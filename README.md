# Prahalad Singh Gaur

Engineer at **SourcingXPress** · Ex-**Morgan Stanley** · Building **Remit Labs**  
Bengaluru, India · [LinkedIn](https://www.linkedin.com/in/prahaladsinghgaur/) · [X](https://x.com/its_me_psg_) · [Remit Labs](https://remitlabs.github.io)

I build distributed backend systems, AI agent security tooling, and verification runners that catch failures before production.

### Selected Work

| Project | What it does | Benchmarks | Links |
| :--- | :--- | :--- | :--- |
| **Remit** | Skill runtime, 64-rule static scanner, Ed25519 revocation feeds, containerized `strace` canary, and MCP router for third-party AI agent skills | `0.22 ms` p50 scan (107 files) · `~15k → ~150` tokens · `0.8 ms` API p50 · `81 MB` RSS · `v0.1.1` on npm (5 beta users, private repo) | [remitlabs.github.io](https://remitlabs.github.io) · [npm](https://www.npmjs.com/package/@remitlabs/cli) |
| **CD-AVC** | Zero-dependency Python verification runner isolating coding-LLM patch loops from held-out tests via transactional snapshots and SHA-256 receipts | `82.0%` vs `58.0%` baseline (`+24.0 pp`, 41/50 tasks on Qwen2.5-7B-Instruct) | [Repo](https://github.com/billasur/cdavc) · [Site](https://cdavc.vercel.app) |
| **CVIAF** | Offline, AST-verified computer vision integrity framework (SIH 26228) with SHA-256/Ed25519 provenance and hash-chain audit logs | `56,627` clean checkpoints (`5.18%–5.23%` held-out FPR) · `1,188` attack variants (`93.7%` substitution TPR at 0.50 dose) · `54` test modules | [Repo](https://github.com/Collectors-AU/CVIAF) · [Dashboard](https://cviaf.vercel.app) |
| **DOOM RL Agent** | Hierarchical recurrent-PPO agent routing across 3 frozen GRU specialists (exploration, keycards, combat) for single-CPU inference | `+4.4%` (`2,080.87` vs `1,993.36` parent on 37-map suite) · `4.3 ms` p99 CPU · `270 MB` RAM · `5.9 MB` package | [Repo](https://github.com/billasur/doom-rl) |
| **pp (macOS Voice Agent)** | Offline Apple Silicon voice computer-use agent on MLX Swift (`Laya 421M`, fork of `savka777/jev-use`) adding deterministic `GrammarPlanner` and `SafetyCritic` veto gate | `100%` (410/410) top-1 logit parity vs Python MPS · `62.4 ms` mean inference · `186` Swift tests | [Repo](https://github.com/billasur/pp) |
| **SPL Bengaluru** | Full-stack event platform & control room for Startup League Bengaluru (official Startup World Cup regional) | Next.js App Router · Supabase RLS/RPC · Upstash rate limiting · atomic Razorpay HMAC payment lock | [Repo](https://github.com/splbengaluru/splbengaluru) · [Live](https://splbengaluru.vercel.app) |

### Background
- **SourcingXPress** (Oct 2026 – Present): Query Builder (`tRPC` + `Typesense`), domain AI agent (`Azure AI Foundry` + `Temporal`), Azure-to-AWS migration audit, public web pages.
- **Morgan Stanley** (Aug 2025 – Aug 2026): Java 17 / Spring Boot Managed File Transfer platform, Apache Kafka ingestion pipelines, Redis caching (`~40%` DB query reduction), Jenkins blue-green CI/CD, Prometheus/Grafana alerting.
- **Logstrike** (Feb 2025 – Mar 2025): Custom Razorpay SDK, CRM FormBuilder, multimodal RAG/vector search.
