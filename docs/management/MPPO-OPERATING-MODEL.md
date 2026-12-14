# MEX People & Process Office (MPPO)

**Status:** proposed group operating model for review. This document does not assert implementation, legal constitution, employment or certification.

## Mandate
MPPO is a transversal corporate function hosted by MEX Group, not a separate legal entity by default. It designs the human + digital workforce model, role/agent registry, process architecture, SOP/BPM standards, management-system roadmap, integration contracts and consolidated performance reporting. MEX Capital remains a transversal finance function until separately approved.

## Decision rights
- Board/shareholders: strategy, risk appetite, reserved matters, capital allocation and executive appointments.
- Group Executive Office: group priorities, cross-unit conflicts and delegated resource allocation.
- MPPO: organization design, common process taxonomy, role/agent lifecycle, SOP templates, control standards and consolidated KPIs.
- BU general manager: unit P&L, staffing/agent allocation, technical processes, service levels and outcomes.
- Process owner: end-to-end accountability for process risks, controls, data, approvals and KPIs.
- Agent/system owner: registration, permissions, versioning, monitoring, suspension and retirement.
- Legal, Compliance, DPO and Security: second-line oversight and challenge.
- VUC: independent evidence verification; never validate its own execution or report to the executor for the engagement under review.
- Independent certification body/auditor: external conformity assessment when engaged.

## MPPO directorates
1. Workforce & Organization — human roles, competencies, capacity, hiring plans, agent personas and access lifecycle.
2. Process Excellence & Quality — process inventory, BPMN/SOPs, RACI, controls, SLAs and continuous improvement.
3. Automation & Integration — event taxonomy, workflows, APIs and ERP/CRM/HRIS/BI/DMS integration standards.
4. Governance, Risk & Compliance — policies, risk registers, approval matrices, privacy and regulatory mapping.
5. Performance & Reporting — BU scorecards, process KPIs, exceptions and management reviews.

## BU team pattern
Each BU has one accountable general manager, named process owners, human specialists, registered agents, a technical/system owner and a risk/control contact. Shared agents need a sponsoring BU, explicit scope, data boundary, cost allocation and service owner. Agent personas are not human employees or credentialed professionals.

## Autonomy and approvals
Register agent -> classify purpose/data/risk -> appoint business and system owners -> assess impact and permissions -> test -> human release approval -> monitor -> review changes/incidents -> suspend or retire. Use least privilege by BU, process, data class and environment. Human approval is mandatory for legal commitments, employment decisions, payments beyond delegated limits, material external representations, regulated engineering release, safety-critical changes, production security changes, filings, certifications and irreversible actions. No agent approves its own high-impact output.

## Canonical interaction/execution event
Record at minimum: event_id, execution_id, UTC timestamps, schema_version, legal_entity_id, business_unit_id, process_id/version/owner, actor_type/id, agent/model version where applicable, initiator, counterparty reference, channel, direction, purpose, data classification, approval_id/approver, action/tool/system, outcome, status, exception_code, correlation_id, evidence references, source URI, content hash and signer/signature metadata where available. Minimize captured content; do not log secrets or unnecessary sensitive personal data. Apply LGPD, role-based access, retention, legal holds, data-subject rights and per-entity segregation.

## Systems of record
ERP: finance/procurement/inventory/contracts/projects. CRM: customers/partners/cases/interactions. HRIS: employee data/competencies/payroll. Agent Registry: identity/model/version/tools/scope/lifecycle. BPM: process versions/tasks/SLAs/approvals. DMS: controlled policies/procedures. BI: curated indicators with source lineage. VUC: independent evidence package/provenance/hashes/result. An event log or hash alone is not proof of legal validity, technical correctness or certification.

## Management-system roadmap
MPPO coordinates gap assessments; it does not issue certificates. Assess scope/applicability per entity, site and service. Candidate references: Group governance ISO 9001/37301/37001 and ISO 31000 guidance; AI governance ISO/IEC 42001; security ISO/IEC 27001; energy/industrial ISO 9001/14001/45001/50001; cloud ISO/IEC 27001/22301/20000-1. These are candidates, not certification claims. IFRS/US GAAP are accounting frameworks, not ISO certifications. Independent competent certification bodies perform certification.

## Assurance model
Three lines: (1) BU operations own risks and controls; (2) risk/compliance/security oversee and challenge; (3) internal audit/VUC tests independently. External assurance/certification is separate. VUC results are PASS / FAIL / UNVERIFIED; missing, incomplete or non-reproducible evidence is UNVERIFIED, never PASS. VUC cannot manufacture missing evidence or certify a management system.

## TMF Group sourcing
TMF Group is a potential provider for corporate administration, accounting/tax, payroll/HR administration and entity management—not the owner of MEX processes, agent orchestration, decisions or evidence architecture. FEL-1: market sounding/RFP/make-buy analysis. FEL-2: limited onboarding when first entities and recurring obligations are approved. FEL-3: add payroll/HR administration when employees exist. FEL-4: multi-country entity management only after international subsidiaries are approved. FEL-5: optimize at scale. Contract modularly with SLAs, audit rights, data-processing terms, exit/portability, subprocessor transparency and per-entity pricing.

## Rollout gates
G0 approve charter/sponsor; G1 inventory entities/BUs/people/agents/processes/systems; G2 name owners and risk tiers; G3 pilot canonical event/evidence contract; G4 test integrations/controls; G5 expand after VUC evidence and human acceptance; G6 independent certification/assurance when scope is stable.

## KPIs
Named process-owner coverage; registered/risk-classified agent coverage; complete event metadata; approval compliance; SLA attainment; exception/rework rate; evidence completeness; high-risk findings; cost per completed process; workforce capacity/training.

## Decisions still requiring approval
Reporting line, budget, delegated authority thresholds, entity boundaries, retention schedule, certification scope and TMF procurement remain decisions for the Board/Executive Office.