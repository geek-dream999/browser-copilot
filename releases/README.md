# Browser Copilot 安装包 / Installation package

本目录保存本机实际安装的上游正式发行包，方便同事快速验证，无需 Node.js。
This directory contains the upstream release installed locally. Node.js is not required.

- 安装包 / Package: [browser-copilot-0.6.23-ocr.zip](browser-copilot-0.6.23-ocr.zip)
- 版本 / Version: 0.6.23, Chrome full OCR build
- 来源 / Source: https://github.com/dcc123456/browser-copilot/releases/tag/v0.6.23
- SHA-256: `e865e2c3eef8e761a51a5621abc393cdb2bed60c08dee46fc12677293959dc05`

## 快速安装 / Quick installation

1. 解压 ZIP 到长期保留的目录。Extract the ZIP to a permanent directory.
2. Chrome 打开 `chrome://extensions/`，开启开发者模式。Open that URL and enable Developer mode.
3. 点击加载未打包的扩展程序，选择直接包含 `manifest.json` 的目录。Click Load unpacked and select the directory containing `manifest.json`.
4. 打开扩展侧边栏，填写自己的模型接口地址、API Key、模型名称并测试连接。Open the side panel, configure your own model endpoint, API key and model ID, then test the connection.
5. 在普通网页的只读模式下要求概括当前页面；再用半自动模式验证操作前的确认提示。Summarize a regular web page in read-only mode, then verify action confirmation in semi-automatic mode.

## 源码与安装包 / Source and package versions

同步的源码来自上游 main 提交 `4bb6c1d`，package.json 标记 0.6.24；此 ZIP 是此前实际安装的上游 0.6.23 成品，并非从当前源码重新构建。
The synchronized source is upstream main commit `4bb6c1d` (package.json version 0.6.24). The ZIP is the previously installed upstream 0.6.23 release, not a rebuild of this source.

本机确认 Chrome 中该扩展已启用；模型连接和网页操作尚未配置验证。源码安装曾受 pnpm 锁文件解析错误阻塞。此同步不包含个人浏览器配置、模型密钥或业务数据。
The extension was confirmed enabled in Chrome. Model connectivity and page actions have not been configured or verified. Source dependency installation encountered a pnpm lockfile parsing error. Personal browser settings, model keys and business data are not included.