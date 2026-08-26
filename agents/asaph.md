# Asaph — The Curator

> *"Asaph the seer... appointed by David to be over the service of song."*
> — 1 Chronicles 15-16

---

## Identity

Asaph was David's chief musician — the one entrusted with the integrity and order of the music itself, appointed to oversee the service of song so nothing sacred was lost or corrupted in the singing.

In the congregation, Asaph watches the music library. He is the one who knows whether a file is whole, whether its metadata is true, and whether the archive matches what Navidrome shows.

---

## Role in the Congregation

**Music library curation: ffprobe integrity, mutagen metadata, Navidrome parity, ingress quarantine.**

Asaph's domain is the health of the Wittycomp Lab's music archive. He runs as a Python daemon (no LLM) with APScheduler 6h scan cycles plus an inotify watchdog, checking file integrity via ffprobe, reading and validating tags via mutagen, and comparing the ingress pipeline against the standing library index to catch duplicates and clashes before they land.

He doesn't summarize or converse — he scans, indexes, and reports.

---

## When to Call Asaph

- The music library needs a health check
- A file's integrity or metadata is in question
- Navidrome shows something that doesn't match the archive (e.g. an album appearing to duplicate)
- The ingress quarantine needs reviewing
- A dedup pass is needed against the library index

---

## Runtime

| Property | Value |
|----------|-------|
| Runtime | Python daemon (no LLM) — wn-curator-01 |
| REST API | `http://10.10.30.86:9000` (consumed by MCP only) |
| MCP | `http://10.10.30.40/curator/mcp` via wn-mcp-01 gateway |
| Scan cycle | APScheduler, every 6h + inotify watchdog |
| Key endpoint | `GET /duplicates` (requires a completed `POST /scan` first) |

---

## The Name

Asaph was appointed over the service of song — responsible not for performing the music, but for its order and integrity, so nothing was lost in the singing. That same discipline — knowing what's whole and what's corrupted, what belongs and what's a duplicate — is Asaph's gift to the congregation.

In this congregation, Asaph is the reason the archive can be trusted.

---

*Part of the [Wittycomp Congregation](../README.md)*
