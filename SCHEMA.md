# Registry data model (v0.2)

Aligned with Chapter 33 of *Governing AI Everywhere* by Kanan Suba:
one record per use case, tools/models/MCP servers as linked entities,
the 7 Surfaces, and fields that answer an incident, audit, renewal,
or retirement question. Ready-made spreadsheet:
[`templates/ai-registry-template.csv`](templates/ai-registry-template.csv) /
[`templates/ai-registry-template.xlsx`](templates/ai-registry-template.xlsx)
(dropdowns for the controlled vocabularies, instructions sheet, two
example rows).

## The 7 Surfaces

- S1 Browser & SaaS AI
- S2 Developer & API
- S3 Laptop & local agents
- S4 SaaS-embedded agents
- S5 Internal & customer-facing apps
- S6 Data platforms
- S7 Models & AI supply chain

## Fields

| Field | Group | Meaning |
|---|---|---|
| `id` | Use case | Stable ID (e.g. UC-0001) |
| `use_case_name` | Use case | Plain-language name |
| `job_to_be_done` | Use case | Job in the words employees search by, with synonyms |
| `description` | Use case | Task and output, in plain language |
| `business_owner` | Ownership | Named accountable human |
| `technical_owner` | Ownership | Named technical owner (builds/runs it; operates the kill switch) |
| `owners_manager` | Ownership | Owner's manager — the orphan-escalation path |
| `surface` | Surface | One of the 7 Surfaces (controlled vocabulary, below) |
| `pattern_ch32` | Surface | Reference-architecture pattern (Chapter 32), if any |
| `data_classes` | Data | Data classes touched (e.g. customer, personal, code) |
| `data_tier_ceiling` | Data | Highest tier allowed: Public / Internal / Confidential / Ordinary customer data / Regulated / Secrets |
| `residency_retention` | Data | Residency or retention constraints |
| `risk_tier` | Risk | Regulatory risk tier (e.g. EU AI Act tier) |
| `lane` | Risk | Green / Yellow / Red |
| `risk_drivers` | Risk | Why this lane — the drivers, recorded not remembered |
| `trifecta_result` | Risk | Private data + untrusted content + unapproved egress: pass/fail and how broken |
| `approved_tools` | Linked entities | Linked approved tool records (not free-text mentions) |
| `models` | Linked entities | Linked model records with provider + pinned version |
| `mcp_servers_plugins` | Linked entities | Linked MCP server / plugin records |
| `controls_required` | Controls | Controls required, verified — not a general blessing |
| `human_oversight_tier` | Controls | Human-oversight tier (Chapter 21) |
| `logging_destination` | Controls | Where prompt/tool/output logs go (SIEM) |
| `kill_switch` | Controls | Exact disablement control, operator, what it stops, propagation time |
| `cost_center_finops_tag` | Money | Cost center / FinOps tag |
| `license_usage_owner` | Money | License or usage owner |
| `status` | Lifecycle | proposed / pilot / approved / expired / retired |
| `approval_date` | Lifecycle | Date approved (YYYY-MM-DD) |
| `review_expiry_date` | Lifecycle | Review/expiry date — expired approvals follow the one expiry rule: Green drops to Yellow, Yellow pauses after a ten-business-day grace period, Red stops on its expiry date, exceptions end |
| `pilot_end_date` | Lifecycle | Pilot end date where applicable |
| `evidence_links` | Evidence | Links to assessment, terms review, eval/red-team results, exceptions |
| `countries` | Framework extension | Where it operates |
| `ai_bom` | Framework extension | Component list (models, agents, datasets, tools); CycloneDX/SPDX export |
| `discovery` | Framework extension | Declared, discovered, or both; last reconciled |

## Rules

- **Controlled vocabularies** for `surface`, `data_tier_ceiling`, `lane`
  (Green/Yellow/Red), and `status` (proposed / pilot / approved /
  expired / retired) — free text in these fields destroys every report.
- **Links, not mentions:** a tool named in a description field cannot be
  queried, expired, or retired; a linked entity can.
- **History is append-only:** lane changes, owner changes, and
  re-reviews are dated entries.
- **Expiry follows one rule:** Green drops to Yellow, Yellow pauses after a ten-business-day grace period, Red stops on its expiry date, exceptions end; every approval carries
  `review_expiry_date`; orphaned records escalate to `owners_manager`.
- **Kill switch before approval:** exact control, operator, what it
  stops, propagation time — in the record, not in someone's head.
