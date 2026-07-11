# Workflow Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define an implementation-ready company workflow without embedding implementation code.

## Required Content

- trigger, inputs, outputs, and owner;
- states, transitions, and deterministic steps;
- referenced Decision Points;
- exceptions and escalation paths;
- Human Authority decisions;
- Company Agent and A2A references;
- adapter and data contracts;
- context, memory, permission, loop, retry, budget, and evidence requirements;
- acceptance criteria and Factory Detachment impact.

Workflow state must be authoritative outside Agent conversation memory.

Machine contract: `schemas/workflow.schema.json`.
