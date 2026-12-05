---
name: design-index
description: >-
  Living design memory and concept-to-code index stored in .design-index/: maps
  user terminology to stable code anchors, tracks active decisions, and records
  ruled-out approaches to cut discovery turns and prevent regressions. Use only
  when explicitly invoked via /design-index or when the user asks to load,
  update, or commit .design-index/ cards.
---

# Design Index (`/design-index`)

Maintain a compact, living snapshot of user-owned design decisions, negative space, and domain-term-to-code landmarks in `.design-index/`.

## Contract
- **User-owned theory only**: record only decisions the user explicitly stated or agreed to, plus observed code or failure facts. Leave untouched existing code unprimed rather than inferring its intent.
- **Organic on-disk updates**: update `.design-index/` cards directly on disk during `/design-index` turns so the index improves with use and heals path drift automatically.
- **Single-writer orchestration**: parallel subagents and background workers treat `.design-index/` as **read-only** and return discovered landmarks, changes, or dead ends in their output. Only the top-level parent agent sifts those findings and writes to `.design-index/`.
- **Public yet shielded**: `.design-index/` is tracked in Git for repo clarity, while repo-root `.ignore` hides it from routine `rg`/`fd` searches during unrelated queries. Always skip `.design-index/README.md`.

---

## Step 1: Locate & Initialize `.design-index/`

1. **Anchor root**: resolve the nearest Git repo root governing the target files (`git rev-parse --show-toplevel`), falling back to the workspace root when no `.git` exists. Store all `Map:` paths relative to this root.
2. **First-time repo setup** (only when `<root>/.design-index/` does not exist yet):
   - Create `<root>/.design-index/INDEX.md` (empty file or header comment) and `<root>/.design-index/README.md` using the Human README Template below.
   - Add `.design-index/` to `<root>/.ignore` (creating `.ignore` if absent; keep it out of `.gitignore` so Git tracks `.design-index/`).

---

## Step 2: Hydrate & Align (Turn 1)

1. **Route via `INDEX.md`**:
   - If `.design-index/INDEX.md` has `≤150` lines, read it directly.
   - If it exceeds `150` lines, query it with `rg --no-ignore -i "<keywords>" .design-index/INDEX.md`.
   - For a bare `/design-index` or `/design-index continue` with no topic keywords, pick the most recently touched card via `.git/design-index/LATEST` or `git log -n 1 --name-only -- .design-index/`.
2. **Load focused cards**:
   - Open the relevant topic card(s), targeting **2–3 cards** by default (expand only when a cross-cutting task spans more).
   - Open `.design-index/global.md` **only** when a loaded card declares `Inherits: global`.
   - Skip `.design-index/README.md`.
3. **Resolve anchors**:
   - Use `Map:` paths and stable identifiers (class, function, variable, widget `objectName`, HTML `#id`/`data-testid`, config key) to jump directly to live code via targeted `read_file` or `rg -n "<symbol>" <path>`.
   - **Non-blocking drift handling**: silently repair moved paths or renamed symbols in `Map:` when encountered. If live code contradicts an `Active:` decision, keep moving and note the mismatch in one brief inline line so the user can steer naturally.
4. **Align before acting**:
   - State a compact 2–4 line alignment summary (loaded cards, active rules, ruled-out paths, frozen boundaries) and proceed directly into the user's task (architecture/planning, debugging, coding, or `/pseudocode`).
   - If no card matches, state in one line that the area is unprimed (no prior decisions recorded) and proceed without guessing intent for untouched files.

---

## Step 3: Execute & Coordinate

- **Honor negative space and boundaries**: treat `Ruled Out:` entries as closed unless their `Re-open only if:` condition is met, and keep `Frozen:` areas untouched.
- **Pair with `/pseudocode`**: when invoked with or right before `/pseudocode`, pass loaded `Map:`, `Active:`, `Ruled Out:`, and `Frozen:` straight into `/pseudocode` Stage 1 to eliminate redundant discovery.
- **Parallel subagents**: pass relevant card facts to subagents (or let them read `.design-index/` read-only) and instruct them to report new landmarks, moved symbols, and failed attempts back to the parent rather than editing `.design-index/`.

---

## Step 4: Organic Update & Sync

Whenever a `/design-index` turn establishes or revises decisions, discovers durable landmarks, hits a failed approach, completes a paired `/pseudocode` stage, or merges subagent reports:

1. **Update affected card(s) in place** (`.design-index/<slug>.md`):
   - **Replace superseded decisions**: overwrite changed `Active:` rules in place (e.g., replace double-click with single-click) and move the retired choice to `Ruled Out:` with its reason and `Re-open only if:` condition.
   - **Tag provenance on rejections**: mark `Ruled Out:` bullets `[USER]` (user rejected) or `[OBSERVED]` (tested and failed).
   - **Keep cards compact (`≤45` lines)**: omit empty sections; split a card into two focused topic cards when it outgrows one screen. Never add an `Unknowns:` section.
   - **Respect user edits**: treat manual edits or renames to cards as ground truth.
2. **Sync `INDEX.md`**:
   - Rebuild `.design-index/INDEX.md` deterministically from every topic card's `Aliases:` line and primary directory scope (1 line per card, sorted alphabetically by slug, excluding `README.md` and `global.md`).
3. **Update local latest pointer**:
   - When `.git/` exists, write the active card slug to `.git/design-index/LATEST` (stays untracked and never pollutes commits or merges).
4. **Git commit policy**:
   - Leave `.design-index/` edits on disk by default so they commit naturally alongside code or `/pseudocode` checkpoints.
   - Create a standalone `git add .design-index/ && git commit --no-verify -m "design-index: <short-summary>" -- .design-index/` commit **only** when the user asks (e.g., `/design-index commit`) or requests a standalone planning milestone commit.
5. **Report concisely**: end with 1–2 lines naming created or updated cards as clickable `file://` links.

---

## Reference Formats

### `.design-index/INDEX.md`
One line per topic card: `<slug> | <aliases> | <primary-dir>`
```markdown
- python-lessons | tutorial prose style, direct tone | docs/python/
- sentence-breakdown | "Sentence Breakdown", font-size -/+, ichimoe toggle, single-click | src/LunaTranslator/gui/
```

### `.design-index/<topic>.md`
Omit any section that has no entries. Anchor `Map:` entries to stable symbols, IDs, or tags rather than brittle raw line numbers, grouping shared directory prefixes.
```markdown
Aliases: "Sentence Breakdown", font-size -/+, ichimoe toggle, single-click
Inherits: global

Map:
- src/LunaTranslator/gui/
  - "Sentence Breakdown" panel -> sentencebreakdown.py :: SentenceBreakdownDialog
  - "Fontsize -/+" controls -> sentencebreakdown.py :: btn_font_minus, btn_font_plus
  - "Ichimoe toggle" -> translatorUI.py :: toggle_ichimoe_btn

Active:
- Single-click triggers word breakdown.
- Font-size buttons live in the top header bar, pinned right.

Tentative:
- Exploring keyboard shortcuts for cycling breakdown entries.

Ruled Out:
- Double-click activation — too slow in daily use [USER]; re-open only if accidental clicks become frequent.
- QScrollArea inside Splitter — breaks resize [OBSERVED]; re-open only if cards become fixed-height.

Frozen:
- Keep translatorUI.py main event loop unchanged during breakdown UI tweaks.
```

### `.design-index/global.md` (Optional)
Create only when repo-wide hard constraints exist (e.g., deployment target, prose rules). Loaded only by cards declaring `Inherits: global`.
```markdown
Active:
- Single-binary deployment; no external database or message broker.
- Keep documentation prose direct and technical without conversational intros.
```

### `.design-index/README.md` (Human README Template)
Generated once on repo init for human readers on GitHub; always skipped by the skill.
```markdown
# `.design-index/`

Living design notes, concept-to-code landmarks, and ruled-out approaches maintained with the [`/design-index`](https://github.com/manhattantea/design-index-skill) agent skill.

- **`INDEX.md`**: one-line-per-topic dictionary mapping domain terms to cards.
- **`<topic>.md`**: active decisions, stable code anchors, tentative ideas, and ruled-out approaches (with re-open conditions).
- **`global.md`** *(optional)*: repo-wide constraints inherited explicitly by topic cards.

This directory is listed in `.ignore` so routine CLI searches (`rg`, `fd`) skip it unless explicitly queried.
```
