# Android 应用与音视频开发

我用 Java 做 Android 工具，也研究相机预览帧如何变成 H.264 码流，再回到屏幕上。这里可以直接下载应用，或按处理步骤阅读示例源码。

## 汇率换算 · RMBExchangeApp

输入金额，点选币种，立即查看换算结果。支持 31 种货币、双向换算和本地查询记录。联网失败时，人民币、美元、日元和土耳其里拉仍有内置参考值。

**[下载 Android 试用版 v2.1](https://github.com/511430890/RMBExchangeApp/releases/download/v2.1/RMBExchangeApp-2.1.apk)**　·　[使用说明](https://github.com/511430890/RMBExchangeApp#readme)　·　[版本记录](https://github.com/511430890/RMBExchangeApp/releases)　·　[反馈问题](https://github.com/511430890/RMBExchangeApp/issues/new/choose)

## 从相机预览到视频播放

| 想了解什么 | 从这里开始 |
| --- | --- |
| 预览帧怎样送进编码器？ | [CamToH264](https://github.com/511430890/CamToH264) · 从 Camera 回调、YV12 转 I420 读到 MediaCodec 的输入队列。 |
| 怎样把本地 H.264 数据画到屏幕上？ | [CamToH264-1](https://github.com/511430890/CamToH264-1) · 对比 TextureView 和 SurfaceView 两个解码示例。 |
| 设备预览、录像和回放怎样分工？ | [GoSky-Android](https://github.com/511430890/GoSky-Android) · 查看相机界面、USB 相机模块和播放器的工程结构。 |

另外两个小例子展示了 [Android 动画](https://github.com/511430890/Android_Animation) 和 [TCP 文本发送](https://github.com/511430890/NetTCPTool)。这些早期工程保留了当时的依赖和设备假设，各自的 README 里标出了阅读入口和运行限制。
