# Daily Pulse 资源聚合页

## 首次上传新版
将 index.html、style.css、app.js、data.json、README.md 五个文件上传至现有仓库根目录，覆盖同名文件。保持 GitHub Pages 的 main / (root) 设置。

公开页面：https://h39816437-pixel.github.io/daily-pulse/
管理页面：https://h39816437-pixel.github.io/daily-pulse/?admin=1

## 每日更新
1. 进入管理页，新增或编辑内容，填写资源链接。提取码写在内容介绍里。
2. 点击“管理分类”增删分类。删除分类会把内容移到“其他”，没有“其他”则移到剩余的第一个分类。至少保留一个分类。
3. 点击“导出 data.json”。
4. 在 https://github.com/h39816437-pixel/daily-pulse 点击 Add file → Upload files，上传导出的 data.json 并点击 Commit changes。文件名必须保持 data.json，不要带 (1) 等后缀。
5. 等待 Actions 中 Pages 部署完成后刷新公开页面。以后只需上传 data.json，不需重复上传程序文件。

## 保存与共享
管理修改只保存在本机浏览器；上传数据文件后才会公开。公开页面总是读取仓库数据。换设备管理或需要跟上其他设备发布的修改时，点击“使用线上版本”，该操作会丢弃未发布草稿。导入文件会替换当前草稿，请先导出备份。

管理入口是编辑工具，不是密码保护。其他人打开后只能编辑他们本机的草稿，无法修改你的仓库；发布权限由 GitHub 控制。不要把密钥放在网页中。

旧版只保存文件名的资源无法恢复下载，需要手动填写链接。支持 http/https，不上传或托管文件。

双击本地网页时可能无法自动加载数据，可在管理页导入 data.json；部署后自动加载。初始数据为空，不含虚构资源。
