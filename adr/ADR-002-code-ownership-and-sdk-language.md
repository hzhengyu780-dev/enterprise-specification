# ADR-002: Three-Class Code Ownership and Python SDK

**Status:** Approved  
**Approval Class:** Major  
**Owner:** Architect Agent  
**Approved By:** Human Authority  
**Approved At:** 2026-07-11  

## Problem

The boundary between Factory platform code and Company business code was not explicit. Without classification, company meaning could leak into reusable SDK code or Company Runtime could depend on live Factory services.

## Decision

Classify code as:

1. Factory Internal Code;
2. Deliverable Runtime Capability;
3. Company-Specific Code.

Company-specific business meaning always belongs to the independent Company Project. Company-neutral Runtime capability belongs to Enterprise SDK and may be delivered as a pinned artifact. Factory Internal Code must not be required during normal Company Runtime.

Use Python as the initial Enterprise SDK language. Keep Constitution and Specification language-neutral where implementation language is not authoritative.

Do not create an `enterprise-platform` repository in the first version.

## Consequences

- Company Runtime may depend on a pinned SDK artifact but not live Factory authority, credentials, private context, or construction services.
- Company Project Manifest records artifact class, version, checksum, owner, credential owner, and Runtime necessity.
- A future shared multi-company Runtime platform requires a new Major ADR.

## Validation

Validate code ownership in SDK tests and Factory Detachment tests.
