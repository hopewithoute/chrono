# Chrono Skills

Chrono is a small Agent Skills suite for feature-continuity documentation in AI-assisted software development.

It treats code as the current implementation truth, tests as behavior truth, PRDs/specs as intent truth, and feature chronicles as the continuity layer that preserves why, when, and how a feature evolved.

## Included skills

| Skill | Use when |
|---|---|
| `chrono-prd-indexer` | Convert a PRD/spec into a feature index, initial feature memories, and suggested implementation slices. |
| `chrono-feature-loader` | Load only the relevant feature-scoped memory before implementing or reviewing a change. |
| `chrono-repo-mapper` | Backfill an existing repository into feature chronicles, decision vaults, implementation maps, and test maps. |
| `chrono-session-updater` | Convert a work session, conversation, diff, commit, or PR into a proposed feature chronicle update. |
| `chrono-drift-detector` | Compare PRD/spec, chronicle, implementation, and tests to detect spec drift or behavior drift. |
| `chrono-decision-promoter` | Decide whether a feature-level decision should remain local or be promoted into an ADR. |

## Suggested lifecycle

```text
PRD/spec
  -> chrono-prd-indexer
  -> feature index + initial memory
  -> chrono-feature-loader
  -> implement small slice
  -> chrono-session-updater
  -> human approves proposed memory update
  -> next slice

Existing codebase
  -> chrono-repo-mapper
  -> draft chronicles
  -> human review
  -> accepted feature memory

Maintenance/change request
  -> chrono-feature-loader
  -> implement/fix/review
  -> chrono-session-updater
  -> chrono-drift-detector when behavior/spec changes
  -> chrono-decision-promoter when a decision becomes architectural
```

## Core artifacts

Recommended repository convention:

```text
docs/
  features/
    FEATURE_INDEX.md
    <feature-slug>/
      prd.md
      feature-chronicle.md
      current-behavior.md
      decision-vault.md
      implementation-map.md
      test-map.md
      risks-and-open-questions.md
      evolution-log.md
  adr/
    0001-example-decision.md
```

## Principle

Do not preserve every raw thought. Preserve curated continuity:

```text
fact        = supported by code, tests, docs, PR, issue, or commit
inference   = plausible rationale, explicitly labeled
assumption  = unverified belief, requires review
decision    = accepted direction with rationale and consequence
```
