# Decision Point Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define how every material workflow decision is identified, owned, classified, and validated.

## Required Fields

- identifier and workflow location;
- decision owner and authority source;
- inputs and expected outputs;
- known rules and uncertainty;
- risk and reversibility;
- evidence requirements;
- implementation class;
- completion, stop, and escalation conditions.

## Classes

- `DETERMINISTIC`: script, rule, or state transition;
- `AGENT_ASSISTED`: Agent proposes; governed mechanism executes;
- `HUMAN_AUTHORITY`: accountable human decision;
- `CROSS_DOMAIN`: explicit A2A interaction between separate authority domains.

An Agent must not be created where deterministic implementation is sufficient.

Machine contract: `schemas/decision_point_registry.schema.json`.
