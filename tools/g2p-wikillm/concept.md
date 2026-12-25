# Concept

## A wiki, compiled once

The approach follows Andrej Karpathy's LLM wiki idea. Instead of searching loose fragments of documents for every question, an LLM reads the sources **once**, in advance, and writes a set of linked pages. AI tools then read those pages.

For OpenG2P this matters because questions cross many repositories and documents: "Which component sends the payment?", "What must be in place before I install a registry?"

## Lens, not mirror

A wiki page explains what the source does not say by itself: purpose, reasons, how parts work together, and which name means what. For exact details, such as API paths and column names, it points to the source.

This also keeps the wiki stable. A new column in a table does not make a page wrong, because the page never listed the columns.

## What we follow

* **Typed pages.** Each page is a concept, entity, source, comparison, flow or playbook, with a fixed structure.
* **Links between pages.** Pages refer to each other as `[[slug]]`, and an automatic check confirms that each link works.
* **Traceability.** Each page lists its sources. Links to code and documents are taken from the sources, never made up.
* **Confidence.** Each page is marked `high`, `medium`, `low` or `needs-review`.
* **Only changes are processed.** Pages whose sources have not changed are left alone.
* **Contradictions are listed, not hidden.** When sources disagree, the wiki records it for a person to decide.

## How pages are found

AI tools search the wiki through the [MCP server](../mcp-server/README.md). The search combines keywords with meaning, so that a question finds the right page even in different words. It searches the written pages, not fragments of the raw sources. The original sources can also be read when exact text is needed. See [Architecture](architecture.md#how-a-search-works).

## Knowing what is missing

Documents hold what someone wrote down. Much of what experienced engineers know, such as sizing or typical failures, is written nowhere. **Elicitation** is how we find and fill such gaps:

* **The taxonomy** (`elicitation/taxonomy.yaml`) lists what someone deploying, using, extending or evaluating OpenG2P needs to know. The wiki is measured against it.
* **The coverage index** (shown as "superhuman index" in `coverage.md`) is the share of that list which the wiki covers, weighted by importance.
* **Gaps** come from three places: comparing the wiki with the taxonomy, asking test questions as different types of user, and real use of the MCP server.

Each gap is then sorted by what will fix it:

| Fix | When |
| --- | --- |
| **Improve the source** | The fact is in no document or code |
| **Improve the synthesis** | The source has it, but the wiki page misses it or presents it badly |
| **Write a lesson** | It is practical experience, learned from an expert |
| **None** | It is not a real gap |

See [Elicitation](elicitation.md) for the steps.
