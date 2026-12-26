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

`boot.img` and `dtbo.img` are UI-independent (the UI lives entirely in the rootfs); a
Release takes both from the console build leg.
On non-release builds the same files are attached as Artifacts (`flash-console` / `flash-phosh`).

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

> ⚠️ **This overwrites the Android `super`, `boot` and `dtbo` partitions. Back up all three first!**
> A `super` backup alone is not enough: restoring Android also needs the stock `boot` and `dtbo`.

1. Back up the stock partitions, once. This needs root: `adb root` is refused on stock builds, so
   use a rooted Android or a custom recovery whose `adb shell` runs as root:
```sh
adb shell getprop ro.boot.slot_suffix     # active slot, _a or _b - used below
adb pull /dev/block/by-name/boot_a stock-boot.img
adb pull /dev/block/by-name/dtbo_a stock-dtbo.img
adb pull /dev/block/by-name/super  super.img
```
   If `adb pull` is denied on a rooted Android, read the partitions through `su` instead, e.g.
   `adb exec-out "su -c 'cat /dev/block/by-name/boot_a'" > stock-boot.img`. Check that every file
   has the size of its partition before you continue.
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

The password is the same in every image and SSH is enabled: change it with `passwd` right after the
first login.

### Restore Android

Flash the backups from step 1 while the same slot is active:

```sh
img2simg super.img super-s.img
fastboot flash boot  stock-boot.img
fastboot flash dtbo  stock-dtbo.img
fastboot flash super super-s.img
fastboot reboot
```

## Updating

There is no OTA repository — updating means flashing a newer Release's
`boot.img` + rootfs image. The device is set with
`deviceinfo_flash_kernel_on_update="true"`, so on-device package upgrades rebuild the
boot image and reflash the boot partition automatically.

## Artifacts (non-Release builds)

Builds triggered by a `main` push or manually do **not** publish a Release, but their
Artifacts mirror the release contents exactly — one artifact per UI variant:

| Artifact | Contents | Retention |
| --- | --- | --- |
| `flash-console` | boot.img + dtbo.img + oneplus-instantnoodle-console.img | 14 days |
| `flash-phosh` | boot.img + dtbo.img + oneplus-instantnoodle-phosh.img | 14 days |

Build logs are attached as `build-logs-<ui>` **only when a build fails**.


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
