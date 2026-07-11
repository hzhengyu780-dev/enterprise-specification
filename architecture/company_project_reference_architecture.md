# Company Project Reference Architecture

**Version:** 0.1.0  
**Status:** Draft  
**Owner:** Architect Agent  

## Boundary

A delivered Company Project is an independently versioned and operated system. Factory roles and Factory-private context are not Runtime dependencies.

```text
Company Project
├─ Company World
│  ├─ dictionary
│  ├─ entities and relationships
│  ├─ events and states
│  └─ goals, constraints, rules and authority
├─ Business Runtime
│  ├─ deterministic workflows and state machines
│  ├─ scripts and rules
│  ├─ bounded Company Skills and Agents
│  ├─ adapters and mappings
│  └─ human approval interfaces
├─ Context and Memory
│  ├─ operational state
│  ├─ case working memory
│  ├─ approved company knowledge
│  └─ evidence and audit
├─ Runtime Controls
│  ├─ permissions
│  ├─ A2A contracts
│  ├─ loop and resource guards
│  ├─ recovery and idempotency
│  └─ company-owned credentials
└─ Delivery
   ├─ Company Project Manifest
   ├─ pinned SDK artifacts
   ├─ tests and validation evidence
   └─ Factory Detachment evidence
```

## Code Classes

| Class | Owner | Company Runtime |
|---|---|---|
| Factory Internal Code | Enterprise SDK or Enterprise Projects | Absent |
| Deliverable Runtime Capability | Enterprise SDK | Pinned and packaged where required |
| Company-Specific Code | Independent Company Project | Owned and operated by company |

## Agent Rule

An Agent is justified only by a bounded Decision Point. It must have a Company Agent Specification, Context and Memory Contract, permission boundary, output contract, safety limits, evidence requirements, and escalation target.

## A2A Rule

A2A is used only for `CROSS_DOMAIN` Decision Points. Authority is the intersection of sender authority, receiver authority, Company policy, and active scope. A2A does not create authority.

## Runtime Independence

The Company Project must continue startup, business-event processing, Agent execution, state persistence, memory access, authorization, logging, recovery, and the approved business loop while Factory services are unavailable.

---

# 中文说明

Company Project拥有全部公司业务含义、数据、流程、Agent、权限和状态。通用SDK能力可以固定版本随项目交付，但Factory角色、凭证、私有提示词和构造服务不得成为运行依赖。
