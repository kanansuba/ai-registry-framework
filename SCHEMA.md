# Registry data model (v0.1)

One record per use case. Minimum fields:

| Field | Meaning |
|---|---|
| id | Stable ID (e.g. UC-0001) |
| title / purpose | Job-to-be-done in plain language |
| owner | Named accountable human + team |
| surface | Employee SaaS / developer / laptop agent / SaaS-embedded / in-network app / model platform / agent fleet |
| data_classes | Public / internal / confidential / regulated / secrets; personal-data flags |
| countries | Where it operates |
| risk_tier | EU AI Act tier + internal lane (Green/Yellow/Red) |
| approved_tools | Linked tools, models, MCP servers, plugins with versions |
| controls | Required controls + evidence links |
| oversight | Human-approval tier |
| status | Proposed / pilot / approved / production / expiring / retired |
| review_date | Re-attestation due date |
| ai_bom | Component list (models, agents, datasets, tools) |
| discovery | Declared, discovered, or both; last reconciled |
