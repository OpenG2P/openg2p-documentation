# Elicitation

How to find what the wiki lacks, and fill it. For the ideas, see [Concept](concept.md#knowing-what-is-missing). For the regular update, see [Updating the wiki](updating.md).

Run the commands in the `tools/` folder of [g2p-wiki](https://github.com/OpenG2P/g2p-wiki). Those marked **LLM** use Claude Code.

There are three ways to find gaps:

| Way | Finds |
| --- | --- |
| [Gaps from real use](#gaps-from-real-use) | What users asked and did not get. **Start here** |
| [Coverage scan and interviews](#coverage-scan-and-interviews) | Topics that the wiki does not cover, filled by asking experts |
| [Test questions](#test-questions) | Questions that get a poor answer even though a page exists |

## Gaps from real use

The MCP server logs weak searches, reported gaps and feedback.

1. Copy the logs from the cluster:

   ```bash
   mkdir -p ../mcp-server/data && for f in calls gaps feedback; do kubectl -n <namespace> exec deploy/mcp-server -c mcp-server -- sh -c "cat /data/mcp-$f.jsonl 2>/dev/null || true" > ../mcp-server/data/mcp-$f.jsonl; done
   ```

2. Preview the gaps, without writing anything:

   ```bash
   npm run export:gaps -- --dry
   ```

3. Write them:

   ```bash
   npm run export:gaps
   ```

4. [Sort them](#sort-the-gaps).

{% hint style="warning" %}
The logs can contain confidential details from users. The export removes email addresses, phone numbers and long ID numbers, but not names of people or organisations. **Review the preview before you go on,** because the sorted list is committed to a public repository. `mcp-server/data/` itself is never committed.
{% endhint %}

Problems with the server itself, such as a wrong link, are written separately to `mcp-server/data/mcp-tooling-issues.md`.

## Sort the gaps

**LLM**

```bash
npm run elicit:triage
```

This collects the gaps from all three ways, and decides what will fix each one: the source, the synthesis, a lesson, or nothing. Results are in `elicitation/gaps/`:

* `gap-report.md`: the report to read. It proposes documentation tasks, which a person then creates in Jira.
* `gap-records.json`: all gaps. You can correct a decision here, and later runs keep it.

Add `-- --no-llm` to collect the gaps without sorting them.

## Coverage scan and interviews

This suits practical knowledge that is written nowhere.

1. **Measure.** This compares the wiki with `elicitation/taxonomy.yaml`, and writes `coverage.md` and `gap-ledger.md` in `elicitation/gaps/`:

   ```bash
   npm run elicit:scan
   ```

2. **Write the questions** for the 15 largest gaps (**LLM**, because of `--sharpen`). Use `--area <area>` or a gap's ID to choose others:

   ```bash
   npm run elicit:guide -- --top 15 --sharpen
   ```

   {% hint style="warning" %}
   This overwrites existing interview files for the same gaps, **including any answers**.
   {% endhint %}

3. **Ask an expert** to fill in the file in `elicitation/interviews/`, on the `_Answer:_` lines. Part answers are fine. Real files, such as a runbook with secrets removed, are more useful than memory.

4. **Turn the answers into a draft lesson** (**LLM**):

   ```bash
   npm run elicit:synthesise -- <file>.md
   ```

5. **Review the draft** in `lessons/proposed/`. If it is correct and contains nothing confidential, move it to `lessons/`.

6. **Measure again** with `npm run elicit:scan`.

{% hint style="info" %}
The MCP server does not serve `lessons/` yet. To make an answer available to users now, add it to the documentation.
{% endhint %}

## Test questions

An AI plays a type of user, asks questions, and a second AI judges the answers.

| Persona | Who |
| --- | --- |
| `evaluator` | A decision-maker considering OpenG2P |
| `developer` | A developer building on OpenG2P |
| `implementer` | An engineer deploying it |
| `operator` | An administrator using a running system |

1. **Write the questions** (**LLM**). Review them, then keep them fixed, so that results can be compared over time:

   ```bash
   npm run elicit:persona-generate -- operator
   ```

2. **Run them** with `npm run persona -- operator`, in the [G2P Advisor](../g2p-advisor/gap-feedback-loop.md) repository. This tests the Advisor's answers, not those of ChatGPT or Claude, and uses the Advisor's paid API key.

3. [Sort the gaps](#sort-the-gaps).
