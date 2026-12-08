# HTML Hub v1.4
Render 本地存储版。上传 HTML、ZIP 或项目文件夹，入口 index.html，保留相对路径。更新项目可上传 ZIP，原链接不变。每项目最多 25 MB、200 文件。旧版 JSON 数据兼容。发布链接公开，勿上传密钥。沙箱隔离可能限制 localStorage、跨域 API、模块脚本等。免费 Render 重启或重新部署可能丢失数据。
部署：Web Service / Node / main / Root Directory html-hub / npm install / npm start / ADMIN_PASSWORD 自设强密码。可选 DATA_DIR 指向付费持久化磁盘。

登录：访问首页自动跳转登录表单，用户名 admin，密码为 ADMIN_PASSWORD。记住登录最长7天，服务重启后需重新登录。发布链接无需登录。


## v1.5
修复首页尾部斜杠路由冲突，增加发布后 HTTP 验证。免费 Render 本地存储仍不保证持久。
