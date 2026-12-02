**English** | [简体中文](README.zh-CN.md)

# oneplus-8-nura

**Nura** (formerly postmarketOS) for the OnePlus 8 (`oneplus-instantnoodle`, Qualcomm SM8250) —
a mainline Linux build repository. On every `v*` tag push, CI automatically builds flashable
images from the **latest master** of
[Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle) and publishes
them to a GitHub Release.

## Release contents (one per tag)

| File | Description |
| --- | --- |
| `boot.img` | Android boot image (kernel + initramfs + DTB, header v2), **shared by both UIs** |
| `oneplus-instantnoodle-console.img` | Sparse rootfs image, headless console (SSH over USB) |
| `oneplus-instantnoodle-phosh.img` | Sparse rootfs image, Phosh (GNOME for mobile) |
| `dtbo.img` | DTBO overlay image, **shared by both UIs** |
| `sha256sums.txt` | Checksums for all assets |

`boot.img` and `dtbo.img` are UI-independent (the UI lives entirely in the rootfs); CI verifies
that both build legs produced an identical kernel before publishing a single boot/dtbo pair.
Full exports are also available as Artifacts:
`postmarketos-oneplus-instantnoodle-<ui>` (boot.img / dtbo.img / rootfs / initramfs / vmlinuz / dtbs / export.tar).

## Triggering a build

Three triggers — **only `v*` tag pushes publish a Release**:

| Trigger | Behavior |
| --- | --- |
| `git tag v1.0 && git push origin v1.0` | Builds console + phosh and publishes Release `v1.0` with flashable files |
| Push to `main` (README.md / AGENTS.md changes excluded) | Build only, no Release |
| Actions → Build flash images → Run workflow | Build only, no Release |

Each run: resolves the latest upstream commit → parses the kernel version from its Makefile →
downloads the source tarball and pins a freshly computed sha512 → builds both rootfs images →
publishes to the tag's Release. The kernel package takes ~30-45 min per leg (native aarch64
build on `ubuntu-24.04-arm`); caches make re-runs significantly faster.

## Flashing (fastboot)

> ⚠️ **This erases the Android `super` dynamic partition. Back it up first!**

1. Back up the stock super partition (from Android, once):
```sh
adb root
adb pull /dev/block/by-name/super super.img
```
2. Power off, boot to fastboot with `Volume-` + `Volume+` + `Power` (bootloader must be unlocked).
3. From the Release assets, flash one UI variant:
```sh
fastboot flash boot  boot.img
fastboot flash super oneplus-instantnoodle-console.img     # or -phosh (sparse, fastboot supports it directly)
fastboot flash dtbo  dtbo.img
fastboot reboot
```

### First boot

- **console**: the device is on 172.16.42.1/24 over USB; log in via SSH:
```sh
ip link set <usb-nic> up
ip addr add 172.16.42.2/24 dev <usb-nic>
ssh user@172.16.42.1        # password 147147
```
- **phosh**: GNOME mobile session on screen; user `user`, password `147147`.

### Restore Android

```sh
# super.img is the backup from step 1
img2simg super.img super-s.img
fastboot flash super super-s.img
fastboot reboot
```

## Updating

There is no OTA repository — updating means flashing a newer Release's
`boot.img` + rootfs image. The device is set with
`deviceinfo_flash_kernel_on_update="true"`, so on-device package upgrades rebuild the
boot image and reflash the boot partition automatically.

## Artifacts (non-Release builds)

Builds triggered by a `main` push or manually do **not** publish a Release, but all outputs
are attached as Artifacts of the run:

| Artifact | Contents | Retention |
| --- | --- | --- |
| `flash-console` / `flash-phosh` | boot.img / rootfs.img / dtbo.img (directly flashable) | 14 days |
| `postmarketos-oneplus-instantnoodle-<ui>` | Full export (boot / dtbo / rootfs / initramfs / vmlinuz / dtbs / export.tar) | 7 days |
| `build-logs-<ui>` | pmbootstrap build log (for troubleshooting) | default |

## Repository layout

```
packages/
├── device-oneplus-instantnoodle/    # device package (deviceinfo, dtbo, kernel cmdline)
├── linux-oneplus-instantnoodle/     # mainline kernel package (based on op8_defconfig)
├── firmware-oneplus-instantnoodle/  # firmware (adsp/slpi/cdsp/venus/a650/ath11k/qca)
└── alsa-oneplus-instantnoodle/      # ALSA UCM2 audio config
ci/keys/                             # fixed apk signing keys
.github/workflows/build.yml          # console/phosh matrix build + Release publishing
```

- Kernel source: <https://github.com/Xo666/mainline-instantnoodle> (master, auto-followed)
- pmOS note: `device-oneplus-instantnoodle` is not in upstream pmaports yet; this repo injects
  it as an overlay in CI.

## Feature status

| Feature | Status |
| --- | --- |
| Boot / USB networking / SSH | working |
| Display / touch | working |
| Wi-Fi / Bluetooth | working |
| Audio (WCD938x + 2x TFA9874) | working |
| Battery gauge (bq27411) | working |
| Charging | 5W only (no Warp 30W driver) |
| Front camera (imx471) | partially working |
| NFC | working |
| Calls / SMS / mobile data | not working (modem not enabled) |
| GPS / sensors / vibration | untested |
| Boot on plug-in | not supported (press power button) |

## Known caveats

- Kernel config is based on Xo666's `op8_defconfig`; CI additionally disables `DEBUG_INFO`
  to keep the build fast and the package small.
- `deviceinfo` sets `deviceinfo_drm="true"` (required by Phosh).
- Containers (podman / podman-compose) work out of the box: the kernel ships with
  namespaces, cgroup v2, overlayfs, nftables built in; networking bits (veth, bridge,
  masquerade) are modules and autoload at runtime.
- Local builds are possible too: install pmbootstrap via the official
  [git/symlink method](https://wiki.nura.eco/wiki/Pmbootstrap/Installation), run
  `pmbootstrap init` picking this device, then `pmbootstrap install`
  (~30 min kernel build on an i5-14400).
- The firmware package deliberately excludes `regulatory.db*` (conflicts with wireless-regdb).

## Credits

Standing on the shoulders of:

- [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle) —
  mainline enablement for the OnePlus 8 (DTS, drivers, `op8_defconfig`), the kernel this repo builds
- [SQL0106/oneplus-8-mainline](https://github.com/SQL0106/oneplus-8-mainline) —
  direct predecessor of this repo (CI mechanics, signing keys)
- [Nura](https://nura.eco) (formerly postmarketOS) — the distribution itself
  - [pmbootstrap](https://gitlab.postmarketos.org/postmarketOS/pmbootstrap) — build toolchain
  - [pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports) — package definitions
  - [pmbootstrap docs](https://wiki.nura.eco/wiki/Pmbootstrap/Installation) and the
    [vendor kernel guide](https://postmarketos.org/vendorkernel)
- [Alpine Linux](https://alpinelinux.org) — the base distribution

## License

This repository (CI workflow, APKBUILD packaging scripts) is licensed under
[GPL-3.0](LICENSE), matching [pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports)
and [pmbootstrap](https://gitlab.postmarketos.org/postmarketOS/pmbootstrap).
The vendored kernel source remains under its own GPL-2.0; firmware keeps its upstream licenses.
