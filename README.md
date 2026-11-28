<div align="center">

# 老雅快跳 · Flappy Dot

**一只大头，一次点击，一条逃不完的缝 —— 轻量级 Flappy 风格跳跃小游戏**

![Flutter](https://img.shields.io/badge/Flutter-3.38.10-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.10.9-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/Version-5.3.0%2B10-FF69B4)

</div>

## 简介

**老雅快跳** 是一款以「大头」为主角的 Flappy 风格休闲跳跃游戏。玩家只需点击屏幕（或按空格）让主角向上跳，穿过由上下两只「抓人的手」组成的缝隙，每穿过一道墙计一次「逃脱次数」。

项目采用 **Flutter 外壳 + 内嵌 HTML5 游戏** 的混合架构：Flutter 负责竖屏沉浸式全屏与离线加载，游戏本体是 `assets/www/index.html` 中用 Canvas 2D 与原生 JavaScript 编写的单页小游戏。整个应用纯本地运行，无需联网，无第三方游戏引擎依赖，体量小、启动快。

## ✨ 功能特性

- **单点跳跃操作** —— 点击屏幕或空格键让主角上跳，松手后受重力自然下坠，操作跟手。
- **手墙障碍与计分** —— 上下「手」构成通道，成功穿过即累积「逃脱次数」。
- **最佳成绩持久化** —— 通过 `localStorage` 记录历史最佳（BEST），重开应用仍保留。
- **静音开关并记忆状态** —— 一键切换音效，静音偏好本地保存。
- **日间 / 夜间双主题** —— 跟随手机系统深浅色自动切换配色。
- **轻量背景动画** —— Canvas 绘制云朵与樱花花瓣，纯代码实现、无额外资源开销。
- **竖屏沉浸式全屏** —— 锁定竖屏、隐藏系统栏，禁用缩放并拦截外部跳转，专注游戏本身。
- **素材可替换** —— 主角、手墙、草地、音效等集中在 `assets/` 目录，方便二次换皮。

## 🧱 技术栈 / 架构

- **应用外壳**：Flutter（Dart SDK `^3.10.9`），Material 组件。
- **WebView 容器**：`webview_flutter ^4.14.1`，开启 JS、禁用缩放、禁止导航跳转，加载本地 asset 页面。
- **游戏本体**：原生 HTML5 `Canvas 2D` + JavaScript 单页（无游戏引擎），含物理、碰撞、计分与主题切换逻辑。
- **平台层**：Android（Kotlin / Gradle KTS / Java 17）。
- **持续集成**：GitHub Actions 自动构建调试版 APK。

外壳只做三件事：锁定竖屏与沉浸式全屏、创建 WebView 加载 `assets/www/index.html`、保持纯离线单页运行。游戏状态与规则全部由前端脚本管理。

## 🚀 快速开始 / 构建

需先安装 [Flutter](https://flutter.dev/)（建议 3.38.x，Dart 3.10.x）与 Android SDK。

```bash
# 安装依赖
flutter pub get

# 本地运行（连接设备或模拟器）
flutter run

# 构建调试版 APK
flutter build apk --debug
```

构建产物位于 `build/app/outputs/flutter-apk/`。

> 说明：当前 `android/app/build.gradle.kts` 的 release 构建仍使用 debug 签名密钥，正式发布前需自行配置发布签名；CI 流程仅构建并上传 **debug** APK。

## 📂 目录结构

```
flappy-dot-flutter/
├── lib/main.dart           # Flutter 入口：竖屏沉浸式外壳 + WebView 容器
├── assets/www/
│   ├── index.html          # 游戏本体（Canvas + 原生 JS 单页）
│   └── assets/             # 游戏素材（主角 / 手墙 / 草地 / 音效）
├── android/                # Android 工程（Kotlin、Gradle KTS）
├── .github/workflows/      # GitHub Actions 自动构建 APK
├── pubspec.yaml            # 依赖与资源声明
└── analysis_options.yaml   # Dart 静态检查规则
```

## 📄 许可 / 致谢

- 本仓库当前未包含 `LICENSE` 许可证文件，版权归作者 **lyrnoxfan** 所有。如需开源授权，请另行添加许可证文件。
- 游戏美术素材（主角、手墙、草地等）与音效位于 `assets/www/assets/`，使用时请遵循相应权利归属。
- 感谢 Flutter 与 `webview_flutter` 提供的跨平台外壳与 WebView 能力。
