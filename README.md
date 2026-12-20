# AI Registry Framework

**An open framework for registering, classifying, and governing every AI use case in an organization — use case first, declared meets discovered.**

By **Kanan Suba**, author of *Governing AI Everywhere: A Practical Playbook for Who Can Use Which AI, with What Data, and Who Approves It*.

## The gap

Governance tools record what people declared. Discovery tools see what is actually running. Model registries track models, not use cases. Nobody reconciles the three into one registry of record that maps a use case to its risk tier and its approved tools — openly, in standard formats, free to adopt.

## What it defines

1. **Use-case-first intake** — purpose, owner, affected people, data, countries; a named human on every record.
2. **Automatic regulatory classification** — EU AI Act tiers with article-level obligations, Article 5 check.
3. **Cross-framework mapping** — NIST AI RMF, EU AI Act, ISO/IEC 42001 from one record.
4. **Living AI-BOM** — models, agents, datasets, skills, plugins, MCP servers and tools per use case; CycloneDX/SPDX export.
5. **Discovery and reconciliation** — declared vs discovered; unregistered = shadow AI, stale = retire.
6. **Lifecycle governance** — submit, review, approve, production, re-attest, retire.
7. **Approved-tools catalog** — end users search by job-to-be-done and see the approved tool, data limits and approval lane *before* requesting anything new. Search first, request second.

Full specification: [FRAMEWORK.md](FRAMEWORK.md). Data model: [SCHEMA.md](SCHEMA.md). Worked examples: [examples/](examples/).

## Start with the spreadsheet

[`templates/ai-registry-template.xlsx`](templates/ai-registry-template.xlsx)
(or the [CSV](templates/ai-registry-template.csv)) is the Chapter 33
registry as a ready-made workbook: one row per use case, columns for
business **and technical owner**, owner's manager, the **7 Surfaces**,
data-tier ceiling, lane, linked tools/models/MCP servers, controls,
human-oversight tier, logging destination, **kill switch**, cost
center, status, approval and **review/expiry dates**, and evidence
links — with dropdowns for surface, data tier, lane, and status, an
instructions sheet, and two example rows to copy or delete. Publish a
read-only catalog view from the same file; the catalog is a view of
the registry, never a second list.

## The 7 Surfaces

Every record is tagged with exactly one surface, which routes it to
the right controls:

- S1 Browser & SaaS AI
- S2 Developer & API
- S3 Laptop & local agents
- S4 SaaS-embedded agents
- S5 Internal & customer-facing apps
- S6 Data platforms
- S7 Models & AI supply chain

## Status

Framework specification v0.2: schema aligned with Chapter 33 of the book (7 Surfaces; technical owner, expiry, and kill-switch fields) plus the spreadsheet template. v0.1 was the first specification with schema and examples. Reference implementation and discovery connectors are roadmap items — contributions welcome (see CONTRIBUTING.md).

## License

Apache License 2.0 — free to use, inspect and extend, including commercially. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
