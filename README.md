# 转码器 iOS 工程

一个 WKWebView 壳，加载内置的 `index.html`（与手机网页版同一套逻辑，离线可用）。

- 包名：`com.dsh.zhuanmaqi`
- 最低系统：iOS 14.0
- 显示名：转码器
- 图标：红色「文」字（Assets 里 1024×1024）

> 说明：iOS 的可执行文件（Mach-O）必须用 Xcode / iOS SDK 编译，Windows 上无法产出可用 IPA。
> 这份工程就是为了让你在 Mac 上一键构建，或在 GitHub Actions 的 macOS 机器上云端构建。

## 目录结构

```
ios-src/
├─ project.yml                  # XcodeGen 工程描述（自动生成 .xcodeproj）
├─ App/
│  ├─ Sources/ZhuanMaQiApp.swift   # SwiftUI + WKWebView
│  ├─ Resources/index.html         # 转码器页面
│  ├─ Assets.xcassets/             # 应用图标
│  └─ Info.plist
└─ .github/workflows/build-ipa.yml # 云端构建未签名 IPA
```

## 方式一：在 Mac 上构建

```bash
brew install xcodegen
cd ios-src
xcodegen generate
open ZhuanMaQi.xcodeproj
```

然后：

1. Xcode → 选中 ZhuanMaQi target → Signing & Capabilities → 选你的 Team（自动签名）
2. 选真机/模拟器，⌘R 运行
3. 出 IPA：Product → Archive → Distribute App → Ad Hoc / Development → Export

也可以命令行产出**未签名** IPA（再自己签名）：

```bash
xcodebuild -project ZhuanMaQi.xcodeproj -scheme ZhuanMaQi \
  -configuration Release -sdk iphoneos \
  -archivePath build/ZhuanMaQi.xcarchive archive \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" DEVELOPMENT_TEAM=""

mkdir -p build/Payload
cp -R build/ZhuanMaQi.xcarchive/Products/Applications/ZhuanMaQi.app build/Payload/
(cd build && zip -qry ZhuanMaQi-unsigned.ipa Payload)
```

## 方式二：没有 Mac？用 GitHub Actions

1. 把 `ios-src` 里的内容推到 GitHub 仓库（保留 `.github/workflows/build-ipa.yml`）
2. Actions → build-ipa → Run workflow
3. 跑完在 Artifacts 下载 `ZhuanMaQi-unsigned-ipa`

这是未签名 IPA，用 AltStore / Sideloadly / 企业签名服务重签后即可安装。

### 方式二补充：完全不用命令行（网页操作）

没有装 git 也能做，全程在浏览器里完成：

1. 打开 github.com → 右上角 `+` → **New repository**
   - Repository name：`zhuanmaqi-ios`（随意）
   - 可见性：**Public**（Actions 时长完全免费）或 **Private**（免费 2000 分钟/月，macOS 按 10 倍计，够用）
   - 不要勾选 “Add a README file”，直接 Create
2. 解压 `转码器-iOS工程.zip`，把里面的 `App` 文件夹、`project.yml`、`README.md` 拖进网页的 “uploading an existing file” 区域并提交
3. `.github` 是隐藏文件夹，网页拖拽通常带不上，手动创建：
   - **Add file → Create new file**
   - 文件名填：`.github/workflows/build-ipa.yml`
   - 把 zip 里同名文件的内容整段粘贴进去 → Commit changes
4. 仓库顶部 **Actions** → 若提示启用，点 “I understand my workflows, go ahead and enable them”
5. 左侧选 `build-ipa` → **Run workflow** → 分支选 `main` → Run workflow
6. 等 3~8 分钟，进入这次运行，页面底部 **Artifacts** → 下载 `ZhuanMaQi-unsigned-ipa`
7. 解压得到 `ZhuanMaQi-unsigned.ipa`（未签名）→ 用你自己的签名方式（AltStore / Sideloadly / 企业签名）重签安装

## 自定义

- 改页面：编辑 `App/Resources/index.html`（就是手机网页版，逻辑与电脑版一致）
- 改包名：`project.yml` 里的 `PRODUCT_BUNDLE_IDENTIFIER`
- 改图标：替换 `App/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png`

## 备选：不打包也能用

iPhone 的 Safari 打开 `转码器-手机版.html` → 分享 → 添加到主屏幕，效果与 App 基本一致，且无需签名。
