# CozyWeb Files

CozyWeb 的私有文件站，使用 FileBrowser Quantum 在浏览器中浏览、上传和下载服务器上已配置的文件。

[访问站点](https://files.cozyweb.cloud/) · [部署说明](deploy/cozyweb/README.md)

## 快速开始

使用站点账号登录，在侧栏选择有访问权限的文件来源，打开或下载所需文件。上传、编辑和分享能力取决于账号和文件来源的权限设置。

## 部署与维护

准备 Docker 和 Docker Compose，按部署说明创建应用数据、普通文件和重要文件的挂载目录，再从模板生成配置。初始化管理员账号后，由 Caddy 转发站点请求。将模板用于已有实例前，先核对挂载路径和目录权限。[Compose、配置和 Caddy 示例](deploy/cozyweb/README.md)

## 上游与许可

文件管理应用基于 [FileBrowser Quantum v2.0.2-stable](https://github.com/gtsteffaniak/filebrowser/releases/tag/v2.0.2-stable)。文件来源、权限和分享选项见上游文档。[上游 README](README.upstream.md) · [FileBrowser Quantum 文档](https://filebrowserquantum.com/) · [Apache-2.0 许可证](LICENSE)
