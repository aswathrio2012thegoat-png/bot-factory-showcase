# BOT FACTORY

![BOT FACTORY Pro Suite](assets/cover_01_bot_factory_suite.jpg)

**20 Standalone, Security-Hardened Rust Discord Bots** built on `poise 0.7.1` / `serenity 0.12.5` (edition 2021).

> **Commercial Software Showcase** — This repository contains public documentation, automated verification proof screenshots, security architecture, feature matrix, pricing, and legal policies only. **No bot source code is hosted publicly in this repository.**

---

## Why Teams & Agencies Choose BOT FACTORY

- **Single self-contained Rust binary:** Verified `guardian` release build compiles to **16 MB stripped** (`21 MB` unstripped) — zero Node/Python runtime dependencies, designed to host multiple bots cheaply on a single low-cost VPS.
- **Zero external database required:** Crash-safe atomic JSON persistence (`0o600` file permissions) out of the box.
- **Least-privilege by default:** **Zero `ADMINISTRATOR` requirement**; privileged gateway intents (`GUILD_MEMBERS`) are opt-in only.
- **Independently deployable:** Every bot is its own standalone binary and container — zero shared runtime coupling.
- **Hardened for production:** `#![forbid(unsafe_code)]`, locked-down `allowed_mentions`, DNS-pinned SSRF protection, bounded HTTP readers, and non-root `cap_drop: ALL` containers.

---

## Verified Automated Proof (Real Captured Output)

> All **20/20** bots passed `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test` (**66 tests, 0 failed**), and static security checks (**20,338 lines of Rust**). Live Discord gateway screenshots are added per deployment using your own bot token.

| Full 20-Bot Verification | Security Hardening Matrix |
|---|---|
| ![All 20 Bots Verified](assets/proof_01_all_20_bots_verified.png) | ![Security Audit Matrix](assets/proof_02_security_audit_matrix.png) |

| Flagship Automated Test Output | Portfolio Breakdown |
|---|---|
| ![Flagship Test Outputs](assets/proof_03_flagship_test_outputs.png) | ![Portfolio Dashboard](assets/proof_04_portfolio_dashboard.png) |

### Flagship Products

| `helpdesk` (Tickets & CSAT) | `watchtower` (SSRF-Safe Uptime) | `guardian` (Moderation Shield) |
|---|---|---|
| ![Helpdesk](assets/cover_02_helpdesk.jpg) | ![Watchtower](assets/cover_03_watchtower.jpg) | ![Guardian](assets/cover_04_guardian.jpg) |

| `ticketflow` (B2B Approvals) | `welcome` (Starter Onboarding) |
|---|---|
| ![TicketFlow](assets/cover_05_ticketflow.jpg) | ![Welcome](assets/cover_06_welcome_starter.jpg) |

---

## Portfolio (20 Bots)

| # | Bot | Category | Highlights |
|---:|---|---|---|
| 1 | **GUARDIAN** | Moderation & Anti-Spam | Escalating warnings, mod-log channel, human-review anti-spam heuristics, export/delete |
| 2 | **ORACLE** | AI Community Assistant | Server KB RAG with citations + optional OpenAI-compatible LLM, daily budgets |
| 3 | **HELPDESK** | Support Tickets | Private threads, interactive open button, staff claim, Markdown transcripts, 1–5 CSAT |
| 4 | **PULSE** | Community Analytics | Aggregate-only daily counters (zero message content!), trends, opt-out, Markdown/JSON export |
| 5 | **WELCOME** | Member Onboarding | Templates, rules accept button, checklists, live-checked optional autorole |
| 6 | **LEVELUP** | XP & Progression | Opt-in XP, cooldowns, daily anti-farming caps, progress bars, reward roles |
| 7 | **ROLEMASTER** | Role Management | Safe self-role whitelist, button panels, auto-expiring temp roles, live privilege guard |
| 8 | **EVENTIFY** | Events & Scheduling | Timezone-aware parsing, RSVPs + waitlists, dynamic Discord timestamps, reminders |
| 9 | **GIVEAWAY** | Fair Giveaways | `OsRng` draws, role & account-age eligibility, rerolls, FNV-1a audit checksums |
| 10 | **TRANSLATOR** | Multilingual Support | 30 validated languages, MyMemory/LibreTranslate/OpenAI abstraction, TTL cache |
| 11 | **MUSICBOX** | Music Discovery | Public iTunes Search API, lawful Spotify/Apple/YouTube/Bandcamp links, playlists |
| 12 | **STUDYHUB** | Study Rooms | Pomodoro timers, scheduled rooms, completion pings, opt-in streaks |
| 13 | **CODEGUARD** | Developer Tools | Secret-scanned snippet vault, formatter, leak scanner, repo links, issue templates |
| 14 | **RELEASEBOT** | GitHub Releases | REST poller, prerelease filter, changelog truncation, persistent dedup |
| 15 | **FEEDBACK** | Surveys & Polls | Anonymous (zero author IDs) or attributed surveys, polls, formula-safe CSV export |
| 16 | **TICKETFLOW** | Approval Workflows | Multi-step role-gated state machines, separation of duties, immutable audit trail |
| 17 | **WIKIBOT** | Knowledge Base | Slugged articles, tags, ranked search, revision history |
| 18 | **WATCHTOWER** | Uptime Monitoring | DNS-pinned SSRF-safe HTTP probes, latency stats, incident open/recovery alerts |
| 19 | **CREATOR** | Creator Ops | Announcements, scheduled post dispatcher, collab board, campaign progress bars |
| 20 | **NEXUS AI** | Multi-Provider AI | `openai` / `openrouter` / `gemini` / `ollama` / `local-kb`, tool toggles, budgets |

See [PORTFOLIO.md](PORTFOLIO.md) for the full command breakdown and [SECURITY.md](SECURITY.md) for the hardening summary.

---

## Bundles & Licensing

| Package | Includes | Non-Exclusive Source | Agency White-Label |
|---|---|---:|---:|
| **Starter Community Pack** | `welcome`, `rolemaster`, `giveaway`, `levelup`, `musicbox` | `$49` | — |
| **Server Ops & Support Pack** | `guardian`, `helpdesk`, `pulse`, `eventify`, `feedback` | `$79` | — |
| **Dev & SaaS Founder Pack** | `codeguard`, `releasebot`, `watchtower`, `wikibot`, `ticketflow` | `$89` | — |
| **AI & Creator Pro Pack** | `oracle`, `nexus-ai`, `translator`, `creator`, `studyhub` | `$99` | — |
| **Complete 20-Bot Suite** | All 20 standalone bots + hardened Docker/K8s/systemd + CI | **`$199`** | **`$1,499`** |

> Full source downloads include Dockerfiles, GitHub Actions CI (`fmt`, `clippy -D warnings`, `test`, `cargo audit`), automated test suites, and deployment templates. Self-hosted licenses do not include hosting unless separately purchased.

### Purchase / Custom Deployment
- **Direct Licensing & Partnerships:** Email [aswathrio2012thegoat@gmail.com](mailto:aswathrio2012thegoat@gmail.com) *(individual flagship packs, bundles, setup add-ons, or revenue-share partnerships)*
- **Custom Setup / Agency White-Label:** Email [aswathrio2012thegoat@gmail.com](mailto:aswathrio2012thegoat@gmail.com) with your server/studio needs

---

## Legal & Compliance
- [Security Architecture & Hardening](SECURITY.md)
- [Privacy Policy](PRIVACY.md)
- [Terms of Service](TERMS.md)
- [Commercial Licensing Terms](LICENSING.md)

© 2026 BOT FACTORY. All rights reserved.
