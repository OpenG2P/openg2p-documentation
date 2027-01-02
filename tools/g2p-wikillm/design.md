# Design

## Layers

| Folder | Content | Written by |
| --- | --- | --- |
| `raw/` | Copies of the sources | Ingest scripts. Never edited by hand |
| `wiki/` | The pages | The LLM, through the synthesis scripts. Never edited by hand |
| `workflows/` | Methods that AI tools follow, such as requirements analysis | People |
| `feedback/` | Problems that users ran into, and what would fix them | Scripts, reviewed by people |

All of these are in git. `raw/` is included because the MCP server also serves the original sources.

## Sources

`raw/MANIFEST.yaml` defines what is included.

| Source | What is taken |
| --- | --- |
| **Documentation** (GitBook) | The sections listed under `include_sections`, without archived pages |
| **GitHub repositories** | The public repositories listed under `allow`. Those left out on purpose are under `deny`, and the update warns about any others. Only files that describe the structure: README, changelog, documentation, API specifications, database migrations, Helm charts, Dockerfiles, controllers |
| **Google Drive** | Public documents, spreadsheets, presentations and PDFs that the documentation links to |
| **Website** | A snapshot of [www.openg2p.org](https://www.openg2p.org) |

Private repositories are never included.

## Folders

```
g2p-wiki/
├── CLAUDE.md          # the rules for pages and scripts
├── raw/
│   ├── MANIFEST.yaml  # what to include
│   ├── docs-urls.yaml # live web address of each document
│   ├── gitbook/  repos/  gdrive/  sites/
├── wiki/
│   ├── entities/      # one page per repository
│   ├── concepts/      # topics that span repositories
│   ├── comparisons/   # how related parts differ and fit together
│   ├── sources/       # one page per document
│   ├── flows/         # one process, followed across components
│   ├── index.md       # list of all pages
│   ├── contradictions.md
│   └── research-queue.md
├── workflows/         # methods offered by the MCP server
├── feedback/          # problems found by users
├── tools/             # ingest, synthesis, checks
├── mcp-server/        # MCP server code
├── mcp-content/       # Dockerfile of the wiki content image
└── helm/              # Helm chart of the MCP server
```

## Page types

| Type | About | Main sections |
| --- | --- | --- |
| **Entity** | One repository or service | Purpose, public surface, data model, rationale, dependencies, deployment |
| **Concept** | A topic across repositories, such as approval workflows | Definition, where it appears, variants and decisions |
| **Comparison** | Several related components | How they fit together, distinctions, open questions |
| **Source** | One document | Summary, key claims, terminology, links in the source |
| **Flow** | A request or event across components | Trigger, steps, failure modes |

## Two files that look alike

* **`CLAUDE.md`** contains the **rules**: page types, required sections and naming. The LLM receives it with each page it writes. People edit it, rarely.
* **`wiki/index.md`** is the **list of pages**. Scripts rebuild it, and nobody edits it.

## Links

* A link to code is added only if the documentation gives that link, or if the file was copied from the repository. It then points to the repository's default branch.
* Links to releases and tags are kept exactly as the documentation gives them.
* Links to documents use the live site's own addresses.

**To get a code link into the wiki, put the link in the documentation.**

## Confidence

* **high:** a clear source says so.
* **medium:** the source supports it, with a small inference.
* **low:** a larger inference, or only a brief mention.
* **needs-review:** the sources disagree or are unclear.

## Rules for the LLM

* Do not invent facts that the sources do not support.
* Do not copy source material into pages. Explain it, and link to it.
* Never change `raw/`.
