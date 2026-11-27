# 掷骰子游戏项目状态

## 目标
- [x] 创建适配手机端的掷骰子游戏（HTML）
- [x] 玩家视角固定在木质桌面图像上
- [x] 可选择加入 1-10 个骰子
- [x] 放入骰子后盖上，摇晃时不知道结果
- [x] 停止摇晃 2 秒后自动出结果
- [x] 出结果后显示每个骰子的点数和总点数
- [x] 出结果后不能再摇，需重新开始
- [x] 摇骰子期间有较为真实的音效（Web Audio 合成）
- [ ] 打包成 APK（用户选择：云端构建方案）

## 已完成
- `www/index.html`：完整游戏已重建，包含木桌视觉、骰盅盖上/揭晓动画、1-10骰子选择、DeviceMotion 摇晃检测、2秒静止判定、结果展示、Web Audio 摇骰音效、模拟摇晃按钮（用于无传感器/测试）。
- `package.json`：已配置 Capacitor 依赖与脚本。
- `capacitor.config.json`：已配置 `appId=com.luna.dicegame`、`appName=木桌掷骰子`、`webDir=www`。
- `.github/workflows/android-build.yml`：已配置 GitHub Actions 云端构建 debug APK。
- `.gitignore`：忽略 `node_modules/`、`android/` 等。
- `README_APK.md`：手机端云端构建操作指南。

## 当前环境/约束
- 用户仅使用手机开发。
- 用户已安装 GitHub 并注册账号。
- 当前工作区未包含 Android SDK/Gradle，不能在本地直接出 APK；采用 GitHub Actions 云端构建。

## 待用户操作
1. 将项目文件上传到 GitHub 仓库（必须含 `www/`、`package.json`、`capacitor.config.json`、`.github/workflows/android-build.yml`）。
2. 在 GitHub Actions 启用并运行 `Build Android APK`。
3. 下载 Artifacts 中的 `dice-game-debug-apk`（`app-debug.apk`）并安装。

## 备注
- `node_modules/` 存在于工作区，但不应上传到 GitHub。
- `android/` 由云端 `npx cap add android` 自动生成，无需手动上传。
