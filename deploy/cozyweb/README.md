# CozyWeb 文件管理部署

本目录使用 FileBrowser Quantum 2.0.2 的 slim 镜像。服务将应用数据库、普通文件和重要文件保存到三个独立目录。

需要 Docker 和 Docker Compose。在已有部署上使用前先核对挂载位置。以下步骤用于一个新实例。

```sh
cd deploy/cozyweb
mkdir -p state/data/tmp state/files state/important
cp config.example.yaml state/data/config.yaml
docker compose config --quiet
docker compose up -d
```

确保镜像运行用户可以读写三个挂载目录。打开 `http://127.0.0.1:8081`，从容器日志获取首次启动生成的管理员密码并更换。配置样例关闭了公开注册。初始化完成后，将 Caddy 接入 `filebrowser_private` 并导入 [站点示例](Caddyfile.example)。
