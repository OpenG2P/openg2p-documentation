---
description: How the Staff Portal homepage resolves one layout per user and returns only permitted widgets from the server.
---

# Role-based screen

After sign-in, the Staff Portal loads one homepage for that user: the server chooses the layout and returns only the widgets they are allowed to see. The client renders that list; widget data calls still enforce permissions on the server.

## Summary

| Step | API | Client sends | Server returns |
| --- | --- | --- | --- |
| 1 | `POST /homepage/get_layout_for_user` | { } | One `layoutId` and how it was chosen |
| 2 | `POST /homepage/get_screen_widgets` | `layoutId` | Screen metadata and allowed widgets with positions |

## End-to-end flow

```mermaid
flowchart TB
  SIGN["Sign in"] --> TOK["Access token"]
  TOK --> GL["get_layout_for_user"]
  GL --> U{"User layout?"}
  U -->|Yes| UL["Use user layout"]
  U -->|No| MATCH["Role layouts for this app\nwhere role_id is in user's roles"]
  MATCH --> C{"How many match?"}
  C -->|"0"| AL["Application layout"]
  C -->|"1"| ONE["Use that layout"]
  C -->|"2+"| LOW["Sort by priority, then role_id"]
  UL --> LID["layoutId"]
  ONE --> LID
  LOW --> LID
  AL --> LID
  LID --> GW["get_screen_widgets"]
  GW --> SR["ScreenRenderer"]
  SR --> MORE["See last diagram"]
```

## Layout resolution

`get_layout_for_user` returns one `layoutId` and `source`. The server:

1. If a **user** layout exists for this user and application, return it (`source: user`).
2. Else take the user's **roles** from the token for this `application_mnemonic`. Load **role** layouts for this application whose `role_id` is in that set.
   - **0** matches → return the **application** layout (`source: application`). This covers a user with **no registry staff role** for this application (only other-app roles, or no matching `role_id` on a role layout).
   - **1** match → return it (`source: role`).
   - **2+** matches → sort by **`priority`** ascending, then **`role_id`** ascending. Return the first row. Never use `updated_at`.

`priority` is on the `layout` row when `scope = role`. It is seeded or configured with the layout. It does not live in IAM and does not change when the user saves widget positions. Seed one distinct `priority` per role layout so ties are rare. If two rows share the same `priority`, `role_id` breaks the tie so the same user always gets the same layout.

The client does not merge role and user JSON or override positions locally. Saving a user layout creates or updates a `user`-scoped layout in the API. Reset removes the user override so resolution falls back to role or application layout.

### Request

```http
POST /homepage/get_layout_for_user
Authorization: Bearer …
```

```json
{}
```

### Response examples

User override:

```json
{
  "layoutId": "7c1e9a20-1111-4789-a012-aaaaaaaaaaa1",
  "source": "user",
  "updatedAt": "2026-12-08T12:00:00.000Z"
}
```

Role layout, one matching role:

```json
{
  "layoutId": "7c1e9a20-3333-4789-a012-ccccccccccc3",
  "source": "role",
  "roleId": "Intake Officer",
  "priority": 11,
  "updatedAt": "2026-12-01T00:00:00.000Z"
}
```

Role layout, several matching roles (winner shown):

```json
{
  "layoutId": "7c1e9a20-2222-4789-a012-bbbbbbbbbbb2",
  "source": "role",
  "roleId": "Operations Administrator",
  "priority": 1,
  "updatedAt": "2026-12-01T00:00:00.000Z"
}
```

Application default:

```json
{
  "layoutId": "7c1e9a20-0000-4789-a012-000000000001",
  "source": "application",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

## Screen widgets

### Request

```http
POST /homepage/get_screen_widgets
Authorization: Bearer …
```

```json
{
  "layoutId": "7c1e9a20-1111-4789-a012-aaaaaaaaaaa1"
}
```

### Response

Each widget is ready to render: `type`, trimmed `config`, and `position` from the layout. Permission rules are applied on the server; the response does not need `permission` fields for visibility.

```json
{
  "layoutId": "7c1e9a20-1111-4789-a012-aaaaaaaaaaa1",
  "screen": {
    "id": "command",
    "title": "Command centre",
    "layout": { "type": "grid", "columns": 12, "gap": "md" },
    "widgets": [
      {
        "id": "a1b2c3d4-e5f6-4789-a012-3456789abc06",
        "label": "Pending submissions",
        "type": "metric",
        "position": { "row": 7, "col": 1, "span": 6, "rowSpan": 4 },
        "config": {
          "label": "Pending submissions",
          "scope": { "register": true, "time": true },
          "drill": { "route": "/intake-form", "filters": { "status": "pending" } }
        }
      }
    ]
  }
}
```

`ScreenRenderer` draws this list. Its steps are at the end of this page.

## How `get_screen_widgets` is processed

1. Call with **`layoutId`** and the usual access token. Use the caller’s **application permission list** from IAM for this `application_mnemonic`.
2. Get the list of widgets attached to that layout (`layout_widget`: widget id + position).
3. For each widget, load its **definition** from the catalogue (`type`, `label`, `config`, `permission`).
4. If the widget’s `permission` matches that IAM permission list (or there is no rule), add it to the result — **without** `permission` on the payload. Otherwise skip it.
5. Return screen metadata and the result list as `screen.widgets`.

## Data model

Roles and permissions use existing IAM tables. The homepage adds three tables.

### `layout`

| Column | Notes |
| --- | --- |
| `id` | `layoutId` returned to the client |
| `application_id` | Staff portal application |
| `scope` | `user` \| `role` \| `application` |
| `user_id` | When `scope = user` |
| `role_id` | When `scope = role` |
| `title` | e.g. Command centre |
| `grid_columns`, `gap` | Grid shell |
| `priority` | When `scope = role`. Required for role layouts. Lower number wins among the user's matching role layouts. Null on `user` and `application` |
| `updated_at` | Last save time for the layout row |

### `layout_widget`

| Column | Notes |
| --- | --- |
| `layout_id` | FK → `layout.id` |
| `widget_id` | FK → `widget.id` |
| `row`, `col`, `span`, `row_span` | Grid position |

### `widget`

| Column | Notes |
| --- | --- |
| `id` | Stable widget uuid |
| `application_id` | |
| `label` | Display name |
| `type` | `context_bar`, `search`, `metric`, … |
| `permission` | JSON rule (nullable) |
| `config` | JSON; nested items may include their own `permission` |

Layout answers *where*; catalogue answers *who*. Permission is not stored on `layout_widget`.

| Term | Meaning |
| --- | --- |
| Application layout | Default when no user or role layout applies |
| Role layout | Default homepage grid for one role; ranked by `priority` when the user has more than one role |
| User layout | Saved placement override for one user |
| Widget catalogue | Definitions and permission rules |

## ScreenRenderer

`@openg2p/dashboard-widgets` draws the list from `get_screen_widgets`. It does not choose the layout or filter permissions.

```mermaid
flowchart TB
  SR["ScreenRenderer"] --> SORT["Sort by row, then col"]
  SORT --> HOST["WidgetHost"]
  HOST --> KNOWN{"Known type?"}
  KNOWN -->|No| UNK["Unsupported"]
  KNOWN -->|Yes| CELL["12-column cell"]
  CELL --> CLICK{"drill.route?"}
  CLICK -->|Yes| NAV["onDrill opens route"]
  CLICK -->|No| STAY["Stay"]
```

`WidgetHost` looks up `type` in the dashboard widget registry and puts the component in a grid slot from `position` (`row`, `col`, `span`, `rowSpan`). It passes `onDrill` into the component. Staff Portal supplies that callback and `dataSourceRequestHandler`, which widgets use for data calls. A click follows `config.drill.route` and its filters.
