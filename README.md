# NEXCONF

**Structured Configuration Format**

> Less repetition. Clearer structure. Smarter configuration.

NEXCONF is an experimental proposal for representing application configuration in a structured, readable, and extensible format.

The project explores ways to organize configuration into logical sections, reduce repeated property prefixes, support reusable configuration definitions, and make configuration behavior easier to understand and validate.

**Project status:** Early design / experimental  
**Specification version:** 0.1-draft  
**Implementation status:** Not yet available

## Why NEXCONF?

Application configuration is commonly represented using formats such as Java Properties, YAML, TOML, and HOCON. Each has different trade-offs.

NEXCONF is an exploration of a different configuration model, with particular attention to:

- Grouping related settings into logical sections.
- Reducing repeated configuration prefixes.
- Defining aliases and reusable values.
- Supporting application-wide configuration context.
- Making profile-specific configuration explicit.
- Defining predictable validation and override rules.

These are design goals, not claims that all features are implemented or unique. The project will compare its design with existing formats before making stronger claims.

## Conceptual example

The following is an illustrative draft. Syntax and semantics may change before a stable release.

```ini
[alias]
server := srv

[srv]
port = 8080

[srv:<ssl>]
enabled = true
keystore-type = "PKCS12"
keystore = "classpath:certs/server.p12"

[const]
service-name = "Koottu"
max-login-attempts = 5

[[dev]]
[srv]
port = 8081

[[prod]]
[srv]
port = 8443
```

The example illustrates the intended direction: related settings are grouped, and profile-specific values are visibly separated.

Consult [`specification/SPECIFICATION.md`](specification/SPECIFICATION.md) for the current draft rules. Do not assume that an example is normative unless the specification says so.

## Repository layout

```text
nexconf/
├── specification/       # Format specification and design decisions
├── nexconf-core/        # Planned parser, model, resolver and validator
├── nexconf-spring-boot/ # Planned Spring Boot integration
├── examples/            # Sample NEXCONF configuration files
├── documentation/       # Guides, design notes and decisions
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── CHANGELOG.md
```

## Project principles

1. **Explicit semantics:** every syntax feature must have a documented meaning.
2. **Predictability:** configuration resolution and precedence must be deterministic.
3. **Good diagnostics:** invalid configuration should produce actionable errors.
4. **Interoperability:** integration should not require users to abandon the Java ecosystem.
5. **Measured claims:** compare against existing formats and publish evidence for claimed benefits.

## Roadmap

- [ ] Define the core syntax and grammar.
- [ ] Define data types, escaping and comments.
- [ ] Define aliases, references and imports.
- [ ] Define profile selection and inheritance.
- [ ] Define environment context and protected-property behavior.
- [ ] Define conflict resolution and configuration precedence.
- [ ] Implement a Java parser.
- [ ] Add parser and resolver tests.
- [ ] Build Spring Boot integration.
- [ ] Publish examples and compatibility guidance.

Roadmap items are intentions, not completed features.

## Getting started

There is no stable implementation yet. At this stage, readers can review the draft specification and provide design feedback.

When an implementation becomes available, this section will contain:

- Supported Java versions.
- Installation coordinates.
- A minimal application example.
- Build and test instructions.
- Compatibility information.

## Design feedback

Please open a GitHub issue for a focused proposal, question, or bug report. Include:

- The problem you are trying to solve.
- A minimal configuration example.
- The expected behavior.
- How existing formats handle the same case, if known.

## License

The project source code is intended to be distributed under the Apache License 2.0. See [`LICENSE`](LICENSE).

The specification's licensing and any separate trademark policy should be stated explicitly before inviting external implementations or adoption.
