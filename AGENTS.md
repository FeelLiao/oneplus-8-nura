# 项目记忆

## 硬性约束
- 内核源码：[Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle) master **最新 commit**（CI 每次实时解析，不固定版本）。参考基线：v6.19.0 @ `a00235f5718be6dda1ea112f748c25ece33ad077`（与本地克隆同 commit，已验证同源）。
- **内核 config 会被 Kconfig 静默改写（2026-12-03 实测确认）**：`CONFIG_IPV6=m` 把
  `net/ipv6/netfilter/Kconfig` 整个菜单（`depends on INET && IPV6 && NETFILTER`）的 tristate
  上限压到 m → `NFT_FIB_IPV6` 只能 m → 依赖它的 `NFT_FIB_INET` 也只能 m。源文件写 `=y`
  会被无提示改成 `=m`（构建日志里 prompt 是 `[M/n/?] m`，只有 M/n、没有 y）。
  方案 A（2026-12-03 起）：`CONFIG_IPV6=y` + `NFT_FIB_IPV6=y` + `NFT_FIB_INET=y` 才是真内建，
  之后只刷 boot.img 即可（旧 rootfs 也不缺模块）。CI 在 export 后加了 boot.img IKCONFIG 断言
  （IPV6 / NF_TABLES_INET / NFT_FIB_IPV4 / NFT_FIB_IPV6 / NFT_FIB_INET 必须 =y），不匹配直接 fail。
- 旧 rootfs（v1.0/v1.1，IPv6 是模块）配新内建内核时，`/etc/modules`（alpine-baselayout-data 静态文件）
  里的 `ipv6` 会因旧 modules.builtin 没记录而 modprobe 失败一次（只脏日志）；刷一次配套 rootfs 即恢复。
- **`CONFIG_USB_RTL8152=y`：r8152 USB 以太网驱动内建，不进 rootfs 模块**（2026-12-03 起）。
  `drivers/net/usb/Makefile` 是 `obj-$(CONFIG_USB_RTL8152) += r8152.o` → `=y` 即 obj-y，
  链接进 vmlinux → Image.gz → **boot.img**；只有 `=m` 才会以 r8152.ko 形式装进 rootfs。
  Kconfig 依赖已逐项核对（v6.19.0 源码）：`USB_RTL8152` 本身无 `depends on`（只在
  `USB_NET_DRIVERS` 菜单内，具备 `depends on USB && NET`），且 `select MII/PHYLIB/CRC32/
  CRYPTO_LIB_SHA256`。原配置里唯一低于 y 的是 `CONFIG_MII=m`，已显式改 `CONFIG_MII=y`
  （其余三方本来就是 y；显式写死是为了不依赖 select 的隐式抬升，避免以后被选符号新增依赖
  时变成 unmet direct dependency）。CI 的 boot.img IKCONFIG 断言已加入
  `USB_RTL8152/MII/PHYLIB/CRYPTO_LIB_SHA256`，实际内核若不是 `=y` 直接 fail。
  手机侧 USB 主机栈本来就是内建（`USB=y`、`DWC3=y`、`DWC3_QCOM=y`、`XHCI=y`），
  插 RTL8152/8153 网卡无需任何模块。
- CI runner：build 腿用 **ubuntu-24.04-arm**（公开仓库免费，4 vCPU/16G）——宿主即 aarch64，
  全部包原生编译，无 QEMU 模拟（x86_64 runner 上 systemd 这类无 cross 支持的包要 qemu-only 模拟，慢 5-10 倍）；
  prepare/release 也用 ubuntu-24.04-arm（用户要求全 arm 统一，避免两种镜像环境差异）。runner 版本已固定，不用 ubuntu-latest。
- 注意：arm64 宿主是 pmbootstrap 官方支持的形态，但与本地验证的 x86_64 cross 形态不同——若 CI 出问题，
  优先怀疑 runner 差异（内存/内核特性如 binfmt、DM），必要时可临时切回 ubuntu-24.04 对比。
- 本地机器是 i5-14400（16 线程 / 7.6G RAM，WSL2）**可以本地编译内核**（-j 6，实测 29 分钟）；
  但注意 /home/feel 整体只读挂载，pmbootstrap 全部数据要走 `-c/-w/-p` 指向工作区。
- **铁律：CI/workflow 以本地成功构建实测为准编写**（依赖列表、pmbootstrap 用法、参数），参考仓库
  （SQL0106/oneplus-8-mainline 等）只作机制参考，不照抄——照抄 qemu-user-static/binfmt-support 导致
  runner 上 apt 报 no installation candidate 而失败（本地构建从未装过它们，pmbootstrap 自管 qemu）。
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
- pmbootstrap 在 CI 中**固定到本地验证过的 commit** `6ef6546f9980993a1d0a7cda73497760c9cf60a0`（v3.12.1-era），
  不随 master 漂移（3.13.0 的 nura.eco remote 校验曾把 CI 搞挂，本地 3.12.1 却正常）。升级 pin 需刻意进行，
  升级后重新跑一遍本地构建验证再改。
- pmaports remote 校验随 pmbootstrap 版本变（3.12.x 要 gitlab.postmarketos.org，>=3.13.0 要 gitlab.nura.eco）；
  CI 里把 postmarketos.org 用 `git remote set-url --add origin` 挂为 origin 的第二 URL（**不能另加 remote**：
  新 remote 没 fetch 过 refs，pmbootstrap 读 channels.cfg 的 `git show <remote>/main` 会报 invalid object name，
  CI 二次失败已验证）。origin 克隆即有 refs/remotes/origin/main，两版 pmbootstrap 都选中 origin，均通过。
- WSL2 内核支持 BLK_DEV_DM / BLK_DEV_LOOP，kpartx + losetup 正常。

## CI 结构（build.yml）
- 触发：`push tags v*` / `push main`（paths-ignore 仅 README.md + AGENTS.md；tag 不做排除，永远构建）/ `workflow_dispatch` 手动。
  文档双语：README.md（英文，默认）+ README.zh-CN.md，顶部互相链接切换。
  **只有 tag push 发布 Release**：prepare 里用 `github.ref_type == tag` 判断，非 tag 时 tag 输出为空，
  release job `if: needs.prepare.outputs.tag != ''`。手动触发时 GITHUB_REF_NAME 是分支名，不能当 tag 用。
- prepare job：GitHub API 查 Xo666/mainline-instantnoodle master 最新 commit + raw Makefile 解析
  VERSION/PATCHLEVEL/SUBLEVEL/EXTRAVERSION → 输出 commit/pkgver/tag（EXTRAVERSION 为空属正常）。
- build job（matrix console/phosh 固定）：overlay 注入后 `Pin kernel source` 步骤
  sed 改写 APKBUILD（pkgver/_commit），并把按 commit 下载的 tarball 预置到
  `$WORK/cache_distfiles`（pmbootstrap 的 SRCDEST），sha512 实时计算后 sed 注入 → 保证自动跟随上游且校验真实。
- 缓存：key `pmos-cache-<ui>-<sha>` + restore-keys 前缀，save 后 caches API 自验证。
- 导出：**Artifacts 与 Release 内容完全一致**——flash-<ui> artifact 内含 boot.img + dtbo.img +
  oneplus-instantnoodle-<ui>.img（rootfs 直接用最终名，release job 直接搬）。vmlinuz.sha256 已随跨腿校验一起移除。
  无完整导出 artifact（export.tar/全量文件已移除）。build-logs 仅 failure() 上传。
  **无 OTA apk 发布**（用户已明确移除 pmos-edge）。
- release job：取 console 腿的 boot.img/dtbo.img（UI 无关，只发一份），rootfs 按 UI 发
  oneplus-instantnoodle-<ui>.img（artifact 内即最终名，直接搬）。
  不做跨腿内核哈希校验（曾因两腿 chroot 的 Alpine edge 工具链微版本不同导致 vmlinuz 字节差异而误杀）——
  只对每个文件独立校验 file magic + 非空。gh release create 前置双守卫：job if 含
  最终守卫（两轮 CI 误触发后定型）：release 的 if 只看 ref 与 build 结果
  = startsWith(github.ref, 'refs/tags/') && needs.build.result == 'success'，
  **不依赖 prepare outputs**（曾出现 TAG 为空 release 仍执行的诡异情况——疑似 run 使用了旧版
  workflow 文件，如 tag 指向旧 commit；不猜原因，直接去掉这个依赖）。TAG/KVER/KCOMMIT 在
  release 内有 fallback：TAG 取 GITHUB_REF#refs/tags/，KVER/KCOMMIT 为空时现场查上游 API。
  （先 delete --cleanup-tag 覆盖）。Release notes 用占位符 __KVER__/__KCOMMIT__ + sed 注入
  （heredoc 必须加引号，否则反引号会被 shell 执行）。
- 设备：oneplus-instantnoodle（SM8250，fastboot）。firmware 包不得含 regulatory.db*。
- 刷机：fastboot 刷 boot/dtbo/super。


- **CI 首跑已验证**（main push 触发）：prepare 阶段曾因 SIGPIPE 失败——`set -o pipefail` 下，
  awk 带 `exit` 提前退出会使 >64KB 管道缓冲的上游 printf 收到 SIGPIPE 而整步失败（内核 Makefile ~70KB）。
  修复：EXTRAVERSION 解析去掉 awk exit；cache 自验证改为先捕获再 case 匹配（`grep -q` 同类隐患）。
  本地用 `set -euo pipefail` 复现条件验证通过：PKGVER=6.19.0 解析成功。
- **CI 三次失败（main push）：init 带 `-y` 卡死在镜像选择**——`-y` 把 "Change them?"/"Change mirror?"
  全答 True → 进入 best 延迟测试 → 某镜像无超时挂起（本地是直接 SSL 报错退出，所以本地没暴露）。
  修复：init 去掉 `-y`，`yes ''` 空行走默认值，Change them?→n 直接跳过镜像菜单。
  **教训：CI 里 `-y` init 是反模式，本地验证过的命令形态必须原样搬运。**
- **UUID 钉扎步骤已重写并本地端到端验证（2026-12-03，真实 pmos-export 产物跑通 2 遍）**：
  - 旧 fix_img 方案三个坑：① pmbootstrap 导出的 rootfs 是 **Android sparse 镜像**（字节 0 魔数
    `3a ff 26 ed` = 0xED26FF3A），losetup --partscan 穿不透 sparse 容器看不到 GPT 分区 → p1/p2 不存在；
    ② tune2fs 会往 **stdout** 打版本横幅（实测 `tune2fs 1.47.2 (1-Jan-2025)`），污染
    `read CUR_BOOT CUR_ROOT < <(fix_img ...)` 解析（8d58486 只修了 aligned echo，没修这个）；
    ③ 旧 python `d.replace` 不做存在性断言，替换失败静默 no-op，`strings | grep` 只证明有 UUID 存在
    而非钉扎成功——**绿 ≠ 通过的典型案例**。
  - 新方案（已写入 build.yml，host deps 增加 android-sdk-libsparse-utils）：单个 python 脚本完成——
    CUR UUID 直接从 bootimg v0 头部 cmdline（偏移 64）解析（无需 losetup）；rootfs 先 simg2img 转 raw
    再 losetup --sector-size 4096 --partscan，blkid 读回值与 cmdline **交叉校验一致**；tune2fs 钉到
    6b570899…/a707c561…；fstab 用 sudo tee 改写（CI 非 root 直接 open('w') 不可靠）；img2simg 转回
    sparse（产物保持小体积）；boot.img cmdline 等长（36 字符）原地替换，**每处替换断言恰好出现 1 次**，
    完成后从磁盘重读头部复核 + 统计变更字节数（实测 59 字节，全部落在 cmdline 区）。
  - bootimg v0 头部布局：8 magic + 10×u32 + 16 name → cmdline 在**偏移 64**，512 字节，\0 结尾。
    等长替换时头部 size/offset 字段全部不用动，无需 mkbootimg 重新打包。
  - **udev 竞态（2026-12-03 v1.3 首跑暴露）**：`losetup --partscan` 后立刻 `os.path.exists(/dev/loopXp1)`
    是竞态——两个 run 各随机挂一条腿（console/phosh 轮换），`/dev` 节点由 udev 异步创建。
    修复：以 `/sys/class/block/loopXp1`（内核分区扫描同步生成）判断 attach 成功，`udevadm settle`
    后再等，仍无节点则从 sysfs 的 major:minor 直接 `mknod /dev/pmos-pN`（完全不依赖 udev）；
    attach 先试 4096、失败再试 512 扇区，并打印 raw 大小与 pad。

## 本地构建状态（已验证，2026-11-30）
- 内核包 6.19.0-r0 构建成功：boot/dtbs（含 sm8250-oneplus-instantnoodle.dtb）、333 模块、kernel.release=6.19.0。
- phosh 镜像构建成功：boot.img（Android bootimg header v2，cmdline 含 pmos_boot_uuid）、
  rootfs 2.0G 稀疏镜像、dtbo.img；vmlinuz 解包确认 `Linux version 6.19.0 (Alpine clang 23.1.6)`。
- GitHub tarball sha512=6ac0d9a8…（APKBUILD 内）；本地 git archive 同内容异 gzip → 校验和不同属正常。
- 密钥：`ci/keys/pmos@local-ci.rsa`（私钥已入仓，勿外泄）。

## 待办 / 风险
- build job 两腿（console/phosh）的完整构建尚未在 CI 跑通：SIGPIPE 修复后重推 main 观察（预计 ~50 分钟/腿）。
- 无 OTA 机制：系统更新 = 重刷新 Release 的 boot.img + super 镜像。
