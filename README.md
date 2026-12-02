# oneplus-8-nura

OnePlus 8（`oneplus-instantnoodle`，高通 SM8250）**Nura**（原 postmarketOS）主线 Linux
构建仓库。内核 **6.19.0**（[Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle)
@ `a00235f57`），通过 GitHub Actions 自动构建可刷机镜像并发布到 Release。

## 产物（Release `v1.0`）

每次手动触发（Actions → Build → Run workflow，`ui=all`、`release=v1.0`）构建完成后，
Release `v1.0` 会包含：

| 文件 | 说明 |
| --- | --- |
| `boot-console.img` / `boot-phosh.img` | Android bootimg（内核 + initramfs + DTB，header v2） |
| `oneplus-instantnoodle-console.img` / `-phosh.img` | rootfs 稀疏镜像（fastboot 直接支持），console 为 headless（SSH），phosh 为 GNOME 移动界面 |
| `dtbo.img` | DTBO 覆盖镜像（两版本通用） |
| `pmos@local-ci.rsa.pub` + `APKINDEX.tar.gz` + `*.apk` | 设备端 OTA 用的自编译 apk |
| `sha256sums.txt` | 全部资产校验和 |

同时每次构建还发布滚动 apk 仓库 Release `pmos-edge`（设备端在线升级用），
Artifacts 里另有完整导出 `postmarketos-oneplus-instantnoodle-<ui>`
（含 boot.img / dtbo.img / rootfs / initramfs / vmlinuz / dtbs / export.tar）。

## 触发构建

- **手动**：Actions → Build → Run workflow
  - `ui`：`all`（默认，console + phosh 两个版本）/ `console` / `phosh`
  - `release`：Release tag，默认 `v1.0`；留空则只构建不发布
- **自动**：push 到 `main`（README/AGENTS/workflow 变更除外；此时不发布 Release）

构建使用固定签名密钥（`ci/keys/`）+ actions cache（packages / config_abuild /
config_apk_keys / ccache），内核全量编译约 30-50 分钟，缓存命中后显著加快。

## 刷机（fastboot）

> ⚠️ **会清空 Android 的 super 动态分区。务必先备份原厂 super 分区再刷。**

1. 备份原厂 super 分区（Android 系统下，一次即可）：
```sh
adb root
adb pull /dev/block/by-name/super super.img
```
2. 关机，按住 `音量-` + `音量+` + `电源` 进入 fastboot（bootloader 需已解锁）。
3. 下载 Release `v1.0` 资产，按 UI 选一套刷入：
```sh
fastboot flash boot  boot-console.img                      # 或 boot-phosh.img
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

## 升级（OTA）

构建成功后，CI 会把自编译包（`APKINDEX.tar.gz` + 4 个 apk + 公钥）发布到滚动 tag
`pmos-edge`（固定 URL `releases/latest/download/`）。

### 一次性配置（设备上，首次升级前）

```sh
# 1. 导入签名公钥（Release 资产里有 pmos@local-ci.rsa.pub，或从本仓库 ci/keys/ 复制）
sudo cp pmos@local-ci.rsa.pub /etc/apk/keys/
# 2. 添加自建仓库源（与官方源并存）
echo "https://github.com/<你的用户名>/oneplus-8-nura/releases/latest/download/" >> /etc/apk/repositories
# 3. 确认已启用官方源
cat /etc/apk/repositories
```

### 日常升级（系统包 + 内核）

```sh
sudo apk update && sudo apk upgrade
```

内核包更新后 mkinitfs → boot-deploy 会自动重建 boot.img 并刷写 boot 分区
（`deviceinfo_flash_kernel_on_update="true"`），升级完 `sudo reboot` 即可。
若升级后无法启动，用电脑重刷对应 commit 的 `boot-*.img`。

## 项目结构

```
packages/
├── device-oneplus-instantnoodle/    # 设备包（deviceinfo、dtbo、内核 cmdline）
├── linux-oneplus-instantnoodle/     # 主线内核包（6.19.0，基于 op8_defconfig）
├── firmware-oneplus-instantnoodle/  # 固件包（adsp/slpi/cdsp/venus/a650/ath11k/qca）
└── alsa-oneplus-instantnoodle/      # ALSA UCM2 音频配置
ci/keys/                             # 固定签名密钥（apk 签名，OTA 信任链）
.github/workflows/build.yml          # matrix（console/phosh）构建 + Release 发布
```

- 内核源码：<https://github.com/Xo666/mainline-instantnoodle>（master，commit `a00235f57`）
- pmOS 参考：`device-oneplus-instantnoodle` 暂未合入上游 pmaports，本仓库以 overlay 方式注入 CI

## 功能状态（6.19.0 + phosh）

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
- 本地也可构建：按官方文档 git/symlink 方式安装 pmbootstrap（gitlab.nura.eco/nura/pmbootstrap），
  `pmbootstrap init` 选择本设备后 `pmbootstrap install`；内核包编译约 30 分钟（i5-14400 实测 29 分钟）。
- 固件包不含 `regulatory.db*`（与 wireless-regdb 冲突）。
