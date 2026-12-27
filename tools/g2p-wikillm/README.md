---
noRobotsIndex: true
---

# G2P WikiLLM

The OpenG2P knowledge base for AI tools: a set of linked markdown pages, written by an LLM from OpenG2P's documentation, code and website, and checked automatically.

Partners use it through the [OpenG2P MCP Server](mcp-server/), from ChatGPT, Claude and other AI tools. The [G2P Advisor](../g2p-advisor/) web app also reads it; that app is not being developed at present.

These pages are for the team that maintains the wiki. The repository is [github.com/OpenG2P/g2p-wiki](https://github.com/OpenG2P/g2p-wiki).

## How it fits together

```mermaid
flowchart LR
    subgraph src["Sources"]
        G["Documentation<br/>(GitBook)"]
        R["GitHub repositories"]
        DR["Linked Google Drive files"]
        S["Website"]
    end
    src -->|"ingest"| RAW["raw/<br/>exact copies"]
    RAW -->|"synthesise (LLM)"| W["wiki/<br/>linked pages"]
    W -->|"lint, review, push"| IMG["Wiki content image"]
    IMG --> MCP["MCP server"]
    MCP --> AI["ChatGPT, Claude, ..."]
    AI -.->|"gaps and feedback"| G
```

## Why not give the AI tool the documentation directly

The answer to a real question is often spread over several documents and repositories. The wiki brings it together once, in advance, and links every page to its sources. AI tools then find it with fewer steps, and their answers can be checked.

## Pages

* [Updating the wiki](updating.md): **the regular task**, step by step.
* [Improving the wiki from feedback](feedback.md): what happens to users' feedback, step by step.
* [Concept](concept.md): the ideas behind the wiki.
* [Architecture](architecture.md): how search works, and where AI is used.
* [Design](design.md): sources, folders, page types and rules.
* [Scripts](scripts.md): every command and setting.
* [Elicitation](elicitation.md): finding and filling knowledge gaps.
* [Roadmap](roadmap.md): what is still to be done.

For the server itself, see [MCP Server](mcp-server/) and its [Deployment](mcp-server/deployment.md).

## Editing rules

* **Do not edit `raw/` or `wiki/` by hand.** Updates overwrite them.
* **To correct a fact, correct its source:** the documentation, or the repository's README. The next update carries it into the wiki.
* If a wrong statement cannot wait, fix the wiki page **and** its source.
* `workflows/`, `elicitation/taxonomy.yaml` and `raw/MANIFEST.yaml` are written by hand.
