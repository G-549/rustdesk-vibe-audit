# 使用文档

这套 rustdesk 自托管栈由「主栈 compose.yaml」和「朋友侧 witness-compose.yaml」两部分组成。所有镜像都按 `tag@sha256` 固定；审计日志是一个追加写的透明日志，有签名树头和 Merkle 证明；witness 和 verifier 定时自动验证。

## 1. 它能做什么

- 开源 hbbs/hbbr 做 ID/打洞/中继；API 用 lejianwen/rustdesk-api（账号、地址簿、Web 管理台）。
- hbbs 每次下发对端映射前写一条 `PEER_MAPPING_RESPONSE` 到审计日志，ID 注册时写 `ID_BINDING`。
- 审计日志（audit）保存叶子、维护 Merkle 树、给每个树头签名（EdDSA）。
- witness 定时拉树头、验签、验证与上次的追加一致性；不一致就报分叉。
- verifier 再核对日志里的 `ID_BINDING` 和我们 QQ 里核对过的期望公钥；不符就告警。
- rd-auth 把 Tailscale Serve 身份头或公网登录结果换成统一的 EdDSA 断言，hbbs 会优先用公钥验签。

## 2. 目录结构

```
.
├── compose.yaml              # 主栈（hbbs/hbbr/api/入口/审计/witness/verifier）
├── .env.example              # 复制为 .env 填
├── witness-compose.yaml      # 朋友侧互证
├── witness.env.example
├── caddy/Caddyfile           # 入口配置（需自己写，见第 4 节）
├── authelia/                 # 公网登录配置（见第 4 节）
└── trust/
    └── config/
        ├── members.json      # rd-auth 的成员映射
        └── expected-ids.json # ID → 公钥（QQ 里核对过）
```

`trust/` 是你自己的签名配置仓库的检出目录；`data` 都是 docker 命名的卷，跟着 compose 走。

## 3. 首次部署

1. 准备主机：Docker + compose 插件，一个国内公网可达的地址（公网 IP 或域名），可选 Tailscale。
2. `cp .env.example .env`，按注释填：
   - `SERVER_HOST`、`PUBLIC_API_URL`、`RD_DOMAIN`：你的域名/公网 IP。
   - `RELAY_SERVERS`：逗号分隔的中继地址列表（先填本机 `host:21117`）。
   - `JWT_KEY`、`AUDIT_TOKEN`：`openssl rand -hex 32` 生成。
   - `TRUST_DIR`：`trust/` 目录。
3. 准备 `trust/config/members.json`：至少一个成员：

```json
{
  "members": [
    {
      "id": "m-001",
      "tailscale_logins": ["you@example.com"],
      "emails": ["you@example.com"],
      "roles": ["admin"],
      "scopes": ["*"]
    }
  ]
}
```

4. 准备 `caddy/Caddyfile` 与 `authelia/` 配置（见第 4 节）。没有公网入口时可以先跳过 caddy/authelia，直接 `docker compose up -d hbbs hbbr api audit witness anchor verifier rd-auth`。
5. `docker compose up -d`。
6. 取密钥与公钥：

```bash
# 服务器公钥（客户端里填的 Key）
docker exec rd-hbbs cat /data/id_ed25519.pub
# 审计树头公钥（填回 .env 的 AUDIT_PUBKEY，并固定）
docker exec rd-audit cat /data/sth.key | base64 | ...  # 或直接 GET /v1/pubkey（见下）
curl -s http://<host>:<入口>/v1/pubkey   # 若已暴露
# 或用 docker compose exec 访问 audit
docker compose exec rd-audit wget -qO- http://127.0.0.1:8080/v1/pubkey
```

   第一次启动后把 `AUDIT_PUBKEY` 写进 `.env`，这样 witness/verifier 不再靠 TOFU。
7. 登录 API 管理台修改初始密码：`docker logs rd-api | grep -i admin` 能看到首次打印的密码。
8. 把服务器公钥和审计公钥发到 QQ 群里，和成员互相比对。

## 4. 入口配置（Caddy + Authelia）

`compose.yaml` 引用了 `./caddy/Caddyfile` 和 `./authelia/`，需要自己提供：

- Caddyfile：一个公网站点监听 8443，删除所有 `Tailscale-*`/`Tailscale_*` 头，交给 Authelia；一个尾网站点只绑 `127.0.0.1:8444`，把 `Tailscale-User-Login` 传给 rd-auth；`/api/*` 转给 api。
- Authelia：`configuration.yml` 配好用户、TOTP/OIDC、regulation（防穷举）。

不需要尾网时，可以不启动 caddy/authelia，直接用 `PUBLIC_API_URL` 指向 API 的发布端口。

**注意**：`rd-auth` 的输出是断言，但 `lejianwen/rustdesk-api` 目前还没有合入断言中间件，所以 API 这一层仍然用自己的账号登录；hbbs 已经可以优先用 EdDSA 公钥验签。

## 5. 日常操作

```bash
docker compose ps
docker compose logs -f rd-hbbs rd-audit rd-witness rd-verifier
docker compose up -d          # 应用 .env 或 compose 改动
docker compose pull && docker compose up -d   # 升级镜像
```

- 修改 `MUST_LOGIN`、`ALWAYS_USE_RELAY` 后 `docker compose up -d hbbs` 生效。
- `AUDIT_MODE`：`off` 不写审计；`degraded` 写失败照常应答；`fail-closed` 写失败就拒绝应答（强审计）。
- 看当前树头：`docker compose exec rd-audit wget -qO- http://127.0.0.1:8080/v1/sth`
- 看日志里某 ID 的绑定：`docker compose exec rd-audit wget -qO- 'http://127.0.0.1:8080/v1/events?type=ID_BINDING'`
- 看某条记录：`... /v1/event?seq=3`；包含证明：`... /v1/proof?index=2`；一致性证明：`... /v1/consistency?from=1&to=3`

## 6. 连接前核对

每次连接前，在 QQ 里互相对一次对端公钥指纹；再用 verifier 的 `expected-ids.json` 兜底核对日志里的 `ID_BINDING`：

```json
{
  "123456789": "对方的公钥"
}
```

verifier 定时拉日志、验签、验证一致性、比对这张表；不符时写 `/data/status.json` 并通过 `ALERT_WEBHOOK` 告警。

## 7. 朋友侧互相验证

朋友机器上只跑 `witness-compose.yaml`：

1. 对方把 audit 的只读入口暴露给你（例如把 8080 映射到公网或 Tailscale，并在前面加访问控制）。
2. `cp witness.env.example witness.env`，填 `REMOTE_LOG_URL`、`REMOTE_LOG_PUBKEY`、`TRUST_DIR`。
3. `docker compose -f witness-compose.yaml --env-file witness.env up -d`。
4. witness 会定时拉对方树头、验签、状态存进卷 `witness-state`（`/data/statements/`）；verifier 用 `trust/config/expected-ids.json` 比对 ID 公钥。

每个朋友各跑一份，互相指向对方的 audit 地址，就形成互证。不跑的人只依赖别人的见证和日志。

## 8. 备份与恢复

需要备份的数据卷：

- `core-data`：服务器密钥 `id_ed25519` 和 hbbs 数据库（丢了所有客户端要重新配 Key）。
- `api-data`：API 数据库。
- `audit-data`：透明日志的叶子和树头私钥 `sth.key`。
- `witness-data` / `verifier-data`：见证状态与 status.json。

```bash
docker run --rm -v rustdesk_core-data:/d -v $PWD:/out alpine tar czf /out/core-data.tgz -C /d .
```

恢复：解包回同名卷，`docker compose up -d`。换主机先改 `.env` 里的地址，再把卷搬过去。

## 9. 常见问题

- **hbbs 起不来，提示 `key length` / `Invalid params`**：`RELAY_SERVERS` 为空或格式不对，填成 `host:21117`。
- **客户端提示 Connection failed, please login**：`MUST_LOGIN=Y` 时客户端要先登录 API 账号。
- **手上没有 API 管理台密码**：`docker logs rd-api | grep -i "Admin Password"`。
- **verifier 报 missing ID_BINDING**：该 ID 还没注册，或 `expected-ids.json` 里的 ID 写错了。
- **witness 报 CONSISTENCY MISMATCH**：真有分叉，立刻冻结并核对两边日志。
- **audit 容器退出**：看 `docker compose logs rd-audit`；多为 `/data` 权限或 `sth.key` 损坏。
- **镜像拉不动**：国内网络需要给 docker 配置代理或镜像源；这些镜像在 `d549/` 下。

## 10. 安全边界

见 boundaries.md。要点：不改原版客户端；原版客户端不校验对端指纹，所以每次连接前的人工 QQ 核对仍是最后一道；日志和锚点只能事后或交叉发现异常，不能代替客户端信任根。
