# Contributing to NEXCONF

Thank you for taking an interest in NEXCONF.

NEXCONF is an early-stage design project. Contributions are welcome, but changes to syntax or semantics should be discussed before implementation so that the format remains consistent.

## Before contributing

1. Read the current draft in `specification/SPECIFICATION.md`.
2. Search existing issues and discussions.
3. For a new feature, open an issue describing the problem before submitting a pull request.
4. Keep proposals small and explain their trade-offs.

## What can be contributed?

- Specification clarification.
- Syntax and grammar proposals.
- Examples and documentation.
- Parser and validator implementation (when implementation work begins).
- Tests and bug reports.
- Comparisons with existing configuration formats.

## Reporting an issue

Include:

- A clear title.
- The NEXCONF draft version or commit.
- A minimal input example.
- Expected behavior.
- Actual behavior, if an implementation exists.
- Relevant error output and environment details.

Do not include passwords, private keys, tokens, production secrets, or confidential configuration data.

## Proposing a syntax change

A syntax proposal should answer:

1. What problem does it solve?
2. Why are existing constructs insufficient?
3. What is the proposed syntax?
4. What is the exact meaning of the syntax?
5. How does it interact with aliases, imports and profiles?
6. What happens for invalid or conflicting input?
7. Can the proposal be parsed without ambiguous interpretation?
8. What are the compatibility implications?

Include positive and negative examples.

## Pull request guidelines

- Keep each pull request focused.
- Update the specification when behavior changes.
- Add or update examples.
- Add tests for parser or resolver behavior when applicable.
- Do not introduce undocumented syntax.
- Explain design trade-offs in the pull request description.
- Avoid unrelated formatting or naming changes.

## Development expectations

The planned implementation is Java-based. Until build instructions are published, do not assume module APIs or internal architecture are stable.

When implementation work begins, each pull request should pass the repository's documented build, formatting and test checks.

## Design principles

Contributions should support:

- Explicit and deterministic behavior.
- Readable configuration.
- Useful diagnostics.
- Backward compatibility where practical.
- Clear separation between specification and implementation.
- Honest comparisons with established formats.

## Contributor recognition

Contributors will be credited through the repository's commit history and, where appropriate, release notes.

By submitting a contribution, you agree that it is submitted under the project's stated license, subject to any separate written agreement. If you are unable to make that contribution under those terms, state this clearly before submitting it.

## Code of conduct

Be respectful, constructive and welcoming. Critique ideas and implementations, not people. Harassment, personal attacks and discriminatory behavior are not acceptable.
