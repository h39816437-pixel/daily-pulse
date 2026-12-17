# 夸克资源舱 · GitHub 版

## 本次更新
上传 index.html、style.css、app.js、README.md 四个文件，覆盖仓库同名文件。不要覆盖已有的 data.json，避免清空已经发布的资源。

仓库：https://github.com/h39816437-pixel/daily-pulse
公开页：https://h39816437-pixel.github.io/daily-pulse/
管理页：https://h39816437-pixel.github.io/daily-pulse/?admin=1

网站是独立资源分享站，非夸克官方服务。主题为夸克网盘热点和实用小工具，保留七个可增删的分类。

## 用户投稿
点击“分享资源”，填写标题、分类、资源链接、介绍和提取码，可附参考链接。点击后进入 GitHub 预填的 Issue 页面，用户需登录并点击 Submit new issue 才算完成投稿。需要仓库开启 Issues（Settings → General → Features → Issues）。

投稿不会自动上架。用户可以编辑自己的 GitHub 投稿，但不能更改已发布的 data.json 或网站内容；GitHub 自身不能禁止用户修改他们的 Issue。不要给普通用户仓库写权限。

## 管理员审核发布
1. 在管理页点击“审核投稿”，打开仓库 Issues 查看投稿。
2. 审核资源有效性，点击网站“新增内容”，手动将通过审核的标题、分类、资源链接、说明和提取码填入并保存。
3. 编辑本机草稿前，若其他设备已发布过更新，先导出本机备份，再点击“使用线上版本”，避免旧草稿覆盖新数据。
4. 点击“导出 data.json”。到仓库 Add file → Upload files 上传该文件并 Commit changes。文件名必须为 data.json，不带 (1) 等后缀。
5. 等待 GitHub Pages 部署成功后，公开页面会显示更新。回到对应 Issue 回复处理结果并关闭投稿即可。

## 权限与数据
无需额外数据库和管理员密码，真正发布权限由 GitHub 账号控制。管理页面只是本机草稿编辑工具，任何人打开也不能直接改变公开内容。导入文件会替换当前草稿，请先备份。资源以链接形式保存，不托管文件。打开本地 HTML 时可能无法加载 data.json，可在管理页导入，部署到网站后会自动加载。

管理页支持分类新增、删除、内容编辑和删除。删除分类会将其中内容移到“其他”，若“其他”不存在则移到剩余第一个分类。至少保留一个分类。

如首次安装没有 data.json，请另外创建：
{"version":2,"categories":["游戏","漫文","教程","热点","资料","测试/壁纸","其他"],"entries":[]}
