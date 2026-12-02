**English** | [简体中文](README.zh-CN.md)

# oneplus-8-nura

**Nura**（原 postmarketOS）for OnePlus 8（`oneplus-instantnoodle`，高通 SM8250）主线 Linux 构建仓库。
每次推送 `v*` 标签时，CI 自动拉取 [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle)
master **最新主线内核源码**构建可刷机镜像并发布到对应 Release。

## 产物（每 tag 一个 Release）

| 文件 | 说明 |
| --- | --- |
| `boot.img` | Android bootimg（内核 + initramfs + DTB，header v2），**两个 UI 通用** |
| `oneplus-instantnoodle-console.img` | rootfs 稀疏镜像，headless console（SSH） |
| `oneplus-instantnoodle-phosh.img` | rootfs 稀疏镜像，phosh（GNOME 移动界面） |
| `dtbo.img` | DTBO 覆盖镜像，**两个 UI 通用** |
| `sha256sums.txt` | 全部资产校验和 |

`boot.img` / `dtbo.img` 与 UI 无关（UI 只存在于 rootfs 里）；CI 会校验两条构建腿的内核哈希一致后才发布单一 boot/dtbo。
Artifacts 里另有完整导出 `postmarketos-oneplus-instantnoodle-<ui>`
（含 boot.img / dtbo.img / rootfs / initramfs / vmlinuz / dtbs / export.tar）。

## 触发构建

三种触发方式，**只有推送 `v*` 标签会发布 Release**：

| 触发方式 | 行为 |
| --- | --- |
| `git tag v1.0 && git push origin v1.0` | 构建 console + phosh 并发布 Release `v1.0`（刷机包） |
| push 到 `main` 分支（仅排除 README.md / AGENTS.md 的变更） | 只构建验证，不发 Release |
| Actions → Build flash images → Run workflow | 只构建验证，不发 Release |

每次构建都会：查询上游 master 最新 commit → 解析 Makefile 得到内核版本 → 下载源码包并实时计算校验和
→ 编译 console + phosh 两套 rootfs → tag 触发时发布到该 tag 的 Release。
arm64 原生编译（`ubuntu-24.04-arm`），内核包约 30-45 分钟/腿，缓存命中后显著加快。

## 刷机（fastboot）

> ⚠️ **会清空 Android 的 super 动态分区。务必先备份原厂 super 分区再刷。**

1. 备份原厂 super 分区（Android 系统下，一次即可）：
```sh
adb root
adb pull /dev/block/by-name/super super.img
```
2. 关机，按住 `音量-` + `音量+` + `电源` 进入 fastboot（bootloader 需已解锁）。
3. 下载 Release 资产，按 UI 选一套刷入：
```sh
fastboot flash boot  boot.img
fastboot flash super oneplus-instantnoodle-console.img     # 或 -phosh（稀疏镜像，fastboot 直接支持）
fastboot flash dtbo  dtbo.img
fastboot reboot
```

### 首次进入系统

- console 版：设备处于 172.16.42.1/24，通过 USB 网络用 SSH 登录：
```sh
ip link set <usb网卡> up
ip addr add 172.16.42.2/24 dev <usb网卡>
ssh user@172.16.42.1        # 密码 147147
```
- phosh 版：开屏即 GNOME 移动界面，用户 `user` 密码 `147147`。

### 恢复 Android

```sh
# super.img 为步骤 1 备份的原厂分区
img2simg super.img super-s.img
fastboot flash super super-s.img
fastboot reboot
```

## 更新系统

无 OTA 源——更新即刷入新版 Release 的 `boot.img` + rootfs 镜像。设备端已设置
`deviceinfo_flash_kernel_on_update="true"`，设备上的系统包升级会自动重建 boot.img 并刷写 boot 分区。

## Artifacts（非 Release 构建）

push `main` 或手动触发的构建不发布 Release，但**产物都在本次运行的 Artifacts 里**下载：

| Artifact | 内容 | 保留 |
| --- | --- | --- |
| `flash-console` / `flash-phosh` | boot.img / rootfs.img / dtbo.img（直接可刷） | 14 天 |
| `postmarketos-oneplus-instantnoodle-<ui>` | 完整导出（boot / dtbo / rootfs / initramfs / vmlinuz / dtbs / export.tar） | 7 天 |
| `build-logs-<ui>` | pmbootstrap 构建日志（失败排查用） | 默认 |

## 项目结构

```
packages/
├── device-oneplus-instantnoodle/    # 设备包（deviceinfo、dtbo、内核 cmdline）
├── linux-oneplus-instantnoodle/     # 主线内核包（基于 op8_defconfig）
├── firmware-oneplus-instantnoodle/  # 固件包（adsp/slpi/cdsp/venus/a650/ath11k/qca）
└── alsa-oneplus-instantnoodle/      # ALSA UCM2 音频配置
ci/keys/                             # 固定 apk 签名密钥
.github/workflows/build.yml          # console/phosh matrix 构建 + Release 发布
```

- 内核源码：<https://github.com/Xo666/mainline-instantnoodle>（master，自动跟随）
- pmOS 参考：`device-oneplus-instantnoodle` 暂未合入上游 pmaports，本仓库以 overlay 方式注入 CI

## 功能状态

| 功能 | 状态 |
| --- | --- |
| 启动 / USB 网络 / SSH | 可用 |
| 屏幕 / 触摸 | 可用 |
| WiFi / 蓝牙 | 可用 |
| 音频（WCD938x + TFA9874×2） | 可用 |
| 电池电量（bq27411） | 可用 |
| 充电 | 仅 5W（Warp 30W 无驱动） |
| 前置相机（imx471） | 部分可用 |
| NFC | 可用 |
| 电话 / SMS / 移动数据 | 不支持（modem 未启用） |
| GPS / 传感器 / 马达 | 未测试 |
| 插电自动开机 | 不支持（关机插电需按电源键） |

## 已知坑

- 内核配置基于 Xo666 的 `op8_defconfig`，CI 中额外关闭 `DEBUG_INFO` 以减小体积、加快编译。
- deviceinfo 已设置 `deviceinfo_drm="true"`（phosh 需要此标记）。
- 容器（podman / podman-compose）开箱即用：内核内建 namespaces、cgroup v2、overlayfs、nftables；
  网络相关（veth、bridge、MASQUERADE）为模块，运行时自动加载。
- 本地也可构建：按官方 [git/symlink 方式](https://wiki.nura.eco/wiki/Pmbootstrap/Installation) 安装 pmbootstrap，
  `pmbootstrap init` 选择本设备后 `pmbootstrap install`（i5-14400 实测内核编译约 30 分钟）。
- 固件包不含 `regulatory.db*`（与 wireless-regdb 冲突）。

## 致谢

- [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle) —— OnePlus 8 主线使能（DTS、驱动、`op8_defconfig`），本仓库的内核源
- [SQL0106/oneplus-8-mainline](https://github.com/SQL0106/oneplus-8-mainline) —— 本仓库的直接前身（CI 机制、签名密钥）
- [Nura](https://nura.eco)（原 postmarketOS）—— 发行版本体
  - [pmbootstrap](https://gitlab.postmarketos.org/postmarketOS/pmbootstrap) —— 构建工具链
  - [pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports) —— 设备/系统包定义
  - [pmbootstrap 文档](https://wiki.nura.eco/wiki/Pmbootstrap/Installation) 与 [vendorkernel 指南](https://postmarketos.org/vendorkernel)
- [Alpine Linux](https://alpinelinux.org) —— 底层发行版

## 许可

本仓库（CI 工作流、APKBUILD 打包脚本）采用 [GPL-3.0](LICENSE)，与
[pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports) /
[pmbootstrap](https://gitlab.postmarketos.org/postmarketOS/pmbootstrap) 一致。
内核源码遵循其自身的 GPL-2.0，固件遵循各自上游许可。
