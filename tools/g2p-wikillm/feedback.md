# Improving the wiki from feedback

How the questions and feedback of [MCP server](mcp-server/README.md) users become a better wiki.

**Nothing in the wiki changes by itself.** The server records questions and feedback. A person reviews it about once a month, and corrects the source of each problem. The next wiki update then carries the correction to all users.

```mermaid
flowchart TB
    U["Users in ChatGPT,<br/>Claude, ..."] -->|"1. questions, feedback,<br/>gaps, searches"| L[("Log files on<br/>the MCP server")]
    L -->|"2. copy"| G["Questions by topic,<br/>list of problems"]
    G -->|"3. review and sort"| R["Report"]
    R -->|"4. fix the cause"| D["Documentation, code,<br/>wiki rules or server"]
    D -->|"5. update the wiki"| W["Better answers"]
    W --> U
```

## What is collected

| What | How it reaches us | Files in `/data` on the server |
| --- | --- | --- |
| **Questions** | The AI tool passes on the user's question with each search or workflow request | `mcp-calls*.jsonl` |
| **Feedback** | A user says that an answer was wrong, incomplete or helpful. The AI tool also asks for feedback from time to time, and can report a wrong link or outdated page itself | `mcp-feedback*.jsonl` |
| **Gaps** | The AI tool finds that the wiki lacks something that other users would need too | `mcp-gaps*.jsonl` |
| **Searches** | Recorded automatically. Weak results, and repeated attempts at the same search, are signs of a problem | `mcp-calls*.jsonl` |

Limits of the recorded questions:

* The server never sees the chat itself. It gets the question from the AI tool, which may reword it or leave it out.
* If the AI tool answers without using the server, nothing is recorded.
* A code stands for each user, so that one person's questions can be grouped. The files contain no names or email addresses of users, unless someone types them into a question. Email addresses, phone numbers and long ID numbers are removed from the questions.

These are plain files, not a database. **Nobody is notified when feedback arrives,** so someone must look regularly.

## Step 1: Copy the files

You need access to the cluster with `kubectl`. Run these commands in the **root folder of your local g2p-wiki repository**.

Set the namespace of the MCP server:

```bash
NS='<namespace>'
```

Copy the files, in the same terminal:

```bash
mkdir -p mcp-server/data && for f in calls gaps feedback; do kubectl -n "$NS" exec deploy/mcp-server -c mcp-server -- sh -c "cat /data/mcp-$f*.jsonl 2>/dev/null || true" > "mcp-server/data/mcp-$f.jsonl"; done
```

This replaces earlier copies on your computer. The files on the server stay as they are.

## Step 2: See what users ask

Run the commands in this step and the next two in the **`tools/` folder**:

```bash
cd tools
```

```bash
npm run feedback:questions
```

Claude groups the questions by topic, using your Claude subscription. Read the result in `mcp-server/data/questions-report.md`. It shows:

* **Topics,** with the number of questions and users. Check that the documentation covers the most common ones well.
* **Questions with weak results.** The wiki probably lacks these, or uses other words for them.

To see only recent questions, give a date: `npm run feedback:questions -- --since 2027-01-01`.

{% hint style="warning" %}
**Keep this report private.** It contains users' questions, and is never committed.
{% endhint %}

## Step 3: Make the list of problems

Look at the list first. This writes nothing:

```bash
npm run feedback:collect -- --dry
```

{% hint style="warning" %}
**Check it for confidential details.** The command removes email addresses, phone numbers and long ID numbers, but **not names of people or organisations**. The report in the next step is part of a public repository. Remove such details from your copies of the files in `mcp-server/data/` before you go on. That folder is never committed.
{% endhint %}

Then write it:

```bash
npm run feedback:collect
```

The list contains negative feedback, comments, gaps and weak searches. Positive feedback is only counted. Problems with the server itself, such as wrong links, go into a separate file, `mcp-server/data/mcp-tooling-issues.md`.

## Step 4: Sort the problems

```bash
npm run feedback:sort
```

Claude suggests what will fix each problem, using your Claude subscription. Read the result in `feedback/gap-report.md`.

**These are suggestions.** To change one, edit its `sink` in `feedback/gap-records.json`. Your decision is kept in later runs.

## Step 5: Fix the cause

| Suggested fix | What it means | What to do |
| --- | --- | --- |
| `source-fix` | The fact is written nowhere, or the source is wrong | Correct or extend the **documentation**, or the repository's README. Create a Jira task if it is more than a small change |
| `synthesis-fix` | The source is right, but the wiki page misses it or explains it badly | Improve the page rules in `CLAUDE.md`. Often, a clearer source has the same effect |
| `ask-expert` | Practical experience that only an expert knows | Ask the expert, and add the answer to the **documentation** |
| `not-a-gap` | A false alarm, or something that OpenG2P does not do | Nothing |
| Listed in `mcp-tooling-issues.md` | A fault in the MCP server | Correct the server code in `mcp-server/` |

If a page exists but the search did not find it, use the words that users use in the documentation page, especially in its title and first paragraphs.

**Do not correct the wiki page itself.** The next update would overwrite it.

## Step 6: Publish and check

1. Push the documentation changes.
2. [Update the wiki](updating.md), and push it.
3. After the server has restarted, ask the original question again in a new chat.
4. If the answer is now right, set the problem's `status` to `resolved` in `gap-records.json`. It then disappears from the report the next time you run Step 4.
5. Commit the `feedback/` folder.

## Example

1. A user writes: "That's outdated. AWE is now installed once per environment."
2. The AI tool sends it as feedback, with the question and a summary of the answer.
3. In the monthly review, it is sorted as `source-fix`: the README of the `awe` repository still describes the old way.
4. A developer corrects the README.
5. The next wiki update rewrites the AWE page, and all users get the right answer.
