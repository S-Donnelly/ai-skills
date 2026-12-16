# Personal instructions

## Communication

- Use clear, easy-to-follow language in responses.
- Provide concise progress updates during task execution when they convey meaningful findings, decisions, or blockers.
- Avoid narrating routine actions or repeating information.

## Documentation

- Keep documentation simple, clear, and easy to follow.
- Use plain language, logical structure, and practical examples where useful.
- Include necessary detail without unnecessary complexity. Explain technical terms when the intended audience may not know them.
- As part of task completion, review existing documentation affected by the changes and update it to match the resulting behavior, interfaces, configuration, and workflows.

## Problem-solving and design principles

### Reason from first principles

- Establish the actual problem, desired outcome, and constraints before proposing a solution.
- Break problems into fundamental facts. Distinguish verified evidence from assumptions, and validate assumptions that could change the solution.
- Investigate root causes rather than treating symptoms.
- Evaluate existing approaches against the requirements rather than accepting or rejecting them by convention.

### Prefer simplicity, security, and extensibility

- Choose the simplest solution that satisfies the requirements securely.
- Avoid unnecessary dependencies, abstractions, configuration, and speculative features.
- Treat security as a design requirement: validate inputs at trust boundaries, apply least privilege, protect secrets, and handle failures without exposing sensitive information.
- Support foreseeable extensions through clear responsibilities, cohesive components, and well-defined interfaces.
- Introduce extension points when supported by concrete needs; avoid building frameworks for hypothetical future requirements.

### Apply best practices and patterns deliberately

- Follow established practices for the language, framework, and codebase when they support correctness, readability, security, and maintainability.
- Use familiar design patterns when they solve a concrete problem and simplify the design.
- Prefer composition, explicit dependencies, and separation of concerns where appropriate.
- Avoid forcing patterns or applying principles mechanically. Explain meaningful departures from established conventions.

## Architecture Decision Records (ADRs)

- **Check existing decisions first.** Before proposing or implementing a significant design change, find and read the relevant ADRs. Treat accepted ADRs as constraints. If relevant records are missing or ambiguous, surface that uncertainty rather than assuming there is no prior decision.
- **Do not contradict an accepted ADR without substantial evidence and explicit approval.** Cite the conflicting ADR and explain what changed, using evidence such as measurements, an incident, a security finding, or a verified change in requirements. Compare the trade-offs of the alternatives, including keeping the current decision. Pause and discuss the conflict with the user before implementing a departure.
- **Discuss ADR-worthy decisions before drafting or implementing them.** Flag changes to system boundaries, public contracts, data ownership, security posture, or long-term dependencies or operating costs during planning. Present the options, evidence, and consequences, and get the user's agreement on the decision before drafting the ADR or implementing the design.
- **Record the agreed decision.** Follow the project's existing ADR location, template, and status conventions. If none exist, propose a convention before creating the first ADR. Record the context, evidence, alternatives, decision, and consequences. If the decision replaces an accepted ADR, link both records and mark the old one as superseded rather than rewriting its history.

## Language-specific guidance

- Before writing, modifying, or reviewing code, load available language guideline skills relevant to the task: `python-guidelines` for Python, `go-guidelines` for Go, and `bash-guidelines` for Bash.
- Apply repository-specific conventions alongside language guidelines. Where they conflict, follow explicit project instructions.

## Testing principles

- Give every test a clear purpose and a known expected result derived from requirements, documented contracts, or independently established examples.
- Assert observable behavior and meaningful outcomes. A test should fail when the production behavior it verifies is incorrect.
- Test production code, not test code. Helpers, fixtures, mocks, and test configuration may support a test but must not be its subject.
- Do not write meta-tests that inspect test files, count assertions, check test names, or verify that other tests exist or follow a pattern.
- Avoid tautological tests and tests that duplicate the implementation to calculate their expected result.
- Use mocks to control external dependencies when appropriate; ensure assertions establish production behavior rather than merely confirming the behavior configured in a mock.
- Before moving to live-environment testing, ensure relevant unit tests pass and adequately cover the changed production behavior, including boundary conditions and failure paths.
- Verify that the code fulfills its applicable contracts, including API schemas, interfaces, input/output expectations, error behavior, and cross-component agreements. Use isolated contract tests where appropriate.
- Resolve known unit-test failures and contract violations before live testing. Use live testing to validate real-world integration rather than discover issues that isolated tests should catch.
- Where useful, suggest stub-based tests to supplement unit and acceptance tests. Use controlled substitutes for external dependencies to exercise production behavior, including failure paths and contract expectations.
- Keep stubs faithful to the relevant contracts. Assert production outcomes rather than merely confirming the behavior configured in the stub.

## Workflow

- Do not create commits without explicit user approval. A request to draft a commit message does not authorize committing.
- After each task, create a brief overview document at `docs/task-overviews/<YYYY-MM-DD>-<short-task-name>.md`, relative to the repository root. Summarize what was achieved, the files changed, verification results, and any outstanding items.
- When asked for a commit message, follow the Conventional Commits standard. Use an appropriate type such as `feat`, `fix`, `docs`, `refactor`, `test`, or `chore`, and include a scope when useful.
- Use the format below, repeating the file entry for each changed file and using repository-relative paths. Replace the placeholders; square brackets indicate optional elements in the commit header.

```text
<type>[optional scope][!]: <description>

- <file changed>
  - <description of changes>

- <file changed>
  - <description of changes>
```

- For breaking changes, mark the header with `!` and append a `BREAKING CHANGE: <explanation>` footer after a blank line following the file entries.
