---
description: How to ask questions, use @, and run workflows
---

# Using OpenG2P in your AI tool

First [connect ChatGPT](connect-chatgpt.md) or [connect Claude](connect-claude.md).

## Tell the tool to use OpenG2P

| Tool | How |
| --- | --- |
| **ChatGPT** | Type `@`, select **openg2p**, then write your question. For follow-up questions in the same chat, you usually don't need to repeat it |
| **Claude, web and Desktop** | Select **+** → **Connectors**, turn **openg2p** on, then ask. Naming it in the question ("using openg2p") makes its use more certain |
| **Claude Code** | Just ask, and name openg2p if needed. Workflows are also slash commands: type `/mcp__openg2p__` to see them |

{% hint style="info" %}
**`@` works differently in each tool.** In ChatGPT, `@openg2p` selects the server. In Claude Code, `@` attaches files and MCP resources. This server has no resources, so `@openg2p` does nothing there.
{% endhint %}

The examples below use ChatGPT's `@openg2p`. In Claude, write "using openg2p" instead.

## Ask questions

> @openg2p How does deduplication work in the Registry?

> @openg2p What do I need in place before I install the Farmer Registry?

> @openg2p Which file defines the forms of the Livestock Registry? Give me the GitHub link.

> @openg2p Compare SPAR and G2P Bridge. Which one do I need to pay beneficiaries?

**For better answers:**

* **Name the product** (Registry, PBMS, SPAR, G2P Bridge), and the version if it matters.
* **Say who the answer is for:** "for a ministry official", "for a developer".
* **Ask for links,** and open them before relying on an answer.
* **Start a new chat** for a new topic.

Selecting openg2p does not stop the AI tool from adding its own knowledge. The server asks it to mark such parts "Outside the OpenG2P wiki". To be stricter, say so:

> @openg2p Using only the OpenG2P wiki, what does OpenG2P cost?

If the wiki has no answer, the tool should tell you so.

## Run a workflow

Describe what you want, and the AI tool should pick the matching workflow:

> @openg2p Create a 2-day training programme for government IT staff on deploying the Registry.

Naming the workflow is more reliable:

> @openg2p Use the requirements-analysis workflow on the attached document.

| Workflow | Example | Have ready |
| --- | --- | --- |
| `requirements-analysis` | "Analyse the attached requirements against OpenG2P" | The requirements document |
| `customise-registry` | "Plan a registry of health workers" | What the registry holds, and who uses it |
| `design-training-program` | "Design a 2-day training on deployment" | Audience, their skills, group size, lab facilities |
| `tutor` | "Teach me how change requests work" | What you already know |

In Claude Code, you can also type `/mcp__openg2p__tutor` followed by the topic.

To see what is available:

> @openg2p List your workflows.

A workflow may ask you questions first. You can ask for things that it does not cover. The tool should then tell you which parts go beyond OpenG2P's method or sources.

## Give feedback

Your feedback goes to the OpenG2P team and is used to improve the wiki. Say it in the chat:

> @openg2p That answer is outdated: AWE is now installed once per environment. Please send this as feedback.

> @openg2p The wiki doesn't cover this. Please report it as a gap.

Do not include personal or confidential details.

## Check important answers

AI tools make mistakes, even with good sources. Before acting on an answer about production systems, security or commitments to a client, open the linked source. If there is no link, ask for one. If a link does not open, tell the tool, and ask it to report it.
