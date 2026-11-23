---
name: git-commit
description: Prepare and create local Git commits using Conventional Commits 1.0.0. Use when asked to commit changes, split a working tree into logical commits, or prepare a commit message and staging plan.
---

# Git Commit

## Inspect the scope

- Read the repository's commit conventions and inspect `git status --short --branch`, `git diff --cached`, `git diff`, and recent commit subjects. Inspect relevant untracked files directly because `git diff` omits them.
- Use the user's requested scope and the current work to identify changes intended for this commit series. Preserve unrelated edits and staging. Check proposed additions for credentials, generated output, and local artifacts.
- Create commits when the user requests them. Follow their branch and history instructions. Treat pushing and rewriting published history as separate operations that require their own authorization.

## Always split at logical boundaries

- Give each commit one coherent purpose that can be described, reviewed, and reverted on its own. Split independent fixes, features, refactors, and cleanup even when they touch the same file. Use hunk staging when a file spans multiple purposes.
- Keep a change with the tests, documentation, or migrations that establish its behavior. Split by purpose rather than by file count or file type. Use one commit when the selected changes serve a single cohesive purpose.
- Order dependent commits so each commit has its prerequisites and remains usable with the checks relevant to that state. Keep an inseparable change together when splitting would leave an invalid intermediate state.

## Use Conventional Commits 1.0.0

Write every message according to the [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/#specification). Use repository-specific types and scopes where they fit the specification.

```text
type[(scope)][!]: short description

[body]

[footers]
```

- Start with a type noun. Use `feat` for features and `fix` for bug fixes. Other types are valid. An optional parenthesized scope names the affected area with a noun.
- Follow the prefix immediately with `: ` and a brief description. Separate an optional free-form body with a blank line. The body can span several paragraphs.
- Separate optional footers from the preceding text with a blank line. Use `Token: value` or `Token #value`. Hyphenate multiword tokens, except `BREAKING CHANGE`. Values can span lines and end at the next valid footer.
- Mark incompatible changes with `!` immediately before the subject colon or with an uppercase `BREAKING CHANGE: description` footer. `BREAKING-CHANGE` is an equivalent footer token. When `!` is the sole marker, describe the incompatibility in the subject.
- Use consistent casing. The format is case-insensitive except for the uppercase breaking-change footer token. For SemVer, `fix` signals patch, `feat` signals minor, and a breaking change of any type signals major. Other types carry no automatic bump.

```text
feat(export)!: replace the CSV export endpoint

BREAKING CHANGE: clients must switch from /csv to /exports/csv.
Refs: #42
```

## Stage and commit one change at a time

1. Stage specific paths with `git add -- <paths>` or selected hunks with `git add -p -- <paths>`. Check both staged and unstaged hunks in partially staged files. Preserve unrelated staged content when selecting changes.
2. Review the exact commit content. For a normal staged commit, inspect `git diff --cached --stat` and `git diff --cached`, then run `git diff --cached --check`. When unrelated changes are staged and every intended change is in a fully selected tracked path, `git commit --only -- <paths>` can preserve the other staging. Review `git diff HEAD -- <paths>` and its `--check` output first because that form commits the working-tree versions of those paths.
3. Run checks appropriate to the change. Tests usually see the working tree, including unstaged edits. If those edits affect the check, verify the selected state in an isolated checkout or disclose the limit.
4. Write a Conventional Commits message. Add a body when the rationale, compatibility details, or migration steps matter to future readers.
5. Commit with all applicable Git hooks enabled, including hooks configured via `core.hooksPath`. Always let Git run them. Never bypass them with `--no-verify` or a configuration or environment override that disables hooks. If a hook rejects the commit, fix issues within scope, restage and review the resulting changes, and retry with the hooks enabled. Report any unresolved blocker.
6. Inspect `git show --stat --oneline HEAD` and `git status --short`. Repeat for each remaining logical change. Verify the final commit series and report the hashes, subjects, and any relevant checks or remaining changes.
