# Asahi Gentoo tweaks

Gentoo-specific tweaks (Portage user patches, ebuild versions)

## Silent U-Boot console

**Package:** `sys-boot/u-boot-2026.04_p1`
**Goal:** suppress U-Boot console output during boot.

Portage user patch at `/etc/portage/patches/sys-boot/u-boot/0001-silent-console.patch`,
picked up automatically by `epatch_user` on every `emerge sys-boot/u-boot` —
no `package.env` entry needed.

```diff
--- a/configs/apple_m1_defconfig
+++ b/configs/apple_m1_defconfig
@@ -8,6 +8,7 @@
 # CONFIG_AUTOBOOT_MENU_SHOW is not set
 CONFIG_BOOTCOMMAND="bootflow scan -b"
 CONFIG_USE_PREBOOT=y
+CONFIG_SILENT_CONSOLE=y
 CONFIG_SYS_CBSIZE=256
 CONFIG_SYS_PBSIZE=276
 # CONFIG_DISPLAY_CPUINFO is not set
--- a/board/apple/mac/mac.env
+++ b/board/apple/mac/mac.env
@@ -1,4 +1,5 @@
 stdin=serial,usbkbd,spikbd,mtpkbd
 stdout=vidconsole,serial
 stderr=vidconsole,serial
 boot_targets=nvme usb
+silent=1
```

`CONFIG_SILENT_CONSOLE` enables the feature at build time; `silent=1` in the
board environment actually turns it on at boot. Both are needed — the config
option alone leaves output on.

**Scope:** U-Boot only. Does not touch m1n1 or GRUB output. Survives
`emerge` as long as the patch file stays in `/etc/portage/patches/`.

**Rollback:** delete the patch file (or set `silent=0` in `mac.env` for a
quick toggle without a rebuild), then re-emerge `sys-boot/u-boot`.

**Status:** confirmed working (31.07.2026).
