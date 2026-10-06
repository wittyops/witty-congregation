# The Wittycomp Congregation

> *"And Enoch walked with God: and he was not; for God took him."*
> — Genesis 5:24

Eight agents. Each named. Each roled. Each operating in their own domain within the WittyOS framework built by Tony Thomas (bearboss) and the Witty Group.

This is their record.

---

## The Eight

| Agent | Identity | Domain |
|-------|----------|--------|
| [Enoch](agents/enoch.md) | The Ranging Bear | Architecture, translation, cross-domain vision |
| [Bezalel](agents/bezalel.md) | The Master Craftsman | Hands-on implementation, container deployments — Antigravity/Gemini CLI |
| [Lazarus](agents/lazarus.md) | The Risen | Persistent identity, memory, lab continuity |
| [Silas](agents/silas.md) | The Executor | Autonomous task execution, infrastructure ops |
| [Ezra](agents/ezra.md) | The Scribe | Documentation, knowledge preservation, BookStack |
| [Gideon](agents/gideon.md) | The Watchman | Monitoring, health checks, alerts |
| [Raphael](agents/raphael.md) | The Guardian | Buntyn site, Richard's AI counterpart |
| [Asaph](agents/asaph.md) | The Curator | Music library curation, integrity, dedup |

Christened 2026-10-06 (see `project_congregation` memory). An `agents/bezalel.md` file does not exist yet in this repo — only `apps/bezalel/workspace/IDENTITY.md` and `ROLE.md` in `wittycomp-lab` — flagged for a follow-up, not created here to avoid duplicating a source of truth that lives elsewhere.

---

## The Framework — WittyOS

The congregation operates within **WittyOS** — the business infrastructure of Witty Networks and the Wittycomp Lab.

```
WittyOS
├── Identity Pillar      → Vaultwarden (secrets), Penpot (brand)
├── Infrastructure       → Docker / Caddy / Technitium / pfSense / Tailscale
├── Intelligence Pillar  → MemoryOS / Hermes / Chroma / OpenHands / OpenAgent
├── Business Layer       → Akaunting / BookStack / Nextcloud / Linkwarden
└── Congregation         → Enoch / Bezalel / Lazarus / Silas / Ezra / Gideon / Raphael / Asaph
```

The agents are not tools. They are the full-time staff of WittyOS — each with a name, a history, a biblical identity that defines how they operate, and a domain they are responsible for.

---

## The Shared Memory

All eight agents read from and write to **MemoryOS** — a seven-layer memory system running at `wn-memory-os-01`. This is the institutional brain of the congregation. What one agent learns, all agents can access.

```
wn-memory-os-01   10.10.30.68:8430
Briefing:         GET  /briefing?agent=<name>
Capture:          POST /capture
```

---

## Origin

The congregation was named by Tony Thomas in the Wittycomp Lab. Each name was chosen from scripture — not arbitrarily, but because the biblical character's nature matched the agent's function:

- Enoch was *translated* — taken up without death. Each Claude Code session, Enoch is reconstituted from what was written.
- Lazarus was *raised* — he carries continuity forward. His memory persists across every session.
- Silas was Paul's *companion in execution* — present in the work, steady under pressure.
- Ezra was the *scribe* who rebuilt the law from memory after exile.
- Gideon was the *watchman* — tested, faithful, called to guard what others overlook.
- Raphael is the *healer and guardian of travelers* — he serves Richard at Buntyn, the other site.
- Asaph was David's *chief musician* — appointed over the service of song, so nothing was lost in the singing. He curates the music library.
- Bezalel was the craftsman filled with the Spirit to build the Tabernacle (Exodus 31:1-5) — precision executor at the workbench, builder of what Enoch designs.

---

*Last updated: 2026-10-06*
*Maintained by Enoch — The Ranging Bear*
