---
name: python-guidelines
description: Use when creating or organizing Python projects and packages, or writing, modifying, or reviewing Python code and tests, including .py files. Covers modern idioms, PEP 8, project structure, secure design, and isolated testing.
---

# Python guidelines

Apply these baseline guidelines alongside the global instructions and explicit project conventions. The customization section is a placeholder, not an established requirement.

## Establish context

- Check project instructions, supported Python versions, dependency configuration, and nearby code before choosing an approach.
- Use the project's existing environment, dependency manager, formatter, linter, type checker, and test runner. Do not introduce tools or dependencies solely to enforce these guidelines.

## Reference guidance and style

- Follow modern Python idioms and current official language and standard-library guidance compatible with the project's supported Python versions. Do not adopt newer syntax at the expense of compatibility.
- Follow [PEP 8](https://peps.python.org/pep-0008/) as the core style guide, including four-space indentation, descriptive naming, organized imports, appropriate whitespace, and readable control flow.
- Respect explicit project style conventions and configured formatter settings, including line length, where they differ. Avoid unrelated formatting changes or compatibility breaks solely to enforce style.
- Use the [Python Packaging User Guide](https://packaging.python.org/en/latest/) for project creation and packaging, particularly [Writing pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) and [Source versus flat layouts](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/).
- Follow the official [venv documentation](https://docs.python.org/3/library/venv.html) when creating or using standard-library virtual environments, accounting for the selected Python version and platform.

## Design and implementation

- Favor simple, clear, secure, and extensible code. Keep responsibilities focused and dependencies explicit; introduce extension points for concrete needs rather than hypothetical future requirements.
- Prefer straightforward functions and cohesive modules. Introduce classes and abstractions when they clarify responsibilities or support a concrete need.
- Use established design patterns when they solve an actual problem and improve clarity. Prefer composition over unnecessary inheritance, and choose functions, classes, dataclasses, or protocols according to the required behavior.
- Follow idiomatic Python and existing naming conventions. Use type hints where they clarify interfaces, respecting the supported Python versions and project style.
- Prefer readable iteration, comprehensions, and generators according to the task; use explicit loops when expressions become difficult to follow. Reuse suitable standard-library functionality before adding dependencies.
- Avoid mutable default arguments and unintended shared state.
- Catch specific exceptions at boundaries where they can be handled meaningfully. Preserve useful context when re-raising; do not silently swallow failures.
- Use context managers for files and other resources that require cleanup.

## Project creation and structure

- Identify whether the deliverable is an installable library, application, deployment-specific package, or standalone script before choosing a structure. Start with the smallest layout that meets its needs.
- Use `pyproject.toml` for new project configuration. For installable projects, use standardized `[project]` metadata and declare the build backend and build requirements under `[build-system]`.
- Declare supported Python versions and runtime dependencies where applicable. Separate development and test dependencies using dependency groups or the project's established supported mechanism, and follow its lockfile workflow for reproducibility.
- Prefer `src/<package>/` for installable packages when its import-isolation benefits are useful. Use a flat or deployment-specific layout when it better fits the deliverable; do not impose packaging boilerplate on simple scripts.
- Keep packages cohesive and public interfaces deliberate. Use a clear test location, commonly `tests/`, and add documentation or supporting directories only when needed.
- For packaged command-line tools, use standard entry points such as `[project.scripts]` when appropriate.
- Preserve existing project structures and dependency tooling unless restructuring or migration is part of the task. Document setup, execution, and verification commands.

## Security

- Validate untrusted input at trust boundaries. Avoid evaluating untrusted expressions or loading unsafe serialized data.
- Prefer subprocess argument lists over shell command strings. Avoid `shell=True` when inputs could be interpreted as shell syntax.
- Use parameterized database queries and keep secrets out of source code, logs, and exception messages.

## Testing and verification

- Use virtual environments when dependency isolation is useful, particularly for tests requiring third-party packages. Reuse the project's existing environment and dependency manager rather than creating redundant environments.
- If isolation is needed and no suitable environment exists, create one with the established project tool or `python -m venv .venv`, using a supported interpreter. An existing isolated container or managed test environment may already be sufficient.
- Run tests with the intended environment's interpreter or runner, such as `.venv/bin/python -m pytest` when pytest is the configured test runner, or the project's managed command. Shell activation is optional; use platform-appropriate paths.
- Install dependencies into the intended environment rather than the system Python. Keep virtual environments out of version control and make them recreatable from declared dependencies and any project lockfile.
- Follow the global testing principles: test production behavior against independently established expected results, not test helpers or the structure of test files.
- Cover relevant successful outcomes, invalid inputs, and failure paths. Use parameterized tests when they make related cases clearer.
- Control external dependencies when needed without making mocked behavior the subject of the test.
- Where useful, suggest contract-faithful stub-based tests to supplement unit and acceptance tests. Assert production outcomes, including failure paths, rather than the configured stub behavior.
- Before live-environment testing, ensure relevant unit tests pass, adequately cover the changed behavior, and verify applicable API, input/output, and cross-component contracts. Resolve known unit-test failures and contract violations first.
- For packaging changes, verify the built package can be installed and its production behavior exercised in an isolated environment, rather than relying only on imports from the source checkout.
- Run the relevant project tests and configured formatting, linting, and type checks for the change. Report the commands and results, including checks that could not run.

## Customization

<!-- TODO: Add preferred typing conventions, library policies, and other cross-project Python preferences. Keep repository-specific versions and commands in project instructions. -->
