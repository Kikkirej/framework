# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A personal knowledge base and Enterprise Architecture reference by Fabian Lemke, published at https://kikkirej.github.io/framework. All content is Markdown; there is no application code, test suite, or compiled language.

## Commands

**Install dependencies (Python required):**
```bash
pip install mkdocs-material mkdocs-mermaid2-plugin
```

**Serve locally with live reload:**
```bash
mkdocs serve
```

**Build static site:**
```bash
mkdocs build
```

**Deploy to GitHub Pages (CI handles this automatically on push to `main`):**
```bash
mkdocs gh-deploy --force
```

## Content Structure

All content lives under `docs/`:

- `docs/Architecture/ISAQB-CPSA/` — 10-chapter series on the iSAQB CPSA curriculum
- `docs/Architecture/Content-Framework/` — TOGAF-inspired document templates (Architecture Vision, Contract, Principles, Building Blocks, etc.)
- `docs/saas-ops/` — SaaS Operations topics (authentication, communication)
- `docs/security/` — Security topics, starting with post-quantum cryptography (`post-quantum/`: motivation, inventory, algorithms, OpenSSL, Java, other languages, reverse proxies and databases, cloud/Kubernetes, VPN, SSH, signing)
- `docs/source-control/monorepo/` — Monorepos, synthetic monorepos and the lightweight workspace for AI coding
- `docs/technologies/Workflow-Engines/` — Workflow engine index and technology comparisons

There is no `nav:` key in `mkdocs.yml`; navigation is generated from the folder structure under `docs/`.

## Authoring Conventions

**Mermaid diagrams** — use fenced code blocks with the `mermaid` language tag:
````
```mermaid
graph TD
  A --> B
```
````

**Callout blocks** (via `admonition` extension):
```
!!! note
    Text here.

!!! warning
    Text here.
```

**License:** Content is CC BY-SA 4.0.
