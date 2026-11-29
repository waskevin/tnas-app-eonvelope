# Eonvelope for TerraMaster TOS

Eonvelope 是长期邮件归档与数字保存服务，支持 IMAP、POP、Exchange 和 JMAP，并提供可搜索 Web 界面。官方容器 HTTPS 端口为 443，NAS 映射端口为 10007；归档和日志分别持久化到 `/mnt/archive` 与 `/var/log/eonvelope`。

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://dacid99.gitlab.io/eonvelope
- Docker 镜像：`dacid99/eonvelope:0.8.1`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name eonvelope --restart unless-stopped -e TZ=Asia/Shanghai dacid99/eonvelope:0.8.1
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
