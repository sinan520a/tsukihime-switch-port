# 月姬 · 重制版（全年龄）Nintendo Switch 移植

> 基于 [chromium-nx](https://github.com/shodowlo/chromium-nx)（LKL + Debian Chromium 156 的 Switch homebrew 浏览器），
> 把本项目打包为 **100% 主机离线** 的 file:// 页面。零游戏代码改动。

## 原理

- 游戏是纯静态 Web 应用（Vite 构建，根绝对路径 `/remake-config/...`）
- 把游戏资源直接铺进 chromium-nx 的 ext4 镜像**根目录**，`file:///index.html` 的绝对路径即解析到镜像根
- `--disable-web-security --allow-file-access-from-files` 放行 file:// 下的 fetch/XHR/Web Worker
  （已在 Chromium 156 arm64 + jitless 的 qemu PC 测试台验证：fetch / sync-XHR / Worker / localStorage 全 PASS）
- 存档（localStorage）随 `profile.ext4` 持久化；`.thfull` 导入导出可用浏览器文件选择器从 SD 卡读写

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
