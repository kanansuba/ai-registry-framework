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
7. **Approved-tools catalogue** — end users search by job-to-be-done and see the approved tool, data limits and approval lane *before* requesting anything new. Search first, request second.

Full specification: [FRAMEWORK.md](FRAMEWORK.md). Data model: [SCHEMA.md](SCHEMA.md). Worked examples: [examples/](examples/).

## Status

Framework specification v0.1 with schema and examples. Reference implementation and discovery connectors are roadmap items — contributions welcome (see CONTRIBUTING.md).

## License

Apache License 2.0 — free to use, inspect and extend, including commercially. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
