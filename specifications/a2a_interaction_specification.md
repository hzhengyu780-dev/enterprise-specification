# A2A Interaction Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define bounded cross-Agent interaction for approved `CROSS_DOMAIN` Decision Points.

## Relation Types

- `QUERY`;
- `REQUEST`;
- `DELEGATION`;
- `REVIEW`;
- `EVENT`.

## Required Contract

- interaction, parent-trace, sender, and receiver identity;
- authority basis and active scope;
- requested outcome and inputs;
- permitted and prohibited actions;
- data scope and evidence;
- response schema;
- completion, timeout, retry, budget, duplicate, and escalation conditions;
- status and result evidence.

Effective authority is the intersection of sender delegable authority, receiver authority, Company policy, and active scope. A2A does not amplify authority.

General orchestration is not required by this Specification.

Machine contract: `schemas/a2a_interaction.schema.json`.
