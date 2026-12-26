---
description: Add the OpenG2P MCP Server to ChatGPT
---

# Connect ChatGPT

## Before you start

* **An OpenG2P partner account:** the username and password given to you by the team that runs the server.
* **The server address:** `https://<mcp-host>/mcp`, from the same team.
* **The Keycloak address:** `https://<keycloak-host>`, needed only by the person who adds the server.
* **ChatGPT on the web.** OpenAI documents custom MCP servers for Business, Enterprise and Edu workspaces, and not on mobile.

In a workspace, an admin or owner usually adds the server once and publishes it. Everyone else only needs to [install it and sign in](#install-and-sign-in).

{% hint style="info" %}
ChatGPT's screens change often. If a label below differs from what you see, look for the nearest match, or check [OpenAI's guide](https://help.openai.com/en/articles/12584461).
{% endhint %}

## Add the server

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Enter a name. Use `openg2p`, because this is the name people will type after `@`.
3. Under **Connection**, enter the server URL, including `/mcp`.
4. For authentication, choose **OAuth**, and enter the settings below.
5. Accept the risk notice, then select **Create as a plugin**.
6. Sign in with your OpenG2P partner account when asked.

| OAuth setting | Value |
| --- | --- |
| Registration method | An existing (predefined) client. **Not** dynamic registration (DCR) |
| Client ID | `openg2p-mcp` |
| Client secret | Leave empty |
| Token endpoint authentication | `none` |
| Scopes | `openid email profile` |
| Authorization URL | `https://<keycloak-host>/realms/mcp-partners/protocol/openid-connect/auth` |
| Token URL | `https://<keycloak-host>/realms/mcp-partners/protocol/openid-connect/token` |

The client ID only tells the server which application is connecting. It is the same for everyone, and is not a login. **Each person also needs their own OpenG2P account.**

When it is connected, the plugin's page lists tools such as `search_wiki` and `get_page`.

## Install and sign in

If your admin has published the plugin:

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins) and find **openg2p**.
2. Install it, and sign in with your OpenG2P partner account.

## Test it

Start a **new chat**, type `@`, select **openg2p**, and ask:

> @openg2p What is the OpenG2P Registry Platform? Give links.

The answer should contain links to `docs.openg2p.org` or `github.com/OpenG2P`. Next, see [Using OpenG2P in your AI tool](using.md).

## After the server is upgraded

ChatGPT may keep the old list of tools. Open the plugin's page, select **Refresh**, and start a new chat. New wiki content does not need a refresh.

## Problems

| What you see | What to do |
| --- | --- |
| No **Add custom MCP server** option | Your plan or role does not allow it. Ask your workspace admin |
| "Some app settings were rejected" | The registration method is set to DCR. Change it to a predefined client, with the client ID above |
| Sign-in fails with "Invalid redirect uri" | The server's Keycloak does not list ChatGPT's address. Ask the team that runs it to check [the redirect addresses](deployment.md#sign-in-addresses) |
| Sign-in works, but access is refused (403) | Your account lacks the `MCP_PARTNER` role. Ask the team that runs the server |
| "Usage limit" (429) | You have reached the limit. Wait, or ask for a higher one |
