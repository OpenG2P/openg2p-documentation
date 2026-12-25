# Architecture

How the wiki and the [MCP server](../mcp-server/README.md) work together, and where AI is used.

## Where AI is used

Three AI models play a part, each at a different stage. **The MCP server runs only the small search model.**

```mermaid
flowchart TB
    subgraph A["1. Updating the wiki: now and then, by the OpenG2P team"]
        direction LR
        S["Documentation,<br/>code, website"] --> C(["Claude<br/>writes the pages"]) --> W["Wiki pages"]
    end
    subgraph B["2. Searching: for every question, on the MCP server"]
        direction LR
        Q["Search text"] --> E(["Small search model<br/>finds pages by meaning"]) --> P["Matching pages<br/>and links"]
    end
    subgraph D["3. Answering: in the user's AI tool"]
        direction LR
        U["Question and<br/>matching pages"] --> G(["ChatGPT or Claude<br/>writes the answer"]) --> R["Answer"]
    end
    A --> B --> D
```

| | 1. Updating | 2. Searching | 3. Answering |
| --- | --- | --- | --- |
| **Model** | Claude Sonnet, through Claude Code | `bge-small-en-v1.5`, free and open source | The user's choice |
| **Runs** | At Anthropic | Inside the MCP server | At the AI tool's provider |
| **When** | When someone [updates the wiki](updating.md) | At each search | At each question |
| **Writes text** | Yes, the wiki pages | **No.** It only compares texts | Yes, the answer |

## AI costs

**The MCP server uses no AI API and has no AI costs,** however many people use it. It needs no AI API key. Its search model is free and runs inside the server.

## How a search works

Each search runs in two ways at once, and the results are combined.

```mermaid
flowchart LR
    Q["Where do I see<br/>who changed<br/>a record?"] --> K["Keyword search<br/>which pages use these words?"]
    Q --> M(["Search model<br/>turns the question into numbers"])
    M --> N["Meaning search<br/>which pages have similar numbers?"]
    I[("Search index<br/>numbers for every page")] --> N
    K --> F["Combine<br/>the two rankings"]
    N --> F
    F --> T["Best page in full,<br/>and a list of others"]
```

* **Keyword search** suits exact names, such as `SPAR` or a configuration key.
* **Meaning search** suits questions in everyday words. The model turns a text into a list of 384 numbers that represents its meaning. Texts with a similar meaning get similar numbers, even if they share no words.
* **Combining** favours pages that rank high in both.

**A real example,** from December 2026: *"Where do I see who changed a record?"*

| Place | Keywords only | Both together |
| --- | --- | --- |
| 1 | SPAR | **Version History** |
| 2 | Master Data Service Admin Guide | **Audit-ability and Trace-ability** |
| 3 | Version History | Geography and Boundary Changes |

With keywords alone, common words such as "record" lead to the wrong pages. With meaning added, the two right pages come first.

## How the search index is made

The numbers for every page are calculated in advance, so a search only has to process the question.

```mermaid
flowchart LR
    W["Wiki pages"] --> M1(["Search model"]) --> I[("Search index")]
    I --> C["Wiki content image"]
    W --> C
    C -->|"copied at each restart"| S["MCP server"]
    M2(["Same search model"]) -->|"built into the server image"| S
```

GitHub Actions rebuilds the index with each wiki content image. It always matches the wiki, and nobody has to run anything. The index and the questions must use the **same** model, because numbers from different models cannot be compared.

## Technical details

| | |
| --- | --- |
| **Search model** | [`BAAI/bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5), MIT licence, about 32 MB in the compact version used |
| **Runs on** | The server's processor. No graphics card, and no internet access |
| **Keyword search** | BM25, with extra weight for words in the title |
| **Combining** | Reciprocal rank fusion |
| **Index** | One entry per page, about 740 pages and 6 MB. Kept in memory, so no vector database is needed |
| **Speed** | About 10 milliseconds per search, measured on a laptop. The first search after a restart takes longer |
| **If the model or index is missing** | Search continues with keywords only |

## Limits

* **English only.** The model was trained on English. Many AI tools translate the question before they search, but this is not certain.
* **The start of a page counts most.** Meaning search uses the title and about the first 2,000 characters. Keyword search covers the whole page.
* **Everyday words do not always find the right page.** For example, "find the same person registered twice" does not lead to the Deduplication page, but "deduplication" does. AI tools often search again with other words. Using OpenG2P's own terms helps.
* **Raw sources are not searched by meaning.** They can be searched for exact text, and read.
