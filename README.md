# Android 应用与音视频开发

我用 Java 开发 Android 应用，关注相机采集、H.264 编码和视频回放。这里可以下载汇率换算工具，也可以从具体功能进入音视频项目的源码。

## 汇率换算 · RMBExchangeApp

输入金额，点选币种，立即查看换算结果。支持 31 种货币、双向换算和本地查询记录。联网失败时，人民币、美元、日元和土耳其里拉仍有内置参考值。

**[下载 Android 试用版 v2.1](https://github.com/511430890/RMBExchangeApp/releases/download/v2.1/RMBExchangeApp-2.1.apk)**　·　[使用说明](https://github.com/511430890/RMBExchangeApp#readme)　·　[版本记录](https://github.com/511430890/RMBExchangeApp/releases)　·　[反馈问题](https://github.com/511430890/RMBExchangeApp/issues/new/choose)

## 从相机预览到视频播放

| 想了解什么 | 从这里开始 |
| --- | --- |
| 预览帧怎样送进编码器？ | [CamToH264](https://github.com/511430890/CamToH264) · 从 Camera 回调、YV12 转 I420 读到 MediaCodec 的输入队列。 |
| 设备预览、录像和回放怎样分工？ | [GoSky-Android](https://github.com/511430890/GoSky-Android) · 查看相机界面、USB 相机模块和播放器的工程结构。 |

这两份早期工程的 README 标出了源码入口和运行限制。阅读编码流程可以从相机回调开始，了解应用结构可以从预览和回放页面入手。
