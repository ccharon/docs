# Asahi Gentoo tweaks

Gentoo-specific tweaks (Portage user patches, ebuild versions)

## Silent U-Boot console

**Package:** `sys-boot/u-boot-2026.04_p1`
**Goal:** suppress U-Boot console output and the boot logo during boot.

Portage user patch at `/etc/portage/patches/sys-boot/u-boot/0001-silent-console.patch`,
picked up automatically by `epatch_user` on every `emerge sys-boot/u-boot` —
no `package.env` entry needed.

```diff
--- a/configs/apple_m1_defconfig
+++ b/configs/apple_m1_defconfig
@@ -9,6 +9,7 @@
 # CONFIG_AUTOBOOT_MENU_SHOW is not set
 CONFIG_BOOTCOMMAND="bootflow scan -b"
 CONFIG_USE_PREBOOT=y
+CONFIG_SILENT_CONSOLE=y
 CONFIG_SYS_CBSIZE=256
 CONFIG_SYS_PBSIZE=276
 # CONFIG_DISPLAY_CPUINFO is not set
@@ -33,6 +34,7 @@
 CONFIG_SYS_WHITE_ON_BLACK=y
 CONFIG_NO_FB_CLEAR=y
 CONFIG_VIDEO_SIMPLE=y
+# CONFIG_VIDEO_LOGO is not set
 CONFIG_GENERATE_SMBIOS_TABLE_VERBOSE=y
 CONFIG_SYS_VENDOR=apple
 CONFIG_SYS_BOARD=mac
--- a/board/apple/mac/mac.env
+++ b/board/apple/mac/mac.env
@@ -2,3 +2,4 @@
 stdout=vidconsole,serial
 stderr=vidconsole,serial
 boot_targets=nvme usb
+silent=1
```

`CONFIG_SILENT_CONSOLE` enables the feature at build time; `silent=1` in the
board environment actually turns it on at boot. Both are needed — the config
option alone leaves output on. `CONFIG_VIDEO_LOGO` disabled separately stops
U-Boot from drawing the boot logo on the framebuffer, independent of the
console output.

**Scope:** U-Boot only. Does not touch m1n1 or GRUB output. Survives
`emerge` as long as the patch file stays in `/etc/portage/patches/`.

**Rollback:** delete the patch file (or set `silent=0` in `mac.env` for a
quick toggle without a rebuild), then re-emerge `sys-boot/u-boot`.

**Status:** confirmed working (02.08.2026).

## CPU_FLAGS_ARM and CFLAGS for Apple M2

**File:** `/etc/portage/make.conf`

```
COMMON_FLAGS="-mcpu=native -O2 -pipe"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
CPU_FLAGS_ARM="aes asimd asimddp asimdhp crc32 i8mm neon neon-fp16 sha1 sha2"
```

**Status:** confirmed working (30.07.2026).

## Rescue partition with GRUB boot menu

**Goal:** boot Gentoo Asahi installer/rescue ISOs directly from the GRUB
menu, no USB stick needed, multiple images available in parallel.

**Partition:** `/dev/nvme0n1p5`, 2G, ext4, LABEL=`rescue`,
UUID=`bbf23214-8275-437d-8517-44a4b6a1b2cb`. Sits between the EFI partition
(`nvme0n1p4`) and the LUKS container (`nvme0n1p6`).

**fstab entry** (`/etc/fstab`):

```
UUID=bbf23214-8275-437d-8517-44a4b6a1b2cb	/rescue			ext4	noatime						1 2
```

Mounted automatically to `/rescue` on every boot.

**Directory layout:** ISOs live in `/rescue/iso/*.iso`. Currently there:
`gentoo-arm64-asahi.iso` (label `Gentoo-Asahi-arm64-20260613`). `/rescue` and
`/rescue/iso` are owned root:root with 755 — copying a new image needs
`sudo`, followed by `sudo chown christian:christian` if you want to manage
it yourself afterwards.

**GRUB script:** `/etc/grub.d/99_rescue` (root:root, executable). Picked up
automatically by `grub-mkconfig` — no entry in `40_custom` needed,
`grub-mkconfig` simply runs every executable script under `/etc/grub.d/` in
order.

The script mounts `/rescue` temporarily (if not already mounted), iterates
over `/rescue/iso/*.iso`, reads each ISO's CDLABEL via
`blkid -o value -s LABEL`, and generates its own `menuentry` via loopback
boot (`loopback`, `iso-scan/filename=`, kernel/initrd from
`(loop)/boot/asahi` and `asahi.igz`). That keeps older images bootable in
parallel without maintaining labels by hand — each ISO carries its own
label.

```sh
#!/bin/sh
# Generates one menu entry per ISO found under /iso on the rescue partition
# (UUID below). Drop a new image into /rescue/iso, then run grub-mkconfig --
# done, no manual label bookkeeping needed since every ISO brings its own
# CDLABEL. Older images stay bootable alongside new ones.

RESCUE_MNT="/rescue"
RESCUE_UUID="bbf23214-8275-437d-8517-44a4b6a1b2cb"

mounted_by_us=0
if ! mountpoint -q "$RESCUE_MNT" 2>/dev/null; then
      mkdir -p "$RESCUE_MNT" 2>/dev/null
      mount "UUID=$RESCUE_UUID" "$RESCUE_MNT" 2>/dev/null && mounted_by_us=1
fi

if [ -d "$RESCUE_MNT/iso" ]; then
      for iso in "$RESCUE_MNT"/iso/*.iso; do
              [ -e "$iso" ] || continue
              name=$(basename "$iso" .iso)
              label=$(blkid -o value -s LABEL "$iso" 2>/dev/null)
              [ -n "$label" ] || continue
              cat <<EOF
menuentry "Rescue: $name" {
      insmod part_gpt
      insmod ext2
      insmod iso9660
      insmod loopback
      search --no-floppy --fs-uuid --set=root $RESCUE_UUID
      set isofile="/iso/$(basename "$iso")"
      loopback loop \$isofile
      linux (loop)/boot/asahi dokeymap root=live:CDLABEL=$label rd.live.dir=/ rd.live.squashimg=image.squashfs cdroot iso-scan/filename=\$isofile
      initrd (loop)/boot/asahi.igz
}
EOF
      done
fi

[ "$mounted_by_us" = "1" ] && umount "$RESCUE_MNT" 2>/dev/null

exit 0
```

**Adding a new image:**

1. Copy the ISO to `/rescue/iso/` (needs `sudo`, target directory is
   root:root 755).
2. `sudo grub-mkconfig -o /boot/grub/grub.cfg` — automatically creates a
   new menu entry "Rescue: <filename without .iso>".

**Where to get images:** Gentoo Asahi installer ISOs from
<https://chadmed.au/pub/gentoo/> (`install_` prefix stripped from the
filename, otherwise unmodified).

**Scope:** GRUB boot menu and rescue partition only. Doesn't touch the
running system, no effect on `/boot` (EFI partition) or the LUKS/LVM
chain — purely an extra option in the boot menu.

**Rollback:** remove `/etc/grub.d/99_rescue` and re-run `grub-mkconfig`,
leaving just the regular boot menu. The ISOs and the partition itself can
stay in place independently, or be removed from `/etc/fstab`.

**Status:** confirmed working (02.08.2026).
