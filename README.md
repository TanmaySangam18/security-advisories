# CrossAgent Engram — Security Advisories

Security advisories published by [CrossAgent](https://crossagentsi.vercel.app) for novel attack classes identified during development of Engram, the behavioral firewall for AI agents.

Each advisory names a previously unnamed attack pattern, documents detection criteria, and maps to the CrossAgent endpoint that catches it.

## Advisories

| ID | Title | Severity | Published |
|----|-------|----------|-----------|
| [ENGRAM-2026-001](ENGRAM-2026-001.md) | Cross-Session Many-Shot Context Accumulation | HIGH (CVSS 7.5) | 2026-12-01 |

## About

Engram sits inside your AI agent's memory loop. It detects prompt injection, context poisoning, and behavioral drift before your users do. These advisories document attack classes that existing tools miss — most of which involve cross-session accumulation patterns that look clean in any single session.

- Scanner: free, no account — `POST /memory/scan`
- SDK: `npm install @tanmaysangam018/crossagent`
- Docs: [crossagentsi.vercel.app/docs](https://crossagentsi.vercel.app/docs)
