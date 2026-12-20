# RustDesk 服务端：开源现状与复刻 Pro 功能可行性

调研时间 2026-12-18

## 结论

可行。官方 OSS 的 hbbs / hbbr 已开源（AGPL-3.0），闭源的只是 Pro 那层管理服务与 API；客户端跟 Pro 交互主要走 21114 端口上的 HTTP API，这个协议面已有第三方开源重写（lejianwen/rustdesk-api，MIT）。做法是 OSS 内核 + 自己维护的 API/控制台 + 可信构建，不碰官方闭源二进制。

## 现状

- RustDesk Server OSS：rustdesk/rustdesk-server，含 hbbs（ID/rendezvous）、hbbr（relay）、rustdesk-utils，AGPL-3.0。
- rustdesk-server-pro 仓库只有安装脚本、release 与镜像，二进制闭源；license 绑定 hbbs 所在机器。
- Pro 提供的功能：Web 控制台、API、账号、OIDC/LDAP/2FA、地址簿、日志审计、设备管理、策略同步、访问控制、多中继自动选择、自定义客户端生成器、WebSocket、自建 Web 客户端。
- 客户端多一个 API Server 配置项，指向 21114 上的 API；登录、地址簿、策略都走这个 API。
- OSS 还提供一个 rustdesk-server-demo，单连接的最小实现，适合理解协议。

## 路线

1. 底座：直接用官方 OSS 的 hbbs/hbbr，或 fork 后加小补丁（lejianwen/rustdesk-server 的 forapi 分支加了强制登录、客户端 WebSocket、JWT 校验）。补丁保持小、可审计。
2. API 服务：Go 实现，可基于 lejianwen/rustdesk-api 的 MIT 代码或自行重写，覆盖 /api/login、/api/login-options、地址簿、群组、设备、策略、日志等端点。数据用 sqlite 或 postgres。
3. Web 控制台：用户、设备、分组、访问控制、审计、策略、中继列表。
4. 自定义客户端：客户端开源，离线生成内置 ID/Relay/API/Key 的安装包即可，不必依赖官方生成器。
5. 可信构建：锁 commit、cargo/go vendor、可复现构建、签名、SBOM、校验和；CI 产出二进制并归档对应源码。

## 可以复刻的 Pro 功能

账号登录、地址簿同步、设备与分组管理、标签、访问控制角色、审计日志（连接/文件传输/登录）、2FA、OIDC/LDAP/SMTP、策略同步（安全设置下发）、多中继列表、WebSocket、Web 客户端、自定义客户端生成器、个人 API。

## 做不到或应规避的

- Pro 的 license 激活与计费逻辑：不做，也不去破解。自建实例不需要 license。
- 不能直接复用闭源二进制里的代码或资源；只能按公开协议与客户端行为重写，并保留 clean-room 记录。
- 若某些 Pro 新功能把逻辑放进客户端且只在 Pro 客户端启用，需要核对客户端版本；客户端本身 AGPL，可自行编译打开。

## 许可

- hbbs/hbbr 是 AGPL-3.0：修改后对外提供服务或分发，需公开修改部分源码。
- lejianwen/rustdesk-api 是 MIT：可改可商用，保留版权声明。
- 不发布闭源二进制的逆向产物。

## 下一步

- 确定机器、域名与 TLS 方案。
- 搭 hbbs/hbbr + API + 控制台的最小 docker compose。
- 列第一批自定义需求：强制登录、连接前审批、按组 ACL、审计导出、限制同时会话。

## 来源

- RustDesk Server OSS (https://github.com/rustdesk/rustdesk-server)
- RustDesk Server Pro 文档 (https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/)
- rustdesk-server-pro releases (https://github.com/rustdesk/rustdesk-server-pro/releases)
- rustdesk-server-demo (https://github.com/rustdesk/rustdesk-server-demo)
- lejianwen/rustdesk-api (https://github.com/lejianwen/rustdesk-api)
- lejianwen/rustdesk-server (https://github.com/lejianwen/rustdesk-server)
