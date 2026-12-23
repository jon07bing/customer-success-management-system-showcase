# Technology stack and architectural decisions

## Observed technology choices

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Front end | HTML, CSS, JavaScript | Responsive ticket and reporting interface. |
| Development tooling | Vite | Front-end development and build tooling. |
| Identity | Firebase Authentication | User identity and authenticated sessions. |
| Data | Cloud Firestore | Managed application data storage. |
| Server-side processing | Serverless functions, including Vercel and cloud functions | Supporting operations such as notification processing. |
| Visualization | Chart.js | Dashboard charts and visual summaries. |
| Portability | Spreadsheet-compatible export | Exported data for portability and backup-related workflows. |

Technology names are included only at the product level. Versions, project names, deployment locations, configuration and service identifiers are intentionally excluded.

## Design decisions and trade-offs

The following are design interpretations based on the observed implementation, not quotations from internal decision records.

| Design | Rationale | Consideration |
| --- | --- | --- |
| Lightweight browser interface | Reduces front-end framework complexity for form- and dashboard-oriented workflows. | Shared UI patterns and regression checks become important as views grow. |
| Managed identity and data services | Delegates common platform responsibilities to established services. | Authorization and data access still require careful application-level verification. |
| Role-oriented experience | Presents focused workflows according to user responsibility. | Visibility in the UI is not a substitute for enforced access control. |
| Serverless supporting operations | Keeps background processing separate from browser presentation. | Delivery failures and retries need operational attention. |
| Export capability | Supports portability and an additional recovery-oriented layer. | Export integrity and restoration must be checked independently. |

These choices are documented at a high level only; this showcase does not expose deployment or implementation instructions.
