# 文件哈希校验

一个纯前端的单文件文件哈希计算与校验工具，双击 `index.html` 即可使用，无需安装、无需后端。

## 功能特性

- **#** **四算法并行**：MD5、SHA-1、SHA-256、SHA-512 一次算出，逐项一键复制。
- **📦** **拖拽即算**：点击选择或直接拖入文件，进度条实时反馈；文件只在本地计算，不上传。
- **✓** **官方校验值比对**：粘贴下载页给出的 MD5 / SHA 值，自动识别算法并与计算结果比对，匹配绿色高亮、不匹配红色警示。
- **🌓** **深浅色主题**：偏好保存在 `localStorage file-hash-theme`。

## 使用方式

直接用浏览器打开 `index.html` 即可。大文件（>1GB）会整体读入内存计算，请注意内存占用。

## 技术说明

- 单一 HTML 文件，零构建步骤、零外部依赖。
- SHA-1 / SHA-256 / SHA-512 使用浏览器原生 WebCrypto（`crypto.subtle.digest`）；MD5 为内嵌的 RFC 1321 实现（已通过全部 RFC 测试向量及与系统 `md5` 命令交叉验证）。
- 所有计算在浏览器本地完成，文件内容不上传。
- 动态渲染一律使用 `createElement` / `textContent`，避免 XSS 注入风险。

## 在线访问

已通过 GitHub Pages 部署，可直接访问：

🔗 **https://blog.wangruofeng007.com/file-hash/**

源码仓库：https://github.com/wangruofeng/file-hash
