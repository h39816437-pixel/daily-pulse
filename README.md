# Daily Pulse · 热点聚合页

一个无需后端、可直接部署到 GitHub Pages 的热点内容聚合页。支持按分类发布热点、添加对标链接、上传资源，并在浏览器本地保存内容。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `daily-pulse`）。
2. 上传 `index.html`、`style.css`、`app.js`、`README.md` 四个文件。
3. 打开仓库 **Settings → Pages**，在 **Build and deployment** 中选择 **Deploy from a branch**，分支选择 `main` / `/ (root)`。
4. 保存后等待几分钟，GitHub 会生成访问地址。

## 使用说明

点击“发布今日内容”添加话题。内容保存在当前浏览器的 localStorage 中；“导出数据”可下载 JSON 备份。上传的文件内容仅在当前浏览器中可用，若要让所有用户下载，建议将资源放入 GitHub 仓库后填写公开链接。
