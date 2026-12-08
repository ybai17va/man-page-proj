# Man Page Knowledge Base for Open WebUI

A retrieval-augmented (RAG) knowledge base that makes Unix/CLI **man pages** from
our [Environment Modules](https://modules.readthedocs.io/) tool tree searchable
inside [Open WebUI](https://openwebui.com/), with **source citations** and
**LLM-driven version filtering**.

The LLM decides *when* to answer from a tool's **default** module version (what
`module load <tool>` gives you) versus a **specific** or **all** versions.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Components](#components)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Payload Schema](#payload-schema)
- [Design Decisions](#design-decisions)
- [Open WebUI Configuration](#open-webui-configuration)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)
- [Roadmap](#roadmap)

---

## Overview

Our analytical environment exposes ~100,000 man pages across many tools, each
installed in **multiple versions/variants** via Tcl Environment Modules. Raw
`.1` man files are roff/groff source — unreadable to an LLM and noisy for
embeddings.

This project:

1. **Discovers** every module, its **default** status, and its **man-page
   directory** directly from Environment Modules.
2. **Converts** roff man pages to clean Markdown (`pandoc`, with a `groff`
   fallback).
3. **Embeds** them with **BGE-M3** and stores them in **Qdrant** with rich
   metadata (tool, module, version, variant, `is_default`).
4. Exposes a **`search_man_pages` tool** in Open WebUI that lets the LLM filter
   by tool/version and returns **citable sources**.

---

## Architecture

```text
┌──────────────────────────┐
│  Tcl Environment Modules │  (Modules 4.5.1, /group/tools/.local/Modules)
│  modulecmd, modulefiles  │
└────────────┬─────────────┘
             │ 1) enumerate modules, defaults, MANPATH
             ▼
   ┌───────────────────────┐
   │ build_module_index.py │ ──►  module_index.json
   └───────────┬───────────┘
               │ 2) per-module man dirs
               ▼
   ┌───────────────────────┐        pandoc / groff
   │  ingest_man_pages.py  │ ◄────  roff → Markdown
   │  (BGE-M3 embeddings)  │
   └───────────┬───────────┘
               │ 3) upsert vectors + payload
               ▼
        ┌──────────────┐
        │   Qdrant     │  collection: man_pages (1024-dim, cosine)
        │  vector DB   │  payload-indexed: tool, module, version, is_default…
        └──────┬───────┘
               │ 4) filtered vector search
               ▼
   ┌───────────────────────┐
   │   man_search_tool.py  │  Open WebUI Tool (BGE-M3 query embed)
   │  LLM chooses filters  │
   └───────────┬───────────┘
               │ 5) results + sources
               ▼
        ┌──────────────┐
        │  Open WebUI  │  chat UI · citations · source panel
        └──────────────┘
```

---

## How It Works

1. **Index build** — `build_module_index.py` runs `modulecmd` to list every
   `name/version`, flags the `(default)` one, and resolves each module's man
   directory from the evaluated `prepend-path MANPATH` (falling back to the raw
   modulefile or a `PATH`-derived `share/man`).
2. **Ingestion** — `ingest_man_pages.py` walks each module's man dirs, converts
   roff → Markdown, extracts the canonical **tool name** from the man page's
   `.TH`/`NAME` (which may differ from the module name), embeds each chunk with
   BGE-M3, and upserts to Qdrant with a metadata payload.
3. **Query time** — the LLM calls `search_man_pages(query, tool, module_version,
   include_all_versions)`. The tool's docstring instructs the model to:
   - default to `is_default = true` (the module default),
   - set `module_version` only when a version is named,
   - set `include_all_versions = true` only for cross-version questions.
4. **Answer** — Qdrant returns the best chunks **with `source` paths**; Open
   WebUI renders the answer with citations.

---

## Components

| File | Purpose |
|------|---------|
| `build_module_index.py` | Enumerate modules + defaults, resolve man-page dirs → `module_index.json`. Supports `--dry-run` coverage report. |
| `ingest_man_pages.py` | Convert man pages, embed with BGE-M3, upsert to Qdrant with payload. |
| `man_search_tool.py` | Open WebUI Tool the LLM calls to search with optional tool/version filters. |
| `module_index.json` | Generated index consumed by the ingester. |

---

## Prerequisites

### System tools (on PATH)

- `pandoc` (roff → Markdown)
- `groff` and `col` (fallback renderer)
- Tcl **Environment Modules 4.5.x** (`$MODULESHOME/bin/modulecmd`)

### Python packages

```bash
pip install qdrant-client FlagEmbedding
```

> `FlagEmbedding` pulls in `BAAI/bge-m3` on first run. A GPU speeds up ingestion
> but is not required.

### Services

- **Qdrant** (self-hosted, on-prem).
- **Open WebUI** with vector DB set to Qdrant and embedding model `BAAI/bge-m3`.

### Environment variables

| Variable | Default | Used by |
|----------|---------|---------|
| `MODULESHOME` | `/group/tools/.local/Modules` | index builder |
| `MODULEPATH` | `/group/tools/.local/modulefiles:/group/tools/.local/privilegedmodules` | index builder (fallback) |
| `QDRANT_URL` | `http://localhost:6333` | ingester / tool |
| `QDRANT_COLLECTION` | `man_pages` | ingester / tool |

---

## Installation

```bash
# 1. Clone / copy the scripts into a working directory
cd /path/to/manpage-kb

# 2. Install Python deps (ideally in a venv/conda env)
pip install qdrant-client FlagEmbedding

# 3. Ensure pandoc + groff are available
pandoc --version && groff --version

# 4. Start Qdrant (on-prem)
docker run -d --name qdrant \
  -p 6333:6333 \
  -v "$PWD/qdrant_storage:/qdrant/storage" \
  qdrant/qdrant
```

---

## Usage

### Step 1 — Build the module index (preview first)

```bash
# Coverage report only — writes nothing
python build_module_index.py --dry-run 2>&1 | tee coverage.log

# If coverage looks good, build the index
python build_module_index.py            # -> module_index.json
```

Check `coverage.log` for the **"WITHOUT man path"** count before proceeding.

### Step 2 — Ingest into Qdrant

```bash
export QDRANT_URL=http://localhost:6333
export QDRANT_COLLECTION=man_pages
python ingest_man_pages.py
```

### Step 3 — Wire up Open WebUI

1. **Admin Panel → Settings → Documents**: set vector DB to **Qdrant**,
   embedding model to **`BAAI/bge-m3`**, enable **hybrid search**, **reranking**,
   and **citations**.
2. **Workspace → Tools**: add `man_search_tool.py`.
3. Enable the tool on a **tool-calling-capable** model.

### Step 4 — Ask questions

- *"How do I filter a VCF for indels with bcftools?"* → default version.
- *"What changed in `bcftools norm` between 1.17 and 1.22?"* → cross-version.
- *"Show vcftools 0.1.16 `--hardy` usage."* → specific version.

---

## Payload Schema

Each Qdrant point (one per chunk):

| Field | Type | Example | Purpose |
|-------|------|---------|---------|
| `tool` | keyword | `bcftools` | Canonical command (from man `.TH`/`NAME`). |
| `module` | keyword | `bcftools/1.21-score` | What a user would `module load`. |
| `module_version` | keyword | `1.21-score` | Full version incl. variant. |
| `version_base` | keyword | `1.21` | Numeric base for comparisons. |
| `variant` | keyword | `score` | Variant suffix (`score`, `rhel8.10`, …). |
| `section` | keyword | `1` | Man section. |
| `is_default` | bool | `true` | Matches the module system's `(default)`. |
| `source` | — | `/group/tools/.../bcftools.1` | Citation path. |
| `text` | — | *(chunk body + header)* | Embedded content. |

**Indexed fields:** `tool`, `module`, `module_version`, `variant`, `section`
(keyword) and `is_default` (bool) — enabling fast filtered retrieval.

Each chunk is also prefixed with an **in-text header**
(`Tool: … | Module: … | Version: … | default: …`) so hybrid/BM25 search can
match version keywords even without payload filtering.

---

## Design Decisions

- **Read defaults from Environment Modules, not "latest semver."**
  The default for `bcftools` is `1.21-score` (a *variant*), not `1.22`. The KB's
  `is_default` mirrors exactly what `module load bcftools` yields.
- **Option A: variants are versions of one tool.** A `conflict bcftools` line in
  the modulefile confirms variants are mutually exclusive → treated as versions
  of the same `tool`, discriminated by `variant`/`module_version`.
- **Tool name comes from the man page, not the module.** Module names, install
  dirs, and man-page names can all differ; we keep them as separate fields.
- **BGE-M3 embeddings.** MIT-licensed, hybrid-ready (dense + sparse), 1024-dim —
  ideal for man pages where exact flag/command matches matter.
- **LLM-driven filtering.** Stock Open WebUI can't filter by metadata in the UI,
  so filtering lives in a **tool** whose docstring teaches the model when to
  scope by tool/version. This keeps us close to stock while adding autonomy.
- **One collection, many versions.** Qdrant payload filtering + `is_default`
  keeps everyday search clean while retaining all versions for the rare
  version-specific question.

> ⚠️ **Embedding model consistency:** the model used in `man_search_tool.py`
> **must** match the one used in `ingest_man_pages.py` (`BAAI/bge-m3`, 1024-dim).
> Mismatched models break retrieval.

---

## Open WebUI Configuration

| Setting | Value | Where |
|---------|-------|-------|
| Vector DB | Qdrant (`VECTOR_DB=qdrant`, `QDRANT_URI=…`) | env / Admin |
| Embedding model | `BAAI/bge-m3` | Admin → Settings → Documents |
| Hybrid search | Enabled | Admin → Settings → Documents |
| Reranking | Enabled | Admin → Settings → Documents |
| Citations | Enabled | Admin → Settings → Documents |
| Tool | `search_man_pages` | Workspace → Tools |
| Model | Tool-calling-capable | Workspace → Models |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `modulecmd not found` | `MODULESHOME` wrong | `export MODULESHOME=/group/tools/.local/Modules`. |
| Many "WITHOUT man path" | Tools ship man pages outside `share/man`, or none | Inspect a few; extend `_extract_manpaths` fallbacks. |
| `Permission denied` on a man file | Restricted install dir | Skipped automatically; run ingestion with adequate perms if needed. |
| Empty/garbled Markdown | pandoc couldn't parse roff | `groff` fallback triggers automatically; check `pandoc`/`groff` installed. |
| No results from the tool | Model/dim mismatch or empty collection | Ensure BGE-M3 both sides; verify Qdrant `man_pages` is populated. |
| LLM never filters versions | Weak docstring / non-tool model | Use a tool-calling model; keep the docstring's "ONLY when…" rules intact. |
| Duplicate-looking results | All versions returned | Confirm `is_default` filtering path; check `include_all_versions` isn't forced. |

Verify Qdrant contents:

```bash
curl -s http://localhost:6333/collections/man_pages | python -m json.tool
```

---

## Maintenance

**When tools are added/upgraded or defaults change:**

1. Re-run `python build_module_index.py` to refresh `module_index.json`
   (captures new modules and updated `(default)` markers).
2. Re-run `python ingest_man_pages.py` to embed new/changed pages.
3. Consider a scheduled job (cron/CI) after module-tree updates so the KB stays
   in sync with `module avail`.

> Re-ingestion currently upserts new points. For a clean rebuild, drop and
> recreate the `man_pages` collection before ingesting (see Roadmap for
> incremental sync).

---

## Roadmap

- [ ] `--dry-run` in `ingest_man_pages.py` (report chunk counts per tool without writing).
- [ ] Incremental / idempotent sync (delete-and-replace per module by content hash).
- [ ] Explicit **native sparse vectors** via BGE-M3 for true dense+sparse hybrid in Qdrant.
- [ ] Optional **Pipeline/Function** to expose `tool`/`version` filters at query time in the UI.
- [ ] Additional KBs for **Python** and **R** package docs (same pattern, separate collections/embedding models).

---

## License / Ownership

Internal tooling for the analytical environment. Man-page content retains the
licenses of the respective upstream tools; this repository covers only the
ingestion/search tooling.
