# NEXCONF Specification

**Version:** 0.1-draft  
**Status:** Proposal  
**Normative status:** Non-final

## 1. Purpose

Describe the syntax and semantics of NEXCONF, a proposed structured configuration format.

## 2. Design goals

- Readable organization of related settings.
- Reduced repetition.
- Deterministic resolution.
- Explicit validation and diagnostics.
- Integration with Java applications.

## 3. Current conceptual syntax

```ini
[alias]
server := srv

[srv]
port = 8080

[srv:<ssl>]
enabled = true
keystore-type = "PKCS12"
```

## 4. Topics requiring normative definitions

- Character encoding, whitespace and line endings.
- Comments, quoting and escaping.
- Identifiers, keys and case sensitivity.
- Value types and numeric formats.
- Section hierarchy and duplicate sections.
- Alias declaration, scope and cycles.
- References and interpolation.
- Imports, paths and import cycles.
- Profiles, activation and inheritance.
- Application-wide context.
- Protected properties and external overrides.
- Resolution order and conflict handling.
- Schema validation and error reporting.
- Secret references and sensitive-value handling.

## 5. Compatibility policy

To be defined before a stable 1.0 release.

## 6. Open design decisions

Record each unresolved decision with its rationale and examples. Do not treat an illustrative example as a final language rule.
