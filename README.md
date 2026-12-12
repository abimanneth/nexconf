# 🚀 NEXCONF

### 🌈 Structured Configuration Format

**Less Repetition. Clearer Structure. Smarter Configuration.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-NEXCONF-6C63FF?style=for-the-badge" alt="Project NEXCONF" />
  <img src="https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge" alt="Experimental status" />
  <img src="https://img.shields.io/badge/Specification-0.1--draft-blue?style=for-the-badge" alt="Specification 0.1 draft" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge" alt="Apache 2.0 license" />
</p>

---

## 💡 What is NEXCONF?

**NEXCONF** is an experimental proposal for representing application configuration in a structured, readable, and extensible format.

The project explores ways to organize configuration into logical sections, reduce repeated property prefixes, support reusable configuration definitions, and make configuration behavior easier to understand and validate.

### 📌 Project Information

| Attribute | Details |
|---|---|
| Project | NEXCONF |
| Full Name | Structured Configuration Format |
| Project Status | 🟠 Early Design / Experimental |
| Specification | `0.1-draft` |
| Implementation | 🔴 Not yet available |
| Primary Ecosystem | Java |
| Planned Integration | Spring Boot |

---

## 🎯 Why NEXCONF?

Application configuration is commonly represented using formats such as Java Properties, YAML, TOML, and HOCON. Each has different trade-offs.

NEXCONF explores a different configuration model, with particular attention to:

- 📂 Grouping related settings into logical sections.
- 🔁 Reducing repeated configuration prefixes.
- 🔗 Defining aliases and reusable values.
- 🌍 Supporting application-wide configuration context.
- ⚙️ Making profile-specific configuration explicit.
- 🛡️ Defining predictable validation and override rules.

> These are design goals, not claims that all features are implemented or unique. The project will compare its design with existing formats before making stronger claims.

---

## 🧪 Conceptual Example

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

### ✨ Design Direction

- 🧩 Related settings are grouped.
- ♻️ Reusable configuration concepts are explored.
- 🔀 Profile-specific values are visibly separated.
- 📖 Configuration structure is intended to be easier to understand.

📚 See [`specification/SPECIFICATION.md`](specification/SPECIFICATION.md) for the current draft rules.

**Note:** Do not assume that an example is normative unless the specification says so.

---

## 🏗️ Repository Architecture

```text
nexconf/
│
├── 📁 specification/
│   └── SPECIFICATION.md
│
├── 📁 nexconf-core/
│   └── README.md
│
├── 📁 nexconf-spring-boot/
│   └── README.md
│
├── 📁 examples/
│   └── README.md
│
├── 📁 documentation/
│   └── README.md
│
├── 📄 README.md
├── 📄 LICENSE
├── 📄 CONTRIBUTING.md
└── 📄 CHANGELOG.md
```

### 📦 Planned Modules

| Module | Responsibility |
|---|---|
| `specification` | Format specification and design decisions |
| `nexconf-core` | Parser, model, resolver and validator |
| `nexconf-spring-boot` | Planned Spring Boot integration |
| `examples` | Sample NEXCONF configuration files |
| `documentation` | Guides, design notes and decisions |

---

## 🧭 Project Principles

| Principle | Description |
|---|---|
| 🎯 Explicit Semantics | Every syntax feature must have a documented meaning. |
| 🔒 Predictability | Configuration resolution and precedence must be deterministic. |
| 🔍 Good Diagnostics | Invalid configuration should produce actionable errors. |
| 🔌 Interoperability | Integration should not require users to abandon the Java ecosystem. |
| 📊 Measured Claims | Compare against existing formats and publish evidence for claimed benefits. |

---

## 🛣️ Development Roadmap

### Phase 1 — Specification Design

- [ ] Define the core syntax and grammar.
- [ ] Define data types, escaping and comments.
- [ ] Define aliases, references and imports.
- [ ] Define profile selection and inheritance.
- [ ] Define environment context and protected-property behavior.
- [ ] Define conflict resolution and configuration precedence.

### Phase 2 — Core Engine

- [ ] Implement a Java parser.
- [ ] Add parser and resolver tests.
- [ ] Implement configuration validation.
- [ ] Develop useful error diagnostics.

### Phase 3 — Framework Integration

- [ ] Build Spring Boot integration.
- [ ] Publish practical application examples.
- [ ] Add compatibility guidance.

> 📝 Roadmap items are intentions, not completed features.

---

## 🚀 Getting Started

**Current status:** There is no stable implementation yet.

At this stage, readers can review the draft specification and provide design feedback.

When an implementation becomes available, this section will contain:

- ☕ Supported Java versions.
- 📦 Maven installation coordinates.
- 🧪 A minimal application example.
- 🔧 Build and test instructions.
- 🔄 Compatibility information.

---

## 🤝 Design Feedback

Technical feedback and constructive discussions are welcome.

Please open a GitHub issue for a focused proposal, question, or bug report.

Include:

1. The problem you are trying to solve.
2. A minimal configuration example.
3. The expected behavior.
4. How existing formats handle the same case, if known.

---

## 📜 License

The project source code is intended to be distributed under the **Apache License 2.0**.

See [`LICENSE`](LICENSE) for details.

The specification's licensing and any separate trademark policy should be stated explicitly before inviting external implementations or adoption.

---

<p align="center">
  <b>🚀 NEXCONF — Structured Configuration Format</b>
  <br/>
  <i>Less Repetition. Clearer Structure. Smarter Configuration.</i>
</p>

<p align="center">
  <sub>Designed and developed by Abi Varghese Manneth</sub>
</p>