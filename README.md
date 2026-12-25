# 随写台 iOS 原生版

原生 SwiftUI + UIKit 画布实现的随写台 iOS App（不是 WKWebView 套壳），支持 iPhone 和 iPad。
可读源码在 OneDrive 工程目录 `suixietai-ios/Suixietai`；本仓库 `encoded/*.b64` 是这些源码的 gzip+base64 编码，GitHub Actions 构建前会还原。

## 功能

- 普通画板：笔、橡皮（整笔/局部、擦完回笔）、撤销/清空、输出 LaTeX / 图片 / 文字 / 文件、启动自动弹出文字输入。
- PDF 接收页：抓取当前页、画质（省/标准/清晰）、缩放、适宽/全览、笔迹同步、完成写回。
- Excalidraw 接收页：抓取整画布、缩放、增量同步、图形/笔迹擦除、重抓底图保持视口。
- 自动从 `https://padink-hub.pages.dev/api/where` 获取电脑当前局域网地址。
- 触控：iPad 上 Apple Pencil 书写，手指单指平移、双指缩放；手指压在屏幕上不再阻塞笔。iPhone 上单指书写，PDF/Excalidraw 里双指缩放/平移。

## 构建

推送到 GitHub `main` 后由 GitHub Actions（macos-15-intel）自动构建未签名 IPA，发布在对应 `build-<run>` Release 里；`build.log` 也作为资产上传，方便排查编译错误。