# CozyWeb Files

CozyWeb 的私有文件站，使用 FileBrowser Quantum 在浏览器里浏览、上传和下载服务器上已配置的文件夹。

[![上游 FileBrowser Quantum v2.0.2-stable](https://img.shields.io/badge/FileBrowser_Quantum-v2.0.2--stable-216869)](https://github.com/gtsteffaniak/filebrowser/releases/tag/v2.0.2-stable) · [打开文件站](https://files.cozyweb.cloud/)

## 使用

用站点账户登录后，从侧栏选择有访问权限的文件来源。上传、编辑和分享能力取决于对应账号和来源的设置。仓库中的站点配置模板供部署使用。

## 部署

CozyWeb 部署使用 FileBrowser Quantum 的 Docker 镜像，由 Caddy 转发请求。准备 Docker Compose 后，先按站点部署说明建立数据目录和配置文件，再设置要挂载的文件来源。Compose、应用配置示例和 Caddy 片段都在部署目录。[CozyWeb 部署说明](deploy/cozyweb/)

## 上游与许可证

应用来自 [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser)。文件来源、权限和分享选项见上游文档。[上游 README](README.upstream.md) · [FileBrowser Quantum 文档](https://filebrowserquantum.com/) · [Apache-2.0 许可证](LICENSE)
