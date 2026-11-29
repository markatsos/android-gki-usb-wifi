# Compatibility

Confirmed device + adapter combos, from testing and community
[compatibility reports](../../issues/new?template=compatibility.yml).

**Legend:** ✅ working · 🟡 partial · ❌ failed · (blank) untested

## Devices

| Device | SoC | Kernel string | Status | Prebuilt modules | Reporter |
|---|---|---|---|---|---|
| Teclast P30T | Unisoc UMS9230 (T615) | `5.15.178-android13-8-…-g4ea0fcb5d130-ab13530115` | ✅ | [release](../../releases/latest) | @markatsos |
| Poco F7 | Snapdragon (GKI 6.6) | `6.6.142-4k-g7750565ada3d` | 🟡 | — (build your own) | [@kashyap-tech-hash](../../issues/5) |

The Poco F7 row is **reported, not verified**. The report says monitor mode
worked, but names a driver that cannot drive that adapter, and the reporter's
later output shows a different kernel string — so the details don't yet hang
together. It stays 🟡 until [#5](../../issues/5) is resolved. Only the Teclast
row has been reproduced end to end.

## Adapters

Tested on a confirmed device above.

| Adapter | Chipset | USB ID | Driver | Monitor | Injection | Notes |
|---|---|---|---|---|---|---|
| ALFA AWUS036ACM | MT7612U | `0e8d:7612` | `mt76x2u` | ✅ | ✅ | dual-band; needs `mt7662*.bin` |
| generic USB dongle | MT7601U | `148f:7601` | `mt7601u` | ✅ | ✅ | 2.4GHz only; very common cheap dongle; needs the GKI KMI patch (applied automatically by the workflow) |
| TP-Link Archer T2U Plus | RTL8821AU/8811AU | `2357:0120` | 🟡 unconfirmed | 🟡 reported | — | Reported working on the Poco F7 above. The reporter selected `rtl8xxxu`, but mainline `rtl8xxxu` has no 8821AU support — so this was most likely the out-of-tree build. Driver **pending confirmation** in [#5](../../issues/5); for this chip `morrownr/8821au-20210708` is the best-maintained repo. |

## Known limitation: one adapter module at a time

Each adapter gets its own flashable module. **Enable only the module for the
adapter you're actually using.** Having two enabled at once doesn't work — to
switch adapters:

1. Magisk/KernelSU → Modules → disable the current one, enable the other
2. Reboot
3. Plug in that adapter

In practice this is fine, since you use one adapter at a time anyway.

---

## Your kernel commit isn't public? Still worth trying

`detect.sh` checks whether your kernel's commit (the `gXXXXXXX` token in
`uname -r`) exists on the Android Common Kernel tree. If it doesn't, that used to
read like a dead end here. **It isn't.**

The `module_layout` CRC that `insmod` enforces is computed from **struct
layout**, not from the commit hash. Within one KMI generation the relevant
structures rarely change, so modules built from a *different* ACK commit on the
same branch frequently load fine.

This follows from how the CRC is produced: `genksyms` hashes the type graph of
each exported symbol, and the commit hash is not an input. Two commits with
identical `struct module` and the structs it references therefore yield an
identical `module_layout` CRC, however far apart they are in history.

So this costs one build and one flash to find out, which is always cheaper than
hunting for a vendor source drop you may never find. It is not a guarantee — a
single struct change anywhere in the reachable graph breaks it, and `BTF` or
`LTO` set wrong breaks it on its own.

**How to try it:**

1. Note your kernel generation from `detect.sh` (`ack_branch_guess`). Kernel
   6.6 → `android15-6.6`, 6.1 → `android14-6.1`, and so on. `detect.sh` infers
   this even when `uname -r` has no `androidNN` token.
2. Run the build workflow with that `kbranch` and **`kcommit = auto`** — that
   builds against the newest commit on the branch.
3. Flash it and check:

   ```sh
   dmesg | grep -i module_layout
   ```

   - **nothing** → the CRC matched, you're done
   - `disagrees about version of symbol module_layout` → the CRC really differs;
     now you do need your vendor's GPL source drop

Step 3 costs one flash and a reboot, so it's always worth doing before
concluding your device is unsupported. Match `BTF` and `LTO` to what `detect.sh`
reports — those genuinely do change the CRC.

## About the "Prebuilt modules" column

Modules only load on a kernel whose **`module_layout` CRC matches** the one they
were built against — in practice, the **exact same kernel string**. If your
`uname -r` matches a row above exactly, that row's prebuilt modules should load
on your device too; otherwise build your own (the workflow takes ~35 min).

Links point to the **reporter's own** release. Treat third-party kernel modules
with the caution you'd give any code running in kernel space: prefer building
your own, and only use someone else's binaries if you trust the source.

## Add your device

Run `scripts/detect.sh` — at the end it prints a **pre-filled issue link** with
your kernel and adapter already filled in. Nothing is sent automatically; you
open the link, review, and submit. Confirmed combos get added above.
