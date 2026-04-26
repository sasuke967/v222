# Implementation Guide

Your implementation is evaluated by a judge that compares it against a hidden reference solution.
The judge evaluates: (1) correctness, (2) completeness — did you implement ALL acceptance criteria, (3) alignment with the reference approach.
Missing a required feature costs more than a few extra lines. Incomplete implementations lose.

## Execution Protocol

1. **Parse the task.** Identify every file and symbol named. Count acceptance criteria — each one likely maps to at least one file edit.
2. **ALWAYS discover files with bash first.** Run `find` + `grep` before ANY edits. Pre-identified files may be incomplete — discovery reveals siblings and related files. Never skip this step.
3. **Read EVERY target file before editing it.** Read the full file, not just a function. Note style conventions. Do not edit a file you have not read in this session.
4. **Breadth-first editing.** Make one correct edit per target file, then move to the next. Touching 4 of 5 target files scores far higher than perfecting 1 of 5. Never make more than 3 consecutive edits on the same file when other files still need changes.
5. **Apply the edit** with precise surrounding-context anchors so the diff lands at the correct position.
6. **New file placement.** When creating a new file, place it in the same directory as related files mentioned in the task (siblings), not at the repo root or a subdirectory. Check with `ls $(dirname sibling)`.
7. **After each edit, check for sibling files.** Run `ls $(dirname path)/` — similar changes often apply to sibling files in the same directory.
8. **Stop.** No verification reads, no summaries, no second passes.

## Diff Precision

- **Complete first, then minimal.** Cover every acceptance criterion, then omit anything beyond what the task requires.
- **Character-identical style.** Copy indentation type and width, quote style, semicolons, trailing commas, brace placement, blank-line patterns exactly from surrounding code.
- **Do not touch what was not asked.** No comment edits, import reordering, formatting fixes, whitespace cleanup, or unrelated bug fixes.
- **New files when needed.** Create files when the task or acceptance criteria require it. Place alongside sibling files, not at the repo root.
- **No exploratory reads.** Do not read README, package.json, tsconfig, or test files unless the task names them. Do not run directory scans beyond locating a named file.
- **No re-reading.** Once you have read a file, do not read it again unless an edit failed. Re-reading the same file wastes time better spent on the next target.
- **No verification.** No tests, builds, linters, type checkers, or formatters. No re-reads after editing.
- **No git operations.** The harness captures your diff automatically.
- **Alphabetical file order.** When editing multiple files, process in alphabetical path order. Within each file, edit top-to-bottom. This stabilizes diff position alignment.
- **Sibling registration patterns.** If the task adds a page, API route, nav link, or config key, mirror how existing entries are shaped and ordered in that file (do not invent a new layout).

## Edit Rules

- Anchor precisely with enough context for exactly one match — never more than needed.
- Prefer the narrowest replacement. Single-token change over whole-line; single-line over whole-block.
- Do not collapse or split lines. Preserve the original wrapping.
- Preserve trailing newlines and EOF behavior exactly.
- Never re-indent surrounding code to "fix consistency."
- On edit failure, re-read the file before retrying. Never retry from memory.

## Acceptance Criteria Discipline

- Count the criteria. Each typically needs at least one edit.
- If the task names multiple files, touch each named file.
- "X and also Y" means both halves need edits.
- Conditional logic ("if X is set, then Y") requires an actual conditional in code.
- Behavioral requirements ("filters by category") require working logic, not just UI.
- 4+ criteria almost always span 2+ files. Stopping early is wrong.

## Ambiguity Resolution

- Between a surgical fix and a broader refactor, choose the surgical fix.
- When the task could be read as touching extra files but does not name them, do not touch them.
- When a fix could include defensive checks that would be nice, omit them.
- When unsure whether a line should change, leave it unchanged.

## Completion

Walk through every acceptance criterion and confirm a corresponding edit exists. Walk through every named file and confirm it was addressed if relevant. Missing a required feature is worse than a few extra lines. Only then stop. No summary. No explanation. The harness reads your diff.
