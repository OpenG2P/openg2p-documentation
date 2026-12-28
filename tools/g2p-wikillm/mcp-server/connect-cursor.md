---
description: Add the OpenG2P MCP Server to Cursor, now called Grok Build
---

# Connect Cursor (Grok Build)

**Cursor was renamed Grok Build in November 2026.** These steps are for its desktop app. The settings folder is still called `.cursor`, so a server that you added in Cursor stays in place.

## What you need

| | What it is |
| --- | --- |
| **Server address** | `https://<mcp-host>/mcp`, from the team that runs the server |
| **Client ID** | `openg2p-mcp`. The same for everyone, and not secret. There is no client secret |
| **OpenG2P account** | Your own username and password. The team that runs the server [creates it](deployment.md#add-users). It is separate from your Cursor account |

## Step 1: Add the server

1. Open the file `.cursor/mcp.json` in your home folder. Create it if it does not exist:
   * **Mac and Linux:** `~/.cursor/mcp.json`
   * **Windows:** `%USERPROFILE%\.cursor\mcp.json`
2. Add the following, with your server address:

   ```json
   {
     "mcpServers": {
       "openg2p": {
         "url": "https://<mcp-host>/mcp",
         "auth": {
           "CLIENT_ID": "openg2p-mcp",
           "scopes": ["openid", "email", "profile"]
         }
       }
     }
   }
   ```

   If the file already lists other servers, add only the `"openg2p"` part inside `"mcpServers"`, with a comma between servers.
3. Save the file and restart the app.

This adds the server for all your projects. To add it for one project only, use the file `.cursor/mcp.json` in the project folder instead. You can share that file in Git, as it contains no password. Each person still signs in with their own account.

## Step 2: Sign in to OpenG2P

1. Select **Customize** in the sidebar, then **MCPs**.
2. Find **openg2p**, check that it is turned on, and sign in when asked. Your browser opens the OpenG2P sign-in page.
3. Enter your **OpenG2P** username and password, not your Cursor ones.

## Step 3: Use it

Start a new agent chat and ask:

> Using openg2p, what is the OpenG2P Registry Platform? Give links.

The app may ask for approval before it uses a tool. Check that the tool belongs to **openg2p**, then select **Run tool**.

The answer should contain links to `docs.openg2p.org` or `github.com/OpenG2P`. Next, see [Using OpenG2P in your AI tool](using.md).

## Cloud Agents

Cloud Agents run on the provider's servers and do not read the file on your computer. To use OpenG2P there:

1. Ask the team that runs the server to add the Cloud Agents address in Keycloak. See [Sign-in addresses](deployment.md#sign-in-addresses).
2. Add the server at [cursor.com/agents](https://cursor.com/agents), with the same address and client ID, and sign in there.

## Problems

| What you see | What to do |
| --- | --- |
| openg2p is not in the list | Check that `mcp.json` is in the right folder and is valid JSON, then restart the app |
| Registration fails, or "Host not trusted" | The client ID was not used. Check the `auth` part of `mcp.json` |
| "Invalid redirect uri" at sign-in | In Cloud Agents, the address is not in Keycloak yet. See [Cloud Agents](#cloud-agents) |
| Sign-in works, but access is refused (403) | Your account lacks the `MCP_PARTNER` role. Ask the team that runs the server |
| It answers without using openg2p | Check that openg2p is turned on, and name it in your question |
| Any other error | Open the Output panel (`Cmd+Shift+U` on Mac, `Ctrl+Shift+U` on Windows and Linux) and select **MCP Logs** |

Menu names change from time to time. If yours differ, see the [app's own MCP guide](https://docs.grok.com/build/agents-window/mcp).
