---
description: Add the OpenG2P MCP Server to Claude on the web, the Claude desktop app and Claude Code
---

# Connect Claude

**You add OpenG2P to your Claude account once, on the Claude website or in the desktop app.** It then works everywhere you use that account:

| Where you use Claude | What to do |
| --- | --- |
| **Website** (claude.ai) | [Step 1](#step-1-add-openg2p-to-your-claude-account) and [Step 2](#step-2-sign-in-to-openg2p) |
| **Desktop app, Chat** | Nothing more, if you did this on the website with the same Claude account. You can also do Step 1 here |
| **Desktop app, Code** | The same as Chat, for sessions that run on your computer |
| **Claude Code in a terminal** (CLI) | Nothing more, if you signed in to it with the same Claude account. Otherwise see [Claude Code without a connector](#claude-code-without-a-connector) |

## What you need

You need two different things, and they are easy to confuse:

| | What it is | Who has it |
| --- | --- | --- |
| **Client ID:** `openg2p-mcp` | Tells the server which **application** is connecting. It is not secret, and gives no access by itself | The same for everyone. It has no client secret |
| **OpenG2P account:** a username and password | Tells the server **who you are** | One for each person. The team that runs the server [creates it in Keycloak](deployment.md#add-users) |

You also need the **server address**, `https://<mcp-host>/mcp`, from the same team.

Your OpenG2P account is separate from your Claude account.

## Which menu to use

Claude has several menus with similar names. **You are looking for "Add custom connector".**

| Name | What it is | Needed for OpenG2P |
| --- | --- | --- |
| **Connector** | A link from Claude to an online service, such as this server | **Yes** |
| **Plugins** | In the desktop app, the page where you add connectors. A plugin itself is a package of extra skills and tools for Claude | Only to reach **Add custom connector** in the desktop app |
| **Desktop app** or **Developer** settings, and the file `claude_desktop_config.json` | Settings of the app itself, and servers that run on your own computer | No |

ChatGPT uses the word "plugin" for what Claude calls a connector.

## Step 1: Add OpenG2P to your Claude account

**On a Free, Pro or Max plan,** you do it yourself:

1. Open the page for adding a connector:
   * **Website:** open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), and select **+ Add**.
   * **Desktop app:** open the plugins page in either of these ways. Both lead to the same place:
     * From the chat box: **+** → **Manage plugins**, then **New**.
     * From the settings: **Settings** → **Plugins** → **Find and add more plugins**, then **Add**.
2. Select **Add custom connector**. The wording differs slightly between places, for example **Add a custom connector**, or **Custom** → **Web** on the website.
3. Enter the name `openg2p` and the server address, including `/mcp`. Select **Continue**.
4. For the sign-in method, choose **OAuth**.
5. Under OAuth, choose **Your own OAuth client**. Do not choose the automatic or recommended option.
6. Enter the client ID `openg2p-mcp`. Leave the client secret **empty**.
7. Select **Add**.

A Free plan allows only one custom connector.

**On a Team or Enterprise plan,** an owner does it once for everyone. Open [Organization settings → Connectors](https://claude.ai/admin-settings/connectors), select **Add** → **Custom** → **Web**, then follow steps 3 to 7. Everyone else starts at Step 2.

{% hint style="info" %}
Claude's labels change from time to time. If yours differ, choose the nearest match, or check [Claude's guide](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp). To correct a mistake, remove the connector and add it again.
{% endhint %}

## Step 2: Sign in to OpenG2P

Each person does this once:

1. Find **openg2p** in your list of connectors, for example at [claude.ai/customize/connectors](https://claude.ai/customize/connectors).
2. Select **Connect**. The OpenG2P sign-in page opens.
3. Enter your **OpenG2P** username and password, not your Claude ones.

## Step 3: Use it

| Where | How |
| --- | --- |
| **Website** and **Desktop app, Chat** | Start a new chat. Select **+** below the message box → **Connectors**, and turn **openg2p** on |
| **Desktop app, Code** | Start a new session on your computer. Select **+** next to the message box → **Connectors**, and check that **openg2p** is there |
| **Claude Code in a terminal** | Start `claude`, type `/mcp`, and check that **openg2p** is connected |

If the desktop app or terminal was already open, restart it first.

Then ask:

> Using openg2p, what is the OpenG2P Registry Platform? Give links.

The answer should contain links to `docs.openg2p.org` or `github.com/OpenG2P`. Next, see [Using OpenG2P in your AI tool](using.md).

## Claude Code without a connector

Use this only if you did not add the connector, or if you use Claude Code with an API key instead of a Claude account. It also works for the desktop app's Code tab on the same computer, but not for the website or Chat.

1. Add the server:

   ```bash
   claude mcp add --transport http --scope user --client-id openg2p-mcp openg2p https://<mcp-host>/mcp
   ```

2. Sign in with your OpenG2P account. This opens your browser:

   ```bash
   claude mcp login openg2p
   ```

## Other tools

For Cursor, see [Connect Cursor (Grok Build)](connect-cursor.md). VS Code and other tools that support remote MCP servers with OAuth sign-in can use the same address and client ID. The server accepts sign-ins that return to `localhost`. A web-based tool also needs its own address [added in Keycloak](deployment.md#sign-in-addresses).

## Problems

| What you see | What to do |
| --- | --- |
| Registration fails, or "Host not trusted" | Claude tried to register its own client. Choose your own OAuth client, and enter the client ID |
| Sign-in fails with "Invalid redirect uri" | Ask the team that runs the server to check [the redirect addresses](deployment.md#sign-in-addresses) |
| Sign-in works, but access is refused (403) | Your account lacks the `MCP_PARTNER` role. Ask the team that runs the server |
| You are asked to sign in, but have no OpenG2P account | Ask the team that runs the server to create one. The client ID is not a login |
| openg2p is missing in the desktop app or terminal | Check that you use the same Claude account there, then restart it |
| Claude answers without using openg2p | Check that the connector is on for this chat, and name it in your question |
