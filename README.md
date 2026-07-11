# Enterprise Specification

**Version:** 0.1.0  
**Status:** Draft  
**Owner:** Architect Agent  
**Normative Language:** English  

Enterprise Specification is the authoritative EES repository for approved architecture, formal Specifications, ADRs, Project Context, approved tasks, Company World models, Decision Point definitions, Agent and workflow contracts, and validation definitions.

It is governed by the sibling `enterprise-constitution` repository.

## Repository Boundary

This repository owns meaning and approved engineering definitions. It must not:

- redefine constitutional authority;
- implement Enterprise SDK code;
- own Factory-side implementation evidence;
- act as a delivered Company Project;
- store live company credentials or production state.

## Factory Construction Model

```text
Confirmed Business Truth
        ↓
Company World and Gap Analysis
        ↓
Architecture and Decision Point Registry
        ↓
Workflow, Agent, Memory, A2A and Safety Specifications
        ↓
Approved Implementation Tasks
        ↓
Enterprise SDK and Enterprise Projects implementation
        ↓
Independent Review and Enterprise Validation
        ↓
Company Project Manifest and Factory Detachment
        ↓
Pattern Candidates and governed evolution
```

## Structure

```text
architecture/       Approved reference architecture and compatibility rules
adr/                Architecture Decision Records and templates
specifications/     Human-readable normative Specifications
schemas/            Machine-readable artifact contracts
templates/          Project Context, task, and validation templates
validation/         Company Project and Factory Detachment requirements
project_state.yaml  Current project context
```

## Code Ownership Rule

```text
Company-specific business meaning → independent Company Project
Company-neutral Runtime capability → Enterprise SDK
Factory-only construction or validation code → Enterprise SDK or Enterprise Projects
```

Company Runtime may carry pinned SDK artifacts but must not depend on live Factory roles, credentials, private context, or construction services.

## Reading Order

1. sibling `enterprise-constitution/README.md`;
2. `architecture/factory_construction_model.md`;
3. `architecture/factory_process_tree.md`;
4. `architecture/company_project_reference_architecture.md`;
5. current `project_state.yaml`;
6. applicable ADRs and Specifications;
7. the active approved task.

---

# 中文说明

本仓库拥有已批准架构、Specification、ADR、项目状态、任务和机器可读Schema。它定义“系统应当是什么”，不实现SDK代码，也不保存公司生产状态。

Company Runtime可以携带固定版本SDK，但不得在线依赖Factory。所有公司业务含义最终归独立Company Project所有。
