# 木桌掷骰子 - 手机上云端构建 APK 方案

本项目是一个静态 H5 掷骰子游戏（`www/index.html`），通过 **Capacitor** 包装为 Android 项目，并使用 **GitHub Actions** 在云端构建 APK。你只需要手机 + GitHub 账号。

## 一、项目当前状态（已完成）

- [x] 游戏本体：`www/index.html`（已重建完整可玩版本）
- [x] Capacitor 配置：`capacitor.config.json`
- [x] npm 配置：`package.json`（含 Capacitor 依赖和脚本）
- [x] 云端构建工作流：`.github/workflows/android-build.yml`
- [x] Git 忽略文件：`.gitignore`
- [x] 进度记录：`PROJECT_STATUS.md`

> 说明：`android/` 目录**不需要手动创建/上传**。GitHub Actions 会在云端自动执行 `npx cap add android` 和 `npx cap sync android` 生成它。

## 二、你需要在手机上做的事（GitHub 网页/手机 App）

### 1. 创建 GitHub 仓库
1. 打开 GitHub（App 或浏览器），登录你的账号。
2. 点右上角 `+` -> `New repository`。
3. 仓库名例如：`dice-game`。
4. 选择 `Public` 或 `Private` 都可以（私有仓库 Actions 也能用，但有免费额度限制，一般个人够用）。
5. **不要**勾选 “Add a README file”（避免和本地文件冲突），直接创建。

### 2. 把项目文件上传到仓库
你需要把 `/workspace/1/dice-game/` 里的这些文件上传到仓库根目录：

**必须上传：**
- `www/index.html`
- `package.json`
- `capacitor.config.json`
- `.gitignore`
- `.github/workflows/android-build.yml`
- `PROJECT_STATUS.md`（可选但建议）
- `README_APK.md`（可选但建议）

**不要上传：**
- `node_modules/`（已在 `.gitignore` 中忽略）
- `android/`（云端生成）

#### 手机上上传的简单方法
- **方法 A：GitHub 网页上传**
  1. 进入仓库页面 -> `Add file` -> `Upload files`。
  2. 先上传根目录文件。
  3. `.github/workflows/android-build.yml` 这种嵌套目录，网页上传不方便：可以点 `Add file` -> `Create new file`，文件名输入 `.github/workflows/android-build.yml`（GitHub 会自动建目录），然后把文件内容粘贴进去并提交。
  4. `www/index.html` 同理：创建 `www/index.html` 并粘贴内容。

- **方法 B：用手机 Git 工具（推荐，省事）**
  - 安卓可用 **Termux**（需一定命令行操作）或 **MGit / Spck Editor / Acode** 等带 Git 功能的工具。
  - 如果你愿意用 Termux，我可以给你精确命令。

> 如果你告诉我你更想用“GitHub网页创建文件”还是“Termux/Git App”，我可以按你选的方式给逐屏操作步骤。

### 3. 触发云端构建
1. 上传完成后，进入仓库的 `Actions` 标签页。
2. 第一次可能提示启用 Workflows，点 `I understand my workflows, go ahead and enable them`。
3. 左侧选择 `Build Android APK`。
4. 点 `Run workflow` -> 选择分支（main/master）-> `Run workflow`。
5. 等待几分钟（首次会下载依赖，可能 3-8 分钟）。

### 4. 下载 APK
1. Actions 运行成功后，点进这次运行记录。
2. 页面下方 `Artifacts` 区域会有 `dice-game-debug-apk`。
3. 下载并解压，得到 `app-debug.apk`。
4. 手机上安装 APK 时，允许“安装未知应用”权限。

## 三、如果构建失败，常见排查

- **npm install 失败**：检查 `package.json` 是否完整上传。
- **找不到 www**：检查 `capacitor.config.json` 中 `webDir` 是 `www`，且仓库里有 `www/index.html`。
- **gradlew 权限/构建失败**：工作流已包含 `chmod +x gradlew`；若失败，把 Actions 日志发我，我帮你看。
- **Actions 没出现工作流**：确认文件路径是 `.github/workflows/android-build.yml`，且在默认分支上。

## 四、后续你想改游戏并重新打包

1. 修改 `www/index.html`（或其他 web 文件）。
2. 提交并 push 到 GitHub。
3. Actions 会自动构建新的 debug APK（也可手动 Run workflow）。
4. 在 Artifacts 下载新 APK。

## 五、关于“正式发布版 APK”

当前工作流生成的是 **debug APK**，适合自己安装测试。  
如果要发布到应用商店或给别人长期安装，需要：
- 生成签名 keystore
- 配置签名（`android/app/build.gradle` 或 GitHub Secrets）
- 构建 `assembleRelease` / AAB

这一步涉及密钥安全，我建议你先把 debug APK 跑通后，再让我带你做签名发布版。
