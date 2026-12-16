---
name: daily-status
description: Use when asked for a daily status, daily update, standup notes, or a snapshot of today's work. Ask which repositories to inspect, then summarize task overviews and local Git evidence for the user's team standup.
---

# Daily status

Create a concise snapshot of the user's work for their team's daily standup. Gather evidence on demand from task overviews and read-only local Git inspection. This skill does not track activity in the background or have automatic access to other sessions.

## 1. Establish scope

- Before inspecting repositories, ask: "Which repositories should I include in today's standup update? Please provide their local paths or names."
- If the user has already explicitly listed repositories in the current request, use that list without asking again. Resolve ambiguous names or paths with the user; do not assume the current repository or scan all nearby projects.
- Default to today's local calendar date, from local midnight to the current time. Determine the date and timezone from the environment; ask if the user's intended timezone is unclear. Use a different reporting period when requested and state the date and timezone in the result.
- Identify the user's Git author identity or aliases from available context and repository configuration where possible. Ask if attribution is ambiguous. Do not attribute every contributor's commits or shared working-tree changes to the user.
- Default to returning the update in chat. Save a status document only when requested, confirming its destination if unspecified.

## 2. Read task overviews

For each selected repository:

- Read applicable project instructions, then inspect `docs/task-overviews/` for the reporting date. Use an alternative location if the project documents one.
- Read the matching documents for outcomes, investigations, changed files, verification results, blockers, and outstanding work. Include untracked overview files where available.
- Treat filenames as discovery hints rather than proof of when work happened. Check any dates, timestamps, authorship, and status recorded inside the documents, and distinguish historical work from today's activity.
- Corroborate material claims with Git evidence where possible. A clean working tree does not invalidate a documented investigation, decision, or completed task.
- If task overviews are missing or incomplete, continue with Git inspection and disclose the evidence gap. Do not create or amend overviews in the inspected repositories to fill it.

## 3. Inspect local Git evidence

Use read-only commands in each repository, quoting paths and specifying the working directory. For example:

```bash
git --no-optional-locks -C "<repo>" rev-parse --show-toplevel
git --no-optional-locks -C "<repo>" status --short --untracked-files=normal
git -C "<repo>" log --all --since-as-filter="<start-with-timezone>" --until="<end-with-timezone>" --format=fuller --stat
git -C "<repo>" diff --stat
git -C "<repo>" diff --cached --stat
```

- Inspect locally available branches and remote-tracking refs; `--all` does not contact remotes. Narrow history to the user's confirmed author identities where appropriate and deduplicate commits reachable from multiple refs.
- Git's time filters use committer dates. Inspect author and committer dates when they differ; rebases, cherry-picks, or merges can make older work appear recent. Do not describe inherited or other contributors' changes as the user's work.
- Read relevant commit messages and use targeted `git show`, `git diff`, and `git diff --cached` inspection to establish what changed. Start with summaries and inspect only the detail needed to understand outcomes.
- Include staged, unstaged, and relevant untracked work. Read untracked source or documentation selectively, excluding generated artifacts, installed dependencies, and secrets.
- Working-tree changes have no reliable work date or author. Link them to dated task overviews or user confirmation; otherwise label them as current work with timing or ownership unconfirmed rather than claiming they were done today. Modification times alone are not proof.
- Do not fetch, pull, switch branches, stage, commit, reset, clean, install dependencies, or run tests as part of gathering status. Use existing recorded verification evidence and make clear that it was reported rather than rerun.
- If a path is not a Git repository, still use available task overviews and report that Git evidence is unavailable. For inaccessible repositories, continue with the rest and identify the missing scope.

## 4. Synthesize the snapshot

- Group related activity into meaningful outcomes and identify the project for each bullet. Consolidate overview and Git evidence without counting the same work twice.
- Separate completed work from investigations and work in progress. Writing code, committing, passing tests, and deploying are distinct milestones; claim only those supported by evidence.
- Prioritize what was achieved, why it matters, and the current position. Summarize supporting tasks without listing every file or command.
- Include verification when it materially supports an outcome. Do not infer that checks passed merely because tests were added or a commit exists.
- Include blockers and next steps only when documented or supplied by the user. Mark older outstanding items as unconfirmed if their current status is unknown.
- Use plain, concise language suitable for the team. Omit credentials, sensitive payloads, and unnecessary internal identifiers.
- Do not invent missing activity or claim a complete record of the user's day. Note significant coverage gaps and ask a focused follow-up if needed to avoid a misleading summary.

## 5. Default output

Use this structure, omitting empty sections. Keep the update brief but cover the meaningful outcomes across the selected repositories.

```markdown
# Daily status — YYYY-MM-DD

Period: <start to end, timezone>
Repositories: <selected project names>

## Today

### Completed
- [Project] Outcome achieved and relevant verification.

### Investigated / progressed
- [Project] What was explored or advanced and its current position.

### Blockers / decisions needed
- [Project] Issue, impact, and the action or input needed.

## Next
- [Project] Known next step.

## Coverage notes
- Missing evidence or uncertainty about timing, ownership, or completion.
```

If no activity can be established for the period, say so and explain the available coverage rather than filling the sections with assumptions. Keep supporting overview paths and commit IDs available for follow-up; include them in the update only when useful or requested.
