# Scripts

Reference for the commands in the `tools/` folder of [g2p-wiki](https://github.com/OpenG2P/g2p-wiki). For the regular update, see [Updating the wiki](updating.md), which also covers setup.

Run the commands in `tools/`.

## Everything at once

| Command | What it does |
| --- | --- |
| `./update.sh` | The full update: documentation, repositories, pages and checks |

## Ingest: copy the sources

These do not use the LLM.

| Command | What it does |
| --- | --- |
| `npm run ingest:gitbook` | Copies the documentation from your local clone, and refreshes the live web addresses |
| `npm run ingest:docs-urls` | Refreshes only the live web addresses |
| `npm run ingest:gdrive` | Copies the Google Drive files that the documentation links to. Unchanged files are skipped |
| `npm run ingest:repos` | Copies the key files of each listed GitHub repository |
| `npm run ingest:sites` | Copies the website. **Not part of `update.sh`** |
| `npm run mirror:playbooks` | Copies playbooks into the wiki, word for word |
| `npm run discover:gdrive` | Lists the linked Google Drive files, without copying them |

## Synthesise: write the pages

These use the LLM, through Claude Code. Pages whose input has not changed are skipped.

| Command | What it does |
| --- | --- |
| `npm run synthesise:entities` | One page per repository |
| `npm run synthesise:sources` | One page per document. Removes pages whose document is gone |
| `npm run synthesise:cross` | Concept and comparison pages, and the list of contradictions |

## Check and maintain

These do not use the LLM.

| Command | What it does |
| --- | --- |
| `npm run lint` | Checks page structure, links between pages, sources and the index |
| `npm run link:pages` | Adds the links to code and documents. Runs by itself after each synthesis step |
| `npm run index` | Rebuilds `wiki/index.md` |
| `npm run usage` | Shows the LLM usage of recent runs, and what they would cost on the paid API |
| `npm run typecheck` | Checks the scripts' own code |

## Gaps

See [Elicitation](elicitation.md).

| Command | What it does | Uses the LLM |
| --- | --- | --- |
| `npm run elicit:scan` | Measures how much of the taxonomy the wiki covers | No |
| `npm run elicit:guide` | Writes interview questions for the largest gaps | Only with `--sharpen` |
| `npm run elicit:synthesise` | Turns a completed interview into a draft lesson | Yes |
| `npm run elicit:persona-generate` | Writes test questions for one type of user | Yes |
| `npm run export:gaps` | Turns the MCP server's logs into gap records | No |
| `npm run elicit:triage` | Collects all gaps and sorts them by what will fix them | Yes, unless `--no-llm` |

## Settings

Set these in `tools/.env`, or before a command. All are optional.

| Setting | Default | Meaning |
| --- | --- | --- |
| `OPENG2P_DOCS_PATH` | `../openg2p-documentation` | Where the documentation clone is |
| `GOOGLE_API_KEY` | none | Needed to list the files in Google Drive folders |
| `CLAUDE_MODEL` | `claude-sonnet-4-6` | Model that writes the pages |
| `CLAUDE_TIMEOUT_MS` | 30 minutes | Limit for one LLM call |
| `SYNTH_CONCURRENCY` | 4 | Documents processed at the same time |
| `ENTITY_CONCURRENCY` | 3 | Repositories processed at the same time |
| `ENTITY_FORCE=1` | off | Rewrites all repository pages |
| `SYNTHESISE_INCLUDE_PREFIX` | none | Limits `synthesise:sources` to one part of `raw/` |
| `GITBOOK_INCLUDE_SECTIONS` | none | Replaces `include_sections` for one run |

## Building from nothing

This is rarely needed, and takes many hours. Keep `raw/MANIFEST.yaml`, `wiki/overview.md`, `wiki/research-queue.md`, `wiki/playbooks/`, `wiki/flows/` and `elicitation/`, because scripts do not recreate them.

```bash
npm run ingest:gitbook && npm run ingest:gdrive && npm run ingest:repos && npm run ingest:sites
```

```bash
npm run synthesise:entities && npm run synthesise:sources && npm run synthesise:cross && npm run lint
```
