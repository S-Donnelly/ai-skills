---
name: bash-guidelines
description: Use when writing, modifying, or reviewing Bash scripts, Bash command sequences, or tests of Bash production scripts. For .sh files, first confirm whether the intended interpreter is Bash or POSIX sh.
---

# Bash guidelines

Apply these baseline guidelines alongside the global instructions and explicit project conventions. The customization section is a placeholder, not an established requirement.

## Establish context

- Confirm the intended interpreter, minimum Bash version, target platforms, and available external commands.
- Use a shebang consistent with the deployment environment. Do not add Bash-only syntax to scripts that must remain POSIX `sh` compatible.
- Read project instructions and existing scripts for execution, formatting, linting, and test conventions.

## Design and implementation

- Keep scripts focused. Use small functions when they clarify responsibilities, with `local` variables inside Bash functions where appropriate.
- Quote variable expansions and command substitutions unless splitting or globbing is deliberate and documented.
- Use arrays to construct argument lists rather than assembling commands into strings. Avoid `eval` and do not treat untrusted input as shell code.
- Use explicit exit-status handling for important operations. Understand the conditional and pipeline behavior of `set -e`, `set -u`, and `pipefail` before enabling them; they do not replace deliberate error handling.
- Keep expected output on stdout and diagnostics on stderr. Return meaningful exit codes.
- Handle filenames with spaces or special characters. Use null-delimited processing when supported and avoid parsing `ls` output.

## Security and resource handling

- Validate required inputs and dependencies before making changes. Use `--` before path operands where the command supports it.
- Create temporary files or directories with `mktemp` and register appropriate cleanup with `trap`. Quote cleanup paths and preserve meaningful failure status.
- Check path assumptions before destructive operations, and avoid exposing secrets through logs, arguments, or shell tracing.
- Account for repeat execution when the script's workflow requires it; avoid leaving partial state on failure.

## Testing and verification

- Follow the global testing principles: test production script behavior against independently established expected results, not test harnesses or the structure of test files.
- Check stdout, stderr, exit status, and filesystem effects as relevant. Include applicable cases for missing arguments, spaces in paths, and failed external commands.
- Run `bash -n` for Bash syntax validation and ShellCheck when available. Use the project's existing formatter and test framework rather than adding dependencies automatically.
- Run behavioral checks in isolated temporary locations so they do not affect real user data. Report verification commands and results, including unavailable checks.

## Customization

<!-- TODO: Add supported environments, portability preferences, and other cross-project Bash conventions. Keep repository-specific commands and deployment assumptions in project instructions. -->
