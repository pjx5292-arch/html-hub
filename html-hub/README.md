# HTML Hub v1.1 — Render 本地存储版

无需 Cloudflare R2。支持单文件 HTML（UTF-8，最大 10 MB）、发布、更新、删除、二维码和密码保护的管理后台。发布链接公开可访问，页面使用 CSP sandbox 隔离，部分依赖浏览器存储或跨域 API 的网页可能不兼容。

## Render 部署
在现有 GitHub 仓库的 html-hub 子目录覆盖全部五个文件。创建 Web Service，连接仓库，选择 main，Root Directory 填 html-hub，Runtime 选 Node，Build Command 为 npm install，Start Command 为 npm start，Instance Type 可选 Free。环境变量 ADMIN_PASSWORD 设置强密码，不要提交到 GitHub。部署后打开 Render 地址，用户名 admin，密码为设置的密码。

## 存储
默认 ./data，每个网页一个 JSON 文件。免费 Render 本地文件在重启、重新部署等情况下可能丢失，链接也会失效。保留原始 HTML。若使用付费持久化磁盘，将 DATA_DIR 设置为磁盘挂载路径（例如 /var/data/html-hub）。本版不迁移 R2 数据。

## 本地运行
npm install 后设置 ADMIN_PASSWORD，再运行 npm start，访问 http://localhost:3000。
