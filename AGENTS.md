# 项目记忆

## 硬性约束
- 内核版本：**6.19.0**，源码 [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle) master @ `a00235f5718be6dda1ea112f748c25ece33ad077`（与本地克隆同 commit，已验证同源）。
- CI 只负责编译内核与出镜像（GitHub runner 4 vCPU / 16G，`-j 4` 实测内核包约 29 分钟级）。
- 本地机器是 i5-14400（16 线程 / 7.6G RAM，WSL2）**可以本地编译内核**（-j 6，实测 29 分钟）；
  但注意 /home/feel 整体只读挂载，pmbootstrap 全部数据要走 `-c/-w/-p` 指向工作区。
- 用户明确要求：不要过度思考；按时汇报进展；办事要靠谱，别浪费用户时间。
- 四条铁律：L-每步有 log；C-每步产物留档（本地+云端）；V-用真实数据验证（API/文件/magic/SHA256，绿≠通过）；R-内容可被后续复用。

## pmbootstrap 关键知识
- 安装走官方 git/symlink 方式（gitlab.nura.eco/nura/pmbootstrap；postmarketos.org 全站重定向到 nura.eco）。
- 签名密钥：`$WORK/config_abuild/abuild.conf` 存在即跳过随机密钥生成（pmb/build/init.py:51）。
  固定密钥入仓 `ci/keys/`，init 后复制到 config_abuild/ + config_apk_keys/。
- apk 包内 `.SIGN.RSA.<key>.rsa.pub` 是签名数据，不是公钥；信任靠 `config_apk_keys` 预置公钥（bind-mount 为 chroot /etc/apk/keys）。
- actions/cache/save 失败只降级 warning → 必须用 caches API 自验证（`actions: write` 权限）。
- `pmbootstrap export <dir>` 导出；`dtbs/` 是目录符号链接 → `tar -ch` 全量包 + `cp -aL`。
- init 交互：`-y` 会让所有 confirm 返回 True（包括 "Change them?" → 进镜像测速 best，
  部分镜像 TLS 会报 TLSV1_ALERT_INTERNAL_ERROR 直接炸掉 init）。对策：预置 config（device/kernel/ui/work/aports）后
  用 `yes '' | pmbootstrap init`（不带 -y），全部吃默认值；镜像保持官方默认源（用户明确不要国内镜像）。
- 主机依赖：kpartx 缺失会直接报错（用户已许可用 apt 装）。
- WSL2 内核支持 BLK_DEV_DM / BLK_DEV_LOOP，kpartx + losetup 正常。

## CI 结构（build.yml）
- prepare job：由 workflow_dispatch 的 `ui`（all/console/phosh）与 `release`（tag，默认 v1.0）算出 matrix。
- build job（matrix console/phosh）：固定密钥注入 → 全量编译 → 缓存自验证（key `pmos-cache-<ui>-<sha>`）→
  完整导出（含 dtbs）→ 上传 artifacts：`postmarketos-oneplus-instantnoodle-<ui>`、`flash-<ui>`
  （boot.img/rootfs.img/dtbo.img/签名公钥，公钥随 flash artifact 走，release job 无 checkout）、`build-logs-<ui>`。
  console 腿额外发布滚动 apk Release `pmos-edge`（OTA 源）。
- release job：仅 workflow_dispatch 且 release tag 非空时跑；下载 flash artifacts，
  组装 `boot-<ui>.img` / `oneplus-instantnoodle-<ui>.img` / `dtbo.img` / apk + 公钥，
  file magic + sha256 验证后 `gh release create <tag>`（先 delete --cleanup-tag 覆盖旧版）。
- push 触发只构建不发布；paths-ignore 含 README/AGENTS/workflows，但 packages/、ci/ 改动会触发编译。
- 设备：oneplus-instantnoodle（SM8250，fastboot）。firmware 包不得含 regulatory.db*。
- 刷机：fastboot 刷 boot/dtbo/super。

## 本地构建状态（已验证，2026-11-30）
- 内核包 6.19.0-r0 构建成功：boot/dtbs（含 sm8250-oneplus-instantnoodle.dtb）、333 模块、kernel.release=6.19.0。
- phosh 镜像构建成功：boot.img（Android bootimg header v2，cmdline 含 pmos_boot_uuid）、
  rootfs 2.0G 稀疏镜像、dtbo.img；vmlinuz 解包确认 `Linux version 6.19.0 (Alpine clang 23.1.6)`。
- GitHub tarball sha512=6ac0d9a8…（APKBUILD 内）；本地 git archive 同内容异 gzip → 校验和不同属正常。
- 密钥：`ci/keys/pmos@local-ci.rsa`（私钥已入仓，勿外泄）。

## 待办 / 风险
- 本仓库首次 CI 运行尚未验证：push 后观察 Actions（预计首跑 ~50 分钟/腿）。
- OTA 公钥路径：设备首次升级需手动放 `pmos@local-ci.rsa.pub` 到 /etc/apk/keys/。
