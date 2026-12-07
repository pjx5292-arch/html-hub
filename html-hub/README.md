# HTML Hub

1. 在 Cloudflare R2 创建私有 bucket，创建仅限该 bucket 的对象读写 API token，记录 Account ID、Access Key ID、Secret Access Key。
2. 将本目录所有文件上传到 GitHub 仓库。Render 新建 Blueprint 并选择该仓库，或新建 Node Web Service，Build Command 为 npm install，Start Command 为 npm start。
3. 设置 render.yaml 中的五个环境变量。ADMIN_PASSWORD 使用随机强密码。不要提交密钥到 GitHub。可选 PUBLIC_URL 为实际 HTTPS 部署地址，用于二维码。
4. 部署后访问 Render 分配的 HTTPS 地址，用户名 admin，密码为 ADMIN_PASSWORD。
5. 上传 HTML，复制链接或扫码。更新保留原链接，删除后链接失效。

限制：仅支持单文件 HTML（CSS/JS 可内嵌），最大 10 MB。发布链接公开，后台需要密码。网页使用 CSP sandbox 隔离，依赖 localStorage、同源 API、外部 API CORS 或相对资源的网页可能无法正常运行。不要上传包含私密信息或 API Key 的网页。免费 Render 可能休眠，R2 免费额度及计费以平台为准。尚未进行真实云端联调。
