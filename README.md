Markdown
# 播客智荐 (Podcast App) - Flutter 前端项目

一款采用“微渐变紫 + 极简白”设计风格的沉浸式播客/纯文字推文阅读 App。项目采用 Flutter 跨平台框架开发，已包含完整的 UI 交互、本地状态管理、日夜模式切换以及 Mock API 接口，可随时无缝对接真实后端。

## ✨ 核心功能特性

* **丝滑启动体验**：定制化闪屏页（Splash Screen）与平滑的路由过渡动画。
* **沉浸式阅读**：去除了冗余播放组件的纯净文本阅读详情页。
* **日夜模式无缝切换**：全局状态监听，支持一键切换浅色（极简白）与深色（沉浸黑）主题。
* **完整账号与个人中心**：
    * 支持登录/注册状态切换。
    * 支持自定义修改昵称与专属卡通虚拟头像（通过开源库实时拉取）。
    * 多账号数据隔离与退出登录功能。
* **动态交互与状态联动**：
    * 首页博主关注/取消关注。
    * 文章收藏与专属“我的收藏”夹同步。
    * 支持标签（#Tag）、标题、博主名称的多维度精准搜索。
* **原生级图标**：已配置 `flutter_launcher_icons`，拥有专属的高清应用桌面图标。

---

## 🛠️ 环境配置要求 (Prerequisites)

在运行此项目之前，请确保您的开发环境已安装并配置好以下工具：

1.  **Flutter SDK**: 建议使用最新稳定版 (Stable Channel)。
2.  **IDE**: 推荐使用 [VS Code](https://code.visualstudio.com/)（需安装 Flutter 和 Dart 插件）或 Android Studio。
3.  **针对 iOS 真机调试 (仅限 Mac)**:
    * 已安装 **Xcode**（可从 Mac App Store 下载）。
    * 已安装 **CocoaPods** (用于管理 iOS 原生依赖)。
    * 一台 iPhone 真机，并在手机 `设置 > 隐私与安全性` 中开启了 **开发者模式**。

---

## ⚙️ 安装与初始化步骤 (Setup)

### 1. 获取依赖
在项目根目录打开终端，运行以下命令拉取 Flutter 依赖包：
```bash
flutter pub get
2. 生成桌面图标 (可选，如已生成可跳过)
如果需要重新生成或更新 App 桌面图标，请运行：

Bash
flutter pub run flutter_launcher_icons
3. iOS 专属配置 (仅编译 iOS 时需要)
进入 ios 目录安装 Pod 依赖，然后进行开发者签名：

Bash
cd ios
pod install
cd ..
配置 Xcode 签名：

在 Finder 中打开 ios/Runner.xcworkspace。

在 Xcode 左侧选中 Runner，点击 Signing & Capabilities。

勾选 Automatically manage signing，并在 Team 中选择您的 Apple ID。

将 Bundle Identifier 修改为您专属的包名（如 com.yourname.podcastapp）。

🚀 运行指南 (Usage)
由于直接使用 Debug 模式（flutter run）在真机上运行时，可能会遇到局域网权限拦截导致应用卡死在白屏状态。

强烈建议使用 Release（正式版）模式启动应用：

在终端（项目根目录下）执行以下命令：

Bash
flutter run --release
为什么使用 Release 模式？

告别白屏：切断了对 Mac 局域网调试端口的依赖，彻底解决网络权限导致的启动卡死问题。

极致性能：代码经过 AOT 编译，运行速度最快，动画最丝滑，还原用户最真实的上手体验。

(注：初次在 iPhone 上安装运行时，可能需要前往手机 设置 > 通用 > VPN与设备管理 中信任您的开发者证书。)

📂 项目目录结构 (Directory Structure)
Plaintext
lib/
├── main.dart                  # 应用入口，包含全局主题与路由配置
├── api/
│   └── api_service.dart       # API 服务层 (含 Mock 数据库与会话管理)
└── screens/
    ├── splash_screen.dart     # 闪屏过渡页
    ├── login_screen.dart      # 登录与注册页
    ├── main_navigator.dart    # 底部导航栏框架
    ├── home_screen.dart       # 首页 (推荐信息流)
    ├── search_screen.dart     # 搜索页
    ├── profile_screen.dart    # 个人中心页
    ├── favorites_screen.dart  # 我的收藏页
    └── detail_screen.dart     # 沉浸式阅读详情页
🔌 后端对接指南 (Backend Integration)
目前项目的数据交互均由 lib/api/api_service.dart 代理。当后端接口就绪后，前端完全不需要修改任何 UI 组件代码，只需：

运行 flutter pub add dio shared_preferences 安装网络和本地存储库。

在 api_service.dart 中，将 await Future.delayed(...) 和 _mockDatabase 替换为真实的 Dio 网络请求。

利用 shared_preferences 将登录成功后返回的 JWT Token 存储在本地，并在后续请求头中携带即可。