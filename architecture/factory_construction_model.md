# Factory Construction Model

**Version:** 0.1.0  
**Status:** Approved Direction  
**Owner:** Architect Agent  

## Purpose

This architecture defines the complete Factory construction flow and its stage outputs. It implements `enterprise-constitution/governance/factory_construction_governance.md` without replacing that policy.

## Construction Tree

```text
0. Governance Boot
   └─ identity, authority, compatibility, Project Context, approved task

1. Project Initiation
   └─ objective, company boundary, evidence inventory, smallest enterprise loop

2. Enterprise Discovery
   └─ observations, systems, data, process, assumptions, unresolved questions

3. Company World Construction
   ├─ dictionary, entities, relationships, events, states
   ├─ roles, authority, goals, constraints, rules, systems, workflows
   └─ Company World Gap Analysis

4. Architecture Transformation
   ├─ boundaries, state ownership, adapters, memory, security, recovery
   └─ architecture alternatives and ADRs

5. Decision Point Design
   ├─ DETERMINISTIC
   ├─ AGENT_ASSISTED
   ├─ HUMAN_AUTHORITY
   └─ CROSS_DOMAIN

6. Workflow and Agent Specification
   ├─ workflow and state
   ├─ Agent responsibility and Skills
   ├─ context and memory
   ├─ permission and A2A
   ├─ loop and resource limits
   └─ evidence and acceptance

7. Approved Implementation Planning
   └─ SDK tasks, project tasks, tests, migration and evidence

8. Company Construction
   └─ scripts, rules, Skills, Agents, adapters, memory, permissions and tests

9. Validation Lab
   └─ contracts, replay, authority, memory, loop, recovery and detachment

10. Enterprise Validation
    └─ Human Authority outcome validation and risk acceptance

11. Packaging and Factory Detachment
    └─ Company Project Manifest, independent credentials and Runtime

12. Evidence-Governed Evolution
    └─ Pattern Candidate, review, approval and versioned promotion
```

## Stage Rule

Every stage must declare:

- authoritative inputs;
- responsible and accountable roles;
- outputs and status;
- validation gate;
- unresolved questions;
- downstream handoff.

Implementation must not skip a gate by generating a downstream artifact directly.

## Factory Construction Skills

The initial reusable methods are:

1. `company-world-construction`;
2. `decision-point-design`;
3. `company-workflow-specification`;
4. `company-project-implementation`;
5. `company-project-review-and-promotion`.

Skill contracts are specified here. Reusable implementations belong to Enterprise SDK. Project configurations and evidence belong to Enterprise Projects.

## Minimum Complete Loop

The first pilot must prove one complete path from confirmed Business Truth to Company Project evidence. It may use one Company Agent or none. It must not add Agents where deterministic implementation is sufficient.

## Evolution Rule

Repeated Agent judgment is evaluated as a deterministic rule candidate. Repeated implementation is evaluated as an SDK capability candidate. Repeated construction method is evaluated as a Factory Skill candidate. No promotion occurs without evidence and applicability boundaries.

---

# 中文说明

Factory按照治理启动、企业发现、Company World、架构转化、决策点、Specification、实现、验证、脱离和证据晋升逐层构造。任何阶段不得绕过上游权威。首个项目只验证最小完整闭环，不以Agent数量为目标。
