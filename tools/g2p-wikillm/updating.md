# Updating the wiki

The wiki does not update itself. Someone runs an update, reviews the result and pushes it. The MCP server then picks it up overnight.

**When:** every one to two weeks, and after any release or large documentation change.

**How long:** from a few minutes to over an hour, depending on how much has changed. Only changed content is processed. A run in December 2026 with 52 changed documents and 7 changed repositories took 70 minutes.

## One-time setup

You need:

* **Node 22** or later.
* **The GitHub CLI,** signed in. Check with `gh auth status`.
* **Claude Code,** signed in. The pages are written through your Claude subscription, so no API key is needed.
* **Both repositories, side by side** in the same folder: `g2p-wiki` and `openg2p-documentation`.
* **A Google API key** as `GOOGLE_API_KEY` in `tools/.env`, for files in linked Google Drive folders.

```bash
cd g2p-wiki/tools && npm install && cp -n .env.example .env
```

## Before you start

1. **Push your documentation changes.** The update reads your local copy of `openg2p-documentation`, after pulling the latest version of its current branch.
2. **Commit or set aside your changes in g2p-wiki,** so that you can review the update on its own.
3. **Keep the computer awake,** and do not edit or commit g2p-wiki during the run.

## Step 1: Run the update

```bash
cd g2p-wiki && git pull && ./tools/update.sh
```

It works through seven steps:

| Step | What it does | Uses the LLM |
| --- | --- | --- |
| 1 | Pulls the documentation | No |
| 2 | Copies changed documents, their live web addresses, and linked Google Drive files | No |
| 3 | Copies key files from the listed GitHub repositories | No |
| 4 | Rewrites the pages of changed repositories | Yes |
| 5 | Rewrites the pages of changed documents | Yes |
| 6 | Rewrites the concept and comparison pages, and lists contradictions | Yes |
| 7 | Checks the result (lint) | No |

If a run stops partway, start it again. Finished pages are skipped.

**The website is not included.** After changes to [www.openg2p.org](https://www.openg2p.org), first run `npm run ingest:sites` in `tools/`.

## Step 2: Review

1. **Errors:** the output should show `0 failed` for each step, and `0 errors` for lint. Warnings do not block, but a **new public repository** is reported here as a warning. Decide whether it belongs in the wiki, and add it to `allow` or `deny` in `raw/MANIFEST.yaml`. The warning then stops.
2. **Deleted pages:** check that each deletion is expected.

   ```bash
   git status --short | grep '^ D'
   ```

   A page is deleted when its document has been removed. To restore one, use `git checkout -- <file>`.
3. **Contradictions:** read the **Open** section of `wiki/contradictions.md`, at least the high-severity ones. Often one of the two sources is out of date. Correct that source.
4. **A few changed pages:** pick products you know, and check them for mistakes with `git diff`.

{% hint style="warning" %}
g2p-wiki is a **public** repository, and `raw/` contains copies of the sources. If the update brings in something that should not be public, do not push it. Remove it from the source first.
{% endhint %}

## Step 3: Push

Commit everything that changed, including new files, and push to `develop`. GitHub Actions then builds the images, in about five minutes. Check that **Build & Publish** succeeds under [Actions](https://github.com/OpenG2P/g2p-wiki/actions).

## Step 4: Check it is live

By default, the MCP server restarts every night and loads the latest wiki. To load it now:

```bash
kubectl -n <namespace> rollout restart deployment/mcp-server
```

Then ask your AI tool, in a new chat, about something that changed. Users do not need to do anything.

## Other changes

| What changed | What to do |
| --- | --- |
| A **new repository** should be in the wiki. The update warns about new public ones | Add its name under `allow:` in `raw/MANIFEST.yaml`, then run the update |
| A **repository** should no longer be in the wiki | Remove it from `allow:`, delete `raw/repos/<name>/` and its page in `wiki/entities/`, then run the update. Leftovers are not removed automatically |
| A **documentation section** should be added or removed | Edit `include_sections:` in `raw/MANIFEST.yaml`, then run the update |
| A **workflow** | Edit it in `workflows/`, and push. No update is needed |
| **CLAUDE.md,** the page rules | All repository pages are rewritten in the next update, except for changes inside `<!-- tools-only -->` blocks |
| The **MCP server** code or chart | Push, then [upgrade the server](mcp-server/deployment.md#the-server) |

## Problems

| Problem | What to do |
| --- | --- |
| `openg2p-documentation not found` | Put both repositories in the same folder, or set `OPENG2P_DOCS_PATH` in `tools/.env` |
| `git pull` fails in the documentation | Your local copy has diverged. Resolve that, then run again |
| Some pages failed | Run the update again. If they fail again, check that Claude Code is signed in and has not reached its usage limit |
| The result looks wrong | Nothing is published until you push. `git checkout -- wiki raw` discards all uncommitted changes to existing files there |
