# 技术栈、依赖与部署使用

基线日期 2026-12-19。本文说明最终选用哪些现成组件、如何打包成一个 compose.yaml、部署后怎么用，以及审计和验证如何自动运行。边界与安全声明见 boundaries.md。

## 1. 交付目标

- 一个发布用 `compose.yaml`，包含全部服务；在任意有 Docker 和 compose 插件的 Linux 主机上 `docker compose up -d` 即可启动。
- 镜像全部按 digest 固定；自建镜像发布到镜像仓库并记录源码 commit、构建参数和 SBOM。
- 需要人工做的只有一次性配置和每次连接前在 QQ 里核对指纹；其余审计、见证、锚定、验证由容器定时自动跑。
- 开发时仍可按模块拆分调试，发布时合成为一个 compose 文件；各服务可单独 `docker compose stop/start <service>`。

## 2. 技术栈与依赖

只自写两处胶水：hbbs 的审计钩子与统一断言适配层。其余能力用成熟项目。

| 能力 | 选用组件 | 说明 |
|---|---|---|
| ID/打洞/中继 | `lejianwen/rustdesk-server` fork（hbbs、hbbr） | 自建镜像，加审计钩子和 EdDSA JWT 验签；继承 AGPL-3.0，发布时提供对应源码 |
| 账号/地址簿/Web 管理台 | `lejianwen/rustdesk-api` v2.7 | 自建镜像，加网关断言中间件；MIT |
| 入口/TLS/反代/删头 | Caddy 2 | 公网入口负责 TLS（DNS-01 或高位端口）、删除 `Tailscale-*` 及下划线变体头、转发到后端；尾网入口只绑 `127.0.0.1` |
| 公网登录/2FA/OIDC | Authelia | 密码、TOTP、OIDC、本地用户文件或 LDAP；不自己实现登录页 |
| 尾网身份 | Tailscale Serve | 只在受控回环入口读取 `Tailscale-User-Login`、`Tailscale-App-Capabilities` |
| 统一断言适配 | 自写小 Go 服务（`rd-auth`） | 把 Tailscale 身份或 Authelia 会话换成 EdDSA JWT，交给 hbbs 与 API 校验；只做换签和映射，不做密码存储 |
| 透明日志 | `transparency-dev/tessera` 作为 Merkle 日志库 + SQLite（备选 Trillian + MySQL） | 存叶子、签名树头、包含证明、一致性证明；不自写 Merkle 逻辑 |
| 见证者 | `transparency-dev/witness` | 拉取并验证树头、一致性、签署见证声明、告警 |
| 公共时间锚 | OpenTimestamps `ots` | 树头写 `.ots`，定期 upgrade，验证用 `ots verify` |
| 公共透明日志（可选） | Sigstore Rekor `rekor-cli` | 树头或摘要上传，保存 UUID 与包含证明 |
| 制品签名（可选） | `cosign` | 镜像与发布元数据签名；配置仓库用 git SSH 签名提交 |
| 定时/告警 | 容器内循环 + webhook（ntfy/邮件/自建通知） | anchor、witness、verifier 常驻循环；也可外接 systemd timer |
| 数据库/备份 | SQLite（卷内文件）+ `sqlite3 .backup` + git bare mirror | 不额外引入数据库，除非日志量需要换 Trillian 的 MySQL |

## 3. 一个 compose.yaml 里的服务

| 服务名 | 来源 | 是否常驻 | 作用 |
|---|---|---|---|
| `hbbs` | 自建镜像 | 是 | ID、打洞、下发对端公钥、选 relay、验 JWT、写审计事件 |
| `hbbr` | 同上 | 是 | 中继，转发密文 |
| `api` | 自建镜像 | 是 | 账号、设备、地址簿、审计页、Web 管理台 |
| `caddy` | 官方镜像 | 是 | 公网入口（高位端口/443）与尾网回环入口 |
| `authelia` | 官方镜像 | 是 | 公网登录、2FA、OIDC |
| `rd-auth` | 自建 Go 镜像 | 是 | 统一身份断言签发 |
| `audit` | 自建 Go 镜像 + tessera 库 | 是 | 接收事件、维护 Merkle 树、提供证明与树头 |
| `witness` | transparency-dev 镜像 | 是 | 定时验证各家树头并签署声明 |
| `anchor` | 自建小镜像（含 ots/rekor-cli） | 是 | 定时把树头锚到 OTS/Rekor，并提交到配置仓库 |
| `verifier` | 自建 Go 镜像 | 是 | 自动化核对：验证树头、证明、锚点，比对期望 ID 公钥，异常告警 |

数据卷集中在一个 `data/` 目录下：`data/core`（id_ed25519、db）、`data/api`、`data/audit`、`data/anchor`、`data/witness`、`data/verifier`、`data/caddy`。配置仓库 `trust/` 作为只读挂载或定期拉取的目录。

## 4. 身份与数据流

1. 客户端（客户端只认一个 API server 地址）通过公网 Caddy 或 Tailscale Serve 访问。
2. 尾网请求由 Caddy 回环入口读取 Serve 身份头；公网请求先删 `Tailscale-*` 头，再由 Authelia 完成登录。
3. `rd-auth` 把两种认证结果映射到同一 `member_id`，签发 EdDSA JWT（短有效期），hbbs 与 API 只接受它。
4. 客户端与 hbbs 正常注册/连接；hbbs 在应答里选 relay、给对端公钥前写一条 `PEER_MAPPING_RESPONSE` 事件到 `audit`。
5. `audit` 落盘后返回回执并生成签名树头。
6. `anchor` 定时把树头写进 OTS/Rekor 并提交到 `trust` 仓库；`witness` 定时验证并签名。
7. `verifier` 定时拉树头、证明、锚点，对照成员在 QQ 确认的期望公钥，异常发 webhook。

## 5. 部署

### 5.1 文件

- `compose.yaml`
- `.env.example`（真实 `.env` 首次启动时生成或手动填）
- `trust/`（成员、节点、日志公钥、锚点记录的签名配置仓库）
- `data/`（首次为空，运行后生成）

### 5.2 首次启动

1. 准备主机：Docker + compose 插件；一个国内公网 IP 或域名；如用 Tailscale 则装好并配置 ACL。
2. 把 `compose.yaml` 放到主机；复制 `.env.example` 为 `.env`，填域名/端口/成员邮箱等非秘密项；秘密（数据库密码、JWT 签名私钥、gateway 私钥）由首次启动脚本或 `docker compose` secrets 生成。
3. 克隆或初始化 `trust/` 仓库，放入成员公钥和节点清单；如启用 OTS/Rekor，主机需能访问外网（可用本机现有代理，不把代理写进全局环境）。
4. `docker compose up -d`。所有镜像按 digest 拉取。
5. 首次登录管理台修改初始密码；把服务器公钥指纹发到 QQ，成员互相核对。
6. 客户端填：ID 服务器、Relay、API server、Key。全部成员使用同一个 ID 服务器地址。

### 5.3 使用与日常

- 管理台：尾网用户经 Serve 自动识别；公网用户走 Authelia 登录。
- 客户端连接：照常使用；连接前用 QQ 核对一次对端公钥指纹，或跑 `verifier` 的 `check-id <id> <pubkey>` 子命令。
- 审计页：看树头、包含/一致性证明、锚点、见证者声明、分叉告警。
- 更新：改 compose 里的 digest，`docker compose pull && docker compose up -d`。

### 5.4 备份与恢复

- 备份：打包 `data/`、`.env`、`trust/`；`core` 的 `id_ed25519` 丢了所有客户端要重配。
- 恢复：解包到同一路径，`docker compose up -d`。
- 迁移主机：换公网 IP 后，客户端里的 ID 服务器/API 地址要同步修改；密钥和数据库随 `data/` 迁移。

## 6. 自动化审计与验证

- `audit` 写入即生成树头；`anchor` 与 `witness` 常驻循环，不依赖人手动触发。
- `verifier` 的自动检查：
  - 拉取最新树头并验签；
  - 用旧树头到新树头的一致性证明检查未回滚；
  - 验证每条锚点证明（OTS、Rekor）；
  - 对配置仓库里的期望公钥与日志中的 `ID_BINDING` 比对，不符即告警；
  - 检查 `trust` 仓库提交签名与镜像 digest 是否与发布记录一致。
- 所有检查结果写入 `data/verifier/status.json` 并通过 webhook 通知；失败时状态为异常，可接监控。
- 仍需人工的只有四件事：成员首次核对公钥、每次连接前核对、审批高风险配置变更、处理告警。

## 7. 交付形态

- 发布：一个 `compose.yaml` + 镜像 digest 清单 + 源码与 SBOM + `trust/` 模板；在空白机器上按 5.2 即可一键恢复。
- 开发：可按模块拆分的 compose/profile 保留在仓库中，发布时生成单文件；两种形态使用同一组镜像和同一份 data 布局。
