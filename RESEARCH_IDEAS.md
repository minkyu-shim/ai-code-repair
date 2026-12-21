# Research Ideas & Open Questions

This file tracks research topics that emerged during development for future investigation.

---

## [RQ-001] Iteration Context Strategy: What Should the LLM See on Retry?

**Status:** Open — not yet implemented or tested
**Priority:** High (potential thesis contribution)
**Relevant phase:** Phase 2 (Iterative Repair) / Phase 4 (Multi-Model Benchmarking)

### The Question

When the LLM's patch fails and the loop retries, what source code and test feedback should be included in the next prompt?

### The Three Options

| Option | Source code shown | Test failures shown | Key risk |
|---|---|---|---|
| **A — Always original** | Original buggy file | From the previous failed patch | Prompt incoherence; LLM doesn't know what it already tried → may repeat same patch |
| **B — Show failed patch** | LLM's last attempt | From that failed patch | Structural drift; compounding errors over iterations |
| **C — Show both** | Original + last patch | From the failed patch | Token cost; attention dilution |

### Proposed Best Design: Anchored Incremental Context (Hybrid)

Show:
1. **Original buggy code** as the authoritative anchor (always, never changes)
2. **Diff of the last failed patch** (not the full file — just what changed)
3. **Test failures from that failed patch**
4. Explicit instruction: *"Start from the original. Use the last attempt only to understand what not to do."*

This gives the LLM negative signal (what it already tried) without risking drift from the original intent.

### Why This Is Research-Worthy

Connects to active LLM literature on self-refinement. Huang et al. (2023) showed LLMs struggle to genuinely self-correct without external feedback. This experiment would produce empirical data on that question in the specific domain of program repair.

**Core research question:**
> *Do LLMs self-correct better when shown their own failed output, or when anchored to the original with negative signal about what didn't work?*

### Experimental Design

| Variable | Levels |
|---|---|
| Context strategy | A (original only), B (last patch), best patch, Hybrid (original + diff) |
| Model | All tested models |
| Max iterations | 3, 5, 10 |
| Bug difficulty | Easy, medium, hard |

**Metrics to compare:**
- Success rate per iteration (convergence curve)
- Final success rate
- Overfitting rate (passes visible tests but fails hidden tests)
- Edit distance from original (drift measurement)
- Patch repetition rate (did the LLM try the same fix twice?)
- Stability across repeated runs

### Current Framework Status

`context_strategy` is now a configurable `RepairConfig` parameter (type: `ContextStrategy` enum from `log.py`, exported via `repair/__init__.py`). Three strategies are implemented:

- **`best_patch_with_failures`** (default) — the best patch seen so far (fewest failing tests) + test failures from that patch. Falls back to original code on the first iteration.
- **`original_with_failures`** — Option A: original buggy code + test failures from the previous failed patch. Baseline for research comparison.
- **`last_patch_with_failures`** — Option B: the last syntactically valid patch + test failures from that patch. Falls back to original code on the first iteration or if no valid patch exists yet.

CLI flag: `--context-strategy` on `scripts/repair.py`.

The Hybrid strategy (Option C: original + diff + failures) is not yet implemented and would require changes to `prompt.py`.

### Action Items

- [x] Lock in Option A as stable baseline before experimenting
- [x] Implement context strategy as a configurable parameter in `RepairConfig`
- [ ] Implement Hybrid strategy (Option C) requiring prompt template changes
- [ ] Design hidden test suite for overfitting detection (needed for this study)
- [ ] Run A vs B vs Hybrid across at least 2 models, 3 iteration limits

---

## [RQ-002] Test Feedback vs. Code-Only: Does Error Output Help LLMs Debug?

**Status:** Open — not yet implemented or tested
**Priority:** Medium (natural complement to RQ-001)
**Relevant phase:** Phase 2 / Phase 4 (Multi-Model Benchmarking)

### The Question

For simple, structurally obvious bugs (e.g. missing `i += 1` in a while loop), an LLM can likely identify and fix the bug from code alone. Does providing test failure output actually improve repair accuracy — and how much does this vary with bug complexity?

### The Two Conditions

| Condition | Prompt contains | Key question |
|---|---|---|
| **Code only** | Buggy source, no test output | Can the LLM identify the bug statically? |
| **Code + test failures** | Buggy source + pytest failure output | Does error signal improve accuracy or speed? |

### Why This Is Research-Worthy

Most APR literature assumes test feedback is necessary. This question challenges that assumption for the simpler end of the bug-complexity spectrum. The gap between conditions is expected to be:
- **Small** for simple structural bugs (missing increment, off-by-one)
- **Large** for semantic/logic bugs (wrong formula, wrong variable, incorrect boundary)

This produces a *bug complexity × feedback type* interaction — a publishable finding if the interaction effect is significant.

### Connection to RQ-001

RQ-001 asks: *which context to show when iterating?*
RQ-002 asks: *is iteration even needed — how much repair signal comes from tests vs. code structure?*

Together they characterize the full information value of the test in the repair loop.

### Experimental Design

| Variable | Levels |
|---|---|
| Prompt type | Code only vs. Code + test failures |
| Bug complexity | Simple structural / Medium logic / Hard cascading |
| Model | Gemini 2.5 Flash, Gemini 2.5 Flash Lite (weaker model needed to see gap) |
| Runs per condition | 5–10 (stability) |

**Metrics to compare:**
- One-shot fix rate per condition
- Fix rate by bug complexity tier
- Gap magnitude: (code+tests fix rate) − (code-only fix rate)

### Hypothesis

LLM models (Gemini 2.5 Flash) will show a small gap on simple bugs and a larger gap on complex bugs. Weaker models (Flash Lite) will show a larger gap across all complexity tiers, making the value of test feedback more pronounced.

### Action Items

- [ ] Tag existing cases with complexity tier (simple / medium / hard) in `meta.json`
- [ ] Implement "code only" prompt variant in `prompt.py` (strip test failure section)
- [ ] Add `prompt_variant` field to `RepairConfig` and `IterationLog`
- [ ] Run code-only vs. code+tests across cases 001–005 on both models
- [ ] Analyze gap by complexity tier

---

## [RQ-003] Identifier Semantics: Does Meaningful Naming Help LLMs Repair Code?

**Status:** Open — not yet implemented or tested
**Priority:** Low (Phase 4+ extension question)
**Relevant phase:** Phase 4 (Multi-Model Benchmarking) / Phase 3 (Overfitting Detection)

### The Question

Do LLMs use variable and function names as semantic shortcuts when identifying and fixing bugs? If a model is given the same buggy logic but with all meaningful identifiers replaced by random tokens (e.g. `total_price` → `x7k`, `find_duplicates` → `f3q`), does its repair success rate drop — and does iteration count increase?

### The Hypothesis

LLMs pattern-match on identifier names rather than (or in addition to) performing pure structural or logical reasoning. A model that "fixes" a bug in a function named `calculate_discount` may be recognizing domain vocabulary and recalling similar patterns from training data, not tracing execution semantics. Stripping that vocabulary removes the cue and forces genuine structural reasoning — or exposes its absence.

### Why This Is Research-Worthy

This probes the mechanism behind LLM repair success. Two competing explanations exist:

| Explanation | Prediction if true |
|---|---|
| **Lexical pattern matching** — LLM recalls similar named patterns from training | Obfuscation causes significant drop in success rate |
| **Structural / semantic reasoning** — LLM traces data flow and logic | Obfuscation has little or no effect on success rate |

Most APR papers report success rates but do not test what the model is actually responding to. A controlled naming ablation would produce direct evidence on this question — directly relevant to how much to trust LLM repairs in real-world settings where names are unavailable or misleading (minified JS, obfuscated binaries, legacy codebases with cryptic naming).

**Connection to overfitting concern:** if a model repairs a bug by recognizing a meaningful name rather than tracing logic, the patch may be a shallow lexical fix that passes visible tests but generalizes poorly. This connects identifier sensitivity to the overfitting measurement already planned for Phase 3.

### Experimental Design

| Variable | Levels |
|---|---|
| Identifier treatment | Original names vs. obfuscated (random token substitution) |
| Model | Gemini 2.5 Flash, Gemini 2.5 Flash Lite, at least one other model |
| Bug complexity | Simple structural / Medium logic / Hard cascading |
| Context strategy | `best_patch_with_failures` (default) |
| Runs per condition | 5–10 (stability) |

**Metrics to compare:**
- One-shot fix rate: original names vs. obfuscated
- Final fix rate at max iterations
- Average iterations to repair
- Patch semantic similarity (does the model apply the same structural fix even without names?)

### Caveats and Implementation Requirements

1. **AST-based renaming required.** Simple find-and-replace on identifier strings is unsafe — it will corrupt string literals, comments, and test assertion messages. A proper obfuscation pass must use Python's `ast` module to rename only binding and reference nodes (function defs, assignments, call arguments). This is non-trivial to implement correctly.

2. **Test assertions and messages also leak context.** A test named `test_calculate_total_with_discount` and an assertion like `assert result == expected_price` carry domain semantics. For a clean experiment, test file identifiers and docstrings would also need scrubbing. This significantly increases implementation scope.

3. **Obfuscation must be deterministic and reversible.** The same identifier must map to the same random token within a single file, and the mapping must be saved so that generated patches can be reverse-mapped back to the original names for human review.

### Action Items

- [ ] Assess feasibility: prototype an AST-based identifier renaming script for one case
- [ ] Decide scope: full obfuscation (code + tests) vs. code-only obfuscation as a first approximation
- [ ] Implement obfuscation as a dataset preprocessing step (not baked into the repair loop)
- [ ] Design at least one case specifically to test this: a bug whose fix is obvious from the name (e.g. `compute_net_salary` with a sign error) vs. structurally identical but opaquely named
- [ ] Run experiment on cases 001–005 once simpler questions (RQ-001, RQ-002) are answered
