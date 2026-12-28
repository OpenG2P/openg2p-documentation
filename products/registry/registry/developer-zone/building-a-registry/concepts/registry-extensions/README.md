# Registry Extensions

Understanding the registry architecture is necessary before you write code. These pages explain **how the platform loads your extension**, what metadata drives the UI, and how async pipelines interact with domain code.

| Page | Answers |
| --- | --- |
| [Extensions Contract](extensions-contract.md) | Which classes, methods and names the platform looks for |
| [Anatomy of an extension](../../anatomy-of-an-extension.md) | What goes in each folder, including the `meta_data/` folders |
| [Register Metadata](../registry-and-register-metadata/README.md) | Which table drives which part of the screen |
| [Widget Reference](../../../../design/ui-engineering-design/widget-reference.md) | How to write a section's `section_ui_schema`: fields, data paths, dropdowns, conditions |
| [Ingestion pipeline](../../../../design/ingestion-pipeline.md) and [Outgestion pipeline](../../../../design/outgestion-pipeline.md) | How partner data comes in and goes out: enrichers, templates, new record or update |
| [Score computation framework](../../../../design/score-computation-framework.md) | How to add a computed score |
| [Activity Register Design](../../../../design/activity-register.md) | What an activity register's extension provides |

***

### How the pieces fit together

```mermaid
flowchart TB
    PLAN[Plan domain registers] --> PY[Python extension]
    PLAN --> SQL[meta_data SQL]
    PY --> IMG[Docker images]
    SQL --> IMG
    IMG --> HELM[Helm wrapper]
    HELM --> RUN[Running registry]

    SQL --> RM[register-metadata]
    SQL --> ING[ingestion rules]
    PY --> ENR[enrichers + score compute]
    RM --> UI[Staff portal UI]
    ING --> CEL[Celery workers]
    ENR --> CEL
```

Metadata defines **what** the UI shows and **how** external messages map to registers. Python defines **columns**, **validation**, and **side effects** the metadata layer cannot express. Docker and Helm deliver both to Kubernetes without forking the platform.
