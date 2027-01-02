---
description: Design of the React Native section renderer SDK for the OpenG2P agent app.
---

# Section renderer design

Design of the fresh React Native section renderer SDK for the OpenG2P agent app. The SDK comprises the registry widgets. The agent app hosts it for intake, record view, and change requests.

The composition follows how registry-platform `1.3` draws a section on the web: Section, then Panel, then Widget, from `section_ui_schema`. That web package, `@openg2p/registry-widgets` in `ui/ui-widgets`, is a reference for the walk, the widget keys, and the host contract. The agent app does not use the web SDK. This design is React Native only.

Top architecture: [Agent app architecture](agent-app-architecture.md)

Client SDK: [Client SDK architecture](client-sdk-architecture.md)

<figure><img src="../../../../.gitbook/assets/section-renderer-design.png" alt="Section renderer design"><figcaption><p>Section renderer design</p></figcaption></figure>

## Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "16px", "fontFamily": "Arial"}, "flowchart": {"htmlLabels": true, "curve": "linear", "nodeSpacing": 24, "rankSpacing": 32, "padding": 8}}}%%
flowchart TB
  HOST["Agent app host"]
  PROV["Widget provider"]
  CONT["Sections container"]
  SEC["Section renderer"]
  PAN["Panel renderer"]
  WID["Widget renderer"]
  REG["Widget registry"]
  WDG["Registry widgets"]
  STATE["Form state"]
  CLIENT["Client SDK"]

  HOST --> PROV --> CONT --> SEC --> PAN --> WID --> REG --> WDG
  WDG --> STATE
  HOST --> CLIENT
  WID --> CLIENT

  classDef proposed fill:#d6eaf8,stroke:#1a5276,color:#0b2545,stroke-width:2px,stroke-dasharray: 6 4
  class HOST,PROV,CONT,SEC,PAN,WID,REG,WDG,STATE,CLIENT proposed
```

The host loads schema and data, then hands them to the SDK. The SDK walks Section, Panel, and Widget. Widgets read and write form state. Lookup calls go back to the host, which uses the client SDK.

## Reference composition

On registry-platform `1.3`, `ui/ui-widgets` implements this walk for the web. The public pieces are `WidgetProvider`, `SectionsContainer`, `SectionRenderer`, `PanelRenderer`, `WidgetRenderer`, `widgetRegistry`, and the widgets. Modes are `RegistryView`, `CRView`, and `IntakeForm`. The web package also ships a visual section builder. That builder is a schema editor. It is not part of the phone renderer.

The React Native SDK implements the same composition with React Native views. It does not import the web package. The published web package peers on `react-dom`. The phone SDK uses React Native components, the same schema fields, and the same host contract.

## What the SDK comprises

| Piece | Role |
| --- | --- |
| Widget provider | Holds schema data, translation, theme, host context, and the data-source handler. Creates or accepts the form store. Hydrates values from schema data. |
| Sections container | Takes one or more section schemas. Applies mode, visibility, validation, and the form handle. |
| Section renderer | Draws one section: title, panels, edit or accordion controls, supporting documents where the mode allows them. |
| Panel renderer | Lays out nested panels and then each widget. |
| Widget renderer | Resolves `config.widget` through the registry and draws that widget. |
| Widget registry | Maps a widget key to a React Native widget. Ships the default keys. Allows a later register of another key. |
| Registry widgets | The field, layout, table, and lookup widgets named by the schema. |
| Form state | Values, errors, touched, loading, and data-source options, keyed for the widgets. |
| Helpers | Path binding, validation, conditions, formatting, data-source loading, and section change snapshots. |

The SDK returns `SectionChanges` to the host: `section_id`, `section_register_id`, `records`, and `section_files` when files are present. The host decides whether that payload is an intake save, a local draft, or a change request.

## Schema the SDK reads

The hierarchy is Section, then Panel, then Widget.

A section has `section-id`, `section-title`, `section-editable`, `section-hide-edit-button`, `section-data-options`, `section-column-span`, `section-supporting-documents`, and `panels`.

A panel has `panel-id`, `panel-orientation` of `horizontal` or `vertical`, `panel-column-span`, optional nested `panels`, and `widgets`.

A widget has `widget`, `widget-id`, `widget-type`, `widget-label`, `widget-data-path`, `widget-data-default`, `widget-required`, `widget-readonly`, `widget-data-validation`, `widget-data-format`, `widget-data-source`, `widget-data-options`, and the table fields `widget-data-columns` and `widget-data-operations` when the widget is a table.

`widget-data-path` binds the widget to the record or intake payload, for example `register-id.birth_date`. The path may be a string or an object of named paths. The SDK reads and writes that path in form state, and also stores the current value under the widget id. If the path is empty, the widget id is the key.

## Section, Panel, and Widget walk

1. The host wraps the screen in the widget provider and passes schema data, host context, translation, theme, and the data-source handler.
2. The sections container receives the section list and the mode.
3. In intake draft mode, the container hides a section whose `section-data-options` fail. Other modes keep the given sections.
4. For each visible section, the section renderer draws the section chrome for that mode.
5. The panel renderer walks nested panels. A horizontal panel lays children in a row when the phone width allows it, and stacks them on a narrow screen. A vertical panel stacks children.
6. Each widget config goes to the widget renderer.
7. The widget renderer looks up `config.widget` in the registry. An unknown key draws nothing and reports the missing key. A known key draws the React Native widget with the bound value, errors, and edit state.
8. A widget writes its value back through form state. Conditions and cascades re-evaluate from that state.

Register view and change-request view draw sections as a list. Intake form draws sections as an accordion: one section expanded, later sections locked until the current section is saved or visited, previous and next controls, and a save on the open section.

In register view, one section may enter edit at a time. Change-request view stays read-only and can label old and new values. Intake form is editable while the submission is a draft.

## Widget registry and default keys

The registry maps a string key to a React Native widget. Default keys, matching the registry section schema used on registry-platform `1.3`:

| Group | Keys |
| --- | --- |
| Input | `text`, `textarea`, `number`, `boolean`, `date`, `datetime`, `select`, `radio`, `checkbox`, `multi-select`, `phone`, `file` |
| Display and layout | `display`, `profile`, `header-section`, `scores-display` |
| Collections | `table`, `dialog-table` |
| Lookup and special | `id-authentication`, `register-lookup`, `parent-lookup`, `geo-hierarchy`, `financial-address-details`, `bank-branch` |

`widget-type` classifies a key as `input`, `layout`, `table`, or `group`. Layout widgets such as `profile`, `header-section`, and `scores-display` do not hold a field value. Table widgets hold rows and column configs.

A host may register another key. The first release ships the default keys above. `id-authentication` still needs the network and the registrant-auth routes, which are not on the Agent Portal API today. The widget can be present and stay unavailable until that API exists.

## Host responsibilities

The SDK does not call the Agent Portal API itself. The host owns schema, data, and data-source calls.

**Schema.** Online, the host loads section schemas from the existing Agent Portal API routes: `POST /intake-form-metadata/render_intake_form`, `POST /register-tab-metadata/get_sections`, `POST /register-section-metadata/get_section_ui_schema`, and `POST /register-data/get_schema_definition_for_register_section`. Offline, the host reads the same schemas from the encrypted store after an earlier download. Geography widgets that only mark a location get their levels from master data at runtime, through the host handler.

**Data.** Online, the host loads record or submission values from `POST /register-data/get_tab_records` or the intake submission reads. `get_tab_records` applies data policy. Offline, the host decrypts the cached record or draft in memory and passes that payload as schema data. The SDK hydrates form state from that payload.

**Data-source calls.** A widget with `widget-data-source` of type `api` asks the host handler with service, endpoint, method, and params. The handler comment on the reference implementation says the host handles API calls, formatting, and auth. On this app the host maps that request onto the client SDK, which sends the G2P envelope through the BFF. Static and schema data sources resolve inside the SDK. A missing handler leaves API lookups empty.

**Save.** The SDK validates and returns `SectionChanges`. The host writes the encrypted local draft, or calls the existing save, finalize, or change-request create routes when the phone is online.

**Host context.** The host may pass ids the widgets need, such as `internal_record_id`, `subject_register_id`, `submission_id`, and `form_register_id`.

The host also owns login, permissions, encryption, and sync. Those stay on the client SDK and the API.

## Form state

Form state lives in memory while the screen is open. The store holds:

- `values`: current field values
- `errors`: validation messages by widget id
- `touched`: whether the agent has edited a widget
- `loading`: data-source loads in flight
- `dataSources`: options loaded for select, radio, and lookup widgets

The provider writes schema data into `values` when the host supplies it. A widget reads its value from `widget-data-path` when the path is set, otherwise from its widget id, then from `widget-data-default`. A user edit writes the new value and clears that widget's errors.

The sections container exposes a form handle: `validate`, `getFormData`, `validateAndGetData`, `getStructuredData`, and `hasUnsavedChanges`. Intake submit uses that handle. Outside intake, submit is blocked while a section is dirty. Intake submit validates the visible sections and expands the first invalid one.

When the screen closes, the app backgrounds past the lock timeout, or the agent signs out, plaintext form state is cleared. Disk stays ciphertext in the encrypted store.

## Validation

Validation uses the widget schema. `widget-required` and `widget-data-validation` cover required, type (`email`, `phone`, `url`), pattern, min and max length, and min and max value. Date widgets also apply their date constraints. Table and dialog-table widgets validate each visible column on each row that is not marked deleted. A required table with no active rows fails.

Section validation walks every widget in the section panels. Hidden widgets are skipped. A failed widget is marked touched and given its errors. Intake validation expands the first invalid section.

The SDK validates before it returns `SectionChanges`. The host may also call the existing `validate_intake_form_submission` route when the phone is online. Server validation remains the authority for submit.

## Conditions

`widget-data-options` and `section-data-options` carry rules. A rule has an action and a condition. Actions are `show`, `hide`, `enable`, `disable`, and `require`. A condition names a field, an operator, and a value. Operators are `equals`, `notEquals`, `notEmpty`, `empty`, `greaterThan`, `lessThan`, `contains`, and `notContains`. The field is a widget id in the shared form state.

Rules run in order. Show and hide set visibility. Enable and disable set whether the widget accepts input. Require adds to the required flag. A hidden widget is not drawn and is not validated. A section with failing `section-data-options` is hidden in intake draft mode.

Cascades use `widget-cascade` and data-source `dependsOn`. When the parent value changes, the child reloads its options through the host handler.

## How the agent app hosts the SDK

The agent app is the host. Each form screen loads schema and data, wraps the SDK, and handles save.

### Intake

1. Load the form with `render_intake_form`, or from the encrypted cache.
2. Sort the first tab's sections by `section_order`.
3. Host the sections container in intake form mode, with draft true while the agent can edit.
4. On section save, take `SectionChanges`. Offline, write the draft ciphertext. Online, call `save_intake_form_submission`.
5. On submit, ask the form handle to validate, then call `finalize_intake_form_submission` when online. A locally submitted form stays encrypted until that upload succeeds.

Program submit is this intake path. The registry stores the submission. Staff approve afterwards.

### Record view

1. Load tab sections with `get_sections` and tab values with `get_tab_records`, or from the encrypted cache.
2. Keep sections whose schema has panels. Map values by `section_register_id`.
3. Host each section in register view, read-only, with edit hidden unless the agent starts a change request and has `changeRequest:create` from the last permission fetch.
4. The published record is not patched on the phone.

### Change requests

1. Open the cached or live record in register view.
2. Let the agent edit one section. The section renderer returns `SectionChanges`.
3. Offline, store the create payload encrypted: register, tab, section, `internal_record_id`, change payload, and the download snapshot.
4. Online, or on reconnect, re-read the live record, hold the upload on conflict, then call `create_change_request`, or `create_change_request_for_core_data` for a core section.
5. Review of an existing change request hosts the section in change-request view, read-only, with old and new values.

The SDK does not grant access. The API remains the authority. The SDK does not encrypt the offline store. The client SDK and the device store do that.

## What this SDK is not

The section renderer SDK is the form SDK for this app. It does not log the agent in, store tokens, encrypt records, sync, or decide permissions. It does not replace the Agent Portal API. It does not use the web renderer at runtime.
