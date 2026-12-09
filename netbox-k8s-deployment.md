# NetBox on Kubernetes 部署文档

> 目标：为 `/data/sre-agent`（AI-Native SRE Agent）提供可用的 NetBox 后端。
> 核对基线（2026-12-09 抓取）：netbox-chart **8.4.4**（appVersion **v4.7.6**）、netbox-docker **5.1.2**、NetBox 官方文档 stable。
> 安装前建议用 `helm show chart/values oci://ghcr.io/netbox-community/netbox-chart/netbox` 复核当前版本。

## 0. 官方口径（先看这段）

- NetBox **官方安装文档只覆盖主机部署**：Requirements 为 Python 3.12/3.13/3.14、PostgreSQL 15+、Redis 6.0+，步骤是 PostgreSQL → Redis → NetBox → Gunicorn/uWSGI → HTTP server。**官方文档没有 Kubernetes 章节**。
- 容器镜像来自社区项目 [netbox-docker](https://github.com/netbox-community/netbox-docker)（README 原文：developed and maintained by the NetBox community）。
- Kubernetes 上的事实标准是社区 [netbox-chart](https://github.com/netbox-community/netbox-chart)（README 自称 "The official Helm charts repository for Netbox"，但**不是 NetBox Labs 官方支持**）。
- 结论：k8s 部署可行且是社区主流方案，**兼容与升级责任自负**；生产建议外置 PostgreSQL 与 Valkey/Redis（见 §6）。

## 1. 前置条件

| 项 | 要求 | 校验 |
|---|---|---|
| Kubernetes | ≥ 1.25（chart `kubeVersion: ^1.25.0-0`） | `kubectl version` |
| Helm | ≥ 3.10（OCI 拉取需 ≥ 3.8） | `helm version` |
| StorageClass | 集群有默认 SC（chart 默认给 media 建 1Gi RWO PVC） | `kubectl get sc` |
| 镜像可达 | `ghcr.io/netbox-community/netbox`、`docker.io/bitnamicharts/*`（postgresql、valkey、common）、`docker.io/busybox` | — |
| 可选 | Ingress 控制器、cert-manager | — |

## 2. 部署（Helm，推荐）

### 2.1 创建命名空间

```bash
kubectl create namespace netbox
```

### 2.2 准备 values.yaml

```yaml
# values.yaml
image:
  registry: ghcr.io
  repository: netbox-community/netbox
  tag: "v4.7.6"          # 固定版本；留空则使用 chart 的 appVersion
  pullPolicy: IfNotPresent

# ALLOWED_HOSTS：不在列表里的 Host 会被拒（400）；CSRF_TRUSTED_ORIGINS 由它派生
allowedHosts:
  - netbox.example.com
  - 127.0.0.1
  - localhost
allowedHostsIncludesPodIP: true

superuser:
  name: admin
  email: admin@example.com
  password: "<换成强密码>"
  apiToken: ""           # 注意：NetBox 4.7 上它不会自动变成可用 token，见 §4

loginRequired: true      # 生产建议开启（默认 false，未登录可只读）
timeZone: Asia/Shanghai

# 数据库与 KV：默认用 chart 内置的 Bitnami 子 chart；生产建议外置（§6）
postgresql:
  enabled: true
  auth:
    username: netbox
    database: netbox
valkey:
  enabled: true

# media 持久化（图片附件）。多副本时 RWO 会出问题，见 §6/§8
persistence:
  enabled: true
  accessMode: ReadWriteOnce
  size: 5Gi
  storageClass: ""       # 留空用默认 SC

replicaCount: 1

worker:
  enabled: true          # rqworker，处理后台任务
  replicaCount: 1

housekeeping:
  enabled: false         # NetBox ≥ 4.6 已内置 housekeeping，chart 默认关闭

resources:               # 不写则用 resourcesPreset: medium
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: "2"
    memory: 2Gi

ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt   # 按需
  hosts:
    - host: netbox.example.com
      paths:
        - /
  tls:
    - hosts:
        - netbox.example.com
      secretName: netbox-tls
```

`secretKey`（Django SECRET_KEY）留空时 chart 会自动生成并在升级中保留；`apiTokenPeppers` 同理（见 §4）。

### 2.3 安装

```bash
# OCI 方式（推荐）
helm upgrade --install netbox oci://ghcr.io/netbox-community/netbox-chart/netbox \
  --namespace netbox -f values.yaml --version 8.4.4

# 或传统 repo 方式
helm repo add netbox https://charts.netbox.oss.netboxlabs.com/
helm repo update
helm upgrade --install netbox netbox/netbox --namespace netbox -f values.yaml
```

### 2.4 启动时发生了什么（不用写迁移 Job）

镜像 `ENTRYPOINT tini` → `CMD /opt/netbox/docker-entrypoint.sh /opt/netbox/launch-netbox.sh`：

1. 等待数据库（`DB_WAIT_TIMEOUT=3`、`MAX_DB_WAIT_TIME=30` 秒）。
2. `manage.py migrate --check` 有变更则依次执行 `migrate` → `trace_paths` → `remove_stale_contenttypes` → `clearsessions` → `reindex --lazy`。
3. 创建初始 superuser（除非 `SKIP_SUPERUSER=true`）。
4. 启动 granian（容器端口 **8080**，`GRANIAN_WORKERS` 由 chart 的 `granian.workers` 注入）。

其他事实：

- **数据库迁移自动执行**，升级同理；不要再额外写 migrate Job（会并发迁移）。
- worker Deployment 跑 `manage.py rqworker`。
- Service 端口 80 → 容器 8080；liveness 为 tcpSocket 8080，readiness/startup 为 `GET /login/`（当 `allowedHosts[0] != "*"` 时会带 `Host` 头）。

```bash
kubectl -n netbox get pods,svc,pvc
kubectl -n netbox logs deploy/netbox -f
```

### 2.5 暴露访问

```bash
# 最快验证：端口转发
kubectl -n netbox port-forward svc/netbox 8080:80
# 浏览器/curl: http://127.0.0.1:8080
```

也可改 `service.type: NodePort` / `LoadBalancer`，或用 Ingress（`helm install` 结束时会打印对应访问方式）。集群内访问：`netbox.netbox.svc.cluster.local:80`。

## 3. 不用 Helm 的原生清单（可选）

社区没有维护 k8s raw manifest（netbox-docker 的 wiki 有社区 k8s 指南）。若自写清单，最小组成：

- NetBox Deployment：`ghcr.io/netbox-community/netbox:v4.7.6`，端口 8080，**不要覆盖 command**（保留镜像 entrypoint 的迁移逻辑）。
- worker Deployment：`command: [/opt/netbox/venv/bin/python, /opt/netbox/netbox/manage.py, rqworker]`。
- PostgreSQL（15+）+ Valkey/Redis（6.0+）+ Secret（`secret_key`、DB 密码）+ Service + media PVC。
- 必须显式配置：`ALLOWED_HOSTS`、`SECRET_KEY`（50+ 随机字符）、`API_TOKEN_PEPPERS`（v2 token 必需，见 §4）。

## 4. 获取 API Token（对接本项目的关键）

**本项目 `sre_agent/client.py` 发送 `Authorization: Bearer <token>`，因此必须使用 v2 token。**

| token 版本 | 格式 | 请求头 | 状态 |
|---|---|---|---|
| v2 | `nbt_<key>.<secret>` | `Authorization: Bearer nbt_<key>.<secret>` | 推荐 |
| v1 | 40 位十六进制 | `Authorization: Token <token>` | 4.6 起废弃，5.0 移除 |

要点：

- v2 token 依赖 `API_TOKEN_PEPPERS`（每个 pepper ≥ 50 字符）。chart 的 `apiTokenPeppers: {}` 会自动生成一个（key 1）并在升级中保留；改用 `existingSecret` 时必须自带 `api_token_peppers`（JSON，如 `{"1": "<50+ 随机字符>"}`）。**轮换时只新增更高编号的 pepper，不要删旧条目**，否则已有 token 全部失效。
- **chart 的 `superuser.apiToken` 在 NetBox 4.7 上不会自动注册成可用 token**：镜像里的 `/opt/netbox/super_user.py` 只在同时拿到 `SUPERUSER_API_TOKEN` 和 `SUPERUSER_API_KEY` 时才创建 v2 token，而 chart 只挂载 `/run/secrets/superuser_password` 与 `/run/secrets/superuser_api_token`。所以部署后手动创建（以实际镜像内脚本为准，部署后请再确认一次）：

```bash
# 方式 A：用用户名密码直接 provision（返回的明文只出现一次）
curl -X POST -H "Content-Type: application/json" -H "Accept: application/json" \
  http://127.0.0.1:8080/api/users/tokens/provision/ \
  --data '{"username":"admin","password":"<superuser 密码>"}'
```

方式 B：Web UI 登录 → 用户菜单 → **API Tokens** → 创建（明文仅显示一次，务必保存）。
方式 C：`kubectl -n netbox exec deploy/netbox -- /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py shell` 里用 `users.models.Token` 创建（需 `API_TOKEN_PEPPERS` 已配置）。

- token 必须 **开启 write**（`scenarios/seed_topology.py` 要写站点/机架/设备/接口/IP/前缀）；注意可选的客户端 IP 白名单与过期时间。
- 验证：

```bash
curl -H "Authorization: Bearer nbt_<key>.<secret>" -H "Accept: application/json" \
  http://127.0.0.1:8080/api/dcim/sites/
```

## 5. 对接本项目（sre-agent）

```bash
cd /data/sre-agent
cp .env.example .env
# NETBOX_URL=http://127.0.0.1:8080        # 端口转发场景；或 https://netbox.example.com
# NETBOX_TOKEN=nbt_<key>.<secret>         # 必须是 v2 token（Bearer）
python3 main.py all --approve-all         # 或去掉 --approve-all 手动审批写操作
```

注意事项：

- `NETBOX_URL` **不要**带 `/api` 和结尾斜杠（`client.py` 自己拼 `/api/...`）。
- `allowedHosts` 必须包含你实际访问用的 Host（`127.0.0.1` / `localhost` / 域名），否则 400 DisallowedHost。
- k8s 部署下本项目的两个 Docker 工具不适用：`docker_container_status`、`docker_restart_container` 依赖本机 docker CLI，且只匹配 `netbox-docker-` 前缀容器（`sre_agent/tools.py:53`、`313`、`538`），会返回 `docker CLI 不可用` 或空列表；其余发现/诊断/处置工具走 REST API，不受影响。

## 6. 生产建议（依据 chart `docs/prod.md`）

**外置数据库与 KV**（解耦子 chart 的复杂升级）：

```yaml
postgresql:
  enabled: false
externalDatabase:
  host: pg.example.com
  port: 5432
  database: netbox
  username: netbox
  existingSecretName: netbox-postgresql   # 需含键 postgresql-password
  existingSecretKey: postgresql-password

valkey:
  enabled: false
tasksDatabase:
  host: kv.example.com
  port: 6379
  database: 0
  existingSecretName: netbox-kv           # 需含键 tasks-password
  existingSecretKey: tasks-password
cachingDatabase:
  host: kv.example.com
  port: 6379
  database: 1
  existingSecretName: netbox-kv           # 需含键 cache-password
  existingSecretKey: cache-password
```

其他：

- **存储**：推荐 `persistence.enabled: false` + S3 兼容 `storages`（S3/MinIO/Ceph RGW）；或用 ReadWriteMany；或用 podAffinity 把所有 Pod 固定在同节点；或直接禁用（只影响图片附件）。
- **高可用**：web 多副本（`replicaCount > 1`）+ `affinity.podAntiAffinity`；worker 副本数无需为可用性增加。
- **PDB**：`pdb.enabled: true`（web）、`worker.pdb.enabled: true`。
- **密钥**：用 `existingSecret`（必须含 `secret_key`；可选 `api_token_peppers`、`ldap_bind_password`）；superuser secret 类型为 `kubernetes.io/basic-auth`，键为 `username` / `password` / `email` / `api_token`。
- **收敛 `allowedHosts`**（默认 `["*"]` 只适合测试）。
- **监控**：`metrics.enabled` / `metrics.serviceMonitor`（granian 指标端口 9090）。

## 7. 升级、备份、回滚

```bash
# 1) 升级前备份数据库（Pod/StatefulSet 名称以 kubectl get pods 为准）
kubectl -n netbox exec netbox-postgresql-0 -- \
  env PGPASSWORD="<密码>" pg_dump -U netbox netbox > netbox-$(date +%F).sql

# 2) 升级（迁移由镜像 entrypoint 在启动时自动执行）
helm upgrade netbox oci://ghcr.io/netbox-community/netbox-chart/netbox \
  --namespace netbox -f values.yaml --version <新版本>

# 3) 回滚 release（注意：数据库迁移不会自动回退，必要时从备份恢复）
helm rollback netbox <REVISION> --namespace netbox
```

升级注意：**不要删除旧 pepper**（token 会失效）；**不要改 `secret_key`**（会话与密码重置令牌失效）；跨大版本请先读 chart 的 `docs/migrate.md`。

## 8. 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| Pod 卡 `ContainerCreating` | 多个 Pod 挂同一个 RWO PVC | 改 S3 `storages` / RWX / podAffinity / 禁用 persistence |
| 日志刷 `⏳ Waiting on DB...` 后退出 | DB 不可达或凭据错误 | chart `dbWaitDebug: true`（即 `DB_WAIT_DEBUG=1`）打印完整报错 |
| 400 `DisallowedHost` | 访问用的 Host 不在 `allowedHosts` | 补齐域名/IP（含 `127.0.0.1`） |
| 403 `Authentication credentials were not provided` | token 缺失/过期/IP 白名单/无写权限 | 重新创建 v2 token，确认 write 已开启 |
| readiness 一直失败 | `allowedHosts[0]` 与实际访问 Host 不一致（探针会带 `Host` 头） | 把真实访问 Host 放首位，或临时设为 `"*"` |
| 创建 v2 token 提示 pepper 未配置 | `API_TOKEN_PEPPERS` 未设置（用 `existingSecret` 时易漏） | 在 secret 中补 `api_token_peppers` |
| 媒体/静态文件权限异常 | `podSecurityContext.fsGroup=1000` + init 容器 chown | 改 `runAsUser` 时同步调整 fsGroup 与 PVC 权限 |

## 9. 参考资料

- NetBox 官方安装文档：https://netboxlabs.com/docs/netbox/installation/
- 必填配置参数（`ALLOWED_HOSTS`、`API_TOKEN_PEPPERS`）：https://netboxlabs.com/docs/netbox/configuration/required-parameters/
- REST API 认证（v1/v2 token）：https://netboxlabs.com/docs/netbox/integrations/rest-api/
- netbox-docker（镜像 tag 规则、wiki）：https://github.com/netbox-community/netbox-docker
- netbox-chart（README、`docs/prod.md`、`docs/migrate.md`、`docs/auth.md`、`docs/extra.md`）：https://github.com/netbox-community/netbox-chart
- Artifact Hub：https://artifacthub.io/packages/helm/netbox/netbox
