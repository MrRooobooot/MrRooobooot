I build and operate production web systems — React/TypeScript front-ends, Node and Python back-ends, deployment and operations. What I publish is checked against real execution — tests, CI, live deployments — with notes on what is verified, what is historical, and what is still unproven. Preferred defaults when nothing else dictates: TypeScript on Node, SQLite or Postgres, dependency-light tooling — and as few moving parts as possible.

[![Janebi Arena home page (Persian, RTL)](assets/janebi-arena.jpg)](https://janebiarena.ir)

## Featured Projects

- **[Janebi Arena](https://janebiarena.ir)** — production full-stack e-commerce for a Persian/RTL store (React 19 + Express 5 + Drizzle over SQLite). Gateway-failover payments, anti-overselling inventory transactions, zero-gap blue/green releases, restore-tested backups; 2,700+ unit/API tests and 300+ browser tests. The code is private and available for review on request.
- **[quant-research-lab](https://github.com/MrRooobooot/quant-research-lab)** — falsification-first research: fee-wall analysis, walk-forward ML that failed to beat costs, out-of-sample replays, and a documented correction chain of its own findings. The negative result is the deliverable; paper trading only.
- **[shimi-app](https://github.com/MrRooobooot/shimi-app)** — Telegram Mini Apps plus a Cloudflare Worker running a channel bot's webhook: quiz and planner pages, PDF study assets, KV-backed class bookings; pages served from GitHub Pages.

## How I Work

- **Verification over claims** — projects ship with their own evidence: a local gate (typecheck, tests, build, live probes), assert-based self-checks, or a purpose-built test framework.
- **Production-minded** — hash-sealed release identity, restore-tested backups, health monitors that alert instead of failing silently.
- **Failures stay documented** — rejected strategies and corrected numbers remain in the record instead of being quietly tuned away.

## AI-Assisted Engineering

AI agents are part of my development toolchain — implementation, debugging, test scaffolding, and documentation — under human-directed architecture and review. Shipped systems are validated by tests and real-world behavior.

## Current Focus

- Operating and hardening the live JanebiArena deployment — payments, backups, monitoring.
- Extending the falsification-driven methodology in quant-research-lab.
- Building small, verifiable automation tools.
