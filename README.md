# catnet-portal

[pwq.cat](https://pwq.cat) 的门户页：列出 Catnet 的各个服务。单个静态 HTML，没有构建步骤，由 GitHub Pages 从 `main` 分支根目录发布。

| 文件 | 内容 |
|---|---|
| `index.html` | 页面、样式和四种语言的文案（中文、日本語、English、Català；`.cat` 域名要求有加泰罗尼亚语内容） |
| `fonts/` | 自托管的 Google Sans / Google Sans Code（拉丁子集 `.woff2`，SIL OFL 1.1） |
| `avatar.jpg`、`favicon.jpg` | 头像，取自 [homepage](https://github.com/shenxianovo/homepage) 的 `src/app/icon.jpg` |

加减服务时，在 `index.html` 里同时改 HTML 列表和四种语言的 `T` 字典。服务地址以 catnet 仓库的 `catnet.json` 为准。
