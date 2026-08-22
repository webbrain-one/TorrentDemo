# TorrentDemo
torrent/magnet/ftp/thunder格式种子下载测试

## 运行前准备

本项目依赖迅雷下载引擎的原生动态库（`.so` 文件）。由于这些 `.so` 为闭源二进制文件，仓库中并未包含，直接运行会在加载 native 库时崩溃（`java.lang.UnsatisfiedLinkError`），表现为“下载下来跑不动”。

请从迅雷官方 SDK 获取与设备架构匹配的 `.so` 文件，放入以下目录：

- `thunder/src/main/jniLibs/armeabi-v7a/`
- `thunder/src/main/jniLibs/arm64-v8a/`

补齐 `.so` 文件后重新编译即可正常运行。
