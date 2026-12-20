# Agent 指引：可审计、非中心化的 RustDesk 管理面

> **文档状态：设计草案（不是现成实现规范）**  
> **基线日期：2026-12-18**  
> **适用范围：本仓库根目录中的设计、实现、测试、部署与审计工作**

本文档记录当前系统基线、目标架构、已知安全边界和建议实施顺序。它同时是后续 AI agent 与贡献者的工作约定。没有标为“已确认”的事项不得被实现者当作已经验证的事实。

## 0. 阅读约定与贡献者工作规则

### 0.1 事实标签

- **[已确认-项目背景]**：由项目当前维护者提供，代表目前已知部署或设计事实；仍应在代码库中留存对应 commit、配置或测试证据。
- **[已核实-上游资料]**：已对照上游公开文档；仍需检查本项目 fork 的具体版本是否一致。
- **[设计建议]**：推荐的目标设计，尚不代表已经实现。
- **[待验证]**：缺少代码、协议、部署或实测证据；在验证前不得对外承诺。
- **[明确不做]**：项目范围之外的工作。

### 0.2 Agent / 贡献者必须遵守

1. **先读本文件，再改动仓库。** 开始任务时先检查目录结构、现有部署文件、锁定的镜像 digest、fork commit、许可证文件和已有测试，不要假设本文件中的草案已经落地。
2. **保持原版 RustDesk 客户端兼容。** 除非维护者明确改变项目范围，不得要求桌面端或 Android 客户端安装补丁、替换二进制、加载自定义插件或接受新的客户端协议。
3. **只实现公开、可审计的协议与接口。** 不购买、不分发、不逆向官方闭源 Pro 二进制，不从闭源实现推导未公开行为。管理面应建立在开源 hbbs/hbbr、公开协议和自有代码之上。
4. **不把“日志存在”写成“行为已被证明”。** 设计、测试和文档必须区分服务端自报、独立观察、Merkle 包含证明、历史一致性证明以及客户端实际收到的内容。
5. **固定供应链输入。** 禁止在生产 compose 中使用未固定的 `latest`；记录镜像 digest、源代码 commit、构建工具链、构建参数、SBOM 和发布签名。digest 固定只保证引用内容不漂移，不自动证明该镜像来自可信构建。
6. **不得提交秘密。** JWT 密钥、数据库密码、私钥、OIDC client secret、Tailscale auth key、备份密钥和真实用户凭据只能通过运行时 secret 管理。示例值必须明显是假值。
7. **安全边界默认失败关闭。** 身份断言缺失、签名无效、audience 不匹配、时间过期、重放、配置版本不一致或证明校验失败时，不得静默降级成匿名管理员或信任请求头。
8. **所有协议行为先写测试。** 对身份头清洗、JWT 校验、ID 映射日志、树头签名、包含/一致性证明、中继选择和密钥轮换添加正反向测试。协议变更需同时提供兼容性测试。
9. **将事实与推测分开。** 新发现应更新本文件的事实标签，并附上 commit、测试命令、实验记录或上游文档链接；不得把“计划支持”写成“已支持”。
10. **最小化数据采集。** 不记录密码、访问令牌、JWT 原文、私钥、屏幕内容或不必要的完整网络地址。审计事件只保留验证目标所需的字段。

## 1. 项目目标与非目标

### 1.1 项目目标

建设一个供小规模成员（初期至少 2 人）共同运行的 RustDesk 自托管系统。成员可以各自运行 ID 服务节点、中继节点和 API/管理服务；系统不依赖一个永久在线的中心管理者，也不要求所有参与者把数据或控制权交给单一运营者。

核心目标：

- **开源且可审计**：服务端、管理面、身份网关、审计工具和部署配置均使用公开代码与公开协议；依赖、构建产物和配置变更可追溯。
- **可信构建**：生产镜像固定到 digest，并逐步补齐源码 commit、可复现构建/构建证明、SBOM、签名和发布核验流程。
- **管理能力完整**：在开源 hbbs/hbbr 之上实现账号、设备、分组、地址簿、权限、审计、OIDC/LDAP/2FA 等所需管理能力；以现有开源 API 项目作为起点，而不是复制闭源 Pro 实现。
- **访问控制统一**：tailnet 请求与公网请求最终映射到同一规范 principal；服务间不直接信任来自客户端的身份头。
- **行为可验证**：记录对 RustDesk 客户端有安全意义的服务端声明和映射，生成追加写透明日志、签名树头和 Merkle 证明；由独立见证者和本地记录代理交叉核对。
- **节点自治与协同**：每位成员能维护自己的节点；通过签名配置、Git 多镜像、独立见证和互相核验来形成协作信任，而不是引入单一签发中心。
- **维持原版客户端兼容**：不修改官方原版桌面端和 Android 客户端，不依赖客户端验证 SCT 或自定义审计扩展。

### 1.2 非目标

- **不承诺服务器“无害”或永不作恶。** 本项目试图让关键行为可记录、可比较、可发现异常，不声称能阻止所有恶意服务端行为。
- 不修改原版客户端，不要求客户端支持 SCT、Merkle proof、透明日志查询或新签名格式。
- 不使用、购买、分发或逆向官方闭源 Pro 二进制；不复制其专有实现。
- 不把 Tailscale 当作透明日志、端到端审计或应用层授权的替代品。
- 不把 Git 单独当作完整 CT 日志协议；Git 负责协作、分发和留档，Merkle 结构与见证协议仍需明确定义。
- 不把 hbbr 描述成可信的解密点；按现有架构假设，hbbr 转发加密流量，不应获得远控会话明文。
- 不以普通 TCP 负载均衡器对多个 hbbr 做无状态轮询。
- 不在第一阶段追求大规模多租户、企业 SLA 或完整商业 Pro 功能覆盖。

## 2. 当前现状清单

> 本节记录提供的项目背景。具体仓库 commit、容器 digest、实际端口映射和运行参数必须从仓库与运行环境补录。

### 2.1 组件与许可证

| 层 | 当前组件 | 当前状态 | 许可证/来源 | 证据缺口 |
|---|---|---|---|---|
| ID / 打洞 | `rustdesk/rustdesk-server` 的 `hbbs`，当前采用 `lejianwen/rustdesk-server` fork | [已确认-项目背景] fork 已增加 `MUST_LOGIN`、JWT 校验和客户端 WebSocket 相关改动 | 上游项目按项目背景为 AGPL-3.0；必须核对实际 fork 的 LICENSE、NOTICE 与依赖许可证 | fork commit、补丁清单、许可证文件、构建 recipe |
| 中继 | 同一 fork 的 `hbbr` | [已确认-项目背景] 作为加密流量中继 | 同上，AGPL-3.0（以实际 checkout 为准） | 精确版本、配置、监听地址和健康检查实现 |
| 管理 API | `lejianwen/rustdesk-api` v2.7 | [已确认-项目背景] Go 实现 | MIT（以实际 checkout 为准） | v2.7 对应 commit/tag、依赖许可证、迁移版本 |
| Web 管理台 | rustdesk-api 自带管理界面 | [已确认-项目背景] 已部署/可用 | 随 API 仓库；逐项确认第三方前端依赖许可证 | 前端构建产物来源、版本与 SRI/签名 |
| Web 客户端 | rustdesk-api 配套 Web 客户端 | [已确认-项目背景] 已部署/可用 | 随 API 仓库；逐项确认依赖许可证 | 与 fork 协议兼容性及生产访问路径 |
| 入口 / 网络 | Docker Compose + Tailscale | [已确认-项目背景] 曾部署一版 compose，服务监听 Tailscale IP | 各组件许可证不同 | compose 文件、反向代理、ACL、DNS、证书与防火墙配置 |

### 2.2 已知配置与部署事实

- [已确认-项目背景] 曾部署 `hbbs + hbbr + api` 的 Compose 方案。
- [已确认-项目背景] 容器镜像按 digest 固定；当前仓库尚未在本文档中记录这些 digest。
- [已确认-项目背景] `MUST_LOGIN=Y` 已启用。
- [已确认-项目背景] hbbs/API 使用同一个 `RUSTDESK_API_JWT_KEY` 对 JWT 进行校验/签发协作。**该变量名是秘密占位符，不得把真实值写入仓库。**
- [已确认-项目背景] 部署时使用 `-k _`，意图启用/加载服务器密钥验证；必须对照当前 fork 版本确认 `_` 的准确语义，以及 hbbs、hbbr 是否使用同一密钥文件。
- [已确认-项目背景] 服务监听 Tailscale IP；不能据此推断公网入口、Serve 或 Funnel 已经配置。
- [已确认-项目背景] API 已提供账号登录、地址簿、分组、设备、审计日志、OIDC/LDAP/2FA、Web 管理台和 Web 客户端。
- [待验证] API 数据库类型、schema 版本、备份/恢复方式、JWT claims 与有效期、refresh/revocation 机制、用户和设备授权粒度尚未在本文档中固化。

### 2.3 端口基线

下表是 RustDesk 上游公开自托管文档列出的常见默认端口，不代表当前 compose 已全部映射或对公网开放。fork 版本与自定义配置必须通过容器启动参数、监听 socket 和防火墙实测确认。

| 端口 | 协议 | 组件 | 用途 | 暴露原则 |
|---|---|---|---|---|
| `21114` | TCP | 上游 Pro HTTP API | 官方 Pro 服务端相关 API 端口 | 本项目使用自有 API；不要因为该端口出现在 Pro 文档里就开放它。自有 API 实际端口待补录 |
| `21115` | TCP | hbbs | NAT 类型测试 | 按实际客户端连通性需求开放 |
| `21116` | TCP + UDP | hbbs | ID 注册、心跳、会合与打洞 | 通常是基础功能必需端口 |
| `21117` | TCP | hbbr | 中继通信 | 每个中继节点独立提供；禁止在其前面做普通 TCP 轮询 LB |
| `21118` | TCP | hbbs | WebSocket 会合入口 | 不使用 Web 客户端时可不开放；使用时优先只允许受控反向代理访问 |
| `21119` | TCP | hbbr | WebSocket 中继入口 | 多中继场景需按每个节点配置和验证；使用代理时限制直连 |
| `443` | TCP | 反向代理 / Tailscale HTTPS 入口 | HTTPS/WSS/API 入口 | 按访问路径分别限制；Funnel 是公网入口，不代表身份已认证 |

**多中继现状说明：**

- [已确认-项目背景] hbbs 的 `-r` 支持逗号分隔的中继列表；项目当前理解为连接时从列表中轮询选择一个中继，并确保连接两端使用同一台中继。
- [已确认-项目背景] 多节点需要保持相同的 `id_ed25519` 密钥身份；开放 TCP `21117` 和 `21119`（若使用 WebSocket relay）。
- [已确认-项目背景] hbbs 会健康检查中继并剔除不可用项。
- [明确约束] 不要在 hbbr 前使用普通 TCP 轮询负载均衡。若两端分别被分配到不同 hbbr，会破坏 relay 会话配对。
- [待验证] 上述轮询、健康检查、节点剔除、恢复加入、同 key 约束和两端一致性必须用当前 fork commit 做集成测试；不得仅凭上游相似行为推断。

### 2.4 当前信任模型（设计基线）

- [已确认-项目背景] 原版 RustDesk 客户端配置中的服务器公钥是服务器信任根之一。客户端需要配置正确的服务器公钥。
- [已确认-项目背景] hbbs 负责 ID 到设备公钥的绑定、打洞地址协调，并向客户端分发对端公钥。
- [已确认-项目背景] hbbr 的角色是转发加密流量，不应能解密远控内容。
- [已确认-项目背景] 远控密码在被控端校验。
- [已确认-项目背景] `MUST_LOGIN` 模式下，hbbs 还会校验由 API 签发的 JWT；当前 API/hbbs 共享 `RUSTDESK_API_JWT_KEY`。
- [设计建议] 将“服务器身份密钥”“API/JWT 签名密钥”“透明日志签名密钥”“见证者密钥”“成员 Git 签名密钥”分离。它们的用途、轮换和泄漏影响不同，不应复用同一把私钥。
- [待验证] 逐个确认客户端连接 hbbs、hbbr、API 的具体加密层、签名算法、密钥派生、密钥缓存和错误行为。不要把“配置了服务器公钥”泛化成所有传输链路都具有相同的端到端保证。

## 3. 威胁模型与安全目标

### 3.1 保护对象

1. ID 到设备公钥的映射及其历史变化。
2. 客户端获得的会合/打洞地址与中继配置。
3. 用户、设备、节点和 API 操作的身份归属与授权结果。
4. 服务器身份密钥、JWT 签名密钥、日志签名密钥和见证密钥。
5. 审计日志的追加性、完整性、历史一致性和可用性。
6. 生产构建与部署配置的来源完整性。

### 3.2 攻击者能力假设

- 任意一个 ID/API/relay 节点运营者可能作恶，或其主机被攻陷。
- 公网调用者可以任意构造 HTTP 头，包括伪造 `Tailscale-*` 请求头及其下划线变体。
- 网络路径可能被监听、重放、篡改或劫持；攻击者可能控制 DNS、反向代理或单个入口节点。
- 共享服务器私钥可能从任一节点或备份中泄漏。
- Git 远端、单个日志存储或单个见证者可能被控制；仓库管理员可能重写引用或隐藏历史。
- 原版客户端不理解本项目的透明日志证明；项目不能假设客户端主动报告自己实际收到的映射。

### 3.3 威胁与检测/缓解

| 威胁 | 影响 | 缓解与发现 | 剩余限制 |
|---|---|---|---|
| 单个 hbbs 节点叛变 | 对不同客户端返回不同 ID 映射、地址或对端公钥；遗漏不利事件 | 节点在对客户端返回关键映射前提交事件；独立见证者拉取并验证签名树头、包含证明和一致性证明；本地记录代理独立观察客户端会话；不同成员对相同 ID 做交叉查询 | 未修改客户端不验证 SCT；若恶意节点和观察代理都被控制，或事件未经过可信观测点，不能保证发现每次分叉 |
| 公网伪造 `Tailscale-*` 头 | 绕过用户认证或伪造管理员身份 | 公网网关在信任任何身份头前删除 `Tailscale-*` 与下划线变体；公网用户必须通过密码/OIDC 登录并换发应用断言；后端只验网关签名断言 | 必须确认反向代理对重复头、大小写、下划线、HTTP/2 到 HTTP/1 转换的规范化行为；不能只依赖应用层字符串匹配 |
| 从非 Serve 路径直连后端 | 调用者自行构造身份头 | 后端只监听 loopback/Unix socket 或专用私网；防火墙阻断绕过 Serve/网关的入口；应用校验断言签名、audience、issuer、时间和权限 | 同机其他进程仍可能访问本地监听端口，需主机隔离和最小权限 |
| 中间人攻击 | 替换 ID 映射/地址/公钥或劫持客户端连接 | 原版客户端继续固定配置中的服务器公钥；保护私钥；检查客户端实际失败关闭行为；HTTPS/API 使用标准 TLS；不让普通 LB 破坏 RustDesk 配对语义 | 任何客户端侧信任根/配置错误都会削弱保证；不能仅靠日志修复密钥已泄漏后的实时冒充 |
| `id_ed25519` 私钥泄漏 | 攻击者可冒充服务器身份，影响所有信任该公钥的客户端 | 将密钥放在受控 secret 存储，限制文件权限、挂载和备份访问；记录密钥指纹和轮换事件；成员协商新公钥并更新所有客户端 | 若多节点复制同一私钥，任一节点泄漏即影响整个集群；必须重新配置全部客户端，不能假定可远程撤销旧信任 |
| JWT 共享密钥泄漏 | 攻击者可能伪造被 hbbs 接受的 token | 严格限制 secret 读取；缩短 token 有效期；设计密钥轮换；评估改为非对称 JWT 验签，避免 API 与 hbbs 共享可签发密钥 | 当前共享 HMAC 密钥意味着任何持有者都可能签发 token；具体影响取决于 claims 与 fork 实现 |
| 透明日志被改写/截断 | 删除、替换或重排历史事件 | 哈希链/Merkle 树、签名树头、单调 tree size、历史一致性证明、独立见证、跨成员 gossip 和多镜像保存 | 单个日志签名者可以为不同观察者签发不同树头；只有见证者相互比较并留存历史才能发现分叉 |
| 构建产物被替换 | 运行与审计的源代码不一致 | 固定镜像 digest；构建产物绑定源 commit、工具链、参数和 SBOM；签名发布元数据并由独立成员复核 | digest 只固定内容，不代表来源可信或可复现 |
| 见证者串谋或都离线 | 恶意日志可能长期不被发现 | 见证者由不同成员独立运行；配置最低见证数量/签名门槛；定期交换树头并保留本地历史 | 2 人起步只能提供有限的独立性；两方串谋无法由系统自身解决 |

### 3.4 明确的安全声明边界

本系统可以逐步提供：

- 某个日志签名者确实对指定树头签过名；
- 某条事件属于某个已签名树头对应的 Merkle 树；
- 新树头相对已保存旧树头具有追加一致性；
- 多个独立见证者观察到相同树头，或发现树头分叉；
- 某个独立记录点观察到了某次网络会话/响应，并可将观察结果与日志事件比较（前提是记录点实际能识别对应字段）。

本系统**不能仅凭以上能力**声称：

- 任意一个未修改客户端一定收到了日志中的同一条映射；
- 服务端绝无私下分叉、漏记或选择性服务；
- 所有成员都诚实，所有见证者都独立；
- 密钥泄漏后客户端仍能自动识别冒充者；
- 透明日志能替代客户端信任根、端点安全或访问控制。

## 4. 目标架构与设计方向

## 4.1 统一身份与应用断言

### 4.1.1 设计原则

所有下游 API、审计服务和管理面只接受同一种规范化 principal assertion。下游服务不得直接把 HTTP 请求中的 `Tailscale-*` 头当作授权依据。

断言建议使用短有效期、非对称签名的 JWT 或等价签名封装。断言应至少包含：

- `iss`：断言签发网关标识；
- `sub`：稳定主体标识，不直接用显示名称做主键；
- `actor_type`：`user` 或 `node`；
- `aud`：明确的目标服务；
- `iat`、`exp`：签发和过期时间；
- `jti`：唯一 token ID，用于重放检测/审计关联；
- `authn`：认证方式，如 `tailscale-serve`、`password`、`oidc`；
- `roles` / `scopes`：最小授权集合；
- `tenant` 或 `group`：需要时使用；
- `source_node`：可选的可信 Tailscale 节点引用；
- `policy_version`：签发时采用的授权策略版本。

禁止将任意客户端提供的 `X-User`、`X-Role` 或未经验证的 `Tailscale-*` 值复制到断言。

### 4.1.2 Tailnet / Serve 流量

1. 请求通过 Tailscale Serve 进入专用网关。
2. 网关的上游服务只监听 `127.0.0.1`、Unix socket 或严格隔离的私网，避免请求绕过 Serve 直接伪造身份头。
3. 网关只在确认请求确实经由受控 Serve 入口后读取 `Tailscale-User-Login` 等身份头，并映射到本地成员目录中的稳定主体 ID。
4. 网关根据成员状态、节点状态和策略签发规范 principal assertion。
5. API/hbbs 侧只验签名、issuer、audience、有效期、权限与必要的撤销信息。

重要边界（[已核实-上游资料]）：Tailscale Serve 会为 tailnet 流量注入身份头，并会移除请求中预先存在的同名头以降低伪造风险；这些身份头不适用于来自 tagged devices 的流量。Serve 的 App capabilities 可通过 `Tailscale-App-Capabilities` 转发，要求 Tailscale v1.92 或更高版本，并且同样不适用于 Funnel。官方文档还明确建议后端仅监听 localhost，以避免绕过 Serve 直接伪造头。见参考资料 [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve)。

### 4.1.3 Tagged node 流量

- tagged device 不具备 `Tailscale-User-Login` 用户头，不能把它伪装成某个人类用户。
- 若确需允许 tag 主机调用服务，应将主体建模为 `actor_type=node`，并由网关通过明确的节点注册表、Serve App Capability 或受控节点身份校验来映射。
- [待验证] App capabilities 能证明某个请求节点拥有被授予的 capability，但项目仍需确定如何可靠获得并绑定节点稳定标识；不能只凭 capability 字符串推出唯一设备身份。
- 节点身份默认只获得机器到机器的最小权限，不继承用户管理员权限。

### 4.1.4 公网 / Funnel 流量

1. Funnel 入口不提供 Serve 用户身份头；不得把“请求经过 Funnel”视为“请求来自某个 tailnet 用户”。
2. 公网网关入口第一步删除所有 `Tailscale-*` 头以及下划线变体（例如 `Tailscale_User_Login`），并拒绝歧义/重复身份头。
3. 用户必须通过应用层账号密码或 OIDC 完成登录；必要时再要求 2FA。
4. 网关将账号映射到同一成员目录和规范 principal schema，签发与 Serve 路径相同格式的断言，`authn` 字段不同。
5. 公网只读页面与管理 API 分开路由；只读匿名内容若确有需求，必须显式用 `actor_type=anonymous` 和只读 scopes，不得静默映射成普通成员。

[已核实-上游资料] Tailscale 文档明确指出 Funnel 流量不会包含 Serve 身份头或 App capabilities。见 [Serve 身份头说明](https://tailscale.com/docs/features/tailscale-serve) 与 [Funnel 文档](https://tailscale.com/docs/features/tailscale-funnel)。

### 4.1.5 请求头清洗细节

- HTTP header 名称不区分大小写；清洗逻辑应按规范化后的名称执行。
- 删除 `Tailscale-` 前缀的所有头，并覆盖下划线/连字符混淆形式；至少覆盖 `Tailscale_User_Login` 等已知变体。
- 拒绝多个同名身份头、逗号拼接的身份值、非法编码和过长字段；不要依赖框架对重复头的隐式合并行为。
- 公网反向代理和应用网关都应执行清洗；下游不暴露可绕过网关的 listener。
- 添加集成测试，覆盖 HTTP/1.1、HTTP/2、重复头、大小写混用、下划线映射和代理转发。

## 4.2 透明日志与行为验证

### 4.2.1 设计目标

为 ID 服务关键行为建立类似 Certificate Transparency 的追加写审计轨迹：日志叶子规范化、哈希、Merkle 树、签名树头、包含证明、历史一致性证明和独立见证者 gossip。

客户端不校验 SCT，因此不能依赖客户端自动上报或验证。验证路径由独立审计程序、见证者以及客户端侧/网络边界的本地记录代理组成。

### 4.2.2 建议记录的事件

| 事件类型 | 最低建议字段 | 是否包含敏感数据 |
|---|---|---|
| `ID_BINDING` | `server_id`、设备公钥指纹/公钥、绑定版本、事件时间、hbbs 节点 ID、配置版本 | ID 与公钥可能具有可关联性；需限定可见范围 |
| `PEER_MAPPING_RESPONSE` | 请求 ID 的规范引用、响应中映射的设备公钥指纹、返回地址集合摘要、relay 候选集合摘要、会话关联 ID、响应时间 | 地址可能暴露家庭/网络拓扑；默认避免记录不必要的完整客户端 IP |
| `RELAY_CONFIG` | relay node ID、可公告地址、端口、协议、能力、健康状态变化、配置版本 | 公网地址属于基础设施元数据 |
| `SERVER_KEY_EPOCH` | 服务器公钥指纹、新旧 key epoch、启用时间、轮换批准提交 ID | 不得包含私钥 |
| `AUTH_POLICY_CHANGE` | 策略版本、变更摘要、批准成员签名引用 | 不记录密码/令牌 |
| `NODE_MEMBERSHIP` | 节点 ID、成员主体、角色、加入/撤销时间和批准引用 | 成员身份数据需受访问控制 |
| `BUILD_RELEASE` | 源码 commit、镜像 digest、构建器身份、工具链摘要、SBOM 摘要、签名引用 | 不包含 secret 或构建环境中的凭据 |

记录原则：

- 不记录密码、JWT 原文、refresh token、私钥、屏幕内容、剪贴板内容或远控会话载荷。
- 不能为减少隐私而把需要比较的映射字段全部省略。应先确定审计者必须看到的最小字段，再定义可公开、成员可见和仅本地保存的分层数据。
- 若使用哈希化 ID，所有验证者必须明确其盐/域分离方案；普通无盐哈希不等于隐私保护。
- 如需保留完整地址用于复现，只应放在受限的本地观察记录中；公开日志优先放地址规范化摘要或稳定节点引用。

### 4.2.3 Merkle 日志与签名树头

建议定义一个与 RFC 6962 思路相近、但具有本项目版本号的确定性日志格式：

- 事件先转换为规范编码（例如 RFC 8785 JCS JSON 或明确版本的确定性 CBOR）。
- 叶子哈希与内部节点哈希使用不同前缀，避免结构歧义；例如 `H(0x00 || event)` 与 `H(0x01 || left || right)`。算法与前缀一经发布不得无版本升级。
- 每个日志实例有稳定 `log_id`、签名公钥和 schema 版本。
- 树头至少包括 `log_id`、`tree_size`、`root_hash`、`timestamp`、`previous_tree_head_hash`、`signature_key_id`、`signature` 和 `format_version`。
- 签名应覆盖除 signature 本身外的全部规范化树头字段；密钥轮换需有旧 key 到新 key 的可验证过渡记录。
- 事件应具有严格递增的日志索引；事件的业务时间和提交时间必须分开记录，避免节点回填旧时间伪造顺序。

**签名时机建议：**

- 最低要求：每批次或固定时间窗口生成签名树头，并将树头提交给至少一个外部见证者。
- 对 `PEER_MAPPING_RESPONSE` 这类直接影响客户端信任的事件，强审计模式应在响应返回客户端前完成事件持久化，并取得可恢复的本地提交结果；否则服务端可能先响应、后漏记。
- 若日志暂时不可用，明确选择策略：关键控制面行为默认失败关闭，或进入显式的 `unlogged/degraded` 状态并禁止将该响应宣称为“已审计”。不得静默跳过日志。
- 批次大小、超时、是否等待见证者确认再响应属于性能/可用性折中，必须通过测试决定；不能仅在文档里宣称“实时透明”。

### 4.2.4 见证者互证与反分叉

- 每个运营者为自己的日志签发树头；不设置一个能替所有日志签名的全局 CA。
- 其他成员运行独立 witness，定期拉取树头、验证签名和相对旧树头的一致性证明，并把观察到的树头持久化到本地与 Git 镜像。
- witness 只有在验证签名、树大小单调、时间策略和一致性证明后，才签发 `WitnessStatement`。
- 同一 `log_id`、同一 `tree_size` 出现不同 `root_hash`，或无法提供从已见树头到新树头的一致性证明，应立即标记为 equivocation/分叉并告警。
- 对关键树头采用多成员见证策略，例如起步阶段要求至少 2 个不同成员签名确认；具体阈值应随成员数和可用性要求调整。
- Witness 身份必须彼此独立：不同主机、不同密钥和不同管理者；把多个 witness 容器放在同一台主机不构成真正的独立见证。
- 见证者签名只是“我观察并验证了此树头”的声明，不代表见证者对业务事件真实性背书。

### 4.2.5 证明形式

1. **包含证明（Inclusion Proof）**：证明单个事件叶子属于某个签名树头的 Merkle 树。
2. **一致性证明（Consistency Proof）**：证明较大的树头是较小树头的追加扩展，而非对旧历史进行重写。
3. **Witness Statement**：见证者签署 `log_id + tree_size + root_hash + observed_at + prior_checkpoint + verification_result`。
4. **配置批准证明**：配置提交的 Git commit、成员签名和生效树头之间的引用关系。
5. **观察对照报告**：记录代理观察到的映射、其哈希/规范化字段、关联日志事件及证明校验结果。

验证器至少应验证：签名密钥链、树头签名、事件规范化、叶子哈希、包含路径、旧/新树头一致性、见证者签名阈值、时间和版本约束。

### 4.2.6 本地记录代理：必须先验证可行性

期望能力：在原版客户端与服务端之间记录客户端实际获得的 ID 映射/relay 配置，再与透明日志事件做比对。

**重要限制 [待验证 / P0]：** 普通 TCP 代理只能转发字节流。若相关 RustDesk 消息在代理无法解密的位置加密，代理即使完整抓到流量，也不能从密文中恢复 `server_id → device public key`。服务器公钥固定和协议加密还意味着不能默认通过 TLS/MITM 方式终止连接并解密，而不改变客户端信任模型。

因此先做协议可行性实验，按结果选择实现：

- **方案 A：协议感知的被动记录代理。** 仅当确认映射字段在代理可读的协议层出现，且代理可透明转发、不替换服务器身份密钥时采用。
- **方案 B：客户端主机侧观察代理。** 在客户端网络栈/应用边界记录可合法读取的明文元数据；不修改 RustDesk 客户端二进制。必须验证桌面端和 Android 是否都能提供等价观测点。
- **方案 C：hbbs 出站观察钩子 + 独立外部记录。** 在 hbbs 形成并发送映射的代码路径记录事件，外部 observer 定期比对；这能审计服务端自报，但本身不能证明客户端最终收到的字节与记录相同。
- **方案 D：只记录原始会话摘要。** 若映射不可读，代理可以记录五元组、时间、方向、字节长度和响应密文摘要；这有助于证明会话存在，但不能声称完成了 ID 映射核验。

代理报告必须标记观察等级：`decoded_mapping`、`opaque_payload_hash` 或 `server_side_emission`。不得把后两类证据描述为客户端收到的映射明文。

### 4.2.7 能力边界总结

由于客户端不验证 SCT，透明日志是外部审计系统，不是客户端端到端安全机制。一个恶意 hbbs 仍可能在未被观察的连接上返回分叉结果。项目的可验证性来自多种独立观察路径、见证者互证、历史证明和长期留档的组合，而非单一日志数据库。

## 4.3 多节点中继与节点配置同步

### 4.3.1 运行模型

- 每位成员可独立运行 `hbbr`；hbbs 的中继列表中公布多个可达 relay endpoint。
- 中继节点应直接接收连接，不能把多个节点藏在一个无状态 TCP 轮询地址后面。
- 保持两端对同一会话选择同一 hbbr；由 hbbs/协议规定的选择机制负责，不应由下游普通 L4 LB 二次分流。
- 按当前项目观察，hbbs `-r` 接受逗号分隔列表，轮询选择 relay 并健康检查。此行为和故障恢复细节均需当前 fork 的自动化测试证明。
- 若 fork 要求所有 relay 使用同一 `id_ed25519`，必须将这把共享私钥视作全体节点的共同高价值 secret；节点数量增加会扩大泄漏面。

### 4.3.2 节点注册表建议字段

- `node_id`：稳定、不可复用的逻辑节点 ID；
- `operator_member_id`：负责运营的成员；
- `role`：`id` / `relay` / `api` / `witness` / `gateway`；
- `advertise_endpoints`：客户端可达的 host/port/protocol；
- `tailnet_endpoint`：仅 tailnet 使用的内部地址；
- `server_key_fingerprint`：当前服务器身份公钥指纹；
- `relay_key_fingerprint`：若不同则单列；
- `software_commit`、`image_digest`、`config_revision`；
- `health_status`、`last_seen`、`maintenance_window`；
- `owner_signature`、`config_approvals`。

### 4.3.3 健康检查与故障切换

- 分开检查进程健康、端口可达、协议层握手和实际 relay 成功率；TCP connect 成功不代表 RustDesk relay 会话可用。
- 节点退出公告应进入配置版本和日志；恢复时必须经过相同验证流程，不允许节点私自改变 relay 列表。
- 记录客户端可达地址与节点内部 Tailscale 地址的区别。公网客户端不能使用只在 tailnet 内可路由的 endpoint。
- 分别验证 IPv4/IPv6、NAT、DNS、端口转发和 WebSocket/WSS。

### 4.3.4 Tailscale Services / Serve / Funnel 的定位

- Serve：仅供 tailnet 访问的应用入口，可提供用户身份头；后端应限制在本地监听。
- Funnel：公网入口；不带 Serve 身份头，所有公网用户仍需应用层认证。
- Services：可评估作为服务寻址/多副本/故障处理能力，但不能在没有实验前认定其能承载 RustDesk 所需的全部 TCP/UDP 端口、双向会话粘性和 relay 配对语义。
- [待验证] Personal 计划的 Services 功能、服务类型、TCP/UDP 支持、tag 主机限制、多副本策略、健康检查、配额和故障切换行为，均应对照当前账户实际控制台和最新官方文档实测。Tailscale 当前公开定价页列有 Personal 计划最多 6 位用户和 50 个 tagged resources 起始额度；这不是对 Services 吞吐量、TCP/UDP 或多副本能力的证明。
- Tailnet Lock 的日志可用于核验节点密钥批准事件，但只记录节点密钥层面的信息，不能替代本项目的业务透明日志。

## 4.4 非中心化成员协作与 Git 仓库

### 4.4.1 Git 的角色

Git 仓库用于分发、审阅和保留：

- 成员公钥、角色和撤销记录；
- ID/relay/API/witness 节点清单；
- relay 列表和服务器公钥指纹；
- 经签名批准的配置版本；
- Merkle 树头、见证者声明、证明包和检查报告；
- 构建元数据、SBOM 摘要、镜像 digest 和发布签名引用。

Git 不单独提供可审计的 CT 语义：普通 Git 引用可被强推、删除或重写；必须对 commit/tree head 签名并由其他成员镜像和保存历史。Merkle inclusion/consistency proof 仍应按日志协议实现。

### 4.4.2 成员信任

- 不设置集中 CA。成员自己生成签名密钥，通过线下/可信渠道互相核对公钥指纹。
- 成员目录至少包含 `member_id`、公钥、角色、加入时间、撤销时间、批准记录和密钥用途。
- 新成员加入、提升管理员权限、删除成员、服务器身份密钥轮换、修改 relay 列表等高风险操作，建议要求多个现有成员签名批准。
- 2 人起步时，高风险变更可以先采用双方都签名的规则；后续再定义 M-of-N 门槛和紧急恢复流程。
- 所有成员应有本地 Git 镜像；至少两个不同运营者的镜像定期互相 fetch 并验证签名提交与树头。
- 远端托管服务只是传输点，不是唯一可信存储；必须允许自托管 bare repository 镜像。

### 4.4.3 共享服务器公钥与私钥

- 成员共享服务器公钥、relay 列表和成员名单，并通过指纹核对确认一致。
- [已确认-项目背景] 当前备选方案是生成一对服务器身份密钥并在各节点间复制同一身份；没有单独签发中心，参与者核对公钥指纹。
- 生成密钥不等于获得成员认可；成员认可来自受信任成员的签名配置/批准记录。
- 共享私钥泄漏后，任何获得该密钥的人都可能冒充被客户端信任的 ID 服务器。应按全局密钥泄漏处理：生成新密钥、发布带多方签名的轮换事件、更新所有 hbbs/hbbr 节点、逐台更新所有客户端配置，并将旧指纹标记为撤销。
- [设计建议] 评估能否避免跨所有节点复制同一私钥；若协议或 fork 强制要求同一身份，则在威胁模型中明确接受其集中风险，并采用硬件/受限 secret 管理及节点隔离降低泄漏概率。

## 5. 接口与数据模型草案

> 以下接口仅为逻辑草案，不代表 v2.7 API 当前已有这些路由。最终路径、HTTP 方法、序列化和错误码应通过 ADR 固化。

### 5.1 Principal Assertion

```json
{
  "iss": "https://gateway.example.invalid",
  "sub": "member:alice",
  "actor_type": "user",
  "aud": ["rustdesk-api", "audit-ingest"],
  "iat": 1797600000,
  "exp": 1797600300,
  "jti": "01J...",
  "authn": "tailscale-serve",
  "roles": ["member"],
  "scopes": ["addressbook:read", "device:connect"],
  "tenant": "circle-1",
  "policy_version": "sha256:..."
}
```

断言由 gateway 的非对称签名密钥签发。服务端只需可信公钥即可验签；如果当前 hbbs 只能校验共享 HMAC 密钥，先保留兼容适配层，并单独立项改造，不要在没有确认 fork 能力前直接更换算法。

### 5.2 Audit Event

```json
{
  "schema": "rustdesk-audit-event/v1",
  "log_id": "log:operator-a",
  "event_id": "01J...",
  "sequence": 12345,
  "event_type": "ID_BINDING",
  "observed_at": "2026-12-18T12:00:00Z",
  "effective_at": "2026-12-18T11:59:58Z",
  "node_id": "hbbs-a",
  "config_revision": "git:abcdef...",
  "server_key_epoch": 3,
  "payload": {
    "server_id": "example-id",
    "device_public_key_sha256": "..."
  },
  "payload_visibility": "members",
  "correlation_id": "01J..."
}
```

`sequence` 由单个 log writer 分配。并行写入时必须定义排序规则。事件载荷中不能包含 token、密码或私钥。

### 5.3 Signed Tree Head

```json
{
  "format": "rustdesk-sth/v1",
  "log_id": "log:operator-a",
  "tree_size": 12345,
  "root_hash": "sha256:...",
  "timestamp": "2026-12-18T12:00:00Z",
  "previous_tree_head_hash": "sha256:...",
  "signature_key_id": "log-key-2026-01",
  "signature": "base64:..."
}
```

### 5.4 Witness Statement

```json
{
  "format": "rustdesk-witness-statement/v1",
  "witness_id": "member-b-witness",
  "log_id": "log:operator-a",
  "tree_size": 12345,
  "root_hash": "sha256:...",
  "observed_at": "2026-12-18T12:00:08Z",
  "previous_checkpoint": {
    "tree_size": 12000,
    "root_hash": "sha256:..."
  },
  "consistency_verified": true,
  "signature_key_id": "member-b-witness-2026",
  "signature": "base64:..."
}
```

### 5.5 Recorder Observation

```json
{
  "schema": "rustdesk-recorder-observation/v1",
  "observer_id": "laptop-a-recorder",
  "observed_at": "2026-12-18T12:00:09Z",
  "client_platform": "desktop|android",
  "server_endpoint_id": "hbbs-a",
  "observation_level": "decoded_mapping",
  "session_ref": "sha256:...",
  "mapping": {
    "server_id": "example-id",
    "device_public_key_sha256": "..."
  },
  "matched_log_leaf_hash": "sha256:...",
  "proof_ref": "sha256:..."
}
```

若代理只能拿到密文，`observation_level` 必须写 `opaque_payload_hash`，`mapping` 留空，不能构造虚假的解码结果。

### 5.6 草案 API

| 方法 | 路径 | 用途 | 访问控制 |
|---|---|---|---|
| `POST` | `/internal/v1/principal/exchange` | 将已验证的 Serve 身份或应用登录会话换成规范 principal | 仅可信 gateway |
| `POST` | `/internal/v1/audit/events` | 提交事件并取得持久化回执 | hbbs/API 受信组件；节点身份认证 |
| `GET` | `/v1/logs/{log_id}/tree-head` | 获取最新签名树头 | 公开元数据或成员可见，按策略决定 |
| `GET` | `/v1/logs/{log_id}/proofs/{leaf_hash}` | 获取包含证明 | 按事件可见级别授权 |
| `GET` | `/v1/logs/{log_id}/consistency?from={size}&to={size}` | 获取历史一致性证明 | 可公开验证；需防止未授权数据泄露 |
| `POST` | `/v1/witness/checkpoints` | witness 提交已验证树头声明 | witness 成员签名身份 |
| `GET` | `/v1/federation/config` | 获取当前已批准节点/relay/成员配置 | 只读；返回签名配置版本 |
| `POST` | `/v1/recorder/observations` | 上传本地观察记录 | observer 身份认证；数据最小化 |

错误至少区分：`unauthorized`、`invalid_assertion`、`replay_detected`、`invalid_signature`、`stale_tree_head`、`consistency_failure`、`equivocation_detected`、`proof_not_found`、`schema_unsupported` 和 `audit_unavailable`。

## 5A. 落地实现方案：模块、compose 与具体做法

先白话总结：所有服务都打包成各自的 docker compose，放在同一个仓库下；每个模块能单独启动、停止、删除，模块之间只通过共享 docker 网络和约定的服务名互相访问。`core`（hbbs/hbbr）是必须的，其余模块可选；缺了某个模块，核心仍能工作，只是少相应能力。

### 5A.1 仓库与模块划分

```text
.
├── agent.md
├── deploy/
│   ├── shared.env              # 不提交；由 init.sh 生成（网络名、宿主 IP、数据根路径）
│   ├── modules/
│   │   ├── core/compose.yaml
│   │   ├── core/.env.example
│   │   ├── api/compose.yaml
│   │   ├── api/.env.example
│   │   ├── gateway/compose.yaml
│   │   ├── gateway/.env.example
│   │   ├── audit/compose.yaml
│   │   ├── audit/.env.example
│   │   ├── anchor/compose.yaml
│   │   ├── anchor/.env.example
│   │   ├── witness/compose.yaml
│   │   ├── witness/.env.example
│   │   └── monitor/compose.yaml      # 可选，跑在客户端旁边
│   ├── images/                 # 自建镜像的 Dockerfile 与源码补丁
│   │   ├── hbbs/               # 基于 lejianwen/rustdesk-server fork 加补丁
│   │   ├── api/                # 基于 lejianwen/rustdesk-api 加断言中间件
│   │   ├── gateway/
│   │   ├── audit/
│   │   ├── anchor/
│   │   ├── witness/
│   │   └── monitor/
│   ├── data/                   # 运行时数据，按模块分目录，gitignore
│   ├── trust/                  # 签名配置仓库的 checkout（成员、节点、日志、锚点）
│   └── scripts/
│       ├── init.sh             # 建共享网络、数据目录、检查依赖
│       ├── module.sh           # module.sh up|down|pull|logs|rm <name>
│       └── verify-id.sh        # 人工核对：查日志里某 ID 的公钥并验证明
└── docs/                       # 可选的操作记录
```

模块一览：

| 模块 | 是否必须 | 作用 | compose 项目名 | 依赖 |
|---|---|---|---|---|
| core | 是 | hbbs（ID/打洞/应答）与 hbbr（中继） | rd-core | 无 |
| api | 要账号登录时必须 | 账号、地址簿、分组、设备、审计页、Web 管理台 | rd-api | core |
| gateway | 有公网或要复用 Tailscale 身份时必须 | 统一入口：尾网身份头或公网登录 → 签发统一断言 | rd-gateway | api |
| audit | 要可审计时必须 | 透明日志：收事件、存 Merkle 树、发树头与证明 | rd-audit | 无 |
| anchor | 要公共可信时间时必须 | 定时把树头锚到 OTS / Rekor，存证明并提交仓库 | rd-anchor | audit |
| witness | 要朋友互证时必须 | 拉各家树头、验证一致性、签见证声明、发现分叉告警 | rd-witness | audit、anchor |
| monitor | 可选 | 客户端旁边的核对程序：查映射、验证证明、对指纹 | rd-monitor | api、audit |

### 5A.2 compose 约定

- 每个模块一个 `compose.yaml`，顶层 `name: rd-<模块>`，不用 umbrella compose 把所有服务塞一个文件。
- 网络：`init.sh` 建一次 `docker network create rustdesk-net`；各 compose 以 `external: true` 加入。模块各自 up/down 时网络不受影响，服务名即 DNS 名（`http://rd-audit:8080`、`http://rd-api:21114`）。
- 容器名固定：`rd-hbbs`、`rd-hbbr`、`rd-api`、`rd-gateway`、`rd-audit`、`rd-anchor`、`rd-witness`、`rd-monitor`。
- 端口：只暴露必需的（hbbs 21115/21116/21118，hbbr 21117/21119，gateway 入口）；api、audit 不发布端口，只走共享网络，调试时绑 `127.0.0.1`。
- 配置：每个模块一个 `.env`（模板为 `.env.example`），公共项读 `deploy/shared.env`；秘密不进 compose 文件。
- 数据：`deploy/data/<模块>/`，bind mount；删目录即清数据。
- 镜像：所有 image 写 `@sha256:`；自建镜像放 `deploy/images/<模块>/Dockerfile`，构建后把 digest 填回 compose。
- 日志：统一 `json-file`，`max-size: 10m`，`max-file: 3`；有 HTTP 端口的服务加 healthcheck。
- 拆装：`scripts/module.sh up core` 等价于 `docker compose -f deploy/modules/core/compose.yaml --env-file deploy/shared.env --env-file deploy/modules/core/.env up -d`；`down` 只停本模块。
- 降级：模块间断链的行为写在各自 `.env`。例如 core 的 `AUDIT_MODE=fail-closed|degraded|off`：没有 audit 时选 `degraded` 照常服务并打日志，选 `fail-closed` 则拒绝返回对端映射。
- 升级回滚：改 digest → `module.sh pull <模块> && module.sh up <模块>`；compose 文件进 git，回滚改回旧 digest 再 up。

### 5A.3 各模块具体做法

**core**

- 镜像从 lejianwen/rustdesk-server fork 自建：`rust:1-bookworm` 多阶段编译；保留 LICENSE 与对应源码 tarball（AGPL 要求）。
- 对 hbbs 的补丁只做三件事，保持可 rebase：
  1. **JWT 验签非对称化**：新增 `JWT_PUBKEY`（Ed25519 公钥 base64），`verify_token` 支持 EdDSA；保留 `RUSTDESK_API_JWT_KEY` 的 HMAC 兼容分支，默认走 EdDSA。
  2. **审计钩子**：在生成 `PunchHoleResponse` 的路径（`get_relay_server` 选定 relay 之后、发响应之前）构造 `PEER_MAPPING_RESPONSE` 事件，POST 到 `AUDIT_URL`（`http://rd-audit:8080/v1/events`）并带内部 token；等待回执超时 200ms；`AUDIT_MODE` 为 `fail-closed` 时失败就不发响应，为 `degraded` 时照发并记录，为 `off` 时不调用。
  3. **配置注入**：`-r` 的 relay 列表由 `RELAY_SERVERS` 环境变量注入（由 `trust/config/nodes.yaml` 渲染），不写死在命令行。
- hbbr 保持原样，`-k _`；各节点独立发布 21117/21119。
- 卷：`deploy/data/core/server` → `/root`，`id_ed25519`、`db_v2.sqlite3` 都在这里，进备份。hbbs 与 hbbr 共用这一卷，启动顺序保证 hbbs 先生成密钥（hbbr 的 `gen_sk` 会等最多 300ms 读密钥文件）。

**api**

- 镜像 `lejianwen/rustdesk-api:v2.7` 固定 digest，或 fork 自建；SQLite 存 `deploy/data/api/`。
- 小补丁：加认证中间件——请求带 `X-RD-Assertion` 时验网关的 EdDSA 断言，按 `sub` 映射本地用户，免密码；没有断言时保持原账号密码/OIDC 登录。
- 环境变量：`RUSTDESK_API_RUSTDESK_ID_SERVER`、`RUSTDESK_API_RUSTDESK_RELAY_SERVER`、`RUSTDESK_API_RUSTDESK_API_SERVER`、`RUSTDESK_API_RUSTDESK_KEY_FILE`、JWT 公钥，以及 `MUST_LOGIN` 配套开关。
- 管理台入口只经 gateway，21114 不直接对外。

**gateway**

- Go 单二进制，标准库 `net/http/httputil.ReverseProxy`；JWT 用 Ed25519 自签（`crypto/ed25519` + 手写 JWS 或 `golang-jwt`）。
- 两个 listener：
  - `127.0.0.1:8443` ← Tailscale Serve 反代（`tailscale serve --bg --https=443 http://127.0.0.1:8443`）。只有这个 listener 读取 `Tailscale-User-Login`、`Tailscale-User-Name`、`Tailscale-App-Capabilities`。
  - `0.0.0.0:8443` 公网入口（个人 FRP、端口转发或反向代理进来）。进来第一件事：删除所有 `Tailscale-*`、`Tailscale_*` 及大小写/下划线变体头，拒绝重复身份头；然后要求账号会话（`POST /auth/login` 换 cookie，账号密码或 OIDC 走 api）。
- 身份映射：读 `trust/config/members.yaml`，`tailscale_login → member_id/roles`；公网登录后也映射到同一 `member_id`。
- 断言签发：Ed25519 私钥 `deploy/data/gateway/assert.key`（600，不进 git），签 EdDSA JWT，claims 按 5.1 节，TTL 5 分钟，`aud` 按目标服务填。
- 转发：`/api/*` → `rd-api:21114` 并加 `X-RD-Assertion`；`/audit/*` → `rd-audit:8080` 的只读接口；其余 → API 的 Web 管理台。不向下游透传原始 `Tailscale-*` 头，下游只认断言。
- 测试：`go test` 覆盖伪造头（重复、大小写、`Tailscale_User_Login`）、过期断言、错误 `aud`。残余风险：同机进程可直接连 127.0.0.1:8443 伪造头，靠主机隔离和最小权限控制。

**audit**

- Go 服务，内网 8080。SQLite WAL（`deploy/data/audit/audit.db`）存叶子原文与序号；内存维护 RFC 6962 风格 Merkle 树（SHA-256，叶子前缀 `0x00`，内部节点前缀 `0x01`）。
- 写 `POST /v1/events`：校验内部 token；追加叶子、分配序号、落盘后返回 `{leaf_hash, seq}`；强模式下写完即算新 root 并签 STH（`deploy/data/audit/sth-<size>.json`），签名密钥 `deploy/data/audit/sth.key`（Ed25519）。
- 读：`GET /v1/sth`、`GET /v1/proof/{leaf_hash}`、`GET /v1/consistency?from=&to=`、`GET /v1/events/{seq}`（按可见级别返回原文或摘要）。
- 启动时从 SQLite 重放叶子重建 Merkle 树；备份用 `sqlite3 audit.db ".backup ..."`，树头文件随备份。

**anchor**

- 单容器循环（Go 或 shell + curl），默认每小时：
  1. 从 `http://rd-audit:8080/v1/sth` 取最新树头；
  2. 用 `ots stamp` 得到 `.ots`，存入 `deploy/data/anchor/ots/`；每天 `ots upgrade` 直到确认；
  3. 可选 `rekor-cli upload --artifact sth.json`，保存 entry UUID 与 inclusion proof 到 `deploy/data/anchor/rekor/`；
  4. 把 `sth.json`、`.ots`、`rekor.json` 提交到 `trust` 仓库（SSH 签名 commit），提交前用 audit 的一致性证明确认与上一树头衔接。
- 离线时保留待锚队列；出网走本机代理。

**witness**

- Go 小工具，配置 `trust/config/logs.yaml`（每个日志的 URL 与公钥指纹，来自签名仓库）。每 10 分钟：
  1. 拉各家 STH 并验签；
  2. 与自己保存的上次 STH 比较：`tree_size` 不许倒退（除非有签名密钥轮换记录），用 `/v1/consistency` 验证；同 size 不同 root 或取不到证明 → 记 `EQUIVOCATION` 并告警；
  3. 拉 anchors 验证 OTS / Rekor 证明；
  4. 签 `WitnessStatement`（Ed25519）存 `deploy/data/witness/`，提交到 `trust` 仓库 `witness/<log>/<size>.json`；
  5. 告警写文件，可选 `ALERT_WEBHOOK`。
- 成员不一定要跑 witness，只在愿意的人那里跑；不跑的人用 `scripts/verify-id.sh` 手动查。

**monitor 与手动核对**

- `monitor` 跑在客户端旁边，只读查询 api/audit，不碰 RustDesk 进程：定时拉最新 STH 和与已配对 ID 相关的事件，验包含证明，并用本地保存的"期望公钥"（来自 QQ 确认）对比日志里的 `ID_BINDING`。
- `scripts/verify-id.sh <id> <expected_pubkey>`：取 STH → 找到该 ID 的 `ID_BINDING` 事件 → 验包含证明与签名 → 输出 `OK` / `MISMATCH` 和树大小，供每次连接前人工核对。
- 原版客户端不提示对端公钥，所以"每次连接前比对"以这个脚本加 QQ 为准，`monitor` 只是把它自动化。
- 局限：这两者只能证明"日志里写的"，证明不了"客户端这次实际收到的"（见 4.2.6）。

### 5A.4 数据流

1. 启动 `core` → hbbs 生成 `id_ed25519`，hbbr 读同一份 key；
2. 客户端经 gateway 或直连 API 登录 → 拿到 access token；
3. 客户端连 hbbs 注册 ID、心跳；
4. 连接时客户端问 hbbs 目标 ID → hbbs 选 relay、取目标公钥 → 写一条 `PEER_MAPPING_RESPONSE` 到 audit（等待落盘）→ 回给客户端；
5. audit 签 STH；anchor 把 STH 写进 OTS / Rekor 并提交 trust 仓库；
6. witness 验证各家 STH 与锚点、签声明；任何人可随时验；
7. 用户连前跑 `verify-id.sh`，在 QQ 里和对方确认。

### 5A.5 与里程碑的对应

### 5A.6 现成依赖优先（尽量不自写）

除必须的少量胶水代码外，不自己造基础设施。各项能力的默认选型：

| 需要 | 选型 | 用法 |
|---|---|---|
| 入口/TLS/反代/删头 | Caddy 2 | 两个 site：一个只绑 `127.0.0.1` 接 Tailscale Serve；一个绑公网网卡。公网 site 对 `Tailscale-*`/`Tailscale_*` 头先删除，再走鉴权 |
| 公网账号/OIDC/2FA/会话 | Authelia | 公网 site 用 `forward_auth`；用户组和角色来自 Authelia，不自己实现登录页 |
| 透明日志 | Trillian（或 `transparency-dev/merkle` + SQLite） | 叶子/树/包含证明/一致性证明用现成实现；只写事件 schema 和读写 API 适配 |
| 见证者 | `transparency-dev` 的 witness 工具/库 | 不自己实现 Merkle 逻辑；只做配置和告警对接 |
| 公共时间锚 | OpenTimestamps `ots` | 树头 `.ots`，定期 `ots upgrade`，验证用 `ots verify` |
| 公共透明日志 | Sigstore Rekor `rekor-cli` | 可选；树头或摘要上传，保存 UUID 与包含证明 |
| 签名与校验 | `cosign`（Sigstore）、`git` SSH signing、标准 Ed25519 | 成员签名、提交签名、制品签名校验用现成工具 |
| 备份/存储 | `sqlite3 .backup`、docker volume、git bare mirror | 不引入额外数据库，除非日志量需要 Trillian 的 MySQL |
| 定时任务 | systemd timer 或容器内循环 | anchor/witness 的运行节奏用现成机制 |

只有两处需要自写：hbbs 的审计钩子（必须在 RustDesk 代码里发事件）和把 Tailscale/Authelia 两种身份换成 hbbs 能校验的 JWT 的适配层。适配层尽量只做转发/换签，不做登录、不存密码、不自己实现 Merkle 树。

### 5A.7 国内部署拓扑

- **唯一 ID 服务器**：放有国内公网 IP 的机器（如腾讯云广州），跑 `core` 的 hbbs、`api`、`gateway`、`audit`；它必须稳定在线，因为原版客户端只认一个自定义 ID 服务器。
- **中继**：至少两台，分在不同运营商/地域；各节点同 key，向 hbbs 的 relay 列表注册。中继不需要固定主点，hbbs 会剔除故障节点。
- **端口**：国内 80/443 需备案，未备案时公网入口、API、WebSocket 用高位端口（21114、21118、21119 或自定 8443），证书优先 DNS-01 自动签发。21116 的 UDP 打洞在国内常被 QoS 丢包，保留直连但准备中继兜底，不要强依赖打洞。
- **Tailscale**：用作内网管理入口，Serve 只绑本机回环交给 Caddy；不要把 hbbs/API 直接暴露为 tailnet 任意端口。
- **公网可达性**：客户端只要有公网 IP/域名即可，不必在尾网里；公网入口走 Caddy + Authelia，和尾网入口统一签发 JWT 给 hbbs。
- **备份**：`deploy/data/core/server` 的 `id_ed25519`、数据库，以及 `audit.db`、树头、`.ots`、witness 声明定期备份到另一台机器；`id_ed25519` 丢失等于所有客户端要重配 Key。
- **出网**：锚定 OTS/Rekor 需要能访问外网，主机上可用现有代理或专用出口，不要把代理塞进容器里全局生效。
- **DNS**：主域名 A 记录指向主 hbbs 公网 IP；可准备一台备用 hbbs 但客户端不会自动切换，切换时需更新客户端配置。

| 里程碑 | 主要交付 |
|---|---|
| M0 | `deploy/scripts/init.sh`、各模块 `.env.example`、镜像 digest 清单 |
| M1 | `gateway` + api 断言中间件 + 头清洗测试 |
| M2 | `audit` 服务 + 验证 CLI（`scripts/verify-id.sh` 的前身） |
| M3 | hbbs 审计钩子补丁 + `AUDIT_MODE` 策略 |
| M4 | monitor / 代理可行性实验与结论 |
| M5 | witness + trust 仓库签名/镜像 + anchor |
| M6 | 多 hbbr 节点清单与 relay 配置发布 |
| M7 | hbbs/gateway/audit 自建镜像的可复现构建与签名发布 |

## 6. 建议实施里程碑

里程碑按先消除关键未知、再建立可验证基础、最后扩展协作规模排序。每个里程碑完成后应更新本文件的状态标签和证据链接。

### M0：现状固化与可复现基线

交付：

- 记录 `lejianwen/rustdesk-server`、`lejianwen/rustdesk-api` 的精确 commit/tag、构建参数、许可证和依赖清单。
- 记录生产 compose、镜像 digest、端口映射、数据卷、secret 名称（不含 secret 值）、网络绑定和 Tailscale ACL。
- 固化 hbbs/hbbr `--help`、fork 特有环境变量、JWT claims、数据库 schema 版本。
- 建立一键启动的最小测试环境与健康检查。

验收：其他成员可从文档和固定输入重建相同版本的测试部署；所有未知端口/配置有责任人。

### M1：身份边界与公网网关

交付：

- 规范 principal assertion schema 和签名密钥管理。
- Serve 路径验证用户身份头；公网/Funnel 路径删除所有伪造身份头并通过密码/OIDC 认证。
- tagged node 作为独立 `actor_type=node` 建模；没有稳定身份绑定前只开放低权限功能。
- 下游服务只验签名断言，不直接信任请求头。

验收：伪造/重复/大小写/下划线身份头测试全部通过；绕过 gateway 直连 API 无法获得身份；Serve、Funnel 和 tag 节点分别有清晰测试用例。

### M2：透明日志格式与独立验证器

交付：

- 确定事件 schema、规范编码、哈希算法、Merkle 树结构、树头签名格式和版本升级策略。
- 实现日志 writer、树头签名、包含证明、历史一致性证明和离线验证 CLI。
- 写入密钥轮换、成员变更和配置变更事件。

验收：离线验证器能验证有效样例，并拒绝被改写事件、错误证明、错误签名、树大小倒退和不一致历史。

### M3：hbbs 关键响应审计钩子

交付：

- 识别 hbbs 中 ID 绑定、设备公钥分发、打洞地址和 relay 列表形成/发送的准确代码路径。
- 对关键响应生成审计事件，并在返回前完成强审计模式要求的持久化。
- 明确日志不可用时的 fail-closed / degraded 策略。

验收：实验能将 hbbs 实际发送的字段与审计事件逐字段对照；重启、断电、磁盘满、日志服务不可达时没有静默漏记。

### M4：记录代理协议可行性验证

交付：

- 分别测试桌面端和 Android 原版客户端的服务端交互路径。
- 确定 ID 映射字段在客户端与 hbbs 之间何处可被观察；确认加密层和服务器公钥校验边界。
- 产出可行方案 A/B/C/D 的决策记录；若只能记录密文摘要，应明确缩小产品安全声明。

验收：至少完成一条不修改客户端二进制、不替换服务器信任根的观察路径；否则在产品文档中明确标注“无法端到端证明客户端收到的映射”。

### M5：见证者与 Git 联邦协作

交付：

- 成员公钥目录、签名提交规范、高风险配置的多方批准流程。
- witness 拉取树头、检查一致性、签署声明并交换历史。
- 两个或更多成员独立托管 Git 镜像和日志备份。

验收：模拟单节点分叉、Git 主远端重写、树头不一致、见证者离线和成员密钥撤销；其他成员能发现并保留证据。

### M6：多中继容错与配置发布

交付：

- 多 hbbr 节点清单、直连 endpoint、健康检查和故障切换测试。
- 签名配置包和版本发布流程；更新 relay 列表需经过成员批准并写入日志。
- 完成桌面端和 Android 连接测试，覆盖直连、relay、WebSocket/WSS、单节点故障和恢复。

验收：两端总是连接到同一 relay；节点失效时 hbbs 正确剔除；不存在普通 TCP LB 导致的跨节点配对错误。

### M7：可信构建与审计发布

交付：

- 固定 builder 镜像和 toolchain；将源码 commit、构建参数、产物 digest、SBOM 和签名绑定。
- 由独立成员验证发布元数据；为生产部署提供升级、回滚和密钥轮换 runbook。
- 输出威胁模型、已知限制、透明日志验证方式和安全声明。

验收：从源码到部署镜像有可审计链路；不同成员能独立验证版本来源与签名；没有把“digest 固定”夸大为“可信构建完成”。

## 7. 待解决问题（按优先级）

### P0：架构阻断项

1. **记录代理能否读到真实映射？** RustDesk 客户端与 hbbs 的具体消息格式/加密层在哪里？代理是否能在不终止信任链的情况下解出 ID→设备公钥？桌面端与 Android 是否相同？这是项目可验证性承诺的核心前提。
2. **hbbs 审计钩子放在哪里？** 哪个函数形成最终映射和对端公钥？事件持久化能否发生在字节发送之前？有无竞态或缓存路径绕过？
3. **fork 的精确版本与行为是什么？** `MUST_LOGIN`、JWT claim 验证、`RUSTDESK_API_JWT_KEY`、`-k _`、`-r` 轮询及健康检查分别在哪个 commit 实现？
4. **共享私钥是否真是多中继必需？** 是共享服务器 identity key、relay key 还是仅公钥/密钥文件路径约束？必须从当前 fork 代码和测试确认。
5. **日志不可用时怎么处理？** 强审计模式是否允许暂时不可用？如果允许，要如何向观察者显式标记未审计窗口？

### P1：信任与协作策略

6. 成员公钥首次交换如何核验？是否线下核对指纹并留签名记录？
7. 两人阶段的审批规则如何设计？遇到失联成员、紧急撤销、成员争议和密钥遗失时如何恢复？
8. 透明日志由每个运营者独立维护，还是有共享日志？如何避免共享日志演化成单点？
9. witness 签名门槛、最大 checkpoint 延迟、最大树头年龄和 split-view 告警阈值如何设定？
10. 是否可把 JWT 从共享 HMAC secret 迁移到 API 私钥签发、hbbs 公钥验签？当前 fork 是否支持？
11. 服务器密钥、日志密钥、witness key、Git 提交签名密钥的轮换周期和恢复方案是什么？

### P2：隐私、部署和运维

12. 哪些审计事件可公开，哪些仅成员可见，哪些只保留在本地观察设备？ID、设备公钥、IP/relay 地址的保留期是什么？
13. API 数据库是否在每个成员自己的服务上独立运行？地址簿、设备和用户数据如何同步，是否只同步必要目录元数据？
14. Tailscale Services 当前计划、配额、TCP/UDP 协议支持、健康检查和故障切换能力如何？是否真的适合 RustDesk hbbs/hbbr 的端口与配对模型？
15. Funnel 是否只用于只读网页/文档，还是也暴露 API？公网 API 的速率限制、账号注册、滥用防护和审计要求是什么？
16. 如何处理 Android 端本地观察代理的部署、系统限制和用户授权？
17. `21118`/`21119` WebSocket 入口是否必须暴露？若经反向代理，如何可信设置 `X-Real-IP` / `X-Forwarded-For`？上游文档提示不能让不可信客户端直接访问信任这些头的 WebSocket 端口。
18. 如何验证备份中没有长期残留已轮换的服务器私钥或 JWT secret？

## 8. 实施检查清单

在宣称一个节点或版本“可审计”前，逐项确认：

- [ ] 源码仓库、fork commit、许可证和依赖均有记录。
- [ ] 镜像 digest、构建元数据和部署配置均可追溯。
- [ ] 服务身份公钥指纹已通过成员签名配置发布。
- [ ] 公网请求头清洗和统一 principal 已通过攻击性测试。
- [ ] 透明日志的事件 schema 与哈希/签名格式已版本化。
- [ ] 包含证明和一致性证明可离线验证。
- [ ] 至少一个独立 witness 保存并比较树头历史。
- [ ] 记录代理的观察等级明确，未把密文摘要描述成明文映射。
- [ ] 日志缺失、见证者不可用、树头分叉和密钥泄漏都有告警/runbook。
- [ ] 多中继没有普通 TCP 轮询 LB，客户端两端 relay 选择一致。
- [ ] 密钥轮换流程包含所有节点与所有客户端配置更新。
- [ ] 数据最小化、备份、保留期和成员撤销策略已记录。

## 9. 参考资料

以下是上游资料入口。引用它们仅用于确认上游公开行为；项目 fork 的实际行为仍以固定 commit 的源码和测试为准。

- RustDesk 自托管架构与端口说明：<https://rustdesk.com/docs/en/self-host/>
- RustDesk Server OSS Docker 端口与 WebSocket 代理注意事项：<https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/docker/>
- RustDesk Server 当前公开配置说明（`-k`、`-r`、端口）：<https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md>
- Tailscale Serve 身份头、tagged devices 与 App capabilities：<https://tailscale.com/docs/features/tailscale-serve>
- Tailscale Funnel：<https://tailscale.com/docs/features/tailscale-funnel>
- Tailscale Personal 计划与 tagged resources 配额：<https://tailscale.com/pricing>
- Tailscale 身份概念：<https://tailscale.com/docs/concepts/tailscale-identity>

---

## 10. 当前最重要的工程结论

1. 先做 **M0、M1 和 M4 的 P0 验证**，特别是客户端映射在加密边界上的可观察性；否则“验证客户端实际收到的映射”只是目标，不是已具备能力。
2. 将 Tailscale 只视为网络与入口身份来源之一；Serve 身份头与 Funnel 公网认证必须在网关层统一成规范 principal。
3. 将 hbbs 的实际响应事件、独立见证者树头和客户端侧观察记录分成三类证据；三者互相印证，但不能混为一谈。
4. 多中继依靠 hbbs 与协议层选择同一节点，不能用普通 TCP 轮询 LB 替代。
5. Git 多镜像和签名配置适合小圈子协作，但 Git 本身不等于 CT；必须另行实现 Merkle 证明、树头签名和见证者 gossip。
