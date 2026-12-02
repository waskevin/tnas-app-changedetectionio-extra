# changedetection.io for TerraMaster TOS

这是 changedetection.io 的独立 GitHub 仓库准备目录，当前仅用于线下验证和 Release 材料准备，未提交 TerraMaster。

- 上游项目：https://github.com/dgtlmoon/changedetection.io
- Docker 镜像：`dgtlmoon/changedetection.io:0.71.1`
- 许可证：Apache-2.0
- 目标架构：`linux/amd64`、`linux/arm64`
- 建议双架构 App ID：`changedetectionio-extra-x86_64`、`changedetectionio-extra-aarch64`

## 运行

```bash
docker compose up -d
```

容器端口 `5000` 映射到示例宿主端口 `35512`，数据持久化到 `/datastore`。不得在仓库中写入真实密码、令牌或私钥。

## 已有线下证据

- NAS x86_64：HTTP 200；运行界面截图已采集
- 证据截图：`precheck-screenshots/extra100/changedetectionio/x86_64/runtime.png`
- arm64：Docker Hub manifest 已确认，实机证据仍待补充。

## Release 状态

当前为 `github_release_preparation`：双架构 TOS 安装包、SHA-256、14语言字段和最终审核材料仍需完成后才能进入 `ready_for_off_hours_submission`。
