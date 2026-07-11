# Repository Compatibility

**Version:** 0.1.0  
**Status:** Draft  

## Compatibility Matrix

| Repository | Version | Requires |
|---|---:|---|
| Enterprise Constitution | 0.4.0 | none |
| Enterprise Specification | 0.1.0 | Constitution >= 0.4.0 |
| Enterprise SDK | 0.1.0 | Specification >= 0.1.0; Constitution >= 0.4.0 |
| Enterprise Projects | 0.1.0 | SDK >= 0.1.0; Specification >= 0.1.0; Constitution >= 0.4.0 |

Cross-repository work must stop when required versions are absent, unsupported, or ambiguous.

Every repository must expose its version and required upstream versions in a machine-readable manifest.
