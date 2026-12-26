# ZDroid KPW3 — Kindle Paperwhite 3 微信读书极简启动器

> **状态：已在 KPW3（固件 `5.12.2`）真机完成首轮全链路功能验证。**
> 本项目由 [zdroid-kpw4](https://github.com/iamzhangjinpeng/zdroid-kpw4)（提交 `dc2e0ad`）移植而来。
> 实机已验证离线安装、`binder-compatbrk.ko` 自动加载、`zram0`（256 MB）、`vdloop` Mode 2 挂载、微信读书 `2.1.1` 冷启动（约 27 秒）与翻页显示、前光调 0 完全熄灭、微信读书封面休眠唤醒、44 秒无白屏退出回书架及 AOT 热点编译；隔夜长休眠续航与微信读书 `2.1.2` 长时阅读持续验证中。首次安装前仍建议先备份 Kindle 中的书籍。

## 这是什么

为 **Kindle Paperwhite 3（第 7 代，内核 `3.0.35-lab126`，单核 Cortex-A9 / 512 MB 内存 / 1072×1448 300 ppi）**
编写的极简启动器：在越狱后的 Kindle 上离线安装一个精简安卓环境，直接启动微信读书墨水屏版，
支持合盖休眠与安全返回 Kindle 书架。无需 SSH，书架点击图标即可完成安装。

**适用范围**

- 机型：仅 Kindle Paperwhite 3。安装脚本会检查内核版本，其他机型会直接退出，不做任何改动。
- 应用：微信读书墨水屏版（KPW4 上完整验证的版本是 `2.1.2`）。
- 前提：Kindle 已越狱，并且书架里已经能直接运行 `.sh` 脚本。

## 与 KPW4 版本的差异

通用运行时脚本与 KPW4 版保持相同的文件结构和函数命名，方便两边互相移植修复。
机型差异集中在下面几处：

| 项目 | KPW4 版 | 本项目（PW3） |
| --- | --- | --- |
| 内核 | `4.1.15-lab126` | `3.0.35-lab126` |
| 内核模块 | 按固件版本分 4 套，逐一核对版本串 | 所有固件共用一套，内核按版本标记校验 |
| uinput / tun | 需要加载模块 | 内核自带，只补建设备节点 |
| 系统盘文件系统 | ext4 | ext3（与上游对 PW3 的做法一致），挂载时启用扩展属性 |
| 前光调到 0 | 直接熄灭 | 需再写一次系统背光接口才会熄灭（与上游做法一致） |
| 帧间等待 `KFB_SETTLE` | 18（真机调优） | 24（KPW3 5.12.2 真机已实测跟手无残影） |
| 系统盘 vdloop | 可用模式 2 | 取决于数据分区是否 4KB 页对齐（KPW3 5.12.2 真机 LBA16 实测已命中 Mode 2；不满足时自动降级 Mode 1） |
| 调谐参数（提频时长、内存、后台进程数等） | 真机调优 | 原样沿用，未在 PW3 上调优 |

屏幕规格、单核 A9 和 512 MB 内存与 KPW4 相同，并且 i.MX6SL 同样带有 NEON 单元，
所以定制编译的显示程序 `prebuilt/kpw3/veradroid-epd` 直接沿用 KPW4 的构建。

## 安装

### 准备资源文件（在电脑上做一次）

需要准备两部分，缺一不可：

- **源代码**：包含安装脚本、`tools/` 工具、运行时和配置。在 [Releases](https://github.com/iamzhangjinpeng/zdroid_kpw3/releases) 页面点击 “Source code (zip)” 下载并解压，或 `git clone` 本仓库。
- **资源文件 `assets/`**：上游预编译的程序、内核模块和系统镜像，不在源代码里，需要单独获取。两种方式任选其一：

**方式一（推荐）：下载 Release 资产包**

1. 从 [Releases](https://github.com/iamzhangjinpeng/zdroid_kpw3/releases) 下载 `zdroid-kpw3-assets-offline.tar.gz`。
2. 解压到上一步的源代码目录中，得到 `assets/` 文件夹，然后校验：

   ```sh
   tar -xzf /路径/zdroid-kpw3-assets-offline.tar.gz
   sh tools/prepare-assets.sh --verify     # 应显示 ok=20 missing=0 diff=0
   ```

**方式二：从上游离线包提取（开发者）**

1. 下载上游 VeraDroid Mini 的老机型离线包 `veradroid-mini-legacy-0.1.0.tar.gz`
   （[VeraDroid 官网](https://veradroid.wenjin.jp/) 或 GitHub Releases），用 `--mini` 提取 bin 与内核模块。
   完整 rootfs 与 KPW4 版共用同一份文件：从
   [zdroid-kpw4 的 Release](https://github.com/iamzhangjinpeng/zdroid-kpw4/releases) 下载资产包，
   解压后把其中的 `assets/rootfs/kpw4-rootfs.tar.gz` 复制为本仓库的 `assets/rootfs/kpw3-rootfs.tar.gz`
   （上游 `VeraDroid-Offline-Legacy.zip` 的官网直链目前已失效；若你有该 zip，也可用 `--legacy` 提取）。
2. 在源代码目录中执行：

   ```sh
   sh tools/prepare-assets.sh --mini /路径/veradroid-mini-legacy-0.1.0.tar.gz
   sh tools/prepare-assets.sh --verify     # 应显示 ok=20 missing=0 diff=0
   ```

`assets/MANIFEST.txt` 记录了每个文件的 SHA-256 来源和校验值。

### 安装到 Kindle

前提：源代码目录中已有 `assets/` 文件夹，且 `sh tools/prepare-assets.sh --verify` 显示 `ok=20 missing=0 diff=0`。

1. 用 USB 连接 Kindle，确认电脑上出现 Kindle 盘符（macOS 下通常是 `/Volumes/Kindle`）。
2. 在源代码目录中执行：

   ```sh
   sh tools/deploy-kpw3.sh --stage-usb /Volumes/Kindle
   ```

   脚本会先确认 `assets/` 齐全，再把所需文件部署到 Kindle 根目录的 `zdroid-kpw3-src` 文件夹，
   创建 `zdroid-apks` 文件夹，并把安装入口 `ZDroid-Install.sh` 放进 `documents`。
3. 把微信读书墨水屏版 APK 放进 Kindle 根目录的 `zdroid-apks` 文件夹。
4. 弹出 USB，在书架点击 `ZDroid Install`。安装时会一并安装 APK，过程显示中文进度，完成后自动回到书架，
   并出现 `ZDroid WeRead` 图标。之后放进 `zdroid-apks` 的 APK 会在下次启动时自动安装。

安装会在 Kindle 根目录创建约 1.5 GB 的系统盘 `zdroid-kpw3-sys.img`，用来存放系统和应用数据。
安装前 Kindle 的剩余空间需要不少于约 1.7 GB；空间不足、内核版本不符或固件缺少创建系统盘的工具时，
安装会提示原因并退出，不做任何改动。

建议使用上面的部署脚本，而不是在访达或资源管理器里手动复制：macOS 手动复制会在 Kindle 上留下 `._` 开头的
隐藏文件，脚本会自动清理。如果不方便运行脚本，也可以手动把源代码目录中的 `runtime`、`config`、`entries`、
`installer`、`tools`、`assets`、`prebuilt`、`LICENSE` 复制到 Kindle 的 `zdroid-kpw3-src` 文件夹，
并把 `entries/ZDroid-Install.sh` 复制到 Kindle 的 `documents` 文件夹。

## 开发与部署

```sh
sh tools/deploy-kpw3.sh --check                      # 对全部脚本做语法检查
sh tools/deploy-kpw3.sh --stage-usb /Volumes/Kindle   # 首次安装前，把整个仓库部署到 Kindle
sh tools/deploy-kpw3.sh --usb /Volumes/Kindle          # USB 热更新运行时脚本（自动备份）
sh tools/deploy-kpw3.sh --ssh root@192.168.x.x        # Wi-Fi 热更新
sh tools/check-upstream.sh                            # 检查上游更新
```

## 目录结构

```
zdroid_kpw3/
├── runtime/            启动、停止、动作分发、预编译与容器内包装脚本
│   ├── zdroid-start.sh / zdroid-stop.sh / zdroid-action.sh / zdroid-aot.sh
│   ├── lib/            core.sh、kpw3_tune.sh（内核模块、内存、CPU）、container.sh、
│   │                   kindle_ui.sh、daemon.sh、sleep.sh、weread.sh
│   └── ZDroidHome.apk 容器内桌面与悬浮面板
├── installer/install-kpw3.sh   离线安装脚本
├── entries/            书架入口脚本
├── config/zdroid.conf  唯一的配置文件（可在系统盘 user.conf 中覆盖）
├── display/epd.c       显示桥源码（tools/cross/build-epd-kpw3.sh 交叉编译）
├── prebuilt/kpw3/      定制编译的显示程序
├── apps/zdroid-home/   桌面应用源码
├── tools/              资源提取、部署、诊断、上游检查工具
├── assets/             本地提取的上游文件（不入库）
└── docs/               技术说明
```

## 真机验证记录与待持续观察项

- **已完成的首轮真机验证（KPW3 / 固件 `5.12.2` / 微信读书 `2.1.1`）**：
  - 1536 MB `ext3` 系统盘创建与离线安装正常；
  - `3.0.35-lab126` 自动识别 `CONFIG_COMPAT_BRK=y` 并加载 `binder-compatbrk.ko`，`zram0`（256 MB）与 `uinput` 正常；
  - `vdloop.ko` 在 LBA16 对齐分区上直接跑通 **Mode 2**（1536 MB 全直通、零 split），自动跳过定时页缓存去重；
  - `vdkaf-sf` 正常代理框架，冷启动约 27 秒进入微信读书，离线 AOT `speed-profile` 编译正常完成；
  - 连续翻页（`KFB_SETTLE=24`）跟手无花屏无残影，顶部面板前光拉到 `0` 可完全熄灯，微信读书封面休眠/唤醒/联网正常，冷退出约 44 秒干净回到 Kindle 原生书架且 USB 识别正常。
- **待持续观察项**：
  - **长休眠与隔夜待机续航**：首轮仅验证了短休眠与唤醒，隔夜深度休眠耗电与长时唤醒稳定性待补充实测；
  - **其他固件版本与微信读书 `2.1.2`**：目前实机样本为 `5.12.2` + 微信读书 `2.1.1`，`5.16.2.1.1` 与 `2.1.2` 长时阅读表现待更多真机反馈；
  - **vdloop 模式兼容性**：能否启用 Mode 2 取决于数据分区是否 4KB 页对齐，未对齐的机器运行时会自动校验并安全降级 Mode 1（不影响使用）。
  - 首次启动若异常卡住，长按电源键约 15–20 秒重启即可回到 Kindle 原生系统；安装不会改动 Kindle 系统分区。

排查问题或参与真机测试，请查看 [真机测试与日志提交指南](docs/testing-guide.md)（在书架点击 `ZDroid Diag` 一键导出报告，日志位于 Kindle 的 `zdroid-kpw3/logs/`）。

## 许可与致谢

宿主脚本（`runtime/`、`entries/`、`installer/`、`tools/`、`config/`）以 **GPL-3.0-or-later** 开源。

| 来源 | 提供的内容 |
| --- | --- |
| [xyc0677/veradroid-mini](https://github.com/xyc0677/veradroid-mini)（`veradroid-mini-legacy-0.1.0.tar.gz`） | ARM 原生引擎二进制、3.0.35 内核模块（binder / zram / vdloop） |
| [xyc0677/veradroid](https://github.com/xyc0677/veradroid)（`VeraDroid-Offline-Legacy.zip`） | Micro-AOSP 7.1.1 系统镜像（Cortex-A9，512 MB） |
| 本仓库 | `apps/zdroid-home/`、`config/zdroid.conf`、`runtime/**`、`entries/**`、`installer/**`、`tools/**`、`display/epd.c` 的定制部分 |

微信读书墨水屏版 APK 版权归腾讯所有，需自行准备，严禁提交到本仓库。

越狱与第三方系统改造有一定风险，请提前备份 Kindle 中的重要书籍与文档。
