# `/design-index` — Living Design Memory & Concept-to-Code Index Skill

A language-agnostic skill that maintains a compact, living snapshot of user-owned design decisions, domain-term-to-code landmarks, and ruled-out approaches ("negative space") inside a tracked `.design-index/` folder.

Built around Peter Naur's *Programming as Theory Building*: the thinking lives with the user, while code is only one projection of it. `/design-index` helps an agent align quickly on planning, debugging, or coding—alone or paired with `/pseudocode`—without re-discovering the same files or re-proposing rejected ideas every session.

---

## Installation

Install globally with the [Skills CLI](https://skills.sh/):

```bash
npx skills add manhattantea/design-index-skill -g
```

Invoke explicitly with `/design-index`.

---

## How It Works

1. **Hydrate & Align (`/design-index <task, bug, or design question>`)**: reads `.design-index/INDEX.md`, loads the 2–3 matching topic cards (plus `global.md` only when inherited), jumps straight to live code via stable symbol/tag anchors, and aligns before planning or editing.
2. **Organic Updates**: as decisions evolve (e.g., switching double-click to single-click), `/design-index` updates affected cards directly on disk, moves retired approaches into `Ruled Out:` with `Re-open only if:` triggers, repairs moved `Map:` paths silently, and re-syncs `INDEX.md`.
3. **Public Yet Shielded**: `.design-index/` is tracked in Git with a human-facing `README.md` for GitHub readers, while repo-root `.ignore` hides it from routine `rg`/`fd` searches during unrelated queries.

---

## Layout

```text
.ignore                           # includes `.design-index/` so routine rg/fd skip it
.design-index/
  README.md                       # human-facing explainer (skipped by the skill)
  INDEX.md                        # derived 1-line-per-card concept dictionary
  global.md                       # optional repo-wide constraints (explicit `Inherits: global`)
  <topic>.md                      # ≤45-line living snapshot card per feature/subsystem
```

### Example Card (`.design-index/sentence-breakdown.md`)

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

---

## Key Behaviors

- **Zero-assumption epistemology**: records only user-stated/agreed decisions and observed facts; never guesses intent for untouched existing code.
- **Stable anchors**: maps domain terms to repo-relative paths plus class/function/variable/HTML/UI identifiers rather than brittle raw line numbers.
- **Parallel-agent safe**: subagents read `.design-index/` read-only and report findings back to the parent orchestrator, which merges updates into cards and re-syncs `INDEX.md`.
- **Pairs with `/pseudocode`**: hydrates `Map:`, `Active:`, `Ruled Out:`, and `Frozen:` directly into Stage 1, then updates touched cards as work wraps up.
- **On-demand commits**: leaves updates on disk to travel with normal or `/pseudocode` commits; creates a standalone `design-index: <summary>` commit when requested (`/design-index commit`).
