# Context and Memory Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define what an Agent may read, retrieve, retain, write, forget, and cite.

## Required Boundaries

- company, role, case, time, and data scope;
- authoritative sources and retrieval order;
- working-memory retention and expiry;
- persistent-memory write authority;
- evidence required for writes;
- version and validity filtering;
- redaction and privacy;
- prohibited sources;
- failure behavior when evidence is insufficient.

Retrieval should prefer structured references and exact identifiers before semantic retrieval. RAG is optional implementation, not an authority source.

Machine contract: `schemas/context_memory_contract.schema.json`.
