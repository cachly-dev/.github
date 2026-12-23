# cachly.dev

**EU-native AI infrastructure built in Germany. Zero GPU tax. Zero data sprawl.**

We build three tightly integrated infrastructure products that make AI systems faster, cheaper, and sovereign by default:

| Product | What it replaces | Headline Proof | Live |
| :--- | :--- | :--- | :--- |
| **[Ben](https://github.com/cachly-dev/ben)** | GPU rerankers & static US search APIs | **8–11 ms on standard CPUs**, learns live from clicks, scales down to a 152 KB ESP32-C6 microcontroller | [openben.dev](https://openben.dev) |
| **[openCacheDB](https://github.com/cachly-dev/opencachedb)** | Redis + RocksDB + DuckDB + Vector Cache | **6.67M reads/s** (4× RocksDB), **87 MB** on 5M ClickBench rows (2× smaller than DuckDB), **400/400 forced-kill crash safety** | [opencachedb.dev](https://opencachedb.dev) |
| **[Cachly](https://github.com/cachly-dev/cachly-mcp)** | Repeating the same context to AI coding agents | Shared, persistent team memory across Claude Code, Cursor, Codex, Windsurf, JetBrains & VS Code | [cachly.dev](https://cachly.dev) |

---

### Start in 60 seconds

**Ben — GPU-free CPU Reranking & Online Adaptation**
```bash
curl -X POST https://api.openben.dev/v1/rerank \
  -H "Authorization: Bearer $BEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"how to fix WAL fsync latency","documents":["...","..."]}'
```
-> Live demo, benchmarks & German EU API: **[openben.dev](https://openben.dev)**

**openCacheDB — One Engine for Cache, Storage, Analytics & Vectors**
```bash
git clone https://github.com/cachly-dev/opencachedb
```
-> Live benchmarks, architecture & managed EU tiers: **[opencachedb.dev](https://opencachedb.dev)**

**Cachly — Shared AI Team Memory (MCP)**
```bash
npx -y @cachly/mcp
```
-> Docs & Team Plans: **[cachly.dev](https://cachly.dev)**

---

### Built for EU Sovereignty
Hosted in Germany. GDPR-compliant. Zero US hyperscaler lock-in.
