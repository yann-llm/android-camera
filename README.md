# 我的应用 (My Application)

一个使用 Jetpack Compose 构建的现代化 Android 应用程序，展示了高级相机功能、媒体管理和本地数据持久化。

## 功能特性

- **高级相机能力**：使用 CameraX 实现高质量的照片拍摄和视频录制。
- **媒体库管理**：
    - 列表按编辑时间倒序排列，优先展示最新内容。
    - 智能视频预览：自动提取视频首帧作为列表缩略图。
- **沉浸式媒体查看器**：
    - 全屏查看照片和视频，支持双指缩放查看图片细节。
    - 使用 Google Media3 (ExoPlayer) 实现高性能视频播放。
    - 媒体条目之间支持无限循环的左右滑动切换。
- **个人资料与持久化**：
    - 使用 Jetpack DataStore 实现用户名和头像 URI 的本地持久化存储。
    - 智能头像管理：支持相册选择并自动处理 URI 持久化访问权限。
    - 交互优化：输入框失去焦点自动保存，点击外部区域自动清除焦点。
- **流畅交互导航**：
    - **滑动切台**：底部标签栏配合 HorizontalPager，支持全屏左右滑动切换主页与个人中心。
    - **返回拦截**：针对拍摄模式和预览模式优化了系统返回键处理，侧滑返回先退出预览而非直接关闭应用。
- **现代化 UI/UX**：完全基于 Jetpack Compose 和 Material 3 设计。

## 技术栈

- **UI 框架**：Jetpack Compose, Material 3
- **多媒体**：CameraX (Core, Video, View), MediaStore, Google Media3 (ExoPlayer)
- **数据存储**：Jetpack DataStore (Preferences)
- **图片加载**：Coil (集成 VideoFrameDecoder 视频解码)
- **核心语言**：Kotlin + Coroutines & Flow

## 快速入门

1. 克隆代码库：`git clone git@github.com:yann-llm/android-camera.git`
2. 在 Android Studio 中打开项目。
3. 同步 Gradle 并在 Android 设备上运行（最低 SDK 版本 24）。
