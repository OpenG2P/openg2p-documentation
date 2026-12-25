---
description: Add the OpenG2P MCP Server to Claude on the web, Claude Desktop and Claude Code
---

# Connect Claude

## Before you start

* **An OpenG2P partner account:** the username and password given to you by the team that runs the server.
* **The server address:** `https://<mcp-host>/mcp`, from the same team.

The client ID is `openg2p-mcp`. There is no client secret.

## Claude on the web and Claude Desktop

Claude calls these connections **connectors**. The same connector works on the web and in the desktop app.

| Your plan | Who adds the connector | Where |
| --- | --- | --- |
| Free, Pro, Max | You | [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+ Add** → **Add custom connector** |
| Team, Enterprise | An owner, once for everyone | **Organization settings** → **Connectors** → **Add** → **Custom** → **Web** |

1. Enter the server URL, including `/mcp`, and select **Continue**.
2. Name it `openg2p`.
3. For the sign-in method, choose **OAuth**, then **Your own OAuth client**.
4. Enter the client ID `openg2p-mcp`, leave the secret empty, and select **Add**.
5. Select **Connect**, and sign in with your OpenG2P partner account. On Team and Enterprise plans, each member does this step.

{% hint style="info" %}
Labels change from time to time. If yours differ, check [Claude's guide](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).
{% endhint %}

## Claude Code

Add the server:

```bash
claude mcp add --transport http --scope user --client-id openg2p-mcp openg2p https://<mcp-host>/mcp
```

Sign in, which opens your browser:

```bash
claude mcp login openg2p
```

`--scope user` makes the server available in all your projects. Inside Claude Code, `/mcp` shows whether it is connected.

## Test it

Start a new chat. On the web or in Desktop, select **+** → **Connectors** and make sure **openg2p** is on. Then ask:

> Using openg2p, what is the OpenG2P Registry Platform? Give links.

The answer should contain links to `docs.openg2p.org` or `github.com/OpenG2P`. Next, see [Using OpenG2P in your AI tool](using.md).

## Other tools

Cursor, VS Code and other tools that support remote MCP servers with OAuth sign-in can use the same address and client ID. The server accepts sign-ins that return to `localhost`. A web-based tool also needs its own address [added in Keycloak](deployment.md#sign-in-addresses).

## Problems

| What you see | What to do |
| --- | --- |
| Registration fails, or "Host not trusted" | Claude tried to register its own client. Choose your own OAuth client, and enter the client ID |
| Sign-in fails with "Invalid redirect uri" | Ask the team that runs the server to check [the redirect addresses](deployment.md#sign-in-addresses) |
| Sign-in works, but access is refused (403) | Your account lacks the `MCP_PARTNER` role. Ask the team that runs the server |
| Claude answers without using openg2p | Check that the connector is on for this chat, and name it in your question |
