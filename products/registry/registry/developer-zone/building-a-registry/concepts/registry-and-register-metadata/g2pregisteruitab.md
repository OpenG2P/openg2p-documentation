---
description: >-
  g2p_register_ui_tabs - UI Configuration (Tabs) for Registers & Program
  Registers
---

# G2PRegisterUITab

The [`g2p_register_ui_tabs`](https://github.com/OpenG2P/registry-platform/blob/develop/core/openg2p-registry-core/src/openg2p_registry_core/models/g2p_register_tab.py) table stores **tab definitions for registers** within the OpenG2P Registry platform.

This configuration is applicable only to datasets classified as:

* **REGISTER**
* **PROGRAM\_REGISTER**

The **Registry Staff UI** uses this metadata to dynamically render the **tabbed interface** when viewing or managing records within a register.

Intake forms have their own tabs: see [G2PIntakeFormUITab](g2pintakeformuitab.md).

***

### Attributes

| Attribute        | Description                                                                    |
| ---------------- | ------------------------------------------------------------------------------ |
| **tab\_id**      | Primary key. Uniquely identifies a tab.                                        |
| **register\_id** | Register to which the tab belongs.                                             |
| **tab\_label**   | A translation key, lowercase letters, digits and underscores only (e.g. the tab's own `tab_id`). The staff portal shows its translation from the registry's languages (`domain_translation`). Display text such as `Profile` is refused: [why](../../contracts-that-fail-silently.md#id-11.-a-register-tabs-label-is-a-translation-key). |
| **tab\_order**   | Display order. Lower values appear first.                                      |

***

### Lifecycle

| Attribute      | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| **is\_active** | When `FALSE`, tab is retired without deleting configuration. |

***

### Related metadata

Sections are linked to tabs through G2PRegisterUITabSection.

| Table                          | Document                                    |
| ------------------------------ | ------------------------------------------- |
| `g2p_register_ui_tab_sections` | [G2PRegisterUITabSection](g2pregisteruitabsections.md) |
| `g2p_register_sections`        | [G2PRegisterSection](g2pregistersection.md) |

***

## Reference Implementation

Reference implementation of this table for a Farmer Registry can be found in the Farmer Extension repository - [here](https://github.com/OpenG2P/farmer-registry/blob/develop/farmer-extension/src/openg2p_registry_farmer_extension/meta_data/register-metadata/g2p_register_ui_tabs.sql).
