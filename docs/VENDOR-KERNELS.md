# Vendor and pre-GKI kernels (5.4-qgki, 4.x, custom forks)

The automated workflow in this repo builds against the **Android Common Kernel**
(ACK). If your kernel didn't come from there, the automation can't help you —
but the **method** still works, and on some kernels it's actually easier than on
a modern GKI device.

This page is for you if `detect.sh` said any of:

- `NOT GKI` (kernel older than 5.10)
- `ack_branch_guess: unknown`
- a kernel string with a vendor suffix and no `androidNN-k` token, such as
  `5.4.302-qgki`, `4.14.180-Lemonade`, `6.6.163-BetterWorld`

## Why the automation stops

A real GKI release is named `w.x.y-zzz-k-suffix` — for example
`5.4.42-android12-0-foo` — where `w.x-zzz-k` is the **KMI version**. That token
is what the workflow pins a build to.

A string like `5.4.302-qgki` has no KMI token. The `qgki` suffix is Qualcomm's
own fork of the common kernel, and its source lives with the OEM, not on
`android.googlesource.com`. There is nothing for the workflow to fetch.

There's a second reason specific to 5.4. GKI came in two generations: **GKI 1.0**
shipped with Android 11 on kernel 5.4 and **GKI 2.0** with Android 12 on 5.10+.
Only GKI 2.0 enforces a stable KMI. GKI 1.0 allowed so much vendor modification
that it never reached the project's goals, and Google has since deprecated it.
So on 5.4 there is no stable interface to build against even in principle — you
build against *your* source or nothing.

## The good news

If your kernel has `CONFIG_CFG80211=y` and `CONFIG_MAC80211=y` built in, you are
in a **better** position than a typical GKI 2.0 user:

| | GKI 2.0 device | Your vendor kernel |
|---|---|---|
| cfg80211 / mac80211 | often must be built and shipped | already built in |
| risk of breaking internal Wi-Fi | real — a custom `cfg80211.ko` clobbers the vendor's | none, you ship neither |
| KMI symbol trimming | can hide symbols your driver needs | not applied the same way |
| what you ship | a stack of `.ko` files | **one** `.ko` |

So yes — building only the USB Wi-Fi driver against your exact kernel source and
`insmod`-ing it is exactly the right approach. That's an ordinary out-of-tree
module build, not a workaround.

## Check these four things first

In this order. The first one can end the project; the rest only cost time.

```sh
# 1. THE HARD GATE. If this is y, stop - unsigned modules will never load.
zcat /proc/config.gz | grep MODULE_SIG_FORCE

# 2. Do you even need to build? Vendor kernels often already have the driver.
zcat /proc/config.gz | grep -iE "MT76|RTL8XXXU|ATH9K_HTC|RT2800USB"
lsmod; ls /vendor/lib/modules/

# 3. Symbol trimming - if y, symbols not used by built-in code may be gone.
zcat /proc/config.gz | grep TRIM_UNUSED

# 4. The exact compiler your kernel was built with. You need this one.
cat /proc/version
```

`detect.sh` reports 1–3 for you. Number 4 matters because of LTO, below.

## Getting your source

GPL requires the OEM to publish it. The usual homes:

| OEM | Where |
|---|---|
| Xiaomi / Redmi / Poco | `github.com/MiCode/Xiaomi_Kernel_OpenSource` |
| Samsung | `opensource.samsung.com` |
| OnePlus / Oppo / Realme | `github.com/OnePlusOSS`, `github.com/oppo-source` |
| Motorola | `github.com/MotorolaMobilityLLC` |
| Sony | `github.com/sonyxperiadev` |

Pick the branch matching your device codename **and** build number. A kernel from
a different firmware revision can still produce different CRCs.

If you run a custom kernel, its source is on the maintainer's GitHub — and
asking them to flip `CONFIG_MT76x2U=m` is often faster than building it yourself.
It costs them one defconfig line.

## The build

```sh
export ARCH=arm64 SUBARCH=arm64
export PATH=/path/to/matching-clang/bin:$PATH

make O=out LLVM=1 <your_device>_defconfig

# enable the driver you need, as a module
./scripts/config --file out/.config -m CONFIG_MT76x2U
make O=out LLVM=1 olddefconfig

# FULL build once: Module.symvers must contain the CRCs for the built-in
# cfg80211/mac80211 symbols your driver links against. modules_prepare alone
# is not enough when CONFIG_MODVERSIONS=y.
make O=out LLVM=1 -j"$(nproc)"

# then just the driver
make O=out LLVM=1 M=drivers/net/wireless/mediatek/mt76 modules
```

Push the `.ko` to the device and load it:

```sh
su
insmod mt76x2u.ko
dmesg | tail -20
ip link            # look for wlan1
```

## The obstacles, in the order they'll bite

**1. `CONFIG_LTO_CLANG=y` — the fiddly one.** With LTO the module must be built
by the **same Clang** that built the kernel, or the symbol CRCs won't line up.
`cat /proc/version` names the exact version; fetch the matching prebuilt from
`android.googlesource.com/platform/prebuilts/clang/host/linux-x86`. Building with
a different Clang is the most common cause of a module that compiles perfectly
and then refuses to load.

**2. `module_layout` CRC mismatch.** The symptom:

```
disagrees about version of symbol module_layout
```

This means your source, config or toolchain doesn't match the running kernel.
Usual causes, most likely first: wrong Clang (see 1), wrong LTO setting, wrong
`CONFIG_DEBUG_INFO_BTF`, source from a different firmware revision.

**3. Driver not in your kernel version.** 5.4 has `mt76x2u`, `mt7601u`,
`ath9k_htc` and `rt2800usb`. It does **not** have RTL8188EU support in
`rtl8xxxu` — that arrived in 6.2, when the old staging `r8188eu` was folded in.
For Realtek on an older kernel you need the out-of-tree driver, and backporting a
newer in-tree driver to 5.4 is usually more work than it's worth.

**4. Firmware.** Same as everywhere: the file must sit where the kernel looks,
under the name the driver asks for. See [TROUBLESHOOTING.md](../TROUBLESHOOTING.md).

## What this repo can still give you

Everything after the module exists is kernel-agnostic and worth reusing:

- the **firmware staging** and SELinux labelling in `packaging/service.sh`
- the **autoprobe-off load trick**, if your SoC has a watchdog that panics on a
  slow `module_init` (a Unisoc problem; Qualcomm devices generally don't need it)
- the **boot script** that survives CE-encrypted storage
- the **monitor-mode** setup through the Kali chroot

Only the build step is ACK-specific.

## If you get it working

Please [file a report](../../../issues/new?template=compatibility.yml). Vendor
kernels are exactly the gap in the compatibility list, and "5.4-qgki, built from
OEM source, mt76x2u loaded" is worth more to the next person than any amount of
theory on this page.
