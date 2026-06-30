**AlgerMusicPlayer-Mobile**  
基于 [AlgerMusicPlayer](https://github.com/algerkong/AlgerMusicPlayer) Web 端，借助 Capacitor 打包生成 iOS（IPA）与 Android（APK）移动端安装包。


### 使用说明

#### 1. 音源支持  
- **仅兼容** `lx-music` 音源脚本。  
- 若遇到连接异常，请尝试切换其他音源脚本，通常可解决问题。

#### 2. 内置服务  
- 已集成 `NeteaseCloudMusicApi`，因此安装包体积较大，建议预留充足存储空间。

#### 3. 安装指南  

**iOS**  
- 需自行签名后方可安装（可使用 AltStore、爱思助手等工具）。

**Android**  
- 提供四种 CPU 架构的 APK，请根据设备实际情况选择对应版本：  
  - `armeabi-v7a` – 32位 ARM（适配老旧设备）  
  - `arm64-v8a` – 64位 ARM（绝大多数现代手机）  
  - `x86` – 32位 Intel（模拟器 / 少量设备）  
  - `x86_64` – 64位 Intel（Intel 平板 / 模拟器）  
- 若不确定设备架构，建议先尝试 `arm64-v8a`。


