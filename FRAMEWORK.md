# The AI Registry Framework

**Authored by Kanan Suba**
*AI Security Practitioner*

---

## The problem this framework solves

Ask any large organization a simple question — *what AI do we run, where does it run, what data does it touch, who approved it, and what risk does it carry?* — and nobody can answer it completely.

The pieces exist, but they never meet:

- **Governance tools** record what people *declared*: a form, a spreadsheet, a ticket. They never verify what is actually running.
- **Discovery tools** (cloud security, endpoint, SaaS scanners) see what is *actually running*: models, agents, plugins, API keys. They know nothing about purpose, ownership, or legal obligation.
- **Frameworks** — the EU AI Act, the NIST AI Risk Management Framework, ISO/IEC 42001 — each describe the same systems in different vocabularies, so the same use case gets assessed three times, three different ways, and the answers drift apart.

The result is the **declared-vs-discovered gap**: AI that is approved but never deployed, AI that is deployed but never approved, and no single record an auditor, a regulator, or a CISO can trust. Agents make this worse every month — an agent is not one asset but a bundle of a model, tools, skills, plugins and data connections, and almost nobody inventories the bundle.

**There is no open, shared way to keep one AI registry of record. This framework is that way.**

## What the framework is

The AI Registry Framework defines the minimum a trustworthy AI registry must do, and ships a reference implementation. It has six components:

1. **Use-case-first intake.** Registration starts with the *use case*, not the technology: purpose, owner, who is affected, what decisions it influences, what data it uses, and in which countries it operates. A named human is accountable for every record.
2. **Automatic regulatory classification.** Every use case is classified on submission against the EU AI Act risk tiers — Unacceptable, High, Limited, Minimal — with the article-level obligations that tier carries, including the Article 5 prohibited-practice check. Classification is a starting point for human review, never a substitute for it.
3. **Cross-framework mapping.** The same record is mapped once to the control language of the major frameworks — NIST AI RMF (Govern, Map, Measure, Manage), EU AI Act, ISO/IEC 42001 — so one registry serves every audience without duplicate assessments.
4. **A living AI bill of materials (AI-BOM).** Every use case carries its full component list: models (with provider and version), agents, datasets, and the skills, plugins and tools an agent can call. The BOM is exportable in standard formats (CycloneDX ML-BOM, SPDX AI profile) so it can feed other tools instead of trapping the data.
5. **Discovery and reconciliation.** The registry connects to the environments where AI actually runs — cloud platforms (AWS, Azure, GCP), AI platforms, and security tools such as Wiz and CrowdStrike — imports what it finds into the BOM, and continuously reconciles *discovered* against *declared*. Anything discovered but not registered is flagged as shadow AI; anything registered but no longer found is flagged for retirement.
6. **Lifecycle governance.** Registration is the beginning, not the end: status workflow from submission through review, approval and production; evidence attached to the record; periodic re-attestation by the owner; and a retirement path so the registry never fills with ghosts.

## The 7 Surfaces and the record

Every use case is tagged with exactly one of the book's 7 Surfaces,
which routes it to the right controls and playbook:

- S1 Browser & SaaS AI
- S2 Developer & API
- S3 Laptop & local agents
- S4 SaaS-embedded agents
- S5 Internal & customer-facing apps
- S6 Data platforms
- S7 Models & AI supply chain

The record itself follows the Chapter 33 data model (see
[SCHEMA.md](SCHEMA.md)): business owner **and technical owner**,
owner's manager for orphan escalation, data classes and tier ceiling,
lane with its drivers and trifecta result, linked tools/models/MCP
servers, controls, human-oversight tier, logging destination, an
exact **kill switch** (control, operator, what it stops, propagation
time), cost center, status, approval date, and **review/expiry
date** — expired approvals follow the one expiry rule (Green drops to Yellow; Yellow pauses after a ten-business-day grace period; Red stops on its expiry date; exceptions end) instead of lingering as folklore. A ready-made spreadsheet implementing the model ships in
[`templates/`](templates/).

## Principles

- **Use case before technology.** Risk lives in what the AI is *for* and whom it affects, not in the model name.
- **Declared meets discovered.** A registry that only records intentions, or only scans infrastructure, is half a registry.
- **Framework-neutral.** Regulations change; the registry maps to many frameworks rather than hard-coding one.
- **Standard formats in and out.** AI-BOMs in CycloneDX / SPDX; no lock-in of the inventory itself.
- **Open by default.** The framework and reference implementation are open source (Apache License 2.0), because a shared industry problem should have a shared, inspectable answer — not another proprietary black box.
- **A named human on every record.** Accountability is a field, not a hope.

## What it is not

The framework is not an AI gateway, not a model evaluation platform, and not a security scanner. It integrates with all three. Its job is the one job none of them do: being the single, reconciled, framework-mapped registry of record for an organization's AI.

## Why now

The EU AI Act's obligations are phasing in, AI inventories are becoming a standard auditor and regulator request, and agentic AI is multiplying the number of components an organization runs faster than any spreadsheet can track. Commercial governance platforms exist, but they are closed, expensive, and each maps the world its own way; the one near-complete open alternative is source-available under a license that charges organizations to use it. A genuinely open framework — free to adopt, free to inspect, free to extend — is the missing piece.

## Roadmap

- **Phase 1 (this release): framework specification, schema and examples covering** use-case intake, EU AI Act classification, NIST AI RMF mapping, registry with lifecycle workflow, AI-BOM inventory, integration framework.
- **Phase 2:** live discovery connectors (cloud AI services, Wiz, CrowdStrike and peers) with declared-vs-discovered reconciliation; CycloneDX / SPDX AI-BOM export.
- **Phase 3:** ISO/IEC 42001 mapping, evidence automation, re-attestation cycles, vendor / third-party AI records.

---

*The AI Registry Framework is a proposal to the industry by Kanan Suba: this is what an AI registry should be, and it should be built in the open.*
