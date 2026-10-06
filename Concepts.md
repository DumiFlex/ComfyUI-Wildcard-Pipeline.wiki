# Concepts

How the pieces fit together — the mental model behind the nodes + modules.

- [The `$variable` pipeline](#the-variable-pipeline)
- [Context chaining](#context-chaining)
- [Seeds and loops](#seeds-and-loops)
- [Constraints in depth](#constraints-in-depth)
- [Internal variables](#internal-variables)
- [Conflicts and warnings](#conflicts-and-warnings)
- [Bundles](#bundles)

---

## The `$variable` pipeline

Every module in a Context publishes one or more `$variables` (except constraints, which only re-weight). Later modules in the same stack — plus any downstream Context — can read those variables.

The Prompt Assembler is the consumer: its template string mentions `$variables`, and the engine fills them in at run time.

**The token syntaxes that appear in templates, option values, and rule values:**

- `$varname` — substitute the value of `$varname` from the context. `$varname.K` indexes a multi-pick result (0-based, e.g. `$colors.0`); a bare `$varname` joins the whole list with its separator.
- `{a|b|c}` — inline pick from an alternation list, evaluated at render time. Weight an arm with `N::value` (`3::cat|dog`); escape a literal `$` / `@` / `{` as `$$` / `@@` / `{{`.
  - **Multi-pick** — `{N$$sep$$a|b|c}` picks N arms joined by `sep`; `{N-M$$sep$$…}` picks a random count in the N–M range. Add `~` for *independent* (with replacement — arms may repeat): `{N~$$…}`. The default is *unique* (no repeats).
  - **Nested arms** — an inline pick's arms are resolved recursively, so they can themselves contain `$vars`, `@{}` refs, and further `{…}` picks (subject to the surface gate below).
- `@{uuid}` — reference another library module by its 8-hex uuid. Optional, combinable segments: `@{uuid#name}` caches a display name (shown if the row goes missing), `@{uuid:filter}` narrows a referenced wildcard's pool by a sub-category boolean expression (`warm or cool`), `@{uuid!null}` drops the null option. Full form: `@{abcd1234#Mood:calm or intense!null}`.

**Not every token resolves on every surface.** Each module resolves only the tokens that make sense for it; anything else is left as literal text:

| Surface | `$var` read | `@{uuid}` ref | `{a\|b}` pick |
|---|:---:|:---:|:---:|
| Wildcard option value | — | ✓ | ✓ |
| Combine template | ✓ | literal | ✓ |
| Derivation **action** value | ✓ | ✓ | ✓ |
| Derivation **condition** value | ✓ | — | — |
| Fixed Values value | — | — | ✓ |
| Prompt Assembler template | ✓ | literal | literal |

Wildcards are *producers* — they don't read `$vars`. The Assembler is seedless, so picks/refs in its template render verbatim. Derivation **action** values now resolve `@{}` refs (a rule can inject a nested wildcard's pick); derivation **conditions** stay plain comparisons.

---

## Context chaining

Two `WP Context` nodes can be chained: the upstream one publishes its `$vars`, the downstream one adds new ones or overrides existing ones. **Last write wins** — a downstream `$style` replaces an upstream `$style`.

![Two Contexts chained](Images/context-chaining.png)

*Upstream Context publishes Starter subject + Starter style. Downstream Context adds an Override style row (orange MOD border) plus its own Starter subject. Assembler reads the downstream's overridden `$style` while `$subject` flows through.*

**When to chain**

- **Base context + variation layers** — keep a shared style/quality base in the upstream Context, branch off downstream Contexts with different subjects.
- **A/B comparisons** — same upstream, two different downstream Contexts, two assemblers.
- **Bundle composition** — drop the same base bundle into multiple downstream Contexts.

---

## Seeds and loops

### The chain seed

Every Context node has a `seed` input. At generation time each module gets its own independent random stream derived from that seed — so changing the seed re-rolls every module's pick together, but reordering modules doesn't disturb each other's results.

### Locked module seeds

Any single module can flip its **Lock seed** runtime toggle. That module always makes the same pick regardless of the Context seed — useful for holding a background style or art direction steady while everything else varies. Locked modules are also unaffected by `WP Context Loop`'s per-iteration variation.

### Seed scope: vary vs hold

Inside a loop, each module decides whether it rides the per-iteration seed or the run's base seed. Wildcard, combine, fixed-values and derivation modules carry a **Hold across run** runtime toggle:

- **Vary** (default) — the module re-rolls every iteration, so its pick changes across the batch.
- **Hold across run** — the module resolves once at the first iteration and reuses that exact *value* every iteration, then re-rolls next run. It holds the resolved value, not just the seed: a constrained wildcard keeps its option even as the constraint reshapes the pool, and nested `@{}` refs stay frozen too — `@{color} jeans` that lands on "green jeans" stays "green jeans" all run. A held **derivation** works a little differently: it freezes each rule branch's random roll, not *which* branch fires — the conditions still pick the branch from the current inputs, but a chosen branch always resolves to the same value it landed on at the first iteration. No manual lock needed. Flip it from the module's Runtime settings, or right-click the row and pick **Hold across run** for a two-click toggle.

Hold is the "keep this element steady for the whole batch, re-roll next time" switch — distinct from a locked seed, which freezes the pick for good (every run, not just within one).

### Loop flow

Drop a `WP Context Loop` in front of your Context and one Generate runs the whole chain N times in a single click — each iteration with its own seed and its own fresh roll of wildcards. The **Variation strategy** controls how those per-iteration seeds spread:

- **Hashed** (default) — each iteration gets an unrelated seed derived from the base. Most variety.
- **Sequential** — `base, base+1, base+2, …`. Adjacent iterations feel related and drift gradually.
- **Stride** — large prime jumps. Wide spread, deterministic.

To compare chosen options instead of random rolls, use the loop's **Sweep combinations** menu: it runs every combination of the wildcard options you pick, one iteration each, and can hold everything else steady. See [[Nodes]] → WP Context Loop.

### Sampler seeds inside a loop

The loop emits a **list of prompts** — one per iteration. Downstream samplers run once per prompt. But a standard KSampler takes a single INT seed (not a list), so every iteration is sampled with that same seed. If two iterations happen to roll the same prompt string, the sampler produces the same image for both.

**Three ways to keep every output distinct:**

1. **Drop a [WP Seed List](Nodes#wp-seed-list) between the loop and your sampler** (cleanest). It emits a list of N seeds that pairs with the loop's prompts so each (prompt, seed) is unique. Auto-matches the loop's count + strategy when you wire `loop_config`.
2. **Bake `$iteration` into the prompt template** — it never repeats, so the prompt text is always unique.
3. **Wire `$iteration` through a WP Var → Int** into the sampler's seed input so each iteration also gets its own seed.

### Iteration variables

Inside each loop iteration, two `$variables` are available:

- `$iteration` — current pass, 1-based (1, 2, 3 … up to count). Use it as `frame 1 of 4 — $subject`.
- `$iteration_total` — total runs, constant per iter.

Both are **internal by default** so they help downstream modules without leaking into the rendered prompt. Flip the `internal` toggle off in the loop config if you want them to appear.

### Per-iteration seed locks

Both `WP Context Loop` and `WP Seed List` carry a **Per-iteration seeds** button that opens the seed list for the run. From there:

- Lock any single iteration to a fixed seed (the rest stay derived), or **Lock all** / **Unlock all**.
- **Copy** / **Paste** the series as `#N: seed` text (Alt-click Copy grabs only the locked rows).
- **Prev** — lock the seed an iteration *actually used on the previous run*, not the upcoming one.

`Prev` is the one to use after a run you liked: with control-after-generate set to *randomize*, the base seed has already rotated, so the list's upcoming seeds won't reproduce what you just saw. Prev pins last run's seed — greyed out until a run has happened (and, on the loop, until **Override seed** is on).

---

## Per-iteration overrides

A `WP Context Loop` fans the chain into N passes ("frames"). By default every frame resolves from the same **base** settings. An **override** is a per-frame exception — a single frame gets a different value while the rest keep the base. Think keyframes: most of the run follows the base; you pin only the spots that need to differ.

### Editing a frame

The loop widget carries an **edit frame** chip row: `base`, then `#1 #2 #3 …` up to the count. Pick a frame chip and the module editors switch to editing *just that frame* — open any module, change it, and the change is recorded as that frame's override, not the base. Switch back to `base` to edit the default every un-pinned frame uses.

Overrides are sparse (a frame stores only the fields you changed) and **instance-level** — they patch how a module resolves (the pick, the lock, the template text, enable/disable), not its structure. Adding/removing a wildcard option, or changing a module's identity, always edits the base. A per-row badge marks which frames diverge; **revert to base** clears a frame's override.

### What you can override

- **Wildcard pick** — pin one frame's option while the rest re-roll.
- **Combine template / fixed value** — give a frame its own text or value.
- **Seed lock** — lock a module's seed on one frame only (the others keep varying).
- **Enable / disable** — run a module only on some frames, or skip it on others.

### Per-frame enable / disable

The enable checkbox is frame-aware: effective state = the per-frame setting if you set one, else the base on/off. So **base on + frame off** skips select frames, and **base off + frame on** introduces a module on just a couple of frames. A skipped frame still produces an image; `WP Debug` distinguishes a per-frame skip from a globally-disabled module.

### Per-frame seed lock

Locking a module's seed while a frame chip is active pins the seed for *that frame only*. That's the difference between "hold one element steady across the batch" (lock at base) and "make frame #4 reproducible but let the rest roam" (lock on #4). While a frame is active the run-level toggles (**Hide from prompt**, **Hold across run**) are disabled — those apply to every frame, so switch to `base` to change them.

---

## Constraints in depth

A `Constraint` module is a one-shot re-weighter: it watches a source wildcard's pick, then nudges a downstream target wildcard's option weights before that target makes its own pick.

### Stack order

`source wildcard → constraint → target wildcard` is the rule. The constraint claims the **first** target wildcard instance downstream of itself.

If you have two `$mood` wildcards downstream of the constraint and want to influence both, you need **two** constraints (each claims one). Position in the stack controls which target each constraint claims.

### Matrix vs Exceptions priority

- **Exceptions** (per-option pairs) win over **matrix** (sub-category × sub-category) rules when both apply to the same option.
- Use **matrix** for broad category nudges (feline → intense).
- Use **exceptions** for precise overrides (tiger → sleepy = exclude).

### Carrier-via-nested-ref

A wildcard option whose value contains `@{uuid}` references a downstream wildcard "nested" inside it. A constraint targeting that nested wildcard fires when the **carrier** option is picked. The wiki UI flags carriers with a `↪×N` collapsed chip so you can drill into which constraints route through which option.

### Target reach

By default a constraint re-weights **every** matching target instance downstream. A per-instance **Target reach** selector narrows that:

- **All** *(default)* — every downstream target instance.
- **First** — only the first target instance after the constraint.
- **Next N** — the next N target instances (a count).
- **Pick** — only specific target rows you select (direct instances, or nested-ref carriers).

A constraint whose reach covers zero reachable targets is flagged `constraint_orphan_target`.

### Reattaching a broken axis

If a constraint's source or target wildcard isn't in your library — you installed the constraint without its wildcards, or deleted one — that axis is **stranded**: the editor shows the dead uuid and locks the matrix read-only. **Reattach** re-points the axis at a local wildcard (or downloads the missing one from the community); the matrix + exceptions remap onto the new wildcard's sub-categories.

### "Never fired" warning

When a constraint runs but its target wildcard never appears downstream (e.g. you removed the target without removing the constraint), the runtime emits a `constraint_never_applied` warning. Visible in WP Debug's Warnings tab.

---

## Internal variables

A `$variable` flagged **internal** lives in the context (other modules read it normally) but is **stripped at the Assembler boundary** so it doesn't render in the prompt text.

**When to use**

- A `$mood` that drives a derivation but shouldn't appear literally in the prompt.
- A `$weather` used by constraints as a source but irrelevant to the rendered text.
- The loop's `$iteration` + `$iteration_total` (internal by default).

**Where to flip it**

- **Wildcard / Fixed / Combine / Derivation** — each module's runtime "Hide from prompt" toggle.
- **Loop iteration vars** — the loop's iteration var config.

The internal flag is preserved across Context chains — once a variable is internal, every downstream Assembler skips it.

---

## Conflicts and warnings

A non-blocking advisory scanner walks every WP_Context on the graph and flags potential issues before you press Generate:

- **`missing_template_variable`** — an Assembler references a `$var` that no upstream module produces.
- **`shadows_upstream`** — a module overrides an upstream `$var`. Often intentional; informational only.
- **`duplicate_variable`** — two modules in the same Context write the same `$var`. Last one wins.
- **`constraint_orphan_source` / `constraint_orphan_target`** — constraint's source/target uuid not in the catalog or no matching instance.
- **`constraint_excludes_all`** ("rules out all") — for some source value, the constraint rules out every option of its target (excluded, shut out by an Only rule, or weighted 0) and the target has no fallback, so it would come out empty. The hover message lists those source values. Allow an option for them or give the target a fallback.
- **`constraint_never_applied`** *(runtime)* — constraint ran but its target never came up.

![Warning surface](Images/conflicts-warning.png)

*WP Context's pairing row carries an orange CONFLICT badge → WP Debug Warnings tab open showing the constraint-orphan-target message in plain English → WP Prompt Assembler resolves around the unmet constraint without aborting.*

The scanner **never blocks execution** — it advises only. Runtime warnings appear in WP Debug after Generate; pre-run conflicts appear as dot badges on the affected module rows.

---

## Bundles

A `Bundle` is a frozen snapshot of one or more modules, saved into the library as a single reusable unit. Drop a bundle into any Context and the engine treats its children as if they had been placed directly in the stack.

### Frozen snapshot

When you save a bundle, the editor takes a snapshot of every child module's payload **at that moment**. Later edits to the library entries do not propagate into already-inserted bundle instances — the snapshot keeps the bundle reproducible across machines + workflow saves.

### Drift detection

If a library module a bundle references changes after the bundle was saved, the canvas flags the bundle row with a `MODIFIED` chip + offers a re-snapshot action. Same goes for inner bundles (a bundle that references another bundle).

### Cascade

Deleting a bundle that's still referenced from another bundle / workflow fires a confirmation dialog listing every dependent so nothing breaks silently.

---

[← Back to Home](Home) | [Quick Start](Quick-Start) | [Nodes](Nodes) | [Modules](Modules)
