# Nodes

Every WP_* node the pack registers, in the order you'd typically wire them.

| Node | One-liner |
|---|---|
| [WP Context](#wp-context) | Roll a stack of modules into a `$variable` context |
| [WP Context Loop](#wp-context-loop) | Emit N Contexts so the chain auto-iterates per run |
| [WP Context Injector](#wp-context-injector) | Lift external node outputs into named `$variables` |
| [WP Model Info](#wp-model-info) | Name the loaded checkpoint (`$model_family`, `$model_variant`) so rules can branch on it |
| [WP Seed List](#wp-seed-list) | Emit N derived seeds — one per loop iteration |
| [WP Prompt Assembler](#wp-prompt-assembler) | Fill `$var` placeholders in a template string |
| [WP Prompt Cleaner](#wp-prompt-cleaner) | Rule-based cleanup of a prompt string |
| [WP Image Filter](#wp-image-filter) | Pause the run, pick which images (and their prompts) go on, and refine them first |
| [WP Debug](#wp-debug) | Inspect snapshot, trace, picks, warnings |
| [WP Var → Int / Float / Bool](#wp-var--int--float--bool) | Parse a typed value out of a `$variable` |

---

## WP Context

The heart of the pack. Holds a stack of modules (wildcards, fixed values, combines, derivations, constraints, bundles) and emits a resolved `PIPELINE_CONTEXT` — a map of every `$variable` written by the stack.

![WP Context with three modules](Images/wp-context.png)

*A WP Context with three modules (Starter subject, Starter scene flagged MISSING VAR, Starter style) feeding a WP Prompt Assembler. The assembler's chip strip lists the three upstream `$vars`; the resolved preview shows `cat, oil painting,, masterpiece, highly detailed` — the empty `$scene` slot makes the missing-var warning concrete.*

**Inputs**

- `upstream` *(optional)* — another PIPELINE_CONTEXT. Last-write-wins: this node adds/overrides bindings on top.
- `seed` — INT, controls every module's random stream.
- `wp_modules` — the DOM widget holding the module stack (socketless).

**Output**

- `context` — PIPELINE_CONTEXT carrying every `$variable` published by this node and its upstream chain.

**Common patterns**

- **Chain two Contexts** to layer overrides (downstream wins).
- **Drop a bundle** for a reusable group of modules.
- **Add a Context Loop in front** to roll N variations from a single Generate.
- **Hold across run** on a module makes it ride the base seed — same pick every iteration (the "steady this batch" switch); toggle it from the module's Runtime settings or straight from the row's right-click menu. The loop's **edit frame** selector then gives one frame its own pick / lock / enable. See [[Concepts]] → Per-iteration overrides.

---

## WP Context Loop

Optional loop head. Wire its `context` output into your first `WP Context` and one Generate runs the chain N times — same one click, N different prompts.

![Context Loop wired into chain](Images/wp-context-loop-graph.png)

*WP Context Loop (seed 42, count 4, hash strategy, `$iteration` var) → WP Context → WP Prompt Assembler with template `$iteration of $iteration_total: A picture of a $subject, in the style of $style` → Show Any printing four numbered lines side-by-side.*

**Controls**

| Control | What it does |
|---|---|
| **Seed** | Base seed for the batch. Same seed = same set of variations. |
| **Count** | 1–999. Set to 1 to disable looping without removing the node. |
| **Strategy** | `hash` (default, unrelated per iter), `sequential` (base, base+1, …), `stride` (large prime jumps). |
| **Override seed** | When ON, the loop derives N seeds from base and forces each iteration's chain seed. When OFF, each downstream Context keeps using its own widget seed. |
| **Iteration var** | Name of the per-iter variable (default `$iteration`). |
| **Bypass** | Collapse to single run while keeping the node wired. |

**Iteration variables**

The loop publishes two `$variables` to each iteration: `$iteration` (1-based current pass) and `$iteration_total` (the count). Both are **internal by default** — they help your modules but don't leak into rendered prompts unless you flip their `internal` toggle off.

![Looped workflow rendered as image grid](Images/wp-context-loop-grid.png)

*A 2×2 grid showing four iterations rendered through KSampler, each labelled `iteration N of 4`.*

> **Same prompt + same seed = same image.** Wire a [WP Seed List](#wp-seed-list) alongside the loop so every iteration also gets its own seed.

**Per-iteration control**

- **Per-iteration seeds** — opens the seed list for the run: lock individual iterations, **Lock/Unlock all**, **Copy/Paste** the series (`#N: seed`), or **Prev** to lock the seed an iteration actually used on the previous run. These locks take effect when **Override seed** is on.
- **Edit frame** — the `base / #1 #2 …` chip row. Pick a frame and the module editors record a per-frame override (a pinned pick, a tweaked template, a per-frame seed lock or enable/disable) for just that frame. See [[Concepts]] → Per-iteration overrides.
- **Sweep combinations** — compare chosen options instead of random rolls. See below.

**Sweep combinations**

Open **Sweep combinations** on the loop node and switch it on. Pick one or more wildcards from the WP Context nodes after the loop, tick which of their options to include, and one Generate runs **every combination**, one frame each. Sweeping `$hair` (red, blonde, black) against `$mood` (calm, joyful, brooding) makes 9 prompts: red + calm, red + joyful, red + brooding, blonde + calm, and so on. Above each wildcard's options, **all** ticks every option, **none** clears them so you can tick just the few you want, and **enabled only** goes back to the wildcard's enabled options.

| Setting | What it does |
|---|---|
| **Wildcards + options** | Each swept wildcard is one axis. The first axis changes slowest and the last fastest, so two axes read like a grid (row = first, column = second). Use the arrow to reorder. |
| **Limit** | Most frames a sweep runs (default 64, max 999). When the combinations outnumber it, the first ones in order run and the menu says so. |
| **Hold other picks** | On by default: everything you didn't sweep keeps the same pick on every frame, so only the swept wildcards change. Off: the rest re-rolls per frame as in a normal loop. |

The menu shows the total and lists every frame before you run; the node's button shows the frame count, and **Count** follows it. Each frame pins the swept wildcards like pinning an option by hand, so their tag axes still roll and constraints they drive still apply downstream (the swept wildcard itself isn't re-weighted by constraints). Frame bypass and per-frame overrides work as usual; changing the sweep moves each seed lock and bypassed frame with its combination (or drops it when that combination no longer runs), and lowering **Count** drops the ones past it. Keep the sampler on one fixed seed for a clean comparison.

---

## WP Context Injector

Lift any ComfyUI node output (a multiline String, an INT from another sampler, etc.) into a named `$variable` so downstream Contexts can read it as if a module had produced it.

![Injector wired to multiline String](Images/wp-context-injector.png)

*String (Multiline) → WP Context Injector (two binding rows: template_subject + subject) → WP Prompt Assembler → Show Any.*

**Use cases**

- Patch a single `$variable` without adding a full Context node.
- Bring in an external value (a sampler's chosen step count, an injected username) as a `$var` so the prompt template can read it.

---

## WP Model Info

Reads the loaded checkpoint into the Context so derivations and constraints can branch on it: Pony gets these LoRAs and tags, Illustrious gets those.

![WP Model Info node](Images/wp-model-info.png)

*WP Model Info after a run: the detected values with where each came from, and the variant rules with the matching rule lit.*

It writes three variables:

- **`$model_family`** — the architecture, read from the model itself (`sd15`, `sdxl`, `flux`, `sd3`, …). Needs the **model** input.
- **`$model_variant`** — the fine-tune line, read from the file name by the **variant rules** (`pony`, `illustrious`, `noobai`, `animagine`, or empty). Pony and Illustrious are both SDXL underneath, so only the file name tells them apart.
- **`$model_name`** — the file name without folders or extension.

**Wiring**

Put it first: `Load Checkpoint → MODEL → WP Model Info → context → WP Context`. It finds the file name by following the MODEL wire back to the loader, through LoRA loaders and other patches, so nothing needs converting to an input. If a node that loads LoRAs *from the prompt* sits on the model, take MODEL from before it, or the graph loops. Its only output is the context; to use a value outside the pipeline, turn its globe off and put it in an Assembler template.

**Detected** shows the three values and where each came from. Variant and name follow the loader's checkpoint as you change it; the family appears after the first run. The **globe** on each row decides whether the Assembler can use that variable: all three start internal, so later rules read them but the prompt and the Assembler's chips leave them out until you click the globe. Click a row's **pin** to use your own value instead (a file name when no model is wired, or a variant to try your Pony rules without switching checkpoint); click it again to go back to detection.

**Variant rules** are `variant` + `pattern` rows: first match wins, case-insensitive, `|` for alternatives. The matching row lights up, a broken one is outlined in red and skipped, and **reset** brings back the shipped rules.

**LoRAs per model** — the derivation editor's **LoRA by model** button adds a rule that sets `$loras` per `$model_variant`. Swap in your LoRA names and put `$loras` in the Assembler template.

**Constraints from the model** — constraints react to wildcard picks, not variables. Make a wildcard (say *Model*) with options `pony` and `illustrious`, and set **Match variable** to `model_variant` in its node settings. It picks the matching option instead of rolling, so any constraint can use it as its source. Mark an option like `other` as the fallback for checkpoints your rules don't recognise.

No schema change: shared modules that branch on these variables work on older versions too.

---

## WP Seed List

Emits a **list** of N derived seeds — one per loop iteration. Wire its `seed` output (an `INT` list) into KSampler's seed input and the sampler auto-fans-out alongside the loop's prompt list, so every iteration gets its own (prompt, seed) combo. Solves the "same seed across the batch" problem at its root.

**Controls**

| Control | What it does |
|---|---|
| **Base seed** | Starting point for the seed series. |
| **Count** | 1–999 seeds to derive. |
| **Strategy** | hash / sequential / stride — same three the Loop uses. |
| **Override base seed from loop** | When ON + `loop_config` wired, base seed mirrors the Loop's. |
| **Override count from loop** | When ON + `loop_config` wired, count mirrors the Loop's. |
| **Override strategy from loop** | When ON + `loop_config` wired, strategy mirrors the Loop's. |
| **loop_config** (input socket) | Optional WP Context Loop side-output. Auto-on the count + strategy overrides on connect. |

**Output**

- `seed` — list of N derived seeds (`is_output_list=True`). Every emitted seed is masked to 50 bits so it stays inside ComfyUI's frontend randomize range — copy any seed back into a standalone sampler and it reproduces identically.

**Wire it in**

```
WP Context Loop ──loop_config──► WP Seed List ──seed[]──► KSampler.seed
                ──context──► WP Context → WP Prompt Assembler → KSampler.positive
```

Both lists fan out in lockstep — iteration N's prompt pairs with seed N. See [[Concepts]] → Seeds and Loops.

**Per-iteration seed locks**

The **Per-iteration seeds** button opens the seed list: pin any iteration to a fixed seed (the rest stay derived), **Lock all** / **Unlock all**, **Copy** / **Paste** (`#N: seed` text), or **Prev** to lock the seed an iteration used on the previous run. Prev is greyed out until the node has produced a series at least once.

---

## WP Prompt Assembler

Fills `$var` placeholders in a template string with values from the upstream Context. The output is a plain text prompt ready for CLIP Text Encode.

![Assembler with missing-var chips](Images/wp-prompt-assembler.png)

*Template `$mood, $subject, $style, $accent, masterpiece, highly detailed`. Variables strip lists three upstream chips (`$style`, `$scene`, `$accent`) and two dashed-orange missing chips (`$mood`, `$subject`). Resolved preview fills the upstream chips and leaves the missing slots literal.*

**Inputs**

- `context` — PIPELINE_CONTEXT from upstream.
- `template` — multiline string. Type free text and insert `$variable` names where Context values should appear. Supports inline `{a|b|c}` picks; `$$` escapes a literal `$`.

**Output**

- `prompt` — STRING ready for CLIP Text Encode.

**Tips**

- Variables marked **internal** in their module never appear in the rendered prompt — useful for `$mood` that drives a derivation but shouldn't leak into the text.
- The chip strip flags missing variables in orange. Click missing chips to remove from the template.
- Save / Load template buttons let you reuse a template across workflows (see [[Modules]] → Template).

---

## WP Prompt Cleaner

Rule-based post-processor for an assembled prompt — collapses whitespace, drops orphan punctuation, removes empty `()` groups, merges nested weights, tidies LoRA tags, deduplicates tags (exact + fuzzy), filters a custom blocklist.

![Cleaner with rule histogram](Images/wp-prompt-cleaner.png)

*WP Prompt Cleaner fed a deliberately messy tag dump. Mode `tags`, intensity `aggressive`. Rules pane lists hits per family: whitespace 3 · punctuation 6 · tag dedupe 3 · fuzzy dedupe 3 · blocklist 4. Show Any on the right renders the cleaned single-line output.*

**Controls**

| Control | What it does |
|---|---|
| **Mode** | `tags` (split on `,`) or `text` (whole-string trim). |
| **Intensity** | `gentle` (whitespace only), `balanced` (+ empty groups, LoRA spacing, punct, exact dedupe), `aggressive` (+ merge weights, fuzzy dedupe). |
| **Rules** | Per-rule toggles override the intensity preset. |
| **Blocklist** | Custom list of tags to drop. Auto-enables when entries are present. |

**Prompt syntax rules**

| Rule | Example | Preset |
|---|---|---|
| **empty groups** | `red (), dress` → `red, dress`; `(:1.2)`, `[]`, `( , )` removed | balanced |
| **merge weights** | `((a:1.1):1.2)` → `(a:1.32)`, `((a))` → `(a:1.21)`, `(a:1.0)` → `a` | aggressive |
| **LoRA spacing** | `&lt; lora : x : 0.8 &gt;` → `&lt;lora:x:0.8&gt;`, `girl&lt;lora:x:1&gt;` → `girl &lt;lora:x:1&gt;` | balanced |

Escaped `\(` `\)` stay literal, LoRA and embedding names are never edited, and if the brackets don't balance the bracket rules leave the prompt as written. Merging only happens when the inner group is everything inside the outer one, so the weights mean the same thing.

---

## WP Image Filter

Pauses the run so you can pick which images go on. Put it between the first KSampler and the upscaler: only the picked images continue, and their latent, masks, conditioning, prompt text and Context are filtered with them, so the upscaler gets each picked image's own prompt.

![WP Image Filter node](Images/wp-image-filter.png)

*WP Image Filter after a loop run: the settings, and the strip of what the last run kept.*

**Slots** — every input has a matching output; connect only what you need. **images** is required (it's what the picker shows). **latent** and **masks** are sliced to the picks. **positive** / **negative** CONDITIONING is sliced when it's batched like the images, otherwise kept for each frame that keeps an image. **positive_text**, **negative_text** and **context** are kept or dropped with their frame. **extra_1** / **extra_2** take any type and the output matches it. **clip** (input only, optional) re-encodes a prompt you edit in the picker. The **picks** output lists what was kept as `frame:image` (1-based), like `1:2, 3:1`.

**Frames** — a Context Loop (or any list) makes one frame per iteration. Lists line up by frame, and a shorter list repeats its last item.

![The picker](Images/wp-image-filter-picker.png)

*The picker for a 12-frame sweep, grouped by frame, with Fit on.*

**The picker** — click an image to pick it, a frame's **all** button to pick the whole frame, Ctrl+A for everything. Click the frame around an image (its border or label), or **Zoom & refine** in the header, to zoom in and compare, edit the prompt or paint a mask; **Space** zooms the image under the mouse (←/→ move, ↑ picks). **Enter** keeps the picks, **Keep all** sends everything, **Stop branch** stops the nodes after this one while the rest of the run finishes. **Escape** tucks the picker away; a pill at the bottom of the screen reopens it with your picks intact. Cancelling the run closes it. While it waits, a short chime plays and the tab title starts with **● Pick images**; turn the chime off with **Image Filter sound** under Settings → Wildcard Pipeline → Runtime behavior, and turn on **Image Filter desktop notification** there for a system notification while the tab is in the background. **Fit** (**F**) makes the images as big as the picker allows. Leave the picker zoomed and the next one opens zoomed. In the zoom, **C** pins an image so a slider compares it with the next one you step to, and **I** (**Details**) shows the frame's variable values (Copy copies them), seed and other images, with each value marked in the positive prompt.

![Sweep grid](Images/wp-image-filter-grid.png)

*A sweep of `$color` × `$style` × `$mood`: rows and columns, split by `$mood`.*

**Labels, grid and Send to Loop** — with a Context Loop each frame is labelled with its number and the options its sweep pinned (`#3 · red · pencil`); hover for the seed and prompt. A sweep of two or more wildcards opens as a grid: the bar above it picks which wildcard goes on **Rows** and **Columns** (⇄ swaps), any others **Split by** into one small grid per value, and clicking a row, column or group name picks all of it; **Frames** switches back to the list. **Send to Loop** writes the picks back: picked frames get their seeds locked (when the loop overrides seeds) and the rest are bypassed, so the next run repeats only what you kept.

![Refine panel](Images/wp-image-filter-refine.png)

*Zoomed in with Details on: the frame's values, each one marked in the prompt, above the Refine panel.*

**Refine before it goes on** — the zoom's **Refine** panel edits the frame's positive and negative prompt and paints a mask (**M**: brush, eraser, size, invert, clear). An edited prompt replaces the text output; wire a CLIP into the optional **clip** input and the conditioning is re-encoded to match. With Same shape a prompt edit covers the whole frame, with One per image just that image. A painted mask goes to the **masks** output, resized to the image; images you don't paint keep the incoming mask, or an empty one.

![How the picks carry over](Images/how-picks-carry-over.png)

**Settings** — **Mode**: Pause & pick (asks every run), Reuse last picks (no asking while the picks still fit), Pass all. **Send picks as**: Same shape (each frame's picks stay one batch) or One per image (every pick its own item, with its own copy of the frame's prompt, conditioning and Context). **Timeout**: seconds to wait, 0 for no limit; afterwards it keeps all, keeps the first image, or stops the branch.

---

## WP Debug

Read-only inspection. Wire any PIPELINE_CONTEXT into it and after each Generate the viewer fills with a tabbed snapshot of what flowed through that point.

![Debug Snapshot tab](Images/wp-debug-viewer.png)

*WP Context expanding the Starter set bundle into WP Debug. Snapshot tab selected; JSON pane lists this run's resolved `$vars`: subject=tiger, mood=dramatic, style=oil painting, scene=dramatic tiger, accent=cinematic lighting.*

**Tabs**

| Tab | What it shows |
|---|---|
| **Snapshot** | Final resolved `$variable → value` map. |
| **Trace** | Per-module step-by-step: what each ran, what it wrote, where the seed came from. |
| **Picks** | For wildcards: which option was picked, its weight, its sub-category. |
| **Warnings** | Runtime warnings (constraint never fired, missing variable, etc.). |

**Placement**

Drop multiple Debug nodes at different points to compare upstream/downstream state side by side:

![Two-Debug comparison](Images/wp-debug-two.png)

*Two Context→Debug pairs comparing Starter set vs Alt starter set OVERRIDE-flagged stack.*

---

## WP Var → Int / Float / Bool

Three sibling nodes that parse a typed value out of a `$variable` so it can drive any ComfyUI INT/FLOAT/BOOLEAN input — image width, step count, sampler cfg, conditional switches.

### Int

![Two Var → Int reading $resolution](Images/wp-var-to-int.png)

*Two WP Var → Int nodes both reading `$resolution`, dropdown showing upstream chips. Index 0 → 1344 (wired into Empty Latent Image width); index 1 → 768 (wired into height).*

**Controls**: `var_name` (picker), `index` (which number to extract when the variable contains multiple), `default` (fallback when missing / unparseable).

**Output**: `INT`.

### Float

![Var → Float driving KSampler cfg](Images/wp-var-to-float.png)

*WP Var → Float reading `$cfg`, last execute → 7.5, FLOAT output wired into KSampler's cfg input.*

### Bool

![Var → Bool reading yes/no value](Images/wp-var-to-bool.png)

*WP Var → Bool reading `$true_or_false`, parsed from "yes" → True. Accepts yes/no/on/off/1/0/true/false (case-insensitive).*

---

[← Back to Home](Home) | [Next: Modules](Modules) | [Concepts](Concepts)
