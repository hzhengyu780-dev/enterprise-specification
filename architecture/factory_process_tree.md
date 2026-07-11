# Complete Factory Process Tree

**Version:** 0.1.0  
**Status:** Approved Direction  

```text
ENTERPRISE AGENT FACTORY
│
├─ 0. Governance Boot
│  ├─ Constitution, Vision and Principles
│  ├─ active Role and Agent Contract
│  ├─ repository compatibility
│  ├─ Project Context and Active Approved Task
│  └─ gate: identity, authority and task are valid
│
├─ 1. Project Initiation
│  ├─ enterprise objective and company boundary
│  ├─ stakeholders, evidence and system inventory
│  ├─ smallest complete enterprise loop
│  └─ output: Project Context
│
├─ 2. Enterprise Discovery
│  ├─ documents, data, systems, interviews and observations
│  ├─ documented rules versus actual operation
│  ├─ candidate terms, entities, events and states
│  ├─ assumptions and unresolved questions
│  └─ gate: required Business Truth confirmed by Human Authority
│
├─ 3. Company World Construction
│  ├─ dictionary, entities, relationships, events and states
│  ├─ roles, authority, goals, constraints and rules
│  ├─ systems, data sources, workflows and evidence
│  ├─ Company World Gap Analysis
│  └─ gate: slice supports the first complete loop
│
├─ 4. Architecture Transformation
│  ├─ system, repository, data and authority boundaries
│  ├─ state ownership, adapters, memory, security and recovery
│  ├─ code ownership classification
│  ├─ alternatives and ADRs
│  └─ gate: required architecture approved
│
├─ 5. Decision Point Design
│  ├─ identify owner, authority, input, output, evidence and risk
│  ├─ DETERMINISTIC → script, rule or state machine
│  ├─ AGENT_ASSISTED → Agent proposal, governed execution
│  ├─ HUMAN_AUTHORITY → accountable human decision
│  ├─ CROSS_DOMAIN → bounded A2A
│  └─ output: Decision Point Registry
│
├─ 6. Company Workflow Specification
│  ├─ trigger, states, transitions and deterministic steps
│  ├─ exceptions, escalation and human decisions
│  ├─ Agent, Skill and A2A contracts where justified
│  ├─ adapters, context, memory and permissions
│  ├─ loop, retry, budget, duplicate and recovery limits
│  ├─ evidence, acceptance and detachment requirements
│  └─ gate: Developer need not invent architecture
│
├─ 7. Company Agent Design
│  ├─ responsibility and non-goals
│  ├─ structured input and output
│  ├─ context, memory, proposals and actions
│  ├─ A2A, completion, stop, resource and escalation limits
│  └─ gate: bounded, testable and non-sovereign
│
├─ 8. Implementation Planning
│  ├─ bounded approved tasks
│  ├─ SDK versus Company-Specific work
│  ├─ tests, evidence, migration and compatibility
│  └─ gate: Active Approved Tasks exist
│
├─ 9. Company Construction
│  ├─ workflows, scripts, rules, Skills and Agents
│  ├─ adapters, memory, permissions and safety controls
│  ├─ approved SDK reuse
│  ├─ tests and evidence
│  └─ gate: independent-review package complete
│
├─ 10. Validation Lab
│  ├─ schema and contract tests
│  ├─ deterministic, golden and exception replay
│  ├─ Agent and A2A authority and loop tests
│  ├─ memory and cross-company isolation
│  ├─ failure, recovery and idempotency
│  ├─ Factory Detachment
│  └─ gate: Reviewer verdict has no unresolved blocker
│
├─ 11. Enterprise Validation
│  ├─ Human Authority validates enterprise outcome
│  ├─ unresolved risk accepted or rejected
│  └─ gate: delivery approved
│
├─ 12. Packaging and Factory Detachment
│  ├─ Company Project Manifest
│  ├─ all Runtime artifacts and pinned SDK dependencies
│  ├─ company-owned identities, credentials and configuration
│  ├─ Factory-private context and credentials removed
│  ├─ independent startup and business loop
│  └─ output: independent Company Project
│
├─ 13. Company Runtime
│  ├─ no live Factory dependency
│  ├─ company-owned state, memory, dictionary and permissions
│  └─ operational evidence recorded within company boundary
│
└─ 14. Factory Evolution
   ├─ permitted and redacted project evidence
   ├─ Pattern Candidate
   ├─ Architect applicability analysis
   ├─ independent Reviewer assessment
   ├─ Human approval where required
   ├─ Specification, SDK, Skill, rule or validation update
   └─ future project retrieval, difference analysis and revalidation
```

## Invariant

Authority flows downward through approved artifacts. Evidence and discovered problems may flow upward. Company-specific meaning never becomes Factory-wide truth without permission, evidence, applicability boundaries, independent review, and required approval.

---

# 中文说明

本流程树完整定义Factory从治理启动到公司独立运行及证据晋升的十四个阶段。Company World是核心中间表示；决策点决定脚本、Agent、人工或A2A；交付项目必须脱离Factory；持续进化必须通过证据和版本治理。
