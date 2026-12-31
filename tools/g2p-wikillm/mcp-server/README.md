---
description: Ask questions about OpenG2P from ChatGPT, Claude and other AI tools, with answers taken from OpenG2P's own documentation and code
---

# OpenG2P MCP Server

{% hint style="info" %}
**Source:** [github.com/OpenG2P/g2p-wiki](https://github.com/OpenG2P/g2p-wiki)
{% endhint %}

The OpenG2P MCP Server connects AI tools such as ChatGPT and Claude to the OpenG2P knowledge base. Partners keep using the AI tool they already have. The server gives that tool accurate, up-to-date OpenG2P content, with links to the sources.

**MCP** (Model Context Protocol) is an open standard that lets an AI tool call external services. A tool that supports remote MCP servers can connect to this one.

## Why use it

An AI tool on its own answers from its training data, which may be old or wrong about OpenG2P. With the MCP server connected, it can:

* **Search the OpenG2P wiki**, which is built from the documentation, the public GitHub repositories and the website.
* **Link to its sources**, so that you can check an answer.
* **Say when something is not covered**, and report the gap to the OpenG2P team.
* **Follow OpenG2P's own methods** for larger tasks, such as analysing requirements or designing a training programme.

## How it works

```mermaid
flowchart LR
    U["You"] --> AI["AI tool<br/>ChatGPT, Claude, ..."]
    AI -->|"1. sign in"| KC["Keycloak"]
    AI -->|"2. search, read pages,<br/>get a workflow"| MCP["OpenG2P MCP Server"]
    MCP --> W["OpenG2P wiki<br/>pages, sources, workflows"]
    MCP -->|"3. content and links"| AI
    AI -->|"4. answer"| U
```

1. You sign in once with your OpenG2P partner account.
2. When you ask about OpenG2P, the AI tool searches the wiki through the server and reads the relevant pages.
3. The server returns the content with links to the documentation or code.
4. The AI tool writes the answer.

**The server does not write answers.** It holds no AI model that does so, and only provides content. The quality of the wording and reasoning depends on the AI tool and the model you choose. The server uses no AI API, so it has no AI costs. See [Architecture](../architecture.md#ai-costs).

## What it offers

### Tools

The AI tool chooses these by itself. You do not need to name them.

| Tool | What it does |
| --- | --- |
| `search_wiki` | Finds pages by meaning and by keyword, and returns the text of the best match, up to 12,000 characters |
| `get_page` | Reads one wiki page and lists the pages it links to |
| `list_pages` | Lists the pages of one type, for example every repository |
| `grep_wiki` | Finds an exact term, such as a configuration key or an error message |
| `read_source` | Reads the original document or repository file behind a page |
| `list_workflows`, `get_workflow` | Lists the workflows, or gets one to follow |
| `report_gap` | Tells the OpenG2P team that the wiki lacks something |
| `submit_feedback` | Sends feedback on an answer to the OpenG2P team |

### Workflows

A workflow is a method written by the OpenG2P team that the AI tool follows step by step, so that the result is complete and consistent.

| Workflow | Use it to |
| --- | --- |
| `requirements-analysis` | Compare a requirements document with what OpenG2P offers |
| `customise-registry` | Plan and build a new registry, or change an existing one |
| `design-training-program` | Design a training programme with an agenda, labs and assessments |
| `tutor` | Learn an OpenG2P topic through interactive lessons |

## Access and privacy

* **Sign-in is required.** Accounts are created by the team that runs the server.
* **Read only.** The server cannot change your systems or the wiki.
* **Limits.** By default, each user can make 30 calls a minute and 1,000 a day. One question often needs several calls.
* **Your questions are recorded.** With each search, your AI tool also sends your question to the server. The OpenG2P team uses the questions, and any feedback, to improve the content. They are stored with your organisation and a code that stands for you, not your name or email address. Do not put personal or confidential data in questions about OpenG2P.
* The rest of your conversation stays with your AI tool, under that provider's terms.

## Guides

* [Connect ChatGPT](connect-chatgpt.md)
* [Connect Claude](connect-claude.md)
* [Connect Cursor (Grok Build)](connect-cursor.md)
* [Using OpenG2P in your AI tool](using.md)
* [Deployment](deployment.md)
* [G2P WikiLLM](../README.md): how the knowledge base is built and updated
