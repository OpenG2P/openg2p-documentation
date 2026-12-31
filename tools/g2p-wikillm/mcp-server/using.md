---
description: How to ask questions, use @, and run workflows
---

# Using OpenG2P in your AI tool

First connect [ChatGPT](connect-chatgpt.md), [Claude](connect-claude.md) or [Cursor](connect-cursor.md).

## Tell the tool to use OpenG2P

| Tool | How |
| --- | --- |
| **ChatGPT** | Type `@`, select **openg2p**, then write your question. The selection applies to that message only, so **select it again for each follow-up question** |
| **Claude, web and Desktop** | Select **+** → **Connectors**, turn **openg2p** on, then ask. Naming it in the question ("using openg2p") makes its use more certain |
| **Claude Code** | Just ask, and name OpenG2P in the question ("using OpenG2P"). There is no `@openg2p` |
| **Cursor (Grok Build)** | Just ask, and name OpenG2P in the question ("using openg2p") |

{% hint style="info" %}
**`@` works differently in each tool.** In ChatGPT, `@openg2p` selects the server. In Claude Code, `@` attaches files and MCP resources. This server has no resources, so `@openg2p` does nothing there.
{% endhint %}

The examples below use ChatGPT's `@openg2p`. In Claude and Cursor, write "using openg2p" instead.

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

## Run a workflow

You don't need a special syntax for workflows. There are three ways to use one:

| Way | Example |
| --- | --- |
| **Name it.** The most reliable way | "@openg2p Use the **tutor** workflow to teach me change requests" |
| **Describe the task.** The AI tool usually picks the matching workflow, but not always | "@openg2p Create a 2-day training programme on deploying the Registry" |
| **Ask what is available** | "@openg2p List your workflows" |

These are the workflows:

| Workflow | Example | Have ready |
| --- | --- | --- |
| `requirements-analysis` | "Analyse the attached requirements against OpenG2P" | The requirements document |
| `customise-registry` | "Plan a registry of health workers" | What the registry holds, and who uses it |
| `design-training-program` | "Design a 2-day training on deployment" | Audience, their skills, group size, lab facilities |
| `tutor` | "Teach me how change requests work" | What you already know |

In Claude Code, naming the workflow works too. If you added the server with `claude mcp add`, each workflow is also a slash command, such as `/mcp__openg2p__tutor`, followed by the topic. With a connector, these commands may have another name or be missing.

A workflow may ask you questions first. You can ask for things that it does not cover. The tool should then tell you which parts go beyond OpenG2P's method or sources.

At the end, the AI tool should add a short note to the chat that names the workflow, says what it did differently from the method, and lists what does not come from OpenG2P sources. This is the AI tool's own account, so it can be incomplete. It then asks once for your feedback.

## Give feedback

The server [records your questions](README.md#access-and-privacy), so that the team can see what users need. Feedback tells us whether the answers were good.

Your feedback goes to the OpenG2P team and is used to [improve the wiki](../feedback.md). From time to time, the AI tool should ask whether an answer was useful: once per topic, and at the end of a workflow. You can also give feedback at any time, in the chat:

> @openg2p That answer is outdated: AWE is now installed once per environment. Please send this as feedback.

> @openg2p The wiki doesn't cover this. Please report it as a gap.

Do not include personal or confidential details.

## Check where an answer came from

Selecting openg2p makes the wiki available to the AI tool. It does not stop the tool from also using the web or its own general knowledge. To find out what it used:

1. **Look for the tool call in the chat.** An answer that used the wiki has at least one call to an openg2p tool, such as `search_wiki`, `get_page` or `get_workflow`. If your AI tool shows its calls, expand one to see what was sent and returned. How calls are shown differs between tools and plans, and changes over time.
2. **Look for a web search.** In ChatGPT, a **Sources** button, or **•••** → **View sources**, lists the web pages that were used.
3. **Ask for the wiki only:**

   > @openg2p Use only the OpenG2P wiki, and don't search the web. Give a link for each point, and say if the wiki doesn't cover it.

4. **Ask the team that runs the server.** The server [logs every call](deployment.md#usage-logs-and-feedback). This is the only certain proof that it was used.

{% hint style="info" %}
* **A link to docs.openg2p.org is not proof.** A web search can find the same page.
* **A tool call does not prove every sentence.** The AI tool may add its own knowledge. The server asks it to mark such parts "Outside the OpenG2P wiki", but cannot enforce this.
{% endhint %}

## Check important answers

AI tools make mistakes, even with good sources. Before acting on an answer about production systems, security or commitments to a client, open the linked source. If there is no link, ask for one. If a link does not open, tell the tool, and ask it to report it.
