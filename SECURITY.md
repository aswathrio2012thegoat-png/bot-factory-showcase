# Security Architecture & Hardening Summary

BOT FACTORY enforces defense-in-depth engineering across all 20 standalone Rust bots (`poise 0.7.1` / `serenity 0.12.5`):

| Threat Class | Control Applied | Scope |
|---|---|---|
| Memory safety / unsafe code | `#![forbid(unsafe_code)]` | All 20 crates (`lib.rs` & `main.rs`) |
| Mention injection (`@everyone` / `@here` / role bombs) | `allowed_mentions: Some(CreateAllowedMentions::new())` globally | All 20 bots |
| Bot-to-bot amplification loops | Central `command_check` rejecting bot accounts | All 20 bots |
| Button spam / HTTP 429 DoS | Per-user 3s cooldown gate with bounded map pruning | Interactive button bots |
| Token & internal error leakage | Redacted `Debug` on every config; sanitized error replies | All 20 bots |
| Storage races & local snooping | Unique atomic temp files, Unix `0o700` dir / `0o600` file, 50 MiB load cap | All 20 bots |
| SSRF & DNS rebinding | `url::Url` validation, blocks decimal/hex/IPv4-mapped IPv6/RFC1918/metadata/CGNAT; live DNS resolution pinned with `resolve_to_addrs` + `Policy::none()` redirects | `watchtower` |
| Upstream OOM & redirect secret leak | Streaming 2 MiB body cap + `redirect(Policy::none())` | All HTTP-calling bots |
| Plaintext API key transport | Enforces `https://` for remote endpoints (`localhost` exempted) | AI & translation bots |
| Prompt-injection secret echo | Strips tokens/API keys from LLM outputs + 1,900-char cap | `oracle`, `nexus-ai` |
| TOCTOU role privilege escalation | Live `get_guild_roles()` permission re-check at grant/toggle time | `rolemaster`, `welcome` |
| CSV formula injection | Prefixes leading `=`, `+`, `-`, `@`, `\t`, `\r` with `'` | `feedback` |
| Workflow self-approval | Separation of duties blocking requester self-approval | `ticketflow` |
| Secret leakage in pasted code | Expanded leak detector (Discord/AWS/GitHub/GitLab/Anthropic/OpenAI/Stripe/PEM/JWT) | `codeguard` |
| Container & host escape | Non-root UID 10001, `read_only`, `cap_drop: ALL`, `pids_limit: 64`, `noexec` `/tmp`, Kubernetes `seccompProfile: RuntimeDefault`, systemd `MemoryDenyWriteExecute=true` + syscall filters | All deployment templates |
| Dependency vulnerabilities | Automated GitHub Actions `cargo audit` workflow | All 20 bots |

## Responsible Disclosure
No software can guarantee zero risk under compromised host environments or leaked bot tokens. To report a security concern, contact the repository owner privately before public disclosure.
