# file-hash — 项目约定（给 AI 协作时参考）

纯前端、单文件的文件哈希计算与校验工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../emoji-picker`、`../qr-tool` 等保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零外部依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。禁止引入打包器、框架、npm 依赖或构建步骤。
- **纯前端、无后端**：文件只在浏览器本地读取计算，绝不上传。UI 文案中「文件只在本地计算，不会上传」是承诺，改逻辑时不能违背。
- **渲染用户输入一律 `createElement` / `textContent`**，禁止 `innerHTML` 拼接动态内容（XSS 红线）。静态 SVG 图标常量除外。
- 主题用 `html.dark` 类 + CSS 变量，不要硬编码颜色。

## 关键实现点

- **MD5**：WebCrypto 不支持 MD5，使用内嵌的 RFC 1321 手写实现（`function md5(buffer)`，取 ArrayBuffer 返回 hex）。已验证基准：8/8 RFC 测试向量 + 1MB 随机数据与系统 `md5` 命令一致。改实现后必须重新跑这两组验证。
- **SHA-1/256/512**：`crypto.subtle.digest`，注意传入 `buffer.slice(0)` 副本并行调用。
- **大文件**：目前整体 `file.arrayBuffer()` 读入内存；>1GB 只 toast 提示不阻止。如改为分块流式计算，SHA 系列需换实现（WebCrypto 不支持流式 digest）。
- **比对**：`verifyAgainst()` 把输入去空格转小写后按十六进制长度（32/40/64/128）与四种哈希比对；同长度不匹配标 `mismatch`，命中标 `match`。
- **并发保护**：`calcSeq` 递增序号，计算中途换文件时丢弃过期结果。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/file-hash/
