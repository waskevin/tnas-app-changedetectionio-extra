# changedetection.io for TerraMaster TOS

这是 changedetection.io 的独立应用说明与部署配置。

- 上游项目：https://github.com/dgtlmoon/changedetection.io
- Docker 镜像：`dgtlmoon/changedetection.io:0.71.1`
- 许可证：Apache-2.0
- 目标架构：`linux/amd64`、`linux/arm64`
- 双架构 App ID：`changedetectionio-extra-tnas`（x86_64）、`changedetectionio-extra-tnas-arm64`（aarch64）

## 运行

```bash
docker compose up -d
```

容器端口 `5000` 映射到示例宿主端口 `35512`，数据持久化到 `/datastore`。不得在仓库中写入真实密码、令牌或私钥。

