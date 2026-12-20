# rustdesk-vibe-audit

> 这是一个 vibe 出来的产物：在 GPT/DeepSeek 辅助下拼出来的 RustDesk 自托管方案，未经长期生产验证。

RustDesk 自建服务端（开源 hbbs/hbbr + lejianwen/rustdesk-api），外加一套透明日志审计：
hbbs 的 ID 绑定与对端映射写入带签名的 Merkle 日志，witness 和 verifier 定时自动验证。

- 使用说明见 [USAGE.md](USAGE.md)
- 设计草案见 [agent.md](agent.md)
- 安全边界见 [boundaries.md](boundaries.md)

镜像在 Docker Hub 的 d549/ 下（rd-hbbs、rd-audit、rd-auth、rd-witness、rd-verifier）。
