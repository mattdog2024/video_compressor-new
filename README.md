# 万能视频压缩器 v1.0.16

一个功能强大的视频压缩工具，支持将各种视频格式转换为720p H.264 MP4，清晰又小巧。

> **v1.0.16：** 从 GitHub 最新源码重新打包 Windows 64 位离线单文件 EXE；窗口标题、启动日志与 EXE 文件版本保持一致。本次未改变压缩参数及字幕处理逻辑。

> **v1.0.15：** PGS/DVB/VobSub 等图片内置字幕会自动使用 HandBrake 原生烧录器；ASS/SRT 等文字字幕继续走 FFmpeg 快速通道。极速 480p 提升为 900k 视频 / 128k 音频，避免长片明显糊掉。

## ✨ 功能特性

### 核心功能
- 🎯 **万能格式转换** - 支持 MKV/AVI/MOV/FLV/WMV/WebM/TS 等常见格式转720p H.264 MP4
- 📺 **高清小体积** - 极速 480p 使用 900k 视频 / 128k 音频的平衡码率，避免长片明显发糊，也不会无限变大
- 📝 **字幕烧录** - 支持直接烧录内置文本字幕（SRT/ASS/MovText 等）和 PGS/DVB/VobSub 图片字幕；图片字幕自动切换到原生烧录器，每个排队视频可独立选择字幕轨
- 🔊 **音量调节** - 0-100音量自由控制
- ⏩ **跳过片头片尾** - 设置跳过开头/结尾秒数
- 🚀 **GPU硬件加速** - 自动实测NVIDIA/Intel/AMD GPU，极速压缩；驱动不兼容时自动改用CPU，不会因NVENC失败中断
- ✅ **平台兼容模式** - 默认输出 H.264 Main、8位 YUV420P、AAC-LC 48kHz MP4，避免10位视频在上传平台无法播放
- 📦 **批量处理** - 可选择同时压缩 1、2 或 3 个视频，默认最多 3 个

### 额外功能
- 📊 **实时进度** - 显示进度百分比、速度、剩余时间
- 🎨 **暗色主题** - 现代化深色UI，护眼舒适
- 🎚️ **预设质量** - 极速/快速/标准/高质量/无损 五档可选
- 📂 **输出自定义** - 自由选择输出目录和文件名后缀
- 🔇 **可选移除音频** - 进一步缩小文件体积
- 💾 **设置记忆** - 自动保存上次使用的设置
- 🖥️ **视频信息预览** - 显示分辨率、码率、编码、字幕流等详细信息

## 📋 系统要求

- Windows 10/11 (64位)
- 无需联网，完全离线使用
- GPU加速需要对应显卡驱动（可选）

## 🚀 快速开始

### 方式一：直接运行EXE
1. 在 [Releases](../../releases) 下载 `VideoCompressor-v1.0.16-windows-x64.exe`。
2. 双击运行即可使用

### 方式二：从源码构建
```bash
# 1. 安装依赖
pip install Pillow pyinstaller

# 2. 下载 FFmpeg 和 HandBrakeCLI
# 从 https://www.gyan.dev/ffmpeg/builds/ 下载
# 将 ffmpeg.exe 和 ffprobe.exe 放到 assets/ffmpeg/ 目录
# `build.bat` 会自动下载 HandBrakeCLI；它只用于 PGS/DVB/VobSub 图片字幕烧录。

# 3. 运行
python main.py

# 4. 打包为EXE
# 双击 build.bat 或运行:
pyinstaller build.spec --clean --noconfirm
```

## 📖 使用说明

1. **添加文件** - 点击"+ 添加文件"选择视频，或点击"+ 添加文件夹"批量添加
2. **设置参数** - 选择分辨率、质量、编码器等
3. **字幕和并行设置** - 选择“内置字幕（烧录）”后，下面会出现“每个视频单独选择内置字幕”的列表。每一行就是一个视频：可选“自动（默认字幕/第一条）”，或选择该视频自己的任意字幕轨；三个视频可分别选中文、英文或其他字幕，互不影响。选择“同时压缩”可设置 1、2 或 3 个任务。
4. **高级设置** - 默认勾选“平台兼容模式”；上传视频平台时请保持勾选。“字号”是文字字幕的最小值；程序会自动提高过小的字号，并在旁边显示单语与中英双语的实际值。480p 单语至少 28、中英双语至少 26；720p 单语 36 / 双语 34；1080p 单语 48 / 双语 46。PGS/DVB/VobSub 图片字幕保留原片的位置与大小，并使用原生图片字幕烧录器，不能用“字号”修改。
5. **开始压缩** - 点击"▶ 开始压缩"，等待完成

### 编码器选择
- **自动** - 自动选择已经实测可用的最佳编码器（优先GPU）。若显卡驱动在使用中失效，程序会自动用CPU重试一次。
- **NVIDIA NVENC** - NVIDIA显卡硬件加速，速度最快
- **Intel QuickSync** - Intel核显硬件加速
- **AMD AMF** - AMD显卡硬件加速
- **CPU x264** - 软件编码，兼容性最好

### 质量预设
| 预设 | CRF | 速度 | 适用场景 |
|------|-----|------|----------|
| 极速 | 26 | GPU p2 / CPU ultrafast | 480p 视频 900k、音频 128k；适合需要速度又不想明显发糊的长片 |
| 快速 | 26 | veryfast | 日常使用 |
| 标准 | 23 | medium | 推荐默认 |
| 高质量 | 18 | slow | 重要视频 |
| 无损 | 0 | veryslow | 存档备份 |

## 🏗️ 项目结构

```
video_compressor/
├── main.py              # 入口文件
├── gui/
│   ├── app.py           # 主窗口
│   ├── widgets.py       # 自定义控件
│   └── themes.py        # 主题配色
├── core/
│   ├── ffmpeg_engine.py # FFmpeg命令构建与执行
│   ├── hardware.py      # CPU/GPU自动检测
│   ├── subtitle.py      # 字幕处理
│   ├── probe.py         # 视频信息探测
│   └── task_pool.py     # 最多3个任务的并行调度
├── utils/
│   └── helpers.py       # 工具函数
├── assets/
│   ├── icon.ico         # 应用图标
│   └── ffmpeg/          # FFmpeg二进制
├── build.spec           # PyInstaller配置
├── build.bat            # Windows构建脚本
└── requirements.txt     # Python依赖
```

## 📦 自动发布 Windows EXE

现在是**全自动**的：只要有新代码同步到 GitHub 的 `main` 分支，GitHub 就会在全新的 Windows 电脑上自动下载经过校验的 FFmpeg 7.1.1、运行测试、打包 EXE，并把带版本号的成品放到仓库的 [Releases](../../releases) 页面。源码里不需要保存 FFmpeg 的大文件。

你不用填写版本号，也不用点击发布。GitHub 会自己从 `v1.0.1` 开始往上数，每次同步都会自动生成下一个版本，例如 `v1.0.2`、`v1.0.3`。

以后你只要让我“把新代码同步到 GitHub”，等待几分钟后到 **Releases** 页面下载最新的 EXE 就可以了。每次发布包的名字类似：

```text
VideoCompressor-v1.0.1-windows-x64.exe
```

## 📝 许可证

本项目仅供个人学习使用。

图片字幕烧录功能内置了 [HandBrakeCLI](https://github.com/HandBrake/HandBrake) 1.11.2（GPLv2）。发布包会附带其 `COPYING` 和 `LICENSE` 文件；HandBrakeCLI 只在选中 PGS/DVB/VobSub 等图片内置字幕时启动。
