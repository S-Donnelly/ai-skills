---
name: go-guidelines
description: Use when creating or organizing Go projects or modules, or writing, modifying, or reviewing Go code and tests, including .go files. Covers Effective Go, project layout, design, security, and verification.
---

# Go guidelines

Apply these baseline guidelines alongside the global instructions and explicit project conventions. The customization section is a placeholder, not an established requirement.

## Establish context

- Check project instructions, `go.mod`, any workspace configuration, and nearby code for supported versions and established patterns.
- Use existing dependencies and build, lint, and test commands. Do not introduce frameworks or tooling solely to enforce these guidelines.

## Reference guidance

- Follow [Effective Go](https://go.dev/doc/effective_go) for core language idioms, naming, formatting, control flow, interfaces, useful zero values, and resource handling.
- Effective Go does not cover all modern Go features. Consult current official language and library documentation for features such as generics and respect the project's supported Go version.
- When creating or organizing a project or module, follow [Organizing a Go module](https://go.dev/doc/modules/layout) as the primary layout reference.
- Use [golang-standards/project-layout](https://github.com/golang-standards/project-layout) as a supporting collection of community layout patterns. It is not an official Go standard; select patterns that fit the project and prefer the official module guidance where they differ.
- Consult the relevant reference sections when making unfamiliar design or layout decisions. If references cannot be accessed, report that limitation rather than claiming to have checked them.

## Design and implementation

- Favor simple, clear, secure, and extensible code. Keep responsibilities focused and dependencies explicit. Introduce abstractions and extension points for concrete needs rather than hypothetical future requirements.
- Keep packages cohesive, APIs small, and control flow explicit. Prefer composition over unnecessary abstraction.
- Use concise, descriptive package names and avoid redundant exported names such as `client.ClientManager` when a simpler name expresses the intent. Document exported APIs and relevant behavioral contracts with clear Go doc comments.
- Prefer useful zero values where practical. Keep the successful execution path easy to follow, using early returns to handle errors rather than unnecessary nesting.
- Define small interfaces where they are consumed when substitutability is needed. Do not introduce an interface for every concrete type.
- Handle errors explicitly. Add useful context when wrapping errors, preserve error identity when callers need it, and use `errors.Is` or `errors.As` where appropriate.
- Accept and propagate `context.Context` for operations that need cancellation or deadlines. Pass it explicitly, conventionally as the first parameter, rather than storing it in structs.
- Give goroutines clear ownership, cancellation, and termination paths. Protect shared state and avoid unnecessary concurrency.
- Arrange resource cleanup after successful acquisition and handle cleanup errors when they affect correctness.

## Project and module layout

- Identify whether the project is an importable library, a command, a server, or a combination before choosing its layout. Start with the smallest structure that meets its requirements.
- Initialize new modules with an intentional module path matching the intended import or repository location. Keep `go.mod` at the module root; introduce additional modules only when a concrete versioning or distribution need justifies them.
- Do not vendor dependencies for new Go projects or modules. Use Go modules and the module cache, keeping `go.mod` and `go.sum` under version control when present. For existing projects that already vendor dependencies, continue following their established vendoring workflow.
- Keep a simple package or command at the module root when sufficient. Split packages by cohesive responsibilities as the project grows.
- Use `internal/` for implementation packages that should not be externally imported. Go enforces an import boundary based on the directory containing `internal`; it is not a runtime security boundary.
- Use `cmd/<name>/` where appropriate for multiple commands, repositories combining libraries and commands, and server projects. Keep entry points focused on configuration, dependency wiring, startup, and shutdown as complexity grows.
- Expose public packages deliberately at the module root or in descriptive subdirectories. Use `pkg/` only when it adds clarity or follows an established project convention; it is optional and provides no access restriction.
- Apply supporting patterns such as `api/`, `configs/`, `scripts/`, `build/`, `deployments/`, and `docs/` only when the project needs them. Do not copy the full community layout or create empty directories speculatively.
- Keep ordinary Go tests alongside their production packages in `_test.go` files. Use `testdata/` for fixtures when appropriate and separate broader integration assets only when needed.
- Preserve established repository layouts unless restructuring is part of the task. Explain meaningful layout decisions and how the chosen structure supports current requirements.

## Security

- Validate untrusted input at boundaries and use parameterized database queries.
- Bound externally controlled work and use appropriate cancellation, deadlines, and resource limits.
- Keep secrets out of source code, logs, and returned errors.

## Testing and verification

- Follow the global testing principles: test production behavior against independently established expected results, not test helpers or the structure of test files.
- Use table-driven tests when they make related scenarios clearer; give cases meaningful names and expected outcomes.
- Cover relevant error paths and boundary conditions. Avoid timing-dependent assertions and uncontrolled network dependencies.
- Format changed Go files with `gofmt` and run the relevant project tests and configured checks. Use the race detector when concurrency changes warrant it and the environment supports it.
- Report verification commands and results, including checks that could not run.

## Customization

<!-- TODO: Add preferred error conventions, API practices, and other cross-project Go preferences. Keep repository-specific versions and commands in project instructions. -->
