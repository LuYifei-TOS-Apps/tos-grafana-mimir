# Grafana Mimir for TOS 7

Grafana Mimir 接收 Prometheus 远程写入的时序指标，并通过 PromQL 提供查询。此包使用 Grafana Mimir 3.2.6 官方镜像，支持 x86_64 和 aarch64 TNAS。[Mimir 文档](https://grafana.com/docs/mimir/latest/)

TOS 安装时准备应用数据目录。首次启动时，Compose 的 `init` 容器以 UID 10001 生成配置文件，完成后以状态码 0 退出。服务状态以 `mimir` 主容器及其 `/ready` 端点为准。

## 首次连接

1. 在 TOS 安装 Docker Engine 后启动 Mimir，打开 `http://<NAS-IP>:9009/ready` 检查状态。此单机配置未启用身份校验，请用 NAS 防火墙限制该端口的访问范围。
2. 将 Prometheus 或 Grafana Alloy 的 remote write 地址设为 `http://<NAS-IP>:9009/api/v1/push`，等候首批指标写入。
3. 在已有的 Grafana 实例添加 **Prometheus** 数据源，URL 填 `http://<NAS-IP>:9009/prometheus`。在 Explore 查询已采集的指标，例如 `up`。[配置写入和查询](https://grafana.com/docs/mimir/latest/get-started/)

## 数据与备份

此包使用单实例和本地文件系统，适用于可信网络中的小型部署。Mimir 的指标块和写入日志位于容器内 `/var/lib/mimir/mimir`。停止应用后备份 Docker 管理器中显示的对应挂载源，并保留原权限。请按指标写入量定期检查磁盘空间。

[安装包与 SHA-256 校验文件](https://github.com/LuYifei-TOS-Apps/tos-grafana-mimir/releases) · [上游项目](https://github.com/grafana/mimir)

[隐私政策 / Privacy policy](PRIVACY.md)
