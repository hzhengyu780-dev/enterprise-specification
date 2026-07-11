# Loop Safety Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define mandatory progress, resource, recursion, duplicate, stop, and escalation controls for Agent and A2A execution.

Every interaction must define:

- goal and expected output;
- completion condition;
- maximum steps and retries;
- time and cost budget;
- duplicate-detection key;
- progress window;
- escalation target;
- human stop mechanism.

Execution must stop when no configured progress occurs, the same Agent-goal-input tuple recurs without progress, a resource limit is reached, authority conflicts, output violates its contract, or the next action is unauthorized.

Reusable guard implementation belongs to Enterprise SDK.
