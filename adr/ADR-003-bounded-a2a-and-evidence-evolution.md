# ADR-003: Bounded A2A Before General Orchestration

**Status:** Approved  
**Approval Class:** Major  
**Owner:** Architect Agent  
**Approved By:** Human Authority  
**Approved At:** 2026-07-11  

## Problem

A2A is expected to become a primary Company collaboration form, but implementing a general multi-Agent orchestrator before validated cross-domain Decision Points would create speculative architecture and weak authority boundaries.

## Decision

Define the A2A Interaction Contract, authority intersection, completion, timeout, retry, duplicate, progress, cost, stop, and escalation requirements now.

Implement only contract validation and reusable safety guards in Enterprise SDK v0.1.0. Do not implement a general multi-Agent orchestrator until repeated project evidence justifies it.

Continuous evolution is offline and governed: Project Evidence → Pattern Candidate → Architect Analysis → Independent Review → Human Approval where required → versioned promotion.

## Consequences

- A2A is available only for approved `CROSS_DOMAIN` Decision Points.
- Authority cannot be amplified by interaction.
- Online self-modification cannot bypass Specification, review, approval, versioning, or rollback.
- Repeated Agent judgment is evaluated for deterministic-rule promotion.

## Validation

Use A2A contract schemas, loop-safety tests, authority tests, and future cross-domain pilot evidence.
