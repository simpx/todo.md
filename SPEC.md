# todo.md — Format Specification

`todo.md` is a plain‑markdown convention for tracking tasks. It is valid CommonMark, so any editor / renderer that handles standard markdown can read and write the file. The conventions below assign structural meaning to a few markdown constructs (headings, list items, blockquotes) so that tools can present tasks as a tree with progress logs and metadata.

Version: 1.0

---

## 1. Elements

| Construct                                        | Meaning                                  |
| ------------------------------------------------ | ---------------------------------------- |
| `# [ ] xxx` / `- [ ] xxx` / `1. [ ] xxx`         | **todo** — pending task                  |
| `# [x] xxx` / `- [x] xxx` / `1. [x] xxx`         | **todo** — completed task                |
| `# xxx`     / `- xxx`     / `1. xxx`             | **category** — grouping node (no state)  |
| `> key: value`                                   | **metadata** for the nearest item        |
| `> [YYYY-MM-DD[ HH:MM]] xxx`                     | **log entry** for the nearest item       |
| `> any other line`                               | **description** (blockquote form)        |
| plain paragraph text                             | **description** (inline form)            |
| `![[path]]`                                      | **embed** — splice in another todo file  |

The checkbox must be the very first token after the list / heading marker. Only `[ ]` and `[x]` are recognised — uppercase `[X]`, dashes, dots, etc. are **not** valid.

## 2. Hierarchy

Depth is computed per element type:

- **Headings** — depth = number of `#` characters (`#` is depth 1, `##` is depth 2, …).
- **List items** — depth = (containing heading depth) + (list nesting level).
- A heading **resets** the list hierarchy. List items nested under a previous heading cannot become children of a later heading without an intervening heading.

Two items are in a parent/child relation when the child's depth is strictly greater than the parent's and there is no item of equal or smaller depth between them.

```markdown
# [ ] release v2          ← depth 1, parent of everything below
## [ ] cut RC             ← depth 2
- [ ] update changelog    ← depth 3 (heading 2 + list level 1)
  - [ ] mention migration ← depth 4 (heading 2 + list level 2)
## [ ] announce           ← depth 2, sibling of "cut RC"
```

## 3. Ownership

Every metadata line, log entry, description line and child item is **attributed to the nearest preceding todo or category** at the time it is encountered. Blockquotes belong to that nearest item regardless of indentation.

```markdown
# [ ] migrate auth
> priority: P0
> owner: alice
> [2026-05-01] kicked off design doc
A short free-form description can also go here.
> [2026-05-03] design approved
```

All four blockquote lines and the paragraph belong to `migrate auth`.

## 4. Metadata keys

Tools SHOULD recognise the following keys. Unknown keys MUST be preserved verbatim (round‑trip safe) but MAY be ignored for display.

| Key         | Value example                  | Notes                                  |
| ----------- | ------------------------------ | -------------------------------------- |
| `priority`  | `P0`, `P1`, `P2`, `P3`         | Lower number = higher priority         |
| `eta`       | `2026-05-20`, `next-week`      | Free‑form date / deadline              |
| `owner`     | `alice`, `@bob`                | Person responsible                     |
| `workspace` | `backend`, `infra/k8s`         | Project / area tag                     |
| `ref`       | `https://...`, `#123`          | External reference                     |

Tools are free to add more keys; treat the list above as the common baseline.

## 5. Log entries

A log entry is a blockquote line that starts with a bracketed date stamp:

```
> [YYYY-MM-DD] message
> [YYYY-MM-DD HH:MM] message
```

The date format is **fixed**: ISO 8601 date, optional 24h `HH:MM` time. Anything inside the brackets that doesn't match is treated as a description line, not a log.

By convention, completion of a task is marked by both flipping `[ ]` → `[x]` **and** appending `> [date] done`.

## 6. Embeds

A line consisting solely of `![[path]]` (Obsidian‑style) is replaced by the contents of the referenced file when the document is parsed:

- `path` may be absolute, `~`-relative, or relative to the file containing the embed.
- Embeds are resolved recursively. Cycles are broken (each path is included at most once).
- Tools SHOULD track the originating file/line of each embedded line so that edits can be written back to the right source.

## 7. Examples

A minimal file:

```markdown
# [ ] ship onboarding flow
> priority: P0
> eta: 2026-05-20
> [2026-05-01] design approved

## [ ] backend
- [x] schema migration
  > [2026-05-02] deployed
- [ ] email worker
  > owner: bob

## [ ] frontend
- [ ] sign-up form
- [ ] email confirmation page
```

See [`examples/example.md`](examples/example.md) for a richer demonstration.

## 8. Non‑goals

- This spec does **not** define a query language, indexing format, or sync protocol.
- It does **not** prescribe how completed tasks should be archived.
- It does **not** specify how concurrent edits are reconciled — the file is just text; use the merge tool of your choice.
