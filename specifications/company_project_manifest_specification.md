# Company Project Manifest Specification

**Version:** 0.1.0  
**Status:** Draft  

## Responsibility

Define the complete independently deliverable Company Project artifact inventory.

The manifest must identify:

- Company World and Specification versions;
- workflows, scripts, Skills, Agents, adapters, policies, memory definitions, tests, and evidence;
- every Runtime dependency with code class, version, checksum, owner, credential owner, and Runtime necessity;
- company-owned identities and configuration;
- unresolved risk and approval references;
- Factory Detachment test results.

No Company-Specific Code may be owned only by Enterprise SDK or Enterprise Projects. No Factory Internal Code may be required for normal Runtime.

Machine contract: `schemas/company_project_manifest.schema.json`.
