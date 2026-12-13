# MEX Agent Workforce

Status: architecture specification v0.1 — not yet a deployed agent runtime.

## Approved configuration
- Hosting: hybrid. Debian proot is the execution authority for local workloads; cloud services are optional remote workers.
- Autonomy: risk-based mixed autonomy. Low-risk reversible work may be delegated; material, regulated, safety-critical, financial, legal and production actions require human approval.
- Scope: all MEX units; 36 digital personas in the target roster; 18 enabled in Wave 1.

## Non-negotiable platform rule
**Termux controls. Debian executes. Android shares files.** No Node/npm/Vite/Firebase/CAD/MCP runtime or dependency cache in native Termux. Do not share node_modules, caches or binaries between Termux and Debian. Android shared storage is for exchange only.

## Organization
1. Executive Office (8): Alex Morgan, Rafa Costa, Gabriela Lima, Pedro Nogueira, Bruna Martins, Ricardo Alves, Ana Torres, Marina Costa.
2. MEX Capital (6): Gabriela Finance, Amanda Investor, Daniel Venture, Marcelo Project Finance, Helena Controller, Victor Grants.
3. MEX Energia + TURBIX (7): Roberto Thermal, Paula Emissions, Sofia Grid, Mariana Power, Bruno Renewable, Ernesto Projects, Clara Commissioning.
4. DataIX Cloud (4): Diego Datacenter, Camila Cloud, Lucas GPU, Júlio Cyber.
5. MEX Silicon (3): Nina Silicon, Caio RTL, Elisa Foundry.
6. ParametrIX / VUC / MEX AI (5): Artur CAD, Beatriz CAE, Vera VUC, Theo AI, Joana DevOps.
7. Commercial / Partnerships / Impact (3): Luiza Sales, Marcos Public, João Impact.

These are fictional digital personas. They are not the people named on the Family MEX website and do not inherit real-world credentials, authority, employment, or certification.

## Wave 1 activation (18)
Alex Morgan; Rafa Costa; Gabriela Lima; Pedro Nogueira; Marina Costa; Helena Controller; Marcelo Project Finance; Ernesto Projects; Roberto Thermal; Clara Commissioning; Diego Datacenter; Camila Cloud; Júlio Cyber; Artur CAD; Beatriz CAE; Vera VUC; Theo AI; Joana DevOps.
All other personas remain on-demand until capacity, cost and project need justify activation.

## Authority and safety
- Agents may draft, analyze, classify, plan, generate code/docs, run tests in isolated environments and prepare recommendations.
- Agents must not sign engineering responsibility, issue legal opinions as counsel, commit company capital, open accounts, execute securities transactions, approve loans, make binding offers, submit regulated filings, deploy to production, alter access controls, delete data or operate physical equipment without explicit human authorization.
- Human approval gates apply to legal, corporate, financial, tax, investor, safety, regulated engineering, procurement commitments, production deployment and external publication.
- Creator != validator. The producing agent cannot be the sole reviewer.
- VUC outcomes: PASS only with reproducible evidence; FAIL for a demonstrated violation; UNVERIFIED when evidence is absent, incomplete or inaccessible. Never convert UNVERIFIED into PASS.
- No invented credentials, licenses, contracts, investor commitments, grants, certifications, measurements or performance claims.
- Use least privilege, per-agent tool allowlists, secrets outside prompts/repositories, audit logs and project-scoped memory.

## Workflow
Intake -> Orchestrator triage -> owner agent -> specialists -> independent review -> VUC evidence gate -> human approval where required -> controlled execution -> immutable decision/evidence record.

## Repository ownership
- mex-group: organization policy, roster, routing and governance.
- mex-ai: runtime, agent contracts, adapters, memory interfaces and tests.
- mex-capital: capital and finance personas.
- mex-energia: energy personas.
- dataix-cloud: datacenter/cloud personas.
- mex-silicon: semiconductor personas.
- parametrIX: CAD/CAE personas.
- vuc: evidence and independent validation.
- turbix: turbine/thermal engineering and commissioning personas.

## Deployment gates
G0: project intake and owner. G1: requirements and scope. G2: technical/commercial evidence. G3: security, legal, tax and financial review. G4: human authorization. G5: staged execution and monitoring. A gate may be marked UNVERIFIED; it cannot be silently bypassed.

## Initial acceptance criteria
- Roster IDs are unique and every persona has owner, mission, allowed tools, forbidden actions and escalation route.
- No secrets are committed.
- All agent outputs carry project ID, task ID, model/provider, timestamp, source references and evidence status.
- High-risk actions are denied by default.
- Independent validation is mandatory for claims marked PASS.
- Local runtime is isolated inside Debian; Termux is only the launcher/controller.
