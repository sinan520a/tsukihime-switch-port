# 月姬 · 重制版（全年龄）Nintendo Switch 移植

> 基于 [chromium-nx](https://github.com/shodowlo/chromium-nx)（LKL + Debian Chromium 156 的 Switch homebrew 浏览器），
> 把本项目打包为 **100% 主机离线** 的 `http://127.0.0.1:18888` 页面。零游戏代码改动。

## 原理

- 游戏是纯静态 Web 应用（Vite 构建，根绝对路径 `/remake-config/...`）
- 把游戏资源直接铺进 chromium-nx 的 ext4 镜像**根目录**
- `guest/webroot.c`：随 `LD_PRELOAD` 注入 Chromium 的微型静态服务器（约 300 行 C，惰性启动于首个 getenv、串行 accept、白名单路径），在镜像内 `127.0.0.1:18888` 上服务游戏 → 获得**真实 HTTP origin**
- 保留 `--disable-web-security --allow-file-access-from-files`（兼容 file:// 直开入口）

## 存档（重点）

- **file:// 的 localStorage 不会跨会话持久化**（Chromium 对 opaque origin 仅会话内存）——这是最初"无法保存存档"的根因
- HTTP origin 修复后，游戏 v1.9.6 自带的 **SaveSync** 全链路生效：
  `POST /api/local-save` → `Downloads/saves/tsukihime_autosave.thfull`（`.tmp` 原子替换 + `.bak` 回滚）
  → 落在 **SD 卡 `switch/chromium-nx/Downloads/saves/`**，肉眼可见、可备份
  → 下次启动 `GET /api/local-save` 自动恢复
- PC 测试台已验证跨会话：POST 的存档在第二次运行被完整读回；v3 版已在实机（Atmosphère）验证存档持久化
- 手动 `.thfull` 导入导出照常可用（浏览器文件选择器读写 SD 卡）

## 实机调试

在 SD 卡 `switch/chromium-nx/` 放一个空文件 `webroot-debug`，服务器即输出每请求日志：
- SD 卡 `switch/chromium-nx/Downloads/webroot.log`（hostfs 直写，最可靠）
- 系统日志 `chromium-nx.log` 同步捕获
- 每次启动无条件打印构建指纹 `webroot build N ...`，一眼确认实机运行的是哪一版

## 已知问题与修复记录

- **长时游玩黑屏（有声音有交互）**：nouveau 的 448MB 共享纹理堆被 Chromium 堆到碎片化 → GPU context 丢失
  （实机日志 1053 次 `context lost`、3447 次 `Failed to make current`、无 GL OOM 报错 = 无声耗尽特征）
  **修复**：`--force-gpu-mem-available-mb=64 --force-gpu-mem-discardable-limit-mb=16` 紧预算（原 128/32），
  Chromium 提前淘汰闲置纹理，实测长时游玩不再黑屏。VN 画面静止，代价可忽略
- 备用方案（如仍偶发）：`--disable-gpu` 纯 CPU 软渲染（VN 纯 2D 可用，转场略降帧）

## 版本

- **v1.9.6**：跟随上游 v1.9.6（增量 SaveSync-Patch 覆盖到 v1.9.5 目录即可重建镜像）
  - 上游 v1.9.6 的"本地服务器自动存档"（`/api/local-save` 落盘 `.thfull`）依赖 local server，
    **file:// 模式下不生效**——Switch 端存档仍由 `profile.ext4` 的 localStorage 持久化承担（等效于断电不丢），
    手动 `.thfull` 导入导出照常可用
- v1.9.5：首个移植验证版本（file:// 全绿 + 实机可玩）

## 构建补丁（对 chromium-nx main）

| 补丁 | 内容 |
|------|------|
| 0001 | build-chromium.sh：file:// flags、游戏铺镜像根（`$TSUKIHIME` 指向游戏 `app/` 目录）、Noto CJK 字体、filetest 自检页 |
| 0002 | host_nx.c：DEFAULT_COMMAND 同步 flags + 默认 URL `file:///index.html` |
| 0003 | launcher/main.c：file:// 默认 URL 剥离修复（避免双标签页） |
| 0004 | build-nx.sh：LINE 同步 + 预置「月姬」My sites 磁贴（全屏 + 摇杆鼠标模式） |
| 0005 | Dockerfile：+ fonts-noto-cjk |
| 0006 | host_posix.c：上游隐藏编译 bug 修复（cdp_input 缺 finger 字段初始化） |

应用方式（chromium-nx 仓库根目录）：

```bash
for p in patches/*.patch; do patch -p1 < "$p"; done
```

## 构建（Debian 13 WSL 为例，无需 Docker）

```bash
# 依赖
apt install build-essential gcc-aarch64-linux-gnu libc6-dev-arm64-cross qemu-user-static \
  flex bison bc libelf-dev python3 git make rsync cpio e2fsprogs curl unzip aria2
dpkg --add-architecture arm64 && apt update
apt install libegl1:arm64 libgles2:arm64 libegl-mesa0:arm64 libgl1-mesa-dri:arm64 \
  libegl-dev:arm64 libgles-dev:arm64 chromium-headless-shell:arm64 chromium-shell:arm64 \
  chromium:arm64 fonts-dejavu-core fonts-noto-cjk libavcodec-dev:arm64 \
  libavutil-dev:arm64 libswresample-dev:arm64 libxkbcommon-tools xkb-data

# 内核与 gx
git clone --depth 1 https://github.com/lkl/linux /work/linux
bash gx/build-lkl.sh
NO_TESTS=1 bash gx/build-pc.sh

# 镜像（TSUKIHIME 指向本 Releases 便携包解压后的 app/ 目录）
TSUKIHIME=/path/to/Tsukihime-Remaster-AllAges-v1.9.5/app \
  bash gx/build-chromium.sh

# devkitA64 工具链（apt.devkitpro.org 有地区网络问题时，
# 从 devkitpro/devkita64 Docker 镜像层解出 /opt/devkitpro 即可）

# NRO
bash gx/build-nx.sh
# 产物：gx/dist-nx/switch/chromium-nx/{chromium-nx.nro, chromium-full.ext4, sites.ini}
```

## 安装与游玩

1. `chromium-nx.nro`、`chromium-full.ext4`、`sites.ini` 拷入 SD 卡 `switch/chromium-nx/`
2. Sphaira 建 39-bit Forwarder（或每次按住 R 进 hbmenu 启动，Album 模式内存不够）
3. launcher → **My sites → 月姬** → 全屏游玩；触屏点击推进，左摇杆 = 指针、A = 点击

## 已知限制

- **jitless**：Horizon 禁 W+X 内存，V8 无 JIT，WASM Opus 语音解码走解释器；依赖游戏 v1.9.5 的常驻预解码 Worker 压延迟
- Switch 2（kaiHEN）下同为 jitless，建议以 Switch 1 为准
- `--disable-web-security` 全局生效：本构建请勿用于不可信网页浏览

## 版权与分发

- 游戏素材版权归 TYPE-MOON，本补丁集与构建流程仅供个人学习；**产出镜像（chromium-full.ext4）含全部游戏资源，严禁公开分发**
- 请支持官方正版《月姬 -A piece of blue glass moon-》（Switch 版即语音来源）
