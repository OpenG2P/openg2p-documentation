---
description: Install and run the OpenG2P MCP Server on Kubernetes
---

# Deployment

The MCP server is installed on Kubernetes with the Helm chart `openg2p-mcp-server`. It runs as one pod, and adds more when busy. It needs no database.

## What runs

```mermaid
flowchart LR
    C["openg2p-wiki-content<br/>image"] --> I
    S["openg2p-mcp-server<br/>image"] --> M
    subgraph pod["MCP server pod"]
        I["Init container<br/>copies the wiki, then exits"] --> M["MCP server"]
        M --> D[("/data<br/>logs and feedback")]
    end
    CJ["Nightly CronJob"] -.->|"replaces the pod"| I
```

### The two Docker images

| | `openg2p/openg2p-mcp-server` | `openg2p/openg2p-wiki-content` |
| --- | --- | --- |
| **Contains** | The server code, and the small model used to match searches by meaning | The wiki pages, the original sources, the workflows and the search index |
| **Runs as** | The main container, all the time | An init container: it copies its files into the pod at each start, then exits |
| **Changes when** | The server code changes | The wiki or a workflow changes |
| **Reaches your cluster by** | A Helm upgrade | A restart, done every night by default |

They are separate so that a wiki update needs only a restart, not a new release of the server. Both are built from the [g2p-wiki](https://github.com/OpenG2P/g2p-wiki) repository on every push. Neither contains secrets, and the server downloads nothing while running.

### Also in the chart

* **`keycloak-init`:** a job that creates the partner realm, the client and the role in Keycloak.
* **Wiki refresh:** a nightly CronJob that restarts the server, so that it picks up the latest wiki.
* **Autoscaling:** 1 pod normally, up to 3 when busy. See [Scaling and capacity](#scaling-and-capacity).
* **Storage:** a 2 GiB volume, shared by all pods and mounted at `/data`, for call logs, gap reports and feedback.
* **Istio VirtualService:** publishes the server on its hostname.

## Prerequisites

* The [OpenG2P commons](../../../deployment/openg2p-commons-helm-chart.md), with Keycloak (`commons-keycloak`), in the **same namespace**.
* Istio, with a gateway that serves the MCP hostname over HTTPS.
* For each pod, 0.5 CPU and 512 MiB of memory (limits: 1 CPU and 1.5 GiB).
* A storage class that supports **ReadWriteMany**, such as NFS. Without one, turn autoscaling off, as described in the chart's `values.yaml`.
* The Kubernetes metrics server, for autoscaling.
* **DNS names for the MCP server and for Keycloak.** ChatGPT and Claude on the web connect from their providers' servers, so both names must be reachable **from the internet**. Claude Code runs on the user's computer, so it also works over a VPN.

{% hint style="warning" %}
**Before you make Keycloak public,** block `/admin` and `/realms/master` from outside. Otherwise the Keycloak administration login is open to the internet.
{% endhint %}

## Install

```bash
helm repo add openg2p https://openg2p.github.io/openg2p-helm
```

```bash
helm repo update
```

Find the latest version. Development builds are listed only with `--devel`:

```bash
helm search repo openg2p/openg2p-mcp-server --devel
```

Create `values-mcp.yaml`:

```yaml
global:
  mcpHostname: mcp.example.org
  keycloakBaseUrl: https://keycloak.example.org

istio:
  virtualservice:
    gateway: internal     # a gateway that your users can reach
```

Install it:

```bash
helm install mcp-server openg2p/openg2p-mcp-server --version <version> -n <namespace> -f values-mcp.yaml
```

In **Rancher**, the chart is under **Apps** → **Charts** as *OpenG2P MCP Server*, with a form for the same settings.

### Main settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `global.mcpHostname` | `mcp.trial.openg2p.org` | Public hostname. Users connect to `https://<hostname>/mcp` |
| `global.keycloakBaseUrl` | `https://keycloak.<namespace>.openg2p.org` | Public address of Keycloak |
| `global.keycloakRealm` | `mcp-partners` | Realm for partner accounts, separate from staff |
| `istio.virtualservice.gateway` | `internal` | Istio gateway to publish on |
| `wiki.image.tag` | `develop` | Wiki version. `develop` follows the latest |
| `wiki.autoRefresh.enabled` | `true` | Restart on a schedule to pick up the latest wiki |
| `wiki.autoRefresh.schedule` | `0 2 * * *` | When to restart, in the cluster's time zone (usually UTC) |
| `autoscaling.enabled` | `true` | Add pods when CPU use is high, and remove them when it drops |
| `autoscaling.minReplicas`, `autoscaling.maxReplicas` | `1`, `3` | Fewest and most pods |
| `envVars.MCP_LIMIT_PER_MINUTE` | `30` | Calls per user per minute |
| `envVars.MCP_LIMIT_PER_DAY` | `1000` | Calls per user per day |
| `envVars.MCP_TENANT_LIMITS` | `{}` | Other limits for named organisations, as JSON |
| `envVars.MCP_API_KEYS` | `0` | `1` also accepts API keys, for scripts that cannot sign in |
| `envVars.MCP_PUBLIC_ACCESS` | `0` | `1` lets anyone search and read without signing in |

The full list is in the chart's [`values.yaml`](https://github.com/OpenG2P/g2p-wiki/blob/develop/helm/openg2p-mcp-server/values.yaml).

## Check the installation

```bash
kubectl -n <namespace> rollout status deployment/mcp-server
```

```bash
curl -i -X POST https://<mcp-host>/mcp
```

The second command should return **401**. This is correct: the server is reachable and asks for sign-in.

## Add users

The chart creates no users. For each person, in the Keycloak admin console, switch to the **mcp-partners** realm and:

1. **Users** → **Add user**. Fill in the username, email and names, and turn **Email verified** on.
2. **Credentials** → **Set password**.
3. **Role mapping** → **Assign role** → filter by clients → `openg2p-mcp` **MCP_PARTNER**. Without this role, the user can sign in, but the server refuses access.
4. **Attributes:** add `tenant` with the organisation's short name, such as `agri-ministry`. It groups the organisation's usage in the logs and limits.

Then send the user the server address, their account, and the guide for [ChatGPT](connect-chatgpt.md), [Claude](connect-claude.md) or [Cursor](connect-cursor.md). To remove access later, see [Disable a user](#disable-a-user).

### Disable a user

In the Keycloak admin console, in the **mcp-partners** realm, open **Users**, select the user, and turn **Enabled** off.

**This takes effect within about 5 minutes.** The user's AI tool holds an access token, which keeps working until it expires. When the tool then asks for a new one, Keycloak refuses, so further questions fail and the user cannot sign in again.

* **The delay** is the realm's **Access Token Lifespan**, under **Realm settings** → **Tokens**. Keycloak's default is 5 minutes.
* **To block only the MCP server,** and keep the account, remove the user's `MCP_PARTNER` role instead. The delay is the same.
* **To restore access,** turn **Enabled** on again. The user may have to sign in again.
* **API keys are separate.** Disabling a user does not stop a key that they hold. [Revoke the key](#api-keys-for-scripts) too, which takes effect at once.

### Sign-in addresses

After sign-in, Keycloak returns only to addresses listed under **Valid redirect URIs** of the `openg2p-mcp` client. The chart adds:

| Tool | Address |
| --- | --- |
| ChatGPT | `https://chatgpt.com/connector_platform_oauth_redirect`, `https://chatgpt.com/connector/oauth/*` |
| Claude, web and Desktop | `https://claude.ai/api/mcp/auth_callback`, `https://claude.com/api/mcp/auth_callback` |
| Tools on the user's computer | `http://localhost/*`, `http://127.0.0.1/*` |

The chart sets these addresses only when it first creates the client. If one is missing later, add it in Keycloak: **Clients** → `openg2p-mcp` → **Settings** → **Valid redirect URIs**. Upgrading the chart does not add it, and does not remove addresses that you added.

**Cursor (Grok Build):** its desktop app needs nothing more. Its Cloud Agents need one more address, which the chart does not add: `https://www.cursor.com/agents/mcp/oauth/callback`.

{% hint style="info" %}
AI tools must use the client `openg2p-mcp`. Do not enable dynamic client registration for them. A client that registers itself would lack the role and audience that the server checks.
{% endhint %}

### API keys for scripts

Set `envVars.MCP_API_KEYS` to `1`, then create a key. It is shown only once:

```bash
kubectl -n <namespace> exec deploy/mcp-server -c mcp-server -- node_modules/.bin/tsx src/key.ts create <organisation> "<purpose>"
```

Scripts send it as `Authorization: Bearer <key>`. Use `list` or `revoke <key-id>` in place of `create ...` to manage keys.

## Update

### The wiki

Nothing to do: the nightly restart picks up the latest published wiki. To get it now:

```bash
kubectl -n <namespace> rollout restart deployment/mcp-server
```

The new pod starts before the old one stops, so users are not interrupted.

To stay on a **fixed wiki version**, set `wiki.image.tag` to a [published version](https://hub.docker.com/r/openg2p/openg2p-wiki-content/tags), and `wiki.autoRefresh.enabled` to `false`.

### The server

```bash
helm repo update
```

```bash
helm upgrade mcp-server openg2p/openg2p-mcp-server --version <new-version> -n <namespace> -f values-mcp.yaml
```

The data in `/data` is kept. If the tools changed, ask ChatGPT users to [refresh the plugin](connect-chatgpt.md#after-the-server-is-upgraded).

### From a version before autoscaling

Versions up to `0.0.0-develop.74` kept `/data` on a volume named `mcp-server`. Later versions use a new, shared volume named `mcp-server-data`, which starts empty. The old volume is kept: copy its files to the new one to keep earlier logs, feedback and API keys.

## Scaling and capacity

**One pod handles roughly 50 people asking questions at the same time, and three pods roughly 150.** Many more can be signed in, because a signed-in user who is not asking anything uses no resources.

These are estimates from a load test on a developer's computer, adjusted for slower servers. They assume 10 to 17 calls a minute for each active person.

* **When pods are added:** when average CPU use passes 70% of the 0.5 CPU that each pod requests. A new pod is ready in under a minute. Extra pods are removed after about five quiet minutes.
* **For a large event,** such as a training session, raise `autoscaling.minReplicas` beforehand, so that the pods are already running.
* **Usage limits are counted by each pod separately.** With three pods, a user can make up to three times the calls per minute and per day.

## Usage logs and feedback

Each pod writes its own files, with the pod's name in place of `<pod>`:

| File in `/data` | Contains |
| --- | --- |
| `mcp-calls.<pod>.jsonl` | Each tool call: time, organisation, a code for the user, AI tool, the user's question, search text and result quality |
| `mcp-gaps.<pod>.jsonl` | Gaps reported by AI tools |
| `mcp-feedback.<pod>.jsonl` | Feedback from users and AI tools |

See the latest calls of one pod:

```bash
kubectl -n <namespace> exec deploy/mcp-server -c mcp-server -- sh -c 'tail -n 20 /data/mcp-calls.$MCP_POD_NAME.jsonl'
```

Users' questions can contain confidential details, so treat these files as private. The question is only in this file, not in the pod's log. The wiki team [uses them to improve the wiki](../feedback.md).

## Problems

| Problem | Likely cause |
| --- | --- |
| Users get 401 after signing in | `global.keycloakBaseUrl` differs from the address users sign in at, or the pod cannot reach `commons-keycloak`. The pod log gives the reason after "token rejected" |
| Users get 403 | The user lacks the `MCP_PARTNER` role |
| "Host not trusted" in the Keycloak log | The AI tool tried dynamic registration. Give it the client ID `openg2p-mcp` |
| "Invalid redirect uri" at sign-in | The tool's address is missing. See [Sign-in addresses](#sign-in-addresses) |
| ChatGPT cannot reach the server, but Claude Code can | The server or Keycloak is not reachable from the internet |
| Answers are missing recent wiki changes | The wiki build failed, the pod has not restarted since, or the wiki version is fixed |

## Run it on your computer

For development, clone [g2p-wiki](https://github.com/OpenG2P/g2p-wiki), then in its `mcp-server/` folder (Node 22 or later):

```bash
npm install
```

```bash
npm run build:embeddings
```

```bash
MCP_PUBLIC_ACCESS=1 npm run mcp
```

This serves your local wiki at `http://localhost:3333/mcp`, without sign-in. It accepts connections only from your own computer.
