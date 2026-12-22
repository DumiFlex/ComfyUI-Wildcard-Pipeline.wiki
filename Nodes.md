# Nodes

Every WP node, in the order you would usually wire them. The same text is in the extension: open the manager and click **Docs**, or select a WP node and press the indigo **?** in ComfyUI's selection toolbar (the bar over the selected node) to open its page in a window over the canvas, with the docs search and every other page beside it; **Open in manager** takes it to a full tab. ComfyUI's own ⓘ panel shows a shorter help page.

On **WP Toggles**, **WP Slider**, **WP Note** and **WP Bookmark** the same toolbar also has an indigo **pencil** that opens or closes the node's editor. Our buttons sit on an indigo dot so you can tell them from ComfyUI's. Both work in the classic canvas and in Nodes 2.0.

WP nodes can't be dragged narrower than what they show: a node stops at the width its rows, sliders or buttons need, and some (WP Slider and the pads) switch to a narrow layout first, such as a slider's name over its track. A node you made wider or taller by hand keeps that size when the workflow opens again.

- [WP Context](#wp-context)
- [WP Context Loop](#wp-context-loop)
- [WP Seed List](#wp-seed-list)
- [WP Seeds](#wp-seeds)
- [WP Context Injector](#wp-context-injector)
- [WP Model Info](#wp-model-info)
- [WP Toggles](#wp-toggles)
- [WP Slider](#wp-slider)
- [WP Slider 2D](#wp-slider-2d)
- [WP Slider 3D](#wp-slider-3d)
- [WP Node Group](#wp-node-group)
- [WP Mode Relay](#wp-mode-relay)
- [WP Prompt Assembler](#wp-prompt-assembler)
- [WP Prompt Cleaner](#wp-prompt-cleaner)
- [WP Image Filter](#wp-image-filter)
- [WP Label & Grid](#wp-label--grid)
- [WP File Name](#wp-file-name)
- [WP Debug](#wp-debug)
- [WP Var → Int](#wp-var--int)
- [WP Var → Float](#wp-var--float)
- [WP Var → Bool](#wp-var--bool)
- [WP Var → Choice](#wp-var--choice)
- [WP Note](#wp-note)
- [WP Bookmark](#wp-bookmark)

---

## WP Context

*Holds your modules, rolls them every run and passes the $variables on.*

▶ **Video:** [WP Context in depth](https://youtu.be/wkuk_8ytG5s) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it does

Add a wildcard and the node rolls it into `$subject`; add a fixed value and you get `$style`. On every Generate the node runs its modules from top to bottom and passes the finished list of variables to the next node.

**Good for:** One per pack or per character; A second, chained Context that adds to or replaces the first.

**Better with something else:** Text typed onto the canvas or an LLM caption: use WP Context Injector.

![Two WP Contexts from the One image example: Character (its bundles open, each row with its lock, globe and bin) feeds Scene.](Images/wp-context.png)

*A WP Context with a few modules, wired into the next node.*

### Use it

1. Click **Add module** and pick from your library, or **Add Bundle** for a saved group.
2. Mind the order: modules run top to bottom. A combine that reads `$mood` goes below the wildcard that picks it, and a constraint goes between its two wildcards.
3. Wire `context` into a **WP Prompt Assembler** and write a template such as `a photo of $subject`.

Drag a row by its handle to reorder it or move it to another Context. Untick a row to switch it off. Right-click a row for Edit, Duplicate, Hold across run, Save to library and more.

### Inputs and outputs

- **upstream (in)**: Optional. Another WP Context, an Injector, Model Info or a Loop. This node starts with their variables and can add to them or replace them.
- **seed**: Decides every random pick in this node. See Seeds & loops.
- **Seed from**: Shows once a Context Loop or a WP Seeds node is upstream. Auto (the default): the Loop's frame seed while Override Context seed is on, else this node's seed. Loop: always the Loop's frame seed. Own seed: the seed widget, or whatever is wired into it, even while the Loop overrides. A WP Seeds row: that row's seed for each frame. A wired seed is only used on Own seed and Auto. When the picked source isn't upstream, the node runs as Auto and WP Debug says so.
- **context (out)**: The variables. Wire it into a WP Prompt Assembler, a WP Debug or another WP Context.

### What the row markers mean

- **Coloured dot or label**: Something to look at, such as MISSING VAR or a variable set twice. Blue is for your information, amber is worth a look. Hover for the message. Nothing here stops a run.
- **drift**: The library entry changed after you added it. Right-click → Refresh from library to take the change. On a bundle it reads library updated; right-click the bundle → Reset to library snapshot.
- **missing**: The entry isn't in your library (deleted, or the workflow came from someone else). The row still works from its own copy; right-click → Save to library to add it.
- **mod**: You changed this row on the node, so it differs from the library.
- **held**: Hold across run is on.
- **Lock / globe / bin**: The row buttons: lock the pick, hide the variable from the prompt, remove the row. The lock cycles: one click locks the seed, a second click (wildcards, after a run) locks the value, shown as "= option" next to the name, and a third unlocks. With a loop frame open it locks that frame only. Set **Row buttons** to **On hover** (ComfyUI Settings or the Display Playground) to show them only when the pointer is on the row; a pressed lock or globe always shows.

### Good to know

- **Chaining:** a later Context can set the same variable again, and the later value wins. See [Context chaining](Concepts#context-chaining).
- **Keep a pick steady:** Lock pick / Lock seed keeps it for good, Hold across run for one Generate. See [Seeds & loops](Concepts#seeds--loops).
- **Duplicate** renames the copy's variable (`$hair` becomes `$hair_2`) so the copy rolls on its own.
- **Rows are copies.** Editing a module in the library doesn't change the workflow until you Refresh the row, so a saved workflow keeps giving the same results.

**Where @{} references look.** A reference such as `@{color}` looks for its wildcard among this node's rows first (even a switched-off row), then in the library of the machine that runs the workflow. Keep the wildcards a reference needs on the node and a workflow you share works on someone else's machine too. WP Debug shows where each pick came from.

> [!TIP]
> Wire a **WP Debug** to the output to see exactly what each module picked.

---

## WP Context Loop

*Make several variations in one Generate.*

▶ **Video:** [WP Context Loop in depth](https://youtu.be/Oq86nN1CH1c) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it does

Set the **count** to 8, press Generate once, and you get eight prompts (and eight images from your sampler), each with its own picks. No queueing the same workflow by hand.

**Good for:** A batch of variations from one click; A story told over several frames; Comparing chosen options side by side (Sweep).

**Better with something else:** Just giving the sampler a new seed per frame: add WP Seed List.

![WP Context Loop sweeping 9 frames into the Character and Scene Contexts and an Assembler; Preview as Text shows the prompt of the run.](Images/wp-context-loop-graph.png)

*WP Context Loop (count 4) → WP Context → WP Prompt Assembler using $iteration of $iteration_total → one prompt per frame.*

### Set it up

1. Add **WP Context Loop** and wire its `context` output into your first WP Context's `upstream`.
2. Set **count**.
3. Optional: add a **WP Seed List** on `loop_config` so each image also gets its own sampler seed.

> [!WARNING]
> Without a Seed List, a plain KSampler uses one seed for every frame. Two frames that roll the same prompt then give the same image.

### The controls

- **seed**: The loop's own seed. Only used when Override Context seed is on.
- **count**: How many frames one Generate makes (1–999). 1 switches looping off without unwiring the node.
- **values (in)**: Optional text from another node: one frame per line (or per list entry), each writing its line to `$iteration_value`. The values set the frame count and count follows the last run; with a sweep on, every value runs every combination. Its dot sits beside the iteration variable (beside the values note once wired) and shows when you hover it.
- **Strategy**: hash, sequential or stride: how the frame seeds are worked out when Override Context seed is on. See Seeds & loops.
- **Per-iteration seeds**: The seed each frame will use. Lock single frames, Lock all, Copy / Paste, or Prev to keep the seed a frame used last run. Locks need Override Context seed on.
- **Sweep combinations**: Run every combination of the options you pick instead of random rolls. See below.
- **Edit frame**: The base / #1 #2 … chips. Pick a frame to change just that frame (see Per-iteration overrides). Ctrl-click skips a frame, Alt-click locks its seed.
- **Override Context seed**: On: the loop sets every frame's seed from its own seed, so the batch can be repeated. Off (default): each WP Context keeps its own seed and the loop changes it a little per frame.
- **Iteration var**: The name of the frame-number variable ($iteration). The globe and Σ buttons hide or show $iteration and $iteration_total in the prompt.
- **Bypass loop**: Runs a single frame while the node stays wired.

### Sweep combinations

Instead of random rolls, run every combination of the options you choose. Open **Sweep combinations**, switch it on and add wildcards from the WP Contexts after the loop. Sweep `$hair` (3 options) against `$mood` (2 options) and one Generate makes 6 frames: red + calm, red + sad, blue + calm, and so on. The window shows the total and lists every frame before you run.

![The Sweep window: $subject (4 options) × $hair (4 options) = 16 combinations, each listed as a frame.](Images/loop-sweep.png)

*The Sweep window: $subject (4 options) × $hair (4 options) = 16 combinations, each listed as a frame.*

- **all / none / enabled only**: Quick ways to tick a wildcard's options. A wildcard with nothing ticked isn't swept.
- **Order**: The first wildcard changes slowest, so two wildcards read like a grid. Use the arrows to reorder.
- **Limit**: The most frames a sweep runs (64 by default, up to 999). Past it, the first combinations run and the window says so.
- **Hold other picks**: On by default: everything you aren't sweeping keeps one pick on every frame, so only the swept part changes.

> [!TIP]
> Keep the sampler on one fixed seed for a clean comparison, so the image only changes where the prompt does.

**How it works.** A swept wildcard's pick is set by the sweep, so constraints don't change its odds. That means sweeping a constraint's target can show pairs your pack normally rules out. Constraints it drives still apply to the wildcards after it, and its tags still roll.

Skipped frames and seed locks move with their combination when you change the sweep, and are dropped when that combination no longer runs. So does everything the nodes after the Loop keep per frame: a WP Context's frame values and switches, WP Toggles and WP Slider frames, WP Seeds frame locks and a WP Prompt Assembler's frame prompts (wireless WP Toggles included). A frame prompt written for "close-up, golden hour" stays on that combination when you add a lighting option or move a wildcard up.

### Frame numbers in the prompt

`$iteration` is the frame number (from 1) and `$iteration_total` the count. A template of `frame $iteration of $iteration_total, $subject` gives "frame 1 of 4, a fox", "frame 2 of 4, a cat" and so on. Both are hidden from the prompt until you switch off the globe and Σ buttons; while hidden you can still use them in derivation rules.

![A full looped workflow: the loop's loop_config feeds a WP Seed List on the sampler, so each of the four frames gets its own prompt and its own seed.](Images/wp-context-loop-grid.png)

*A full looped workflow: the loop's loop_config feeds a WP Seed List on the sampler, so each of the four frames gets its own prompt and its own seed.*

### Good to know

- A module on **Lock pick** / **Lock seed** keeps its pick on every frame. **Hold across run** keeps it for one Generate. See [Seeds & loops](Concepts#seeds--loops).
- Per-frame changes stay on the canvas: bundles don't save them and the Test Runner doesn't run them.
- Each frame starts fresh. To carry a value from one frame into the next (a counter, a story that builds up), tick **Keep across frames** on a derivation action, and read the previous frame with `$name.prev`. See [Keep across frames](Modules#keep-across-frames).

---

## WP Seed List

*One sampler seed per loop frame, so each frame makes its own image.*

▶ **Video:** [WP Seed List in depth](https://youtu.be/Se5_0BDex9A) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it does

A plain KSampler takes one seed and uses it for every frame of a loop. Two frames that roll the same prompt then make the same image. WP Seed List gives the sampler a list of seeds instead, one per frame: frame 1 gets seed 1, frame 2 gets seed 2, and so on.

**Good for:** Giving each loop frame its own sampler seed; Keeping an image you liked reproducible (lock its seed).

**Better with something else:** Prompt variety: it never changes a prompt. The Context seed and the Loop do that.

### Set it up

*WP Context Loop (N prompts) → WP Seed List (N seeds) → KSampler (N different images)*

1. Wire the loop's `loop_config` output into the Seed List.
2. Wire the Seed List's `seed` output into your sampler's seed input (right-click the sampler and convert seed to an input if needed).

The count now follows the loop, so the two lists always line up.

![WP Context Loop's loop_config wired into WP Seed List: the count and strategy follow the loop, and Preview as Text shows the seeds the run gave each frame.](Images/wp-seed-list.png)

*WP Context Loop's loop_config wired into WP Seed List, whose seed output drives the KSampler's seed.*

### The controls

- **base_seed**: Where the seed list starts. Same base, same seeds.
- **count**: How many seeds it gives (1–999). Follows the loop's count while Override count from loop is on.
- **Strategy**: hash, sequential (base, base+1 …) or stride. It changes which numbers you get, not how varied the images are.
- **Per-iteration seeds**: Lock single seeds, Lock all, Copy / Paste, or Prev to keep the seed a frame used last run.
- **Override … from loop**: Three switches: take the base seed, the count and the strategy from the wired loop. Count and strategy switch on by themselves when you connect loop_config; base seed stays yours unless you switch it on.

> [!TIP]
> Prev is the one to use after a run you liked: the list shows the seeds for the next run, and Prev locks the seed the frame actually used.

### Good to know

- Without a loop it still gives **count** seeds, so the sampler runs that many times. Set count to 1 for a single seed.
- Unplugging `loop_config` leaves the switches as they were; the node falls back to its own values.
- Seeds stay in the range ComfyUI's own randomize button uses, so you can copy one into a plain sampler and get the same image.
- More on seeds: [Seeds & loops](Concepts#seeds--loops).

---

## WP Seeds

*Named seeds per frame: each Context picks the one it runs on, each sampler can take its own.*

### What it does

A Context Loop gives every frame one base seed, and every Context after it follows that seed. WP Seeds lets you name the seeds your workflow needs (Hero, Background, Sampler …) and choose, per node, which one it uses. Each row is a seed of its own, with a value for every frame of the loop, and a lock for any frame you want to keep.

**Good for:** Keeping the hero the same while the background changes every frame; Giving two Contexts or two samplers their own seeds from one place; Locking the seed one frame used, for one Context only.

**Better with something else:** One seed per frame for a single sampler: WP Seed List does just that.

### Set it up

*WP Context Loop (N frames) → WP Seeds (a seed per row) → WP Context (Seed from › Hero)*

1. Wire the Loop's context output into WP Seeds, and WP Seeds' context output into your first WP Context.
2. Select WP Seeds and press the pencil above it. **Add seed** for each seed you need, and name it in its window.
3. On each WP Context, click the **Seed from** chip at the top and pick the row.
4. For a sampler, tick **INT output** in the row's window and wire the dot into the sampler's seed.

![A Context Loop (count 4, seed 5) feeds WP Seeds with From Loop on and the rows Hero (Fixed), Background (Follow) and Sampler (Random, with an INT output into Preview as Text); two WP Contexts after it read Seeds › Hero and Seeds › Background.](Images/wp-seeds-chain.png)

### The controls

## On the node

- **upstream (in)**: Optional. A Context or a Context Loop. Put it after the Loop to get a seed per frame; Contexts after it can read its rows.
- **base_seed**: The seed every Follow row is made from, like the Loop's and Seed List's base seed. Reroll (above the rows inside a Loop, or in the edit view) or control after generate moves all of them at once; locked frames stay.
- **From Loop**: Shown with a Context Loop upstream. On, the rows follow the Loop's seed instead of base_seed (which greys out), like Seed List's base seed from loop: change the Loop's seed and every Follow row moves. Off (the default), the node keeps its own.
- **Rows**: One row per named seed, under labels that group and fold them (click a label's header to fold it). A row shows its name, the seed it gives the frame shown (in the row's colour) and its mode, then three buttons: mode, last run and lock.
- **Mode button (row)**: Cycles the row Follow → Random → Fixed without opening anything. Leaving Follow keeps the seed the row has, so nothing jumps until you reroll.
- **Last run (row)**: Puts the row back on the seed it started from last run and sets it to Fixed: the way back after a Random row rolled on, or to keep a result you liked. Greyed out before the first run and when the row is already on it.
- **Pencil (toolbar)**: Select the node and the pencil in ComfyUI's selection toolbar opens the edit view: grips to reorder, label names, each row's pencil (its window) and bin, Add seed, Add label and Reroll. Done goes back to the clean view.
- **Follow / Random / Fixed**: Follow: made from the base seed and the row's name, so renaming a row changes its seed. Random: its own seed, rolled again after every queue. Fixed: its own seed, never changes.
- **Per frame**: New (the default): every frame of a Context Loop gets its own seed, frame 1 being the row's seed. Same: every frame uses the row's seed.
- **Lock (row)**: Pins the shown frame's seed: the one it used last run if there was one, else the one it will use. The Frame box picks which frame the rows show.
- **Frame**: Which frame of the Loop the rows show. While a frame is picked under the Loop's **Edit frame**, it shows that frame (the box is outlined), and stepping it picks that frame on the Loop too, for WP Debug and the Assembler as well. On base it keeps its own choice.
- **Looks**: Like WP Toggles. In the edit view each label gets an icon and a colour; a row's window has Looks: an icon, its colour, the name's colour and the seed's colour.
- **Seed window**: A row's pencil opens its window: name, mode, seed (New rolls one, Last run puts back last run's), New each frame or Same every frame, its INT output, and Frames: the row's seed on every frame of the Loop, each one a lock. Lock last run pins what the last run used; Unlock all clears them. Changes land when you press Done.
- **context (out)**: The Context, carrying the rows. A Context after it picks a row with its Seed from chip.
- **seed outputs**: One INT per row with its output dot on, at the right of its row: wire it into a KSampler's seed or any INT input. After a Loop it gives one seed per frame. Up to 16.

![The Sampler row's window: the row as it shows on the node with its mode, Last run and lock buttons, its name, Random mode, seed with New and Last run, New each frame, its seed on frames 1 to 4, and its INT output.](Images/wp-seeds-window.png)

> [!TIP]
> A Follow row's seed comes from the node's base seed and the row's name. Renaming the row gives it a new seed; switch it to Fixed first (the mode button on the row) to keep the one it has.

### Good to know

- Nothing takes over on its own: a seed wired into a Context is only used on **Own seed** and **Auto**, and the Loop's override only applies on **Auto** and **Loop**.
- Two rows with the same name: Contexts read the first one, and the second shows a warning.
- Random rows roll a new seed once the prompt is queued, like a seed set to randomize.
- Without a Loop every row has one seed, and its outputs give one value.
- Locks are per row and per frame, so one Context can keep frame 3 while the others move on.

---

## WP Context Injector

*Turn any value on the canvas into a $variable.*

▶ **Video:** [WP Context Injector in depth](https://youtu.be/5pnV2ExnfQk) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### An example

You have a text box with and another with . Wire both into an Injector, name the rows `$outfit` and `$place`, and a template of `a woman wearing $outfit, $place` prints "a woman wearing red hoodie, ripped jeans, rooftop at night".

![Three text boxes (the LoRA trigger words) wired into a WP Context Injector, each becoming a variable; WP Debug after the run lists them with the picks from the Contexts above.](Images/wp-context-injector.png)

*Two text boxes wired into a WP Context Injector, named $outfit and $place, used in the Assembler's template.*

**Good for:** Text from outside your library: something you type, an LLM caption, a LoRA name; A number from a slider or another node.

**Better with something else:** Choices: an injected value isn't a pick, so nothing can constrain it. Use a wildcard with Match variable; Reusable text that rolls: a Combine in the library.

### Use it

1. Wire any output into the next free `input_N`. A row appears for it.
2. Type the variable's name in the row.
3. Wire `context` into a WP Context, an Assembler or a Debug. Wire an existing Context into `upstream` to add to it; its variables pass through.

*Any node (any output) → WP Context Injector (names it $var) → WP Context (merged in)*

### Row options

Right-click a row → **Edit** for its template and negative.

- **Name**: The $variable the value becomes. Letters, digits and underscores, starting with a letter.
- **Template**: Optional. Wrap the value in text, e.g. wearing $input_0. Leave empty to use the value as it is. $$ prints a dollar sign.
- **Negative**: Optional negative words for this variable (it can use $input_0 too, so another node can write it). Only reaches an Assembler that prints the variable. Rows with one show a NEG badge.
- **Hide from prompt (globe)**: The variable still reaches combines and derivations, but prints nothing in the prompt.

### Join several inputs

Click **Add template row** and write a template like `$input_0 by $input_1`. A template row isn't tied to one input, stays when you rewire, and runs after the other rows, so it can also use the variables they made (`$outfit`).

A template can do math on wired numbers: `{= $input_0 * 1.5}px` writes "768px" from 512. A block that isn't a number prints nothing.

**How it works.** A row made for a wired input can only use its own input in its template. It disappears when you unplug that input. Up to 10 inputs per Injector; chain a second one for more. Text works best: images and latents turn into their text description, which is rarely useful in a prompt.

> [!TIP]
> Setting a variable here clears the negatives it had from earlier nodes; the row's own negative takes their place. A template row also carries the negatives of the variables it reads, before its own: `$outfit` = "$cloak with a silver clasp" brings `$cloak`'s "torn fabric". A hidden row, or one that only feeds a derivation, never adds to a negative.

---

## WP Model Info

*Name the loaded checkpoint so rules can branch on it.*

▶ **Video:** [WP Model Info in depth](https://youtu.be/QWK6l4IMCD4) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

One prompt setup rarely suits every checkpoint. Pony wants its score tags, Illustrious wants different LoRAs, Flux reads plain sentences. **WP Model Info** looks at the model you loaded and writes what it found into the Context, so the rest of the pipeline can react to it.

- **$model_family**: The architecture, read from the loaded model itself: sd15, sdxl, flux, sd3, chroma and so on. Needs the model input.
- **$model_variant**: The fine-tune line, read from the checkpoint's file name by the variant rules: pony, illustrious, noobai, animagine, or empty when no rule matches.
- **$model_name**: The checkpoint's file name without folders or extension, e.g. ponyDiffusionV6XL.

Pony and Illustrious are both SDXL underneath, so `$model_family` reads sdxl for both. `$model_variant` tells them apart, and it can only come from the file name.

Some models read in ways you might not expect:

- **Flux.1, Flux.2 and FLUX 3**: All read as flux.
- **Qwen-Image and Qwen-Image 2.1**: Both read as qwen_image.
- **Video models**: Wan reads as wan, every LTX model as ltxv, MiniMax H3 as minimax_h3.
- **Z-Image, Krea 2, Anima**: Read as zimage, krea2 and anima.
- **Models with no entry**: Kolors and others read as their class name, in lower case with underscores.
- **Merges**: A file name without "noob", "pony" or "illustrious" in it gets no variant.

Check once what the node reads for your checkpoint, then pin the variant or add a rule for its file name. Notes per model are on **Writing prompts for your model**.

**Good for:** One pack that writes different quality tags, LoRAs or styles per checkpoint.

**Better with something else:** A workflow that only ever runs one model: a fixed value is simpler.

### Where it goes

*Load Checkpoint (MODEL) → WP Model Info ($model_variant) → WP Context (rules branch on it)*

> [!WARNING]
> If a node that loads LoRAs from the prompt sits on the model, wire Model Info to the MODEL from **before** that node. Otherwise the prompt needs the model and the model needs the prompt, and ComfyUI refuses to run the loop.

![WP Model Info with the family and the checkpoint file name given as text: the family is sdxl, the name is ponyDiffusionV6XL and the pony rule matches it, so the variant is pony.](Images/wp-model-info.png)

*Load Checkpoint → WP Model Info → WP Context → Assembler. The family is pinned to sdxl, the variant is read from the file name, and the template prints both.*

### Inputs, outputs and controls

- **upstream (in)**: An existing Context to extend. Only nodes after Model Info see its variables, so it usually goes first.
- **model (in)**: The MODEL from your checkpoint loader. Gives the family, and the node follows the wire back to the loader for the file name, stepping over LoRA loaders and other model patches.
- **family, variant, name (in)**: Optional text from another node, such as a switch that names the model you're testing. A wired value beats the pin and detection (an empty one is ignored); a wired name goes through the variant rules like the loader's. The row shows wired, and its value after a run. Each input's dot sits beside its row, like a built-in widget's, and shows when you hover the row or wire it.
- **Detected**: The three values and where each comes from. Variant and name update as soon as you change the loader's checkpoint; the family shows after the first run.
- **Globe**: Whether the variable can print. All three start hidden: rules and constraints read them, but the Assembler leaves them out. Click the globe to print one.
- **Pin**: Use your own value for a row instead of the detected one: a file name when no model is wired, or a variant to try your Pony rules without switching checkpoint. Click it again to go back to detection.
- **Variant rules**: Rows of variant and pattern. The first pattern found in the file name sets $model_variant, and its row lights up. Capitals don't matter; | separates alternatives (pony|pdxl). A broken row is outlined in red and skipped. Reset brings back the built-in rules.
- **context (out)**: The upstream Context plus the three variables.

### LoRAs per model

In the derivation editor, **Examples › LoRA by model** adds a ready-made rule: if `$model_variant` is pony, set `$loras` to a Pony LoRA tag; if illustrious, an Illustrious one; otherwise leave it empty. Swap the placeholder LoRA names for yours, add branches for other variants, and put `$loras` in your Assembler template. The same pattern works for quality tags, negatives or anything else a derivation can write.

### Options per model in one wildcard

When one wildcard should offer different options per model, you don't need a constraint. Tag its options with the variants (`pony`, `illustrious`) and pick `$model_variant` under **By variable** in its Pool. Each run keeps the options tagged with the loaded model, plus options with no model tag. Constraints on that wildcard still apply on top.

### Constraints from the model

Constraints react to a wildcard's pick, not to a variable, so the model reaches them through a wildcard. Make a wildcard (say **Model**) with options `pony` and `illustrious`, tag them, add it to your Context, and in its node settings set **Match variable** to `model_variant`. Instead of rolling, it picks the option whose text equals the detected variant, and any constraint can use it as its source, for example “if Model is pony, exclude photo styles”.

> [!TIP]
> Mark one option of that wildcard as the fallback (for example “other”), so checkpoints your rules don't recognise still get a predictable pick. Without a fallback the wildcard rolls as usual and WP Debug notes that nothing matched.

### Good to know

> [!TIP]
> The canvas previews `$model_variant` and `$model_name` from the loader's file name straight away. `$model_family` needs the loaded model, so it previews as a placeholder until the first run (or pin it).

> [!TIP]
> Model Info lives in the workflow, not your library, so packs that branch on `$model_variant` work on any version that has the node.

---

## WP Toggles

*Several on/off switches in one node. Each writes a $variable for rules (true/false, or its own Value), can have a BOOLEAN output, can mute or bypass other nodes, and can lock rows of WP Context nodes.*

▶ **Video:** [WP Toggles in depth](https://youtu.be/LSRj9uxAOTA) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

**WP Toggles** replaces a stack of Boolean nodes. Each toggle writes `$its_variable` as `true` or `false`, so a derivation can branch on it without a Context Injector, can show a BOOLEAN output at the right of its row for a switch node, and can mute or bypass the nodes wired into the dot in front of its row.

![Hires fix is on and Quick preview off: their BOOLEAN outputs feed ComfyUI's If/Else Switch and two Preview as Text nodes, which print what the run sent (True, False, and the switch's pick). Detailer is off, so the text node wired into its dot is muted.](Images/wp-toggles.png)

*LoRA character is off, so the LoRA wired into its dot is bypassed and Use its own clothes (which needs it) is off too.*

### When to use it

**Good for:** Switches you flip by hand: use a LoRA, add a detailer, day or night. Paths a rule picks between: `$use_lora_character` in a derivation. One place to mute or bypass branches of a workflow.

**Better with something else:** A switch a random pick should flip: a wildcard and WP Var → Bool.

### Controls

- **upstream (in)**: Optional Context to extend. Only nodes after this one see the toggle variables. It can also set toggles (see below).
- **Pencil (toolbar)**: Select the node and the indigo pencil in ComfyUI's selection toolbar opens the edit view: the mode, the Pick one options, the grips to reorder, the row buttons, Add toggle and Add label. **Done** goes back to the clean view, which shows only the switches.
- **Any on / Pick one**: Any on: every toggle is on or off by itself. Pick one: exactly one is on, like radio buttons.
- **writes (Pick one)**: Optional variable that also gets the picked toggle's value (or its name), so one rule can branch on it.
- **Show in Assembler (Pick one)**: The picked variable shows in the Assembler and can print in the prompt. Off, it is internal.
- **Style (Pick one)**: How every row looks in Pick one: Radio (the default), Chip (the name across the row, lit when picked), Switch or Check.
- **Layout**: Rows (one row per toggle, the default) or Grid (each toggle in a tile, the tiles wrapping to the node's width), in both modes and every style. Each label has the same switch for its own group. See [Rows or a grid](#rows-or-a-grid).
- **Pencil, globe, trash (row)**: Like a module on a Context node. The pencil opens the toggle's settings in a window, with the row drawn on top as the node will show it; **Done** saves, **Cancel** drops the changes. The globe (on by default) keeps the toggle's variable internal: rules read it, the Assembler doesn't offer it. Turn it off to use the variable in a prompt. The trash removes the toggle.
- **Labels**: A label groups the toggles under it. Its arrow (or a click on its header) folds it, and its icon and colour buttons pick any icon and any colour; its toggles wear that colour on their left edge.
- **control dots (in)**: A toggle that mutes or bypasses has a dot at the left of its row: wire the nodes it drives into it.
- **context (out)**: The Context with every toggle variable added. Internal ones (the globe) are for rules only; the rest show in the Assembler.
- **toggle outputs**: One BOOLEAN per toggle that has an output, at the right of its row. Up to 16.

### Editing a toggle

- **Name**: Shown on the row and on its output. A Chip shows Name · $variable (the variable while Show is on). A name colour also colours its variable.
- **Variable**: Gets true or false, or the toggle's Value while on and nothing while off. `$name.bool` is always true or false. It follows the name until you change it. Internal until you turn off the row's globe. **Show** puts it under the name, or after it on a Chip.
- **Looks**: An icon before the name, and colours for the icon, the name and the control itself, so Day can be yellow and Night blue. None keeps the theme's colour.
- **Value**: What the toggle's variable gets while it is on, instead of true; off, it gets nothing, so `$rain` can print "heavy rain" or nothing. `$rain.bool` still reads true or false, for rules. In Pick one the picked variable gets it too, instead of the toggle's name. A text box like the Assembler's: `$` lists every variable upstream (Context Injector ones included) and tag, LoRA and embedding autocomplete work. A `$name` nothing upstream sets is flagged. Inline `{a|b}` picks need a seed, so they print as written here; roll them in a wildcard instead.
- **Negative**: Words to keep out of the image while this toggle is on. They go with its variable (and, in Pick one, with the picked variable), so an Assembler that prints it sends them to its negative output, like a wildcard option's negative. It can read `$variables`; off, or without one, the variable carries none.
- **Off value / Off negative (Any on)**: What the variable gets while the toggle is OFF, with its own negative. A Buttons toggle Anime / Real can write "anime style" or "photorealistic". Empty, off prints nothing.
- **Style (Any on)**: Switch, Check, Buttons (two words of your own, like Day / Night) or Chip (the name across the row). Hidden in Pick one, where the node's Style sets every row's look.
- **Needs (Any on)**: Another toggle this one needs. While that one is off, this one is off too; it keeps your choice for when it comes back on.
- **Advanced**: A folded section under the main settings, with When off, When on and Upstream can set it. Its header says in one line what the toggle also does ("Bypasses when off · Locks the seed of 2 rows"), and it starts open when any of them is set.
- **When off**: Nothing, Mute or Bypass: what happens to the nodes wired into the row's dot (and the canvas groups you pick) while the toggle is off. On, they run. When several toggles drive one node, off wins: it runs only while all of them let it (Mute beats Bypass).
- **Invert**: Mute or bypass while the toggle is ON instead, for a node used only as a switchboard.
- **Canvas groups**: Groups on the canvas whose nodes When off also covers, by title. No wires needed. The list has the groups of every graph in the workflow: a group inside a subgraph shows as Subgraph › Group, and from inside a subgraph the main graph's groups show as Main graph › Group.
- **Wire dot in front of the row**: Untick it for a toggle that drives only canvas groups: the row, or its line under a grid, loses its dot, so nothing hangs there unwired. Picking the first group for a toggle with nothing wired unticks it for you. Unticking drops a wire that is in the dot.
- **When on**: Nothing, Lock seed or Lock value: switching the toggle on locks the **Rows to lock** to what the last run did (Lock seed keeps each row's seed, Lock value each wildcard's pick and the reference picks of a combine or derivation); off unlocks only the rows it locked. Rows locked by hand stay as they are. With a frame picked in a WP Context Loop's Edit frame, a row under that Loop locks that frame only, and the lock icon shows its number (#3).
- **Rows to lock**: Rows of any WP Context on the canvas, named by the node's codename, its title and the row, each with its module's icon. No wires. Constraints aren't offered (they have no seed), and Lock value offers wildcards, and combines or derivations whose text has an @reference: switching to it takes off rows that can only lock their seed, and says so. A row or node that is gone shows red on the toggle and the node, with a **Remove missing targets** button.
- **Upstream can set it**: When the upstream Context holds this toggle's variable as a yes/no word (`true`, `yes`, `on`, `1`, `false`, `no`, `off`, `0`), that value sets the switch for the run. An arrow next to the name shows it, on a Chip too.
- **Group**: Which label it sits under.
- **BOOLEAN output**: Show an output for switch nodes. Off for a toggle only rules read.

> [!TIP]
> Drag the grip to reorder. A toggle dropped under a label joins that group (a folded one opens), and one dropped above the first label leaves its group. A label moves with its toggles. Moving a row never re-points a wire: each output stays with its toggle.

### Mute or bypass nodes

Set a toggle's **When off** to **Mute** or **Bypass** and its row gets a dot on the left. Wire any node's output into it, or a **WP Node Group** to drive several. Turning the toggle off mutes or bypasses them; turning it on lets them run. Needs and Pick one count: a toggle that is off because of them drives its nodes off too. Once something is wired, an icon next to the name shows it: coloured while it is muting or bypassing, dim while not; hover it for the nodes. Click it to see them: the canvas glides to the wired node or group. When it drives several (a WP Node Group's nodes, or canvas groups you picked) the click opens a list: **All targets** frames them together, or pick one. The Bookmarks dock's Back takes you where you were.

Subgraphs work both ways. The canvas group list has the groups of every graph in the workflow (**Detailer › Faces** is the Faces group inside the Detailer subgraph, **Main graph › Upscale** a group outside the subgraph the toggle sits in), and they are muted or bypassed even in a subgraph you haven't opened. A dot inside a subgraph can be wired from one of the subgraph's inputs: the toggle then drives whatever is wired into that input outside, on every copy of the subgraph. WP Node Group and WP Mode Relay follow wires through a subgraph's edge the same way.

![Two nodes in a group, wired into Detailer's dot. Detailer is off, so both are muted.](Images/wp-node-group.png)

*Detailer is off, so the two nodes in its WP Node Group are muted.*

> [!TIP]
> This happens on the canvas, the moment the toggle flips, so the saved workflow keeps the modes. The wires to the dots never reach the run. An upstream value that sets a toggle changes its variable and output, not the modes.

### Lock rows of WP Context nodes

In the toggle's window, open **Advanced**, set **When on** to **Lock seed** or **Lock value** and pick the rows in **Rows to lock**: any row of any WP Context on the canvas, named by the node's codename, its title and the row, with its module's icon. No wires. Constraints aren't listed (they have no seed to lock), and Lock value lists wildcards, and combines or derivations whose text has an @reference (it keeps what those references picked). Switching the toggle on locks those rows to what the last run did, as the row's own lock button would: Lock value keeps the option each wildcard picked (all picks of a multi-pick row) and the picks of the references inside it, Lock seed keeps the seed. A run over several frames keeps each frame's pick or seed.

When the row's WP Context runs under a WP Context Loop and a frame is picked in the Loop's **Edit frame**, switching on locks that frame only (its pick or seed from the last run), and the lock icon carries the frame's number (**#3**). Switching off then lets go of that frame alone. To lock another frame, pick it in Edit frame and switch the toggle off and on. Switching it off unlocks only the rows this toggle locked. A row you locked by hand, or another toggle did, is left alone both ways, and clicking a row's lock yourself makes it yours again.

A lock icon next to the name shows the setting, lit while it holds. Click it to see the row: the canvas glides to its WP Context and the row blinks; with several rows it opens a list to pick from. When a picked row or its whole node is gone, the row gets a red lock, the node a red badge and a **Remove missing targets** button, and queueing a run warns you; the rest still lock.

> [!TIP]
> Run the workflow once before switching a lock on, so there is a last run to keep. A "Keep the scene" toggle with Lock value on the place and pose rows holds the scene while everything else keeps rolling.

### Use a toggle in the prompt

Give a toggle a **Value** and its variable holds that text while it is on and nothing while it is off: a Rain toggle with the Value "heavy rain" makes `$rain` print "heavy rain" or nothing (turn off its globe so the Assembler offers it). The switch itself is still there as `$rain.bool`, `true` or `false`, for rules and conditions, on this node and every one after it. Its **Negative** goes with the variable while it is on, so an Assembler that prints `$rain` also sends "sunny, dry" to its negative output. A Value that reads a `$variable` brings that variable's negatives along too.

An Any on toggle can also say what it writes while off: its **Off value** and **Off negative** take over when the switch is off, so one toggle can print either of two texts.

> [!NOTE]
> Packs that read `$name.bool` need version 2.22 or later (schema 12), and `bool` can't name a tag group.

### Per frame in a Context Loop

![WP Toggles, WP Slider and WP Slider 2D after a three-frame Context Loop, showing frame 2: Rain and Mood have their own value there (amber frame icons at the row ends).](Images/wp-frames-toggles-sliders.png)

Put WP Toggles after a WP Context Loop that runs more than one frame and a **Frame** bar shows on top, like WP Seeds'. Empty (**Base**) is what every frame uses. Pick a frame there, or in the Loop's **Edit frame** (the two follow each other), and the rows show that frame: a switch you flip now goes into that frame only. Each row ends with a small frame icon, like the lock at the end of a WP Seeds row: amber means this frame has its own switch (click it to put the frame back on Base), dim means the frame uses Base. The bar counts the rows with their own switch on the frame shown. On Base the icon stays quietly amber on rows that have a switch of their own on some frame (its tooltip names the frames), since a change on Base doesn't reach them. Pick one works the same: picking a toggle on frame 3 picks it for frame 3 only.

A toggle that mutes or bypasses acts on the whole graph (a node runs for every frame or for none), so it keeps one switch for every frame: on a frame it shows a globe and a flip changes Base. A lock toggle is per frame: it locks its rows on the frames it is on.

A WP Toggles node with no context wire (only lock toggles, mute or bypass switches, or BOOLEAN outputs into switch nodes) gets the Frame bar too. It follows the Loop that drives the WP Context nodes its lock toggles point at, else the workflow's one Context Loop. Such a node runs once for every frame, so only its lock toggles change per frame; its other switches show the globe. To give a BOOLEAN output a value per frame, wire the node's context in after the Loop. With two Loops and no lock toggle pointing at either one, the node can't tell which it follows, so it shows no Frame bar; a Loop that is bypassed (or inside a bypassed subgraph) doesn't count.

![A WP Toggles node with no context wire beside a 9-frame Context Loop: the Frame bar shows Base / 9, two lock toggles vary by frame, and Film grain shows the globe.](Images/wp-toggles-wireless-frames.png)

### Rows or a grid

The **Layout** switch in the edit bar draws the node as Rows or as a Grid: each toggle in a tile, the tiles wrapping to the node's width (the node never resizes itself). Each label has the same switch for its own group, so one group can be a grid while another stays rows; picking the node's layout there makes the group follow the node again.

In a grid, thin lines under a group's tiles carry the dots: mute/bypass dots stack on the left with their toggle's name and BOOLEAN outputs on the right with theirs, each side packed on its own, so one line can hold two toggles (Dawn | Dawn, then Sunset | Night). The arrow on the first line merges the group's lines into one that carries every dot, like the Context Injector's merged wires; the arrow on the merged line opens them again. Rows keep their dots on the row, and the edit view always shows rows so you can reorder them. A toggle that only bypasses canvas groups needs no dot: untick **Wire dot in front of the row** in its window and its line goes too.

### Pick one

One toggle is on. Which one, first match wins: the toggle the upstream picked variable names (with **Upstream can pick**), then the first toggle upstream set to a yes word, then the first one you switched on. The picked variable gets the toggle's **Value**, or its name; it is internal unless **Show in Assembler** is on.

By default you can switch the picked toggle off too, so none is on. Tick **Always one on** to make the group work like radio buttons: one toggle is always on, clicking it again does nothing, and you switch by picking another. With none on, the first toggle is picked.

### Merge the Boolean nodes you have

Select Boolean nodes, right-click one and pick **Merge into WP Toggles**. Each becomes a toggle named after its title, keeps its value, and its wires move to the matching output. A node can merge when its only output is BOOLEAN, nothing is wired into it and it has one on/off value, so ComfyUI's Boolean and most pack toggles work. Ctrl+Z undoes the merge.

---

## WP Slider

*Several number sliders in one node. Each writes a $variable (the number, your text, or a word per range) and can have an INT or FLOAT output.*

### What it's for

**WP Slider** holds as many sliders as you need, each on its own row. A slider writes `$its_variable` for prompts and rules, and can show a number output at the right of its row for a sampler's steps or cfg, a LoRA strength or any other number input. It draws its sliders as part of the node, so it works in Nodes 2.0, where canvas-drawn sliders don't.

![Steps, CFG and Detail have outputs, with their dots level with their rows. Camera is in Words mode and shows the word its number picks: wide shot.](Images/wp-slider.png)

### When to use it

**Good for:** Numbers you set by hand: LoRA strengths, steps, cfg, a detail weight. One number that feeds both a prompt and a node: `(intricate details:$detail.num)` and a FLOAT output. A dial that picks words: camera distance from close-up to wide shot.

**Better with something else:** A number a random pick should choose: a wildcard and WP Var → Float. An on/off choice: WP Toggles.

### Controls

- **upstream (in)**: Optional Context to extend. Only nodes after this one see the slider variables.
- **Sliders**: Drag a slider's track or type the number in the box after it (its arrows step by the slider's step). Hover a slider's name to see its whole name and what its variable gets now.
- **Level dot (in)**: A slider with levels has one dot at the front of its row. Wire a node (or a WP Node Group) into it and it runs, mutes or bypasses by the level the value is in.
- **Pencil (toolbar)**: Select the node and the indigo pencil in ComfyUI's selection toolbar opens the edit view: the grips to reorder, the row buttons, Add slider and Add label. **Done** goes back to the clean view, which shows only the sliders.
- **Pencil, globe, trash (row)**: Edit view only. The pencil opens the slider's settings in a window, with the row drawn on top as the node will show it; the globe keeps its variable internal (for rules only, never printed); the trash removes it.
- **Add slider / Add label**: A new slider (0 to 1, step 0.05), or a label that groups the sliders under it. A label's arrow (or a click on its header) folds it; a folded label carries its sliders' output dots and level dots, so wires end in front of the group. An open group sits on a panel in its label's colour (the edit view tints its rows the same way); the coloured side bar only marks a folded group. Level dots stay on their rows in the edit view too.
- **context (out)**: The Context with every slider variable added.
- **number outputs**: One per slider that has one, at the right of its row: an INT or a FLOAT (by default an INT when the slider writes 0 decimals, else a FLOAT; the slider's window can pick either). Up to 16.

### Editing a slider

![The Camera slider's window in Words mode: up to 0.3 close-up, up to 0.7 medium shot, the rest wide shot with the negative "cropped".](Images/wp-slider-window.png)

- **Name**: Shown on the row and on its output.
- **Variable**: What the slider writes. It follows the name until you change it. **Show** puts it under the name, with the picked word in Words mode.
- **Range**: Min, Max and Step of the track, and how many decimals the number is written with. 0 decimals writes a whole number and makes an Auto output an INT.
- **Snap to step**: On (the default), a drag lands on the step. Hold **Shift** while dragging to land on any value the decimals can write; off, every drag does that (the arrow keys still move by the step).
- **Value**: Number, Text or Words, see below.
- **Style**: Row, Bar or Fader, see below.
- **Looks**: An icon before the name and colours for the icon, the name and the track.
- **Group**: Which label it sits under.
- **Advanced**: A folded section with the rest; its header says in one line what is set there, and it opens on its own for a slider with levels or a lock.
- **Negative** (Advanced): Words to keep out of the image, carried by the slider's variable to an Assembler that prints it. In Words mode the picked word's negative is added after it, or goes where it says `{neg}` (`{neg}, blurry`). It can read other negatives with `$name.neg`, and a Text value carries the negatives of the variables it reads.
- **Levels** (Advanced): Split the value into ranges like Words (up to 0.5, the last catches the rest), each **Run**, **Mute** or **Bypass**. The node wired into the row's dot takes the mode of the range the value is in, and each range can pick canvas groups that take its mode while the value is in it (and run otherwise): below 0.5 bypass the Hires group, above it bypass the Fast preview group. Untick **Wire dot in front of the row** to drive only groups. When several sliders or toggles drive one node, Mute beats Bypass beats Run.
- **Lock value** (Advanced): The slider can't be dragged on the node until you unlock it (the lock button on its row in the edit view does the same). Runs are not changed.
- **Marks** (Advanced): Ticks at the ends of the track and at each Words range.
- **INT / FLOAT output** (Advanced): Show an output with the number. Off for a new slider. **Auto** makes it an INT at 0 decimals, else a FLOAT; **INT** sends the number rounded to a whole number, **FLOAT** sends it at the slider's decimals.

> [!TIP]
> Drag the grip to reorder. A label moves with its sliders. Moving a row never re-points a wire: each output stays with its slider.

### Number, text or words

A slider's **Value** decides what its variable holds:

- **Number** writes the number with the slider's decimals: `0.45`, or `28` at 0 decimals.
- **Text** writes a text of your own that can read the number: a Detail slider with `(intricate details:$detail.num)` prints `(intricate details:1.2)`.
- **Words** splits the track into ranges, each with a word: a Camera slider writes `close-up` up to 0.3, `medium shot` up to 0.7 and `wide shot` past that. The wide shot's negative `cropped` goes to the Assembler's negative output only while it is picked. **Around the word** wraps the picked word in your own text: `{word}` marks where it goes, and the text can read other variables, so `{word}, $lens lens` writes `wide shot, 35mm lens`.

Whatever the variable holds, `$camera.num` reads the number, in a template, a derivation or another slider's text, the way `$rain.bool` reads a toggle's switch. The output always sends the number. A derivation can test it with **is above** or **is below**, so a slider switches words or rules at a point you pick.

> [!TIP]
> A slider with levels shows an amber mute or violet bypass icon on its row while it mutes or bypasses something; a locked slider shows a lock and doesn't move until you unlock it.

> [!NOTE]
> Packs that read `$name.num` need version 2.23 or later (schema 13), and `num` can't name a tag group.

### Row, bar or fader

![Steps is a row, CFG and the two LoRAs are bars, and four faders stand side by side under Mix, with the Detail and Grain output dots beside their names.](Images/wp-slider-styles.png)

Each slider picks its **Style** in its window:

- **Row** puts the name in a column and a thin track after it, so every track starts at the same place.
- **Bar** makes the whole row the track, with the name inside it, for a LoRA strength you grab anywhere.
- **Fader** stands the track up, value on top and name under it. Faders next to each other stand side by side like a mixing desk, and their output dots line up beside a list of their names (their level dots do the same at the strip's left).

The edit view draws every slider as a row or a bar, so faders can be reordered like any other row.

### Per frame in a Context Loop

After a WP Context Loop that runs more than one frame, WP Slider shows the same **Frame** bar as WP Toggles. Pick a frame (there or in the Loop's Edit frame) and a value you set goes into that frame only; the frame icon at the row's end turns amber (click it to put the frame back on Base), dim rows use Base, and on Base the icon stays quietly amber on rows with a value of their own on some frame. The number output, `$name.num` and words all follow the frame. A slider whose levels mute or bypass nodes has one value for every frame.

---

## WP Slider 2D

*One XY pad: drag a point to set two numbers at once. Each axis writes a $variable like a WP Slider slider and has its own INT or FLOAT output.*

### What it's for

**WP Slider 2D** is one pad with a point on it. Dragging the point sets two numbers at once: X across, Y up. Each axis is a slider of its own, so it writes `$its_variable` (the number, your text or a word per range), `$name.num` reads its number, and it drives its own output, `x` or `y`. Like WP Slider, the pad is part of the node, so it works in Nodes 2.0.

![Width across and Height up in the Size style: the shaded box is the picture, the dashed lines mark 1:1, 4:3 and 16:9, and the corner reads 1024 × 1344.](Images/wp-slider-2d.png)

### When to use it

**Good for:** A picture size: Width across, Height up, wired into an Empty Latent Image, in the Size style. Two numbers you tune together: cfg and steps, two LoRA strengths. A camera pan and tilt from -1 to 1 in the Stick style. A mood map: calm to wild across, dark to bright up, each axis in Words mode, with Show words on.

**Better with something else:** Numbers you set one at a time: WP Slider. A number a random pick should choose: a wildcard and WP Var → Float.

### Controls

- **upstream (in)**: Optional Context to extend. Only nodes after this one see the pad's variables.
- **Pad**: Drag the point (or click anywhere on the pad) to set both numbers at once. Shift while dragging lands on finer values. With the point focused, the arrow keys move it one step (Shift: ten).
- **X and Y**: Above the pad: each axis's name, its `$variable` (with the picked word in Words mode) and its number now.
- **Pencil (toolbar)**: Select the node and the indigo pencil in ComfyUI's selection toolbar shows the edit strip: a pencil on each axis, the pad's style, shape, size and looks, **Swap** (trades the axes' settings) and **Done**.
- **Style**: **Pad** is the plain pad. **Size** is for a picture size: the box to the point is shaded, dashed lines mark 1:1, 4:3, 3:4, 16:9 and 9:16, and the corner reads Width × Height. **Sizes** in the edit strip picks which sets draw their ratio lines: Common (the default), SDXL buckets, SD 1.5, Flux and Video (720p to 4K); pick several to see them all. **Mark common sizes** puts a bigger dot on each of those sizes the axes reach: a drag near one lands on it exactly, even off the step, and the corner names it (1920 × 1080 · 1080p). **Stick** is round with zero in the middle (set both ranges from -1 to 1) and keeps the point inside the circle. (A pad saved with the old Map style opens as Pad with Show words on.)
- **Shape and size**: Square, Wide (3:2), Tall (2:3) or **Auto**, which follows the two ranges (0–1024 across and 0–1344 up is a 3:4 pad). **S**, **M** or **L** sets the pad's width; L fills the node.
- **Dots and Snap to dots**: Dots left empty (Auto) puts a dot on every step of each axis (spread over the steps past 16); a number puts up to that many per side (at most 64), always on steps; 0 hides them. **Snap to dots** makes the point land on a dot or an edge, and the arrow keys walk dot to dot.
- **Show words, Colours, Area, Lines**: **Show words** writes each Words axis's words on the pad as sections, the one the point is in highlighted, in the Pad and Size styles (it needs an axis in Words mode; the round Stick has no sections, so it hides Show words and Colours); **Colours** gives each section its own soft colour, the point's a little stronger. Area shades the box from the bottom-left corner to the point (Size always does; the round Stick never does); Lines draws lines through the point.
- **Template**: **+ Template** in the edit strip adds one line under the axes that joins them into one `$variable` (`$pad_text`), starting as `$x, $y` with your axes' variables. Type its wording right on the node, like `$mood light at $width px`; the result shows under it. Its pencil sets the variable, wording and negative (empty, it carries the negatives of the variables it reads), the globe keeps it internal and the bin removes it. It is a Text value and has no output.
- **Zones (mute and bypass)**: **+ Zone** in the edit strip marks a part of the pad that mutes or bypasses other nodes while the point is in it. A zone has a range on each axis (from and to; an empty end reaches the axis's end, an empty axis is any value), **Mute** or **Bypass**, and optional canvas groups, so one zone can say "Width 512 to 900 and Height from 1000". Each zone gets its own dot at the node's left, named after it, beside its line under the pad: wire a node (or a WP Node Group) into it. While the point is in the zone, that node and the zone's groups take its mode; outside, they run. Untick **Wire dot** to drive only groups. Each zone has its own colour (a new zone takes one no other zone shows; pick another in its editor), stronger while the point is in it. Its corner icon shows what it does (a muted speaker for Mute, a skip arrow for Bypass, a tag for Words); once something is wired or picked, the icon is a button that goes to what it drives. On the round Stick a zone follows the circle's edge instead of running past it. When several zones, sliders or toggles drive one node, Mute beats Bypass beats Run.
- **Zone words**: A zone can also be **Words** instead of Mute or Bypass: tick **Zone words**, name the variable in the box after its `$` (`pad_zone` by default; the template lists it like the axes) and give each Words zone its text, plus an optional negative. While the point is in a zone, the variable says that zone's words and its `.num` is the zone's place (1 for the first zone); outside every zone it says the **Elsewhere** text (with its own **Elsewhere negative**) and `.num` is 0. A Words zone has no dot of its own.
- **context (out)**: The Context with both axis variables added.
- **x / y (out)**: Each axis's number, named after the axis: an INT or a FLOAT (by default an INT at 0 decimals, else a FLOAT).

![The styles: Size, Stick, Pad with Show words, and Pad with Snap to dots on a cfg × steps pad.](Images/wp-slider-2d-styles.png)

### Editing an axis

![The Height axis's window: the same settings as a WP Slider slider, with an Output type instead of the output box.](Images/wp-slider-2d-window.png)

An axis's pencil opens the same window as a WP Slider slider: Name, Variable, Range, Snap to step, Value (Number, Text or Words), Negative and Looks work the same way. **Output** picks Auto, INT or FLOAT; an axis always has its output.

### Per frame in a Context Loop

After a WP Context Loop, a **Frame** bar shows on top, as on WP Slider: pick a frame and the point you set goes into that frame only, and the frame icon at the end of each axis chip turns amber where that axis has its own value (click it to go back to Base). Zone words follow the frame's point. A pad with a zone that mutes or bypasses keeps one point for every frame.

---

## WP Slider 3D

*Three numbers at once: an XY pad with a Z fader, a camera or a light round the subject, or a blend of three things on a triangle.*

### What it's for

**WP Slider 3D** sets three numbers together. Each axis is a slider of its own, as in WP Slider 2D: it writes `$its_variable` (the number, your text or a word per range), `$name.num` reads its number, and it has its own output, `x`, `y` or `z`.

There are three ways to draw it:

- The **pad** styles (Pad, Size, Stick) are the 2D pad with an upright **Z fader** beside it. A ring round the point grows with Z, and the mouse wheel over the pad moves Z one step.
- **Orbit** puts a camera or a light round the subject: X is the angle round it, Y the height, Z the distance. Its **Camera** and **Light** words turn the three numbers into one template line, like `$view` = `front-left view, high angle, medium shot`, ready for a prompt or a multi-angle LoRA.
- **Mix** is a triangle with one thing at each corner. Drag the point to blend them; the three shares always add up to 100%, like `$style_mix` = `(watercolor:0.40), (ink sketch:0.30), (oil painting:0.30)`.

![The pad styles: X and Y on the pad, Z on the fader beside it, with a ring round the point that grows with Z.](Images/wp-slider-3d.png)

### When to use it

**Good for:** A camera angle for a character or product shot: Orbit with the Camera words, `$view` in the prompt. Where the key light comes from: Orbit with the Light words, `$light` in the prompt (backlight, side light from the left, overhead light …). A blend of three styles, moods or LoRAs that adds up to one: Mix, each axis a weight. Three numbers you tune together: cfg, steps and denoise.

**Better with something else:** Two numbers: WP Slider 2D. Numbers you set one at a time: WP Slider.

### Controls

- **upstream (in)**: Optional Context to extend. Only nodes after this one see the node's variables.
- **Pad and Z fader**: The Pad, Size and Stick styles work as in WP Slider 2D, with the Z fader beside the pad.
- **Orbit**: The top view sets X, the angle round the subject (0 the front, 90 the right, ±180 the back), and how far from the middle sets Z, the distance. The side view sets Y, the height angle from below to straight above. The subject is a head and shoulders with its nose to the front. The arrow keys turn it and move it out and in.
- **Mix**: X sits on top, Y bottom left and Z bottom right, each named after its axis. The closer the point to a corner, the more of it. Each axis writes its share of its own range: with 0 to 1 a 50% share is 0.50, with 0 to 1.5 it is 0.75. The arrows move the point, Home makes the shares equal and 1, 2, 3 jump to a corner.
- **X, Y and Z**: Above the pad: each axis's name, its `$variable` and its number now.
- **Template**: Under the axes once the Orbit words or the Mix example are on, or after **+ Template** in the edit strip: one `$variable` that joins the three. It is a Text value reading the axes' variables, so you can reword it right on the node while the edit strip is open, with the result shown under it; the bin removes it.
- **Pencil (toolbar)**: Select the node and the indigo pencil in ComfyUI's selection toolbar shows the edit strip: a pencil on each axis and the template, the style and its looks, and **Done**.
- **Style**: Picking **Orbit** puts the camera words on the axes unless X already turns from -180 to 180. Picking **Mix** puts the style example on them unless there is a template already.
- **Look and Words (Orbit)**: Look draws a camera or a light (an amber sun). **Camera words** or **Light words** puts that word set on all three axes: X the side (front, front-left … back), Y the height (eye level, high angle …; for a light low, high or overhead), Z the shot (close-up … wide shot; for a light soft, diffused or hard), and the template that joins them. It replaces the axes' ranges and words.
- **Zones**: As in WP Slider 2D (Mute, Bypass or Words), with a Z range too: a zone needs X, Y and Z in its ranges. The pad tints the X and Y part, and each zone's Z range is a bar in the zone's colour beside the Z fader (overlapping zones sit side by side); while Z is outside a zone its box on the pad fades. Orbit draws each zone on both panes (a ring part from above for X and Z, a fan from the side for Y and Z), and Mix shades the part of the triangle whose shares fit the zone's ranges.
- **Style example (Mix)**: Three art styles (Watercolor, Ink sketch, Oil painting) as Number axes from 0 to 1, kept out of the prompt, and the template `$style_mix` that weights each one. Rename the axes and reword the template for your own three. It replaces the axes and the template. S/M/L sets the triangle's size.
- **context (out)**: The Context with the three axis variables (and the template) added.
- **x / y / z (out)**: Each axis's number: an INT or a FLOAT (by default an INT at 0 decimals, else a FLOAT).

![Orbit with the Camera words: the top view sets the side and the distance, the side view the height, and $view reads front-left view, high angle, medium shot.](Images/wp-slider-3d-orbit.png)

![Mix with the style example: 55% Watercolor, 30% Ink sketch and 15% Oil painting, and $style_mix weights each one.](Images/wp-slider-3d-mix.png)

### Editing an axis or the template

An axis's pencil opens the same window as a WP Slider slider: Name, Variable, Range, Snap to step, Value (Number, Text or Words), Negative and Looks work the same way. **Output** picks Auto, INT or FLOAT; an axis always has its output. The template's pencil opens it as a Text value.

> The Orbit words are ordinary Words ranges, so you can change any of them in the axis window: rename `medium shot` to `cowboy shot`, or add a range. The back of the subject covers both ends of the turn, -180 and 180.

### Per frame in a Context Loop

After a WP Context Loop, a **Frame** bar shows on top, as on WP Slider: pick a frame and the point you set goes into that frame only, and the frame icon at the end of each axis chip turns amber where that axis has its own value (click it to go back to Base). Zone words follow the frame's point. A pad with a zone that mutes or bypasses keeps one point for every frame.

---

## WP Node Group

*Gather nodes so one WP Toggles switch mutes or bypasses them all.*

▶ **Video:** [WP Node Group in depth: switch many nodes at once](https://youtu.be/rWgYvOhoT0c) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

**WP Node Group** collects nodes for a WP Toggles control. Wire the nodes in on the left and its output into a toggle's dot: when the toggle is off, every node in the group is muted or bypassed. Groups can go into groups. It never runs and is left out of the prompt.

With nothing wired in, put it inside a canvas group instead: it then stands for every node of that group. Muting or bypassing it, or a toggle or relay driving it, mutes or bypasses the whole group.

### When to use it

**Good for:** One switch for a whole branch: a detailer, an upscale pass, a LoRA stack. Muting or bypassing by hand from one place. A mute or bypass switch that lives inside a canvas group, with no wires.

**Better with something else:** A WP Toggles row driving canvas groups it sits outside: pick the groups by title in the toggle.

### Controls

- **node dots (in)**: Wire any node's output in. A new free dot appears as you wire; a freed one goes. Each shows its node's title.
- **nodes (out)**: Wire it into a WP Toggles control dot: that toggle then mutes or bypasses every node here.
- **Run / Mute / Bypass**: Set every node in the group at once.
- **Mode chip**: Each row's chip shows its node's mode. Click it to go Runs → Muted → Bypassed.
- **Whole group**: With nothing wired into its dots (a WP Mode Relay doesn't count), the node gathers every node of the canvas group it sits in, the smallest one when groups nest, and the bar names that group. Nodes a wired-in relay watches stay out. Wire any node in and it goes back to only the wired ones.
- **Covers**: Shown while it stands for a canvas group. Its group: the smallest group it sits in, inner groups included. Not inner: that group, leaving out the nodes of groups inside it. Every group: every group it sits in, outer ones too.

> [!TIP]
> Muting or bypassing the group node itself does the same to its nodes, and setting it back lets them run.

### Whole canvas group

A WP Node Group with nothing wired into its dots looks for the canvas group it sits in and gathers every node of it, so you don't wire each one. The bar then reads **Whole group: &lt;title&gt;** with the count. When groups nest it takes the smallest one around it, inner groups included; **Covers** changes that to **Not inner** (leave out the nodes of groups inside it) or **Every group** (outer groups too). A WP Mode Relay wired in doesn't count as a wired node, and the nodes that relay watches stay out, so the relay never changes what it reads. Wire any other node in and the group node goes back to only its wired nodes.

![A WP Node Group with nothing wired in sits in the Hires fix group. It is bypassed, so the three nodes of the group are too, and the node outside stays on.](Images/wp-node-group-whole-group.png)

*Bypassing the group node bypasses the whole Hires fix group; Empty Latent Image, outside it, keeps running.*

> [!NOTE]
> Notes, bookmarks and other frontend-only nodes in the group are left alone. A WP Toggles node driving the group node never mutes itself, even when it sits in the same group.

With a group node in an outer group and another in an inner one, the outer node covers the inner group's nodes too. When toggles of one WP Toggles node both reach a node, off wins: it runs only while every one of them lets it, whichever you clicked last.

![The outer group node is set to Not inner and bypassed: Outer text is bypassed, Inner text keeps running under the inner group node.](Images/wp-node-group-covers.png)

*Outer node on **Not inner**: bypassing it leaves the Inner group alone.*

---

## WP Mode Relay

*When the nodes it watches get muted or bypassed, mute, bypass or run a WP Node Group.*

▶ **Video:** [WP Mode Relay in depth](https://youtu.be/LYNoJcENR1k) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

**WP Mode Relay** chains mutes and bypasses. It watches the nodes wired into it and, when what they do changes, sets the nodes of the WP Node Group its output goes into. So muting a sampler can bypass its whole save branch, or bypassing one LoRA can let a different one run. It never runs and is left out of the prompt.

![WP Model Info is muted, so the relay watching it sends Mute and its WP Node Group mutes the Render settings nodes.](Images/wp-mode-relay.png)

*The watched node is muted, so the relay mutes the node in its WP Node Group.*

### Controls

- **watch dots (in)**: Wire the nodes to watch. A new free dot appears as you wire.
- **drives (out)**: Wire it into a WP Node Group: the relay sets that group's nodes.
- **All muted**: What to send when every watched node is muted: Run, Mute, Bypass or nothing (—).
- **All bypassed**: What to send when every watched node is bypassed.
- **Any runs**: What to send when at least one watched node runs.

> [!TIP]
> A mix of muted and bypassed sends nothing. The relay acts only when the watched nodes change, never when a workflow loads.

---

## WP Prompt Assembler

*Write a template with $variables and get the prompt and its negative.*

▶ **Video:** [WP Prompt Assembler in depth](https://youtu.be/Zq7pY42f_qI) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it does

Write `a $style portrait of $subject, $lighting` and the Assembler puts each variable's value in its place, every run. The result is plain text for CLIP Text Encode. Variables you set to **Hide from prompt** print nothing.

**Good for:** One per prompt you need: the main prompt, a face detailer, one per region; Each reads the same Context, so their picks agree.

**Better with something else:** Rolling anything: it has no seed. Pick in a wildcard and use its $variable.

![The Assembler with a template, its variable chips and its preview. The preview inside the node is a sample roll; the two Preview as Text nodes show what the run printed.](Images/wp-prompt-assembler.png)

*The Assembler with a template, its variable chips and the resolved preview. A variable nothing sets is underlined and shown as a dashed chip.*

### Write a template

- Type `$` and pick a variable, or click a chip in the **variables** strip to insert it at the cursor.
- A variable nothing sets is underlined in amber and shows as a dashed chip, and prints nothing when you run. Click the chip to remove it from the template.
- With a **WP Context Loop** upstream, a variable that only some frames set (a module switched on or off per frame) is not missing: its chip is blue with a frame tag such as `#4`, the header counts it as **on some frames**, and pointing at it says which frames render it empty. The preview shows one frame, the one picked under the Loop's **Edit frame**; the **‹ 1/4 ›** arrows above it step through them. Each frame's preview rolls on that frame's own seeds and knows its `$iteration`, so it changes as you step, like the run does. See [Per-iteration overrides](Concepts#per-iteration-overrides).
- `$$` prints a single dollar sign.
- **Save** and **Load** in the toolbar keep templates in your library (see [Templates](Modules#templates)).
- To take the template from another node, wire its text into the `template` input (hover the box to see the dot). The box then says **From the template input**; the wired text is the template and its `$variables` still fill in. The negative template takes a wire the same way. Disconnect the wire to type in the box again.

> [!WARNING]
> The Assembler doesn't roll. `{a|b|c}` prints exactly as typed and `@{…}` prints nothing. Put choices in a wildcard or combine and print its variable.

**How empty variables are tidied.** When a variable comes out empty, the commas around it and a joining word left with nothing after it ("with", "and") are removed. Your own words stay: with `$hat`, `$scarf` and `$place` empty, `a girl wearing $hat with $scarf, $pose, in the $place` gives "a girl wearing, sitting". Write templates that still read well when something is empty (put the verb inside a combine), and use WP Prompt Cleaner to remove duplicates. Emoticon tags such as `:d` are kept.

### JSON prompts

Some models, such as Ideogram 4 and FLUX.2, also read a prompt written as JSON. Set **JSON** next to **preview** and the template is JSON with `$variables` inside its quotes. Quotes and line breaks in a rolled value are escaped and empty values are left out, so what comes out is always valid JSON. The preview shows it laid out over several lines, or names the line with a mistake. See [Write a JSON prompt](How-To#write-a-json-prompt).

### A prompt per frame

With a **WP Context Loop** upstream that runs more than one frame, a **Frame** bar shows above the template, like WP Toggles'. Empty (**Base**) is the prompt and negative every frame uses. Pick a frame (in this bar, with the preview's arrows, or in the Loop's **Edit frame**) and the template, the negative and the preview show that frame. Type while a frame is shown and the change goes into that frame only: it gets its own prompt or negative, and the bar counts the frames that have one.

![Frame 3 of 9 picked on the Assembler: the line under the bar says frame 3 has its own prompt, which ends in "in the rain", and the preview of frame 3 shows it.](Images/assembler-own-prompt-frame.png)

- Under the bar, a line says when the frame shown has its own prompt or negative; its **Base prompt** and **Base negative** buttons put that frame back on Base. Typing the Base text again does the same.
- A frame's own prompt wins over a template wired into the input, on that frame. With the template wired, the note under the bar names the frames whose own text runs instead, and showing one of them lets you edit it.
- The preview of a frame matches the run: in a sweep it shows that frame's swept options (with **Hold other picks**, everything else stays on frame 1's picks), and when a rule keeps a value across frames or the template reads `$name.prev`, it plays the frames before first, so a counter shows 3 on frame 3.
- Missing-variable warnings, the pre-run check and Library health read each frame's own prompt and negative too, so a wildcard only a frame prompt uses isn't called unused.
- Outside a Loop the node prints its own template and negative, whatever the frames hold.

### Hide the variables you don't use

A big Context offers many variables, and most of them feed other variables rather than the prompt. The eye button in the **variables** toolbar (beside Load, Save and Clear) marks every variable that neither this template nor the negative template reads as **internal**, so the chip strip and the `$` list only offer what you print.

- Internal only hides a variable from Assemblers. Combines, rules, constraints and the Var nodes still read it, so `$hero` used inside `$scene` keeps working.
- Every other Assembler on the same context is checked first: a variable one of them prints (`$x.0`, `$x.AXIS` and `$x.neg` count) is kept.
- A Context module has one internal switch for all the variables it writes, so a fixed values module that also writes a variable in use is left as it is.
- It flips the same switches you would: the globe on a module, an Injector row, a toggle, a Model Info row or a Loop variable. The message says what it marked and what it kept and why; **Undo** in it puts everything back.
- An Assembler whose template comes from a wire can't tell what it uses, so nothing it can see is marked.

### The negative output

Wildcard options, fixed values, combines and derivations can carry negative words. The `negative` output collects them, but only for variables this template printed: an Assembler for a face detailer that prints just `$face` never gets the hair negatives.

![Hair, Weather and Quality feed an Assembler with both outputs wired. The negative preview shows the words collected from the variables the template printed.](Images/assembler-negative.png)

*Hair, Weather and Quality feed an Assembler with both outputs wired. The negative preview shows the words collected from the variables the template printed.*

- A new Assembler's negative template starts with `$negatives`: just the collected words. Add your standing negative around it, e.g. `lowres, bad anatomy, $negatives`.
- Without `$negatives` the negative is only what you write, and an empty box is an empty negative. Workflows saved before this get `$negatives` added when they load, so they print the same.
- Repeated tags are dropped, also when written with a weight like `(blurry:1.2)`.
- **Clear template** empties the negative template too.

More in [Negatives](Concepts#negatives).

### Inputs and outputs

- **context (in)**: The variables from a WP Context (or anything that ends in one).
- **template**: Your prompt with $variables in it.
- **negative_template**: Optional, in the collapsible negative section. Your standing negative, with $negatives where the collected negative words go.
- **prompt (out)**: The finished prompt. Wire it into CLIP Text Encode or a WP Prompt Cleaner.
- **negative (out)**: The negative words of the variables this template printed, plus your negative template. Wire it into your negative CLIP Text Encode.

---

## WP Prompt Cleaner

*Tidy a prompt: duplicates, stray commas, brackets, LoRA tags, blocked words.*

▶ **Video:** [WP Prompt Cleaner in depth](https://youtu.be/pxq0d4rCO8c) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

Wire a prompt, usually from a **WP Prompt Assembler**, into the Cleaner. It tidies spaces, empty brackets, stacked weights and LoRA tags, drops duplicate tags, and removes words on your blocklist. The clean text goes on to CLIP Text Encode. It needs no Context.

**Good for:** Removing duplicates and near-duplicates after the Assembler; Merging weights, spacing LoRA tags, blocking words.

**Better with something else:** Fixing a pack: if it often removes something, fix the option that wrote it.

> [!TIP]
> Never blocklist or fuzzy-dedupe a LoRA's trigger words, or the LoRA stops working. The blocklist matches whole words, so list every form of a word you block (see **Adult (NSFW) packs**). For prose prompts use text mode on Gentle: tags mode splits on commas, so it would split sentences.

![A messy tag list and negative go into WP Prompt Cleaner and come out without the doubled tags, empty brackets and stray commas. Each rule counts its fixes, and Last run sums them up.](Images/wp-prompt-cleaner.png)

*A messy tag list goes into WP Prompt Cleaner and comes out without the doubled tags and stray commas. Each rule shows how many fixes it made.*

### Inputs and outputs

- **prompt (in)**: The text to clean, usually from a WP Prompt Assembler. Any text works.
- **cleaner widget**: Pick a mode and a preset, switch single rules on or off, and edit the blocklist. After a run it shows how many fixes each rule made, and **Last run** opens the run in a window.
- **negative (in)**: Optional. A negative to clean too: type it or wire in the Assembler's negative. Left empty, the negative output is empty.
- **blocklist (in)**: Optional text from another node, such as one shared word list feeding several cleaners. Its entries join the panel's blocklist (comma- or newline-separated in list mode, one per line in regex mode) and turn the blocklist on; the Blocklist button reads + input. Its dot sits beside that button and shows when you hover it or wire it.
- **prompt (out)**: The cleaned prompt, for CLIP Text Encode.
- **negative (out)**: The cleaned negative, using the negative column's rules. Wire it into your negative CLIP Text Encode.

### Mode

**Tags** is for comma-separated tag lists, the usual SD style: the Cleaner works tag by tag. **Text** is for sentences: tag rules such as duplicate removal are off, and the blocklist removes just the word, not the whole phrase.

### JSON prompts

When the text is a JSON prompt, the Cleaner sees that by itself. Each rule then works inside each value on its own, so nothing breaks the JSON. Names, numbers, colors written `#RRGGBB`, and the values under `text` and `type` are never changed. A value a rule empties leaves with its name. JSON values are usually sentences, so **Text** mode suits them best.

### Presets

- **Gentle**: Only tidies spaces and commas: doubled spaces, spaces at the ends and before a comma, doubled commas and empty slots between them (blurry, , lowres becomes blurry, lowres). The safest choice.
- **Balanced**: Also removes empty brackets, tidies LoRA tags and stray punctuation, and drops exact duplicate tags. None of these change what the prompt means. A good default.
- **Aggressive**: Also merges stacked weights and drops near-duplicates: the same words up to plurals and a leading a, an or the ("a knight", "knight" and "knights" keep the first), or tags 90% alike letter by letter, which includes the same tag at another weight. Now and then it removes something you meant to keep.
- **Custom**: Shown when you've switched single rules away from the preset.

### Prompt syntax rules

Three rules read brackets and tags the way ComfyUI does. They work in both modes and run first, so anything they leave behind is tidied in the same run.

- **Empty groups**: Removes brackets with nothing inside: (), [], ( , ), (:1.2), and groups left empty once those go. red (), dress becomes red, dress. The usual cause is a weighted reference that printed nothing: (@{hat}:1.2) becomes (:1.2). On from Balanced.
- **Merge weights**: Folds stacked weights into one group by multiplying them, as ComfyUI does (a bare ( ) counts as 1.1): ((a:1.1):1.2) becomes (a:1.32), (((a))) becomes (a:1.33), and (a:1.0) becomes plain a. Only merges when the inner group is everything inside the outer one, rounds to 2 decimals, and never touches [ ]. On in Aggressive.
- **LoRA spacing**: Tidies <lora:…> tags (and lyco, locon, hypernet, <embedding:…>): < lora : x : 0.8 > becomes <lora:x:0.8>, and girl<lora:x:1> becomes girl <lora:x:1>. Spaces inside a file name stay. On from Balanced.

> [!TIP]
> Escaped `\(` `\)` stay literal, LoRA and embedding names are never edited, and if the brackets don't balance the bracket rules leave the prompt exactly as written.

### Cleaning the negative

With a negative wired in, one Cleaner cleans both. The rule list gets a second column of tick boxes for the negative. It follows the prompt column, except near-duplicate removal and the blocklist are off: near-duplicates in a negative are usually on purpose, and blocked words often belong in a negative.

**Drop negative tags also in prompt** (off by default) removes a tag from the negative when the prompt asks for it too, since the model can't both draw it and avoid it. Either way, the Last run strip names the tags the two share on an amber line of their own.

### Last run

After a run, click **Last run** at the bottom of the node. A window shows the text before and after side by side: removed tags struck through on red, new ones on green. A rule that only rewrote a tag, such as ((silver hair)) becoming (silver hair:1.21), shows as one tag out and one tag in.

Below that is one line per rule that changed something. Click a line to see that rule's own before and after, and why it fired: each tag a dedupe dropped beside the tag it repeats, each near-duplicate with how alike they are ("detailed backround is 94% like detailed background") or, for a plural or a/the, that it "is another form of" the tag kept, and each blocked tag with the blocklist entry it matched. The cause is marked in blue in the text. With a negative wired in, **Prompt** / **Negative** at the top switches between the two. **Copy cleaned text** copies the result.

Each rule runs once per run, in the order of the list (bracket and LoRA rules first, then whitespace, punctuation, tag dedupe, fuzzy dedupe, blocklist), on what the rule before left. So a rule can count 0 because an earlier one already fixed it: the empty slot in `blurry, , lowres` goes with whitespace, leaving punctuation nothing. Duplicate removal never touches `BREAK` or `AND`, and punctuation keeps emoticon tags such as `:3` and `-_-`.

![The Last run window: Before and After side by side, then one line per rule. Opened lines show the dropped tag in red beside the tag it repeats or the entry it matched in blue, with that cause marked in blue in the text.](Images/wp-prompt-cleaner-last-run.png)

### Blocklist

Add words or phrases you always want removed. Two modes:

- **List:** words separated by commas or new lines; capitals don't matter. In Tags mode the whole tag with the word goes; in Text mode just the word.
- **Regex:** one pattern per line; capitals don't matter. A broken pattern is skipped and named in the run stats.

> [!TIP]
> Hover a rule for what it does. After a run, the count next to each rule shows what it removed, and **Last run** shows which tags and why.

---

## WP Image Filter

*Pause the run and pick which images (and their prompts) go on.*

▶ **Video:** [WP Image Filter in depth: pick, paint and refine](https://youtu.be/tcs5D7BiGTI) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

Upscaling every image of a batch costs time on the ones you'd throw away. Put **WP Image Filter** between the first KSampler and the upscaler: the run stops there, a picker shows every image, and only the ones you pick continue. Everything that belongs to an image travels with it, so the upscaler gets each picked image's own latent, conditioning and prompt.

**Good for:** A human pick before an expensive second pass (hires, upscale, detailer, video); Curating a sweep grid; Inpainting a picked image in the same run.

**Better with something else:** Unattended runs: the queue waits while the picker is open. Set it to pass all, or give it a timeout.

### Where it goes

*KSampler + VAE Decode (images, latent) → WP Image Filter (you pick) → Upscaler (picked only)*

> [!TIP]
> With a **Context Loop**, every iteration is a frame. The picker groups images by frame, and the prompt, conditioning and Context of a frame are kept only when one of its images is. A WP Context after the filter that keeps a value across frames (a counter, `$name.prev`) sees only the frames you kept, so the count runs on over them: keep the counter before the filter when it should count every frame.

### Inputs & outputs

Every input has a matching output. Connect only what you need.

- **images**: The images to pick from. Required: this is what the picker shows.
- **latent, masks**: Sliced to the picked images. A mask you paint in the picker replaces that image's mask.
- **positive, negative**: CONDITIONING. A batched conditioning is sliced with the images; a single one is kept for every frame that keeps an image.
- **positive_text, negative_text**: The prompt strings, kept or dropped with their frame.
- **context**: Each frame's WP Context, kept or dropped with it.
- **clip (in)**: Optional. Re-encodes a prompt you edit in the picker, so the positive/negative conditioning follows the edit. Without it, an edit changes only the text outputs.
- **extra_1, extra_2**: Any type. The output takes the type of what you connect. Batched values are sliced, anything else follows its frame.
- **picks (out)**: What was kept, as frame:image (1-based), for example 1:2, 3:1.
- **labels (out)**: One label per item, in step with images: `#3 · red · 2` by default, or the name you gave the image in the picker. An item with several images has one line per image. It is the last output, so workflows saved before it keep their links.

### The picker

The picker has three modes, switched at the top or with **G**, **D** and **Z**. The window keeps its size in every mode, the pick count and the Keep buttons stay in the footer, and the picker opens in the mode you left it in. With a timeout, the footer counts down; click it to add 1, 5, 10 or 30 minutes and the node waits that much longer.

![Grid: six loop frames of two images each, at tile size M. Three images are picked.](Images/wp-image-filter-picker.png)

*Grid: six loop frames of two images each, at tile size M. Three images are picked.*

- **Grid (G)**: Pick fast. Click an image or press Space over it; Ctrl+A picks everything; a frame says how many of its images are picked, and its Pick frame button picks them all. Tile size S, M, L or Fit (F, as big as the picker allows). Picked only hides what you left out (remembered; it waits until something is picked). Same in every frame picks the 1st, 2nd … image of every frame at once. Double-click an image or click its frame to open it in Detail. Each image's label sits under it; click it to rename. When a run mixes sizes or shapes, every tile takes the shape most images share and the others fit inside it, so rows line up; each tile then says its size (1216 × 832).
- **Detail (D)**: One image next to its size, seed and label (click to rename), with Pick / Picked (P), Compare (C) and Pick frame at the top of the side panel and three tabs under them: Values, Prompt and Mask. Each value is marked in the prompt in its own colour (the same colour in Values); hover a mark to see which variable set it (a value a prompt cleaner reordered is marked piece by piece). Values lists what the prompt uses first, with a search box and a Hide on/off switches box (remembered); while comparing, the values that differ from the pinned image head the list (old → new). Prompt and negative have copy buttons. Only what is wired shows. Every image is scaled to fill the same space, whatever its size, so stepping never moves the buttons. ←/→ step, and so do the mouse wheel and a click in the clear space beside the picture (left half back, right half on); Image N in every frame picks the same image of each frame; the strip under the picture groups a loop's images by frame and jumps to any image. C compares two images with a slider, M paints a mask.
- **Zoom (Z)**: Only the picture, and the picker grows to the whole window (back to its usual size in Grid and Detail), at Fit, 100%, 200% or any level between (− / +, keys 0 1 2). Scroll zooms toward the mouse, drag moves, double-click goes to 100% at that spot. Zoomed in, a mini-map shows where you are (click or drag it to move); the bar fades while the mouse is still. **F** (or the fullscreen button) fills the screen with the picture, with the frame's images, where you are (3 / 8), **Pick** and **Keep picked** along the bottom. ←/→, the ‹ › on the edges, Shift+scroll and a click in the clear space beside the picture (left half back, right half on) step to the next image and keep the zoom and the spot; when it has another size, the zoom keeps the spot the same size on screen, and the image swaps in only once it has loaded. The label says Picked once picked, and while the run waits it shows the time left too (amber in the last 30 seconds). **C** pins the image and the next one shows beside it, locked to the same zoom and spot.

![Zoom on the hand in frame #5 at 200%. The mini-map shows where you are and the label says the image is picked. Step with the arrow keys and the next image opens on the same spot.](Images/wp-image-filter-zoom.png)

*Zoom on the hand in frame #5 at 200%. The mini-map shows where you are and the label says the image is picked. Step with the arrow keys and the next image opens on the same spot.*

- **Enter**: Keep the picks and let the run go on.
- **Escape**: Step back a mode: Zoom to Detail, Detail to Grid. From Grid it tucks the picker away; a waiting pill at the bottom of the screen opens it again, picks intact. The × in the header tucks it away from any mode.

**Keep all** sends everything on. **Stop branch** stops the nodes after this one; the rest of the run finishes normally. Cancelling the run closes the picker.

> [!TIP]
> A short chime plays when the picker opens, and the tab title starts with **● Pick images** while something waits, so you notice from another tab. Turn the chime off with **Image Filter sound** in Settings; turn on **Image Filter desktop notification** to also get a system notification while the tab is in the background.

### Labels, sweep grid and Send to Loop

With a **Context Loop**, each frame is labelled with its number and the options its sweep pinned (for example `#3 · red · pencil`). Hover a label to see the frame's seed and prompt. A sweep of two or more wildcards opens in Grid as a **table**. The bar above it picks which wildcard goes on **Rows** and which on **Columns** (⇄ swaps them); any others **Split by**, one small grid per value. Click a row, column or group name to pick all of it. **Layout › Frames** switches back to the list.

![A sweep of $time × $medium × $mood as a table: rows and columns, split by $mood.](Images/wp-image-filter-grid.png)

*A sweep of $time × $medium × $mood as a table: rows and columns, split by $mood.*

**Send to Loop** writes your picks back to the loop: the picked frames' seeds are locked (when the loop overrides seeds) and every other frame is bypassed, so the next run repeats only what you kept.

### Label each image

Every image has a label, and the `labels` output sends them in step with `images`, one per item. By default a label is the frame number (the loop's number with a Context Loop), the options its sweep pinned, then the image number when the frame has several: `#3 · red · pencil · 2`.

- Rename an image under its tile in **Grid**, or under its title in **Detail**. Clear the name to get the default back.
- With **Same shape** an item holds a frame's picks together, so its label has one line per image.
- **Pass all** labels images `#3 · 2` (no picker, so no option names), and **Reuse last picks** keeps the names from the last pause.

![Grid with a label under every image: the frame number, the swept option and the image number, and one image renamed.](Images/wp-image-filter-labels.png)

*Grid with a label under every image: the frame number, the swept option and the image number, and one image renamed.*

### Refine before it goes on

In **Detail**, the side panel edits the frame's positive and negative prompt and paints a mask for the upscaler. Edits travel with the picks; tiles show ✎ for an edited prompt and ◐ for a painted mask.

- An edited prompt replaces the text output. Wire a **CLIP** into the filter's `clip` input and the conditioning is re-encoded to match; without one the conditioning stays as it was, and a **text only** tag on the Prompt says so.
- With **Same shape** a frame's picks go on together, so a prompt edit covers the whole frame. With **One per image** it covers just that image.
- A painted mask goes to the `masks` output, resized to the image. Images you don't paint keep the incoming mask, or an empty one when nothing is wired in. Once painted, the Mask tab previews it: **Over image** tints the masked part, **Mask only** shows it white on black, as the output sends it.

![Detail on frame 3: Pick, Compare and Pick frame at the top, then the Prompt tab with each value marked in its own colour (hovering one says which variable set it) and the negative. The strip below groups the images by frame.](Images/wp-image-filter-refine.png)

*Detail on frame 3: Pick, Compare and Pick frame at the top, then the Prompt tab with each value marked in its own colour (hovering one says which variable set it) and the negative. The strip below groups the images by frame.*

### Paint a mask

**M** or **Paint** on the Mask tab opens the painter over the image. A mask is not just on or off: each pixel can be part-way masked, and inpainting changes those parts less, so soft edges blend in without a seam.

- **Brush** paints where you drag. **Lasso**: drag around an area and let go to fill it. **Fill**: click to fill the area under the pointer, up to the lines you painted (paint an outline, then fill its inside), or click a painted area to take all of it.
- **Paint** adds to the mask and **Erase** takes it away, with any tool (**X** swaps).
- **Size** is the brush (**[** and **]** change it). **Hardness** softens the edge of the brush, lasso and fill; at 0% the edge fades over half the brush size. **Strength** masks part-way: one stroke at 50% stays 50% where it crosses itself, and a second stroke adds on top.
- A ring under the mouse is the brush at its real size (dashed when erasing, with a dotted inner ring where a soft edge starts).
- **Undo** and **Redo** (Ctrl+Z, Ctrl+Shift+Z) step through strokes, Invert and Clear while the painter is open.

![The painter: a soft brush stroke at the top, an outline filled with Fill, and a soft-edged Lasso on the right. The side panel has the tools, Paint / Erase, Size, Hardness and Strength, then Undo, Redo, Invert and Clear.](Images/wp-image-filter-mask.png)

*The painter: a soft brush stroke at the top, an outline filled with Fill, and a soft-edged Lasso on the right. The side panel has the tools, Paint / Erase, Size, Hardness and Strength, then Undo, Redo, Invert and Clear.*

### Settings on the node

![WP Image Filter after a run of four frames with two images each: three were picked, and only those reach the Preview Image.](Images/wp-image-filter.png)

*WP Image Filter after a run, next to a Preview Image of the three images it kept.*

- **Mode**: Pause & pick asks every run. Reuse last picks keeps the same picks without asking, and asks again when they no longer fit. Pass all lets everything through.
- **Send picks as**: Same shape keeps each frame's picks together as one batch. One per image sends every pick as its own item, with its own copy of its frame's prompt, conditioning and Context.
- **Timeout**: Seconds to wait; 0 waits until you answer. After a timeout it keeps all, keeps the first image, or stops the branch.

The **Last run** strip under the settings shows what the last run kept.

---

## WP Label & Grid


▶ **Video:** [WP Label & Grid in depth: XY plots and contact sheets](https://youtu.be/T_-Dbi0qqD0) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)
Puts labels on images and lays them out in one labelled grid, from a single image up to a whole sweep.

### What it's for

Comparing runs side by side is easier when every image says what it is. **WP Label & Grid** writes a label on each image and, if you like, lays them all out in one grid with a title and row and column headers. It takes one image, a batch, a list, or a Context Loop's frames of batches. Labels are optional.

![A 3 × 3 sweep (three outfits × three times of day) with the XY plot preset: rows from label part 1, columns from label part 2, the title from the run. The stand-in node draws an image per prompt.](Images/wp-label-grid.png)

*A 3 × 3 sweep with the XY plot preset: rows from label part 2, columns from label part 3, the cells keep their #N on a see-through band.*

### Use it

1. Wire your images into **images**. Labels are optional.
2. Pick where the label goes in the node's panel.
3. Run once. The panel says what came in (for example `3 frames × 4 images`) and marks the grid preset that fits it; click **Use it**, or pick another preset.

### Inputs & outputs

- **images**: one image, a batch, a list, or a list of batches. Required.
- **labels**: optional text, one entry per item and one line per image of its batch; one line covers the whole batch, and a single one-line label covers every image of every item. The Image Filter's **labels** output fits straight in. One typed text with a line per image works too, spread over the images in order. When the lines and images don't match, a warning under the run line says how many images got no line or how many lines were left over.
- **label_text**: optional text from another node for what each image shows; the tokens still work. A list gives one text per item, the last one covering any item past it.
- **title**: optional text from another node for the grid title. Once wired, the panel's Title shows that it comes from the wire.
- **row_headers, column_headers**: optional text from another node, one header per line (a list gives one per entry). Wiring one sets that side to typed headers and replaces its dropdown on the panel. Like a built-in widget's, each text input's dot sits beside the field it feeds (Text, Rows, Columns, Title) and shows when you hover that field or wire it.
- **images (out)**: the labelled images, in the shape they came in. A batch stays a batch.
- **grid (out)**: every image in one grid. The node also shows the grid on the canvas, so it can end a branch.

### Label

- **Text**: what each image shows. `{label}` is the incoming label (the default), `{frame}` and `{image}` count from 1 per input item, `{index}` counts across all images, `{count}` is how many there are. `\n` breaks a line. Hover a token above the box for what it gives. Without a labels input, `#{index}` numbers every image.
- **Place**: above, below, left or right adds a strip beside the image. **Over image** draws a see-through band over that edge instead and keeps the size, on any side. The last button draws no label.
- **Text direction** (left and right only): horizontal text, or vertical text turned along the edge (reading upwards on the left, downwards on the right), which keeps the strip thin.
- **Font and size**: your system fonts plus any you drop into the extension's `fonts` folder; type to search. An empty size is automatic, a share of the image width, so labels read the same at 512 px and at 4K. A font the machine doesn't have falls back to the default.
- **Colours**: click a swatch for the colour square and a hex box. The strip or band also has an opacity, and **None** drops it.

### Grid presets

Images can come as one batch, a list, or a list of batches, and each wants a different grid. A preset sets the layout and headers in one click; change anything after.

- **Fit the run**: the default. One batch fills a near-square sheet, up to six single images sit in one row, more fill a sheet, a list of batches gets one row per frame.
- **Sheet**: every image in turn, filled into a near-square sheet, or the columns you set.
- **Side by side**: every image in one row, for comparing a few runs.
- **Frame rows / Frame columns**: one row (or column) per frame of a loop, its batch across. With the Image Filter's labels they are headed #1, #2, ….
- **XY plot**: rows and columns from the two label parts that vary, each part's values as headers.
- **No grid**: only label the images.

### The grid

- **Layout**: fit the run, one row or column per frame, fill rows (with a column count, empty = near square), all in one row, all in one column. Label-part headers set the layout themselves.
- **Rows, Columns**: no headers, typed (one header per line in the box that opens), or a label part. The list shows what each part held on the last run. The node warns when typed headers are fewer or more than the rows or columns.
- **Title, Spacing**: the line above the grid; the gap between cells, the edge around the grid, and the cell width (empty keeps image sizes, a number scales every cell to it).
- **Colours**: the grid's background and the colour of headers and title. **Reset** puts spacing and these back.

### XY plots from labels

A label can hold parts joined by ` · `. The Image Filter writes `#3 · red · pencil`: the frame, then the sweep options in the loop's order, then the image number when a frame has more than one. With **Rows from label part 2** and **Columns from label part 3** (what the XY plot preset picks here), every image lands under its options whatever order it came in, the options become the headers, and the cells keep just `#3`. Two images with the same options (another seed) repeat the row.

An image with no label line (four images, three lines), or one whose label lacks a part, goes to a last row or column headed **(no label)**, so the grid stays a grid, and its cell keeps a blank strip in the grid's background. Column headers sit on the cells, so a header that wraps lines up with its neighbours.

### Good to know

- Long labels wrap to the image width; past three lines they end with "…".
- Images of different sizes are centred in the largest cell.
- Grids are capped at 16384 px on the longest side. Use the cell width to keep them small.
- Wire **grid** into a Save Image node to keep it.

---

## WP File Name

*Name saved images after what the run picked.*

Names saved images after what the run picked: `$character/$outfit_%date%` becomes a folder and a file name with nothing your system refuses in it. Wire **name** into Save Image's `filename_prefix`.

![A WP File Name node with the name $place/%frame%_$time_$shot, its preview and the names of the last run, wired into Save Image](Images/wp-file-name.png)

### On the node

- **context (in)**: Optional. The Context whose variables the name uses: wire in the last one before the Assembler. After WP Image Filter, use the Filter's own context output, so the names follow the images it kept.
- **text (in)**: Optional. Any text from another node, such as a checkpoint's name. Write $text where it goes. With this the node needs no Context.
- **Name**: What the file is called. Type words, $variables (accessors such as $outfit.COLOR work too) and date words. A / makes a folder: $character/$outfit saves into a folder per character.
- **Variable**: Lists every variable this node can read and adds the one you pick. Typing $ in the name does the same.
- **Date, seed**: Adds the date, the time, the seed, the loop frame or the picture's size. Save Image fills in the size; this node fills in the rest.
- **Words**: What joins the words of one value: red-coat, red_coat or red coat.
- **Longest value**: The most letters one value may add (5 to 200, 40 to start). A longer one is cut at a word.
- **Preview**: The folders and the name the next run gives, worked out by the same code as the run. In a Context Loop it shows the frame picked under the Loop's Edit frame.
- **Last run**: The names the last run gave, one per loop frame.
- **name (out)**: Wire it into Save Image's filename_prefix, or into any save node that takes a name as text. In a loop it gives one name per frame.

### Words it fills in

`%date%` (2026-12-22, or your own order with `%date:dd.MM.yyyy%`), `%time%`, `%seed%` (the last WP Context's) and `%frame%` (the loop frame). `%width%` and `%height%` are filled in by Save Image.

### How a value is tidied

Characters a file name can't hold, line breaks, prompt weights and LoRA tags go, words are joined, and a long value is cut at a word. Only a `/` you type makes a folder. An empty value leaves with its separator.

### Tips

- It works without a Context: wire any text into **text** and write `$text`.
- In a WP Context Loop each frame gets its own name. Several images per frame are numbered under that name. Save before any node that joins the frames into one batch.
- After WP Image Filter, wire the Filter's own **context** output in, so the names follow the images it kept.
- Save Image adds `_00001_` itself, so nothing is overwritten.

---

## WP Debug

*See every variable, pick and warning after a run.*

▶ **Video:** [WP Debug in depth](https://youtu.be/iwPrjMEK6kg) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

Wire a Context's output into a **WP Debug**. After each Generate it shows everything that reached that point. It has no output and changes nothing.

![The Scene Context feeding WP Debug after a run. The Variables tab lists each variable, its value, its tags and which module set it.](Images/wp-debug-viewer.png)

*A WP Context with the Starter set bundle and Hair, feeding WP Debug. The Variables tab lists each variable, its value, its tags and which module set it.*

### When to use it

**Good for:** Seeing why one run came out as it did: every variable, who wrote it, each pick and warning.

**Better with something else:** How often options come up over many seeds: use the Test Runner.

### The tabs

- **Variables**: Every $variable and its value at this point, in one card per node that set them (Contexts, WP Context Loop, WP Model Info, WP Toggles, the Context Injector), each with its own icon and colour. A small square gives each row's kind, and a Context module's odds, pin, sweep or branch sit beside its name. The quickest way to check what your wildcards picked. Negative words show under the value in red, with the module they came from when it isn't the variable's own. Toggles show true / false, or their value with its `.bool` state. A long value folds to three lines (a long list to its first three items) until you press **Show all**.
- **Trace**: The run in order: every module and every node that set variables is a numbered step, grouped by Context. Open one to see why it came out that way:
  - **Wildcard**: every option with its weight, chance and why it couldn't come up (filtered out, toggled off, excluded by a constraint, weight 0), the pool after each step, the seed, repeats and separator, and the constraints that changed the odds. When nothing could be drawn the option list opens by itself.
  - **Combine / fixed values**: the template or the text as written, and what each `$variable` read; a `$variable` nothing set is flagged.
  - **Constraint**: the steps it re-weighted (click one to go there). **Derivation**: which branch ran.
  - **Loop, Model Info, Toggles, Injector**: what they read: the frame, its seed and sweep combination; the model class, matched rule and file; a toggle's switch, upstream value or parent that is off; a template's inputs.
- **Warnings**: What came up during the run, such as missing variables or a constraint that changed nothing. Look here first when something seems off.
- **Raw**: Everything as JSON, with a download button. Handy for bug reports.

### The head

- **Run seed**: The seed the run depends on, labelled where it comes from: the Context Loop's seed, a WP Seeds base seed, a Seeds row, or a Context's own seed, whichever most Contexts run on. Click to copy it.
- **+N seeds**: Shows when some Contexts run on another seed. Point at it to see every Context's seed and where it came from; click it for the Trace, whose node headers say the source beside each seed.
- **Ask**: Opens the [AI assistant](AI-Chat) in the manager with this run attached, to explain why it came out so. Each warning has its own. Shows once an assistant model is set.
- **‹ ›**: After a Context Loop, step through the frames' runs. It follows the frame picked under the Loop's **Edit frame**, and stepping here picks that frame on the Loop too.

> [!TIP]
> The filter box at the top of each tab searches by variable name or warning.

**Show node** (in a row's menu) makes the module or field the row came from blink on the canvas. A collapsed node, a folded bundle, a folded Toggles group or the Injector's folded row list opens first; a node inside a subgraph opens that subgraph, which is left as it is.

### Where to put it

After one Context to check that step, or after the last to see everything. Use as many as you like; each shows what it sees at its own spot.

![Two Context → Debug pairs. The second Debug shows a negative ('umbrella') riding along with $weather.](Images/wp-debug-two.png)

*Two Context → Debug pairs. The second Debug shows a negative ('umbrella') riding along with $weather.*

---

## WP Var → Int

*Turn a number in a $variable into a whole-number input.*

▶ **Video:** [WP Var to Int in depth](https://youtu.be/4HQJLkxikkg) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

A pick can hold a number: a size like `1920x1080`, a step count like `30 steps`, or just `512`. **WP Var → Int** takes the number out and gives it to any node that wants a whole number. If there's no number, it gives your default.

![WP Var → Int reads $size ('832x1216', the Render Context's pick for an sdxl model) at index 0 and sends 832 to Empty Latent Image's width.](Images/wp-var-to-int.png)

*WP Var → Int reads $resolution (1024) and sends it to Empty Latent Image's width.*

### When to use it

**Good for:** A pick that drives a whole number: $steps, a width or height, a seed.

**Better with something else:** Text that should stay in the prompt.

> [!TIP]
> Hide the variable it reads (the globe on its row), so the value doesn't print in the prompt. The node re-runs only when that value changes.

### Controls

- **context (in)**: The Context that holds the $variable.
- **var_name**: The $variable to read. The list shows every variable the wired Context has.
- **index**: Which number to take when there are several: 0 is the first, 1 the second. Usually 0.
- **default**: The value to use when the variable is missing, has no numbers in it, or the index is beyond what was found. The node never stops the run; it uses this instead.
- **value (out)**: The whole number, for any INT input: width, steps, batch size and so on.

### How it finds the number

The node finds every whole number in the text (a minus sign counts), in order, and **index** picks one:

- `1920x1080`: index 0 gives 1920, index 1 gives 1080
- `30 steps`: index 0 gives 30
- `hello`: no number, so the default

> [!TIP]
> For width and height from one `$resolution`, use two WP Var → Int nodes on the same variable: index 0 for width, index 1 for height.

---

## WP Var → Float

*Turn a number in a $variable into a decimal input.*

▶ **Video:** [WP Var to Float in depth](https://youtu.be/VH7Ssu56szE) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

A pick can hold a number such as `0.75`, `cfg 7.5` or `8`. **WP Var → Float** takes it out and gives it to any node that wants a decimal. Whole numbers work too. If there's no number, it gives your default.

![WP Var → Float reads $cfg (6.0) and sends it to the KSampler's cfg.](Images/wp-var-to-float.png)

*WP Var → Float reads $cfg (7.5) and sends it to the KSampler's cfg.*

### When to use it

**Good for:** A pick that drives a decimal: $cfg, a LoRA strength, a denoise.

**Better with something else:** Text that should stay in the prompt.

> [!TIP]
> Hide the variable it reads (the globe on its row), so the value doesn't print in the prompt. A derivation can write it from another pick (“if $model_family is flux, $cfg is 1”). The node re-runs only when that value changes.

### Controls

- **context (in)**: The Context that holds the $variable.
- **var_name**: The $variable to read. The list shows every variable the wired Context has.
- **index**: Which number to take when there are several: 0 is the first, 1 the second. Usually 0.
- **default**: Used when the variable is missing, has no number, or has fewer numbers than the index. The node never stops the run; it uses this instead.
- **value (out)**: The number, for any FLOAT input: CFG, denoise, a LoRA strength and so on.

### How it finds the number

The node finds every number in the text, in order, and **index** picks one:

- `cfg 7.5`: index 0 gives 7.5
- `1920x1080`: index 0 gives 1920.0, index 1 gives 1080.0
- `1.5e-3`: index 0 gives 0.0015
- `hello`: no number, so the default

---

## WP Var → Bool

*Turn a yes/no in a $variable into a true/false input.*

▶ **Video:** [WP Var to Bool in depth](https://youtu.be/vVwMWvdM44I) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

**WP Var → Bool** reads a `$variable` as true or false. `true`, `yes`, `on` and `1` are true; `false`, `no`, `off` and `0` are false. Wire it into a switch or toggle, and a wildcard pick decides whether it's on.

![WP Var → Bool reads $quick_preview from a Pick one WP Toggles (Full is picked, so 'false') and outputs False, which an If/Else Switch uses to pick the full-size latent.](Images/wp-var-to-bool.png)

*WP Var → Bool reads $hires ('yes') and outputs True.*

### When to use it

**Good for:** A pick that flips a switch in the graph: $hires into a switch node, a detailer on or off.

**Better with something else:** Text that should stay in the prompt.

> [!TIP]
> Hide the variable it reads (the globe on its row), so the value doesn't print in the prompt. The node re-runs only when that value changes.

### Controls

- **context (in)**: The Context that holds the $variable.
- **var_name**: The $variable to read. The list shows every variable the wired Context has.
- **index**: Which yes/no word to use when there are several: 0 is the first, 1 the second. Other words don't count.
- **default**: Used when the variable is missing or has no yes/no word. The node never stops the run; it uses this instead.
- **value (out)**: True or false, for any BOOLEAN input: a switch node, a toggle and so on.

### How it reads the text

The node splits the text at spaces, commas, semicolons, pipes and slashes and checks each word (capitals don't matter). Other words are skipped and don't count for the index:

- True: `true`, `yes`, `on`, `1`
- False: `false`, `no`, `off`, `0`
- Everything else (e.g. `maybe`, `1.5`, `hello`) is ignored

So `true maybe false` has two: index 0 is `true`, index 1 is `false`.

> [!TIP]
> A wildcard with options `on` and `off` through WP Var → Bool switches any true/false input at random. Weights set how often.

---

## WP Var → Choice

*Send a $variable into a dropdown input, such as the checkpoint or the sampler, so a wildcard can pick the model.*

▶ **Video:** [WP Var to Choice in depth](https://youtu.be/wOF72EMrCz8) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)

### What it's for

**WP Var → Choice** sends a pick into any dropdown: the checkpoint, the sampler, the scheduler, the VAE or a LoRA name. It reads the real list of the dropdown it's wired into and finds the option your text names, so `wai nsfw v14` finds `illustrious/waiNSFW_v14.safetensors`. A wildcard of model names can then pick the model per image, or per frame in a Context Loop.

![WP Var → Choice reads $sampler and sends the matching sampler to the KSampler's sampler_name.](Images/wp-var-to-choice.png)

*WP Var → Choice reads $checkpoint and sends the matching file to Load Checkpoint.*

### When to use it

**Good for:** A pick that chooses the checkpoint, sampler, scheduler, VAE or LoRA. Trying several models in one loop: a wildcard of model names, one per frame.

**Better with something else:** Text that should stay in the prompt. A number (steps, size): use WP Var → Int or Float.

> [!TIP]
> Hide the variable it reads (the globe on its row), so the model name doesn't print in the prompt. Add **WP Model Info** after the loader and your rules can see which model was picked.

### Controls

- **context (in)**: The Context that holds the $variable.
- **var_name**: The $variable to read. The list shows every variable the wired Context has.
- **match**: How close the text must be to an option: exact, loose (the default) or closest. See below.
- **fallback**: A dropdown of the options of the input it's wired into, filled when you connect it. Used when nothing matches or the variable is empty. **(first option)** means the first option in the list.
- **if_no_match**: use fallback carries on with the fallback and warns you. stop the run stops here and lists some of the options: the reason shows in red on the node and in a message.
- **choice (out)**: Wire it into a dropdown input: ckpt_name, sampler_name, scheduler, vae_name, lora_name and so on. The line under the picker names what it feeds and how many options that has.

### How it matches

- **exact**: the text must be an option, letter for letter.
- **loose**: capitals, folders, the file extension, spaces, `_`, `-` and `.` don't matter, so `Euler A` finds `euler_ancestral`. If that finds nothing, it takes the shortest option that starts with your text, then one that contains it, so `dpmpp 2m` finds `dpmpp_2m` and not `dpmpp_2m_sde`.
- **closest**: loose, and then the most similar option, so a typo like `dreamshapr` still lands.

After a run the picker shows what it sent and how it found it. When it used the fallback, the line turns amber and a warning pops up. When **stop the run** stopped it, the line reads **stopped the run** in red with the reason under it (the variable was empty, or nothing matched, with some of the options), and a message says the same at the corner of the canvas. The next run that gets past the node clears it.

> [!WARNING]
> Without this node ComfyUI doesn't check text that comes in through a wire: a name that isn't in the list only fails inside the loader. WP Var → Choice checks it first.

> [!TIP]
> Wired into a switch or another node without a list, the text passes through unchecked and the picker says so.

---

## WP Note


▶ **Video:** [WP Note in depth](https://youtu.be/9ljZ5XU7o7A) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)
A note that explains a workflow on the canvas: a numbered step, a warning or tip with an icon, or a small label, with links into the built-in docs. It never runs and is left out of the prompt; its text is saved with the workflow.

![A Step card with docs buttons, a Warning card with its own icon, a Tip sticky, and a Label.](Images/wp-note.png)

### What it does

It looks like a panel, not a node: no title bar, no frame and no sockets, in the classic renderer and in Nodes 2.0, and its selection outline hugs the panel. Add it from the node search (`WP Note`); a new note opens in its editor, unpinned.

### Looks

| Look | Shows |
|---|---|
| **Card** | A panel with a coloured edge on the left: the title and the text. |
| **Sticky** | The same panel, tinted with the colour. |
| **Label** | A small pill with the title only, sized to it. Hover it to see its text and links in a card; move onto the card to click them. Marks on the pill show that it has text (lines) or a link (chain). |

### Moving, sizing and editing

Unpin a note to drag it like any node. A Card or Sticky resizes from its corner: the width is yours and the height follows the text. A Label sizes itself to its title. Double-click a note, press the indigo pencil in ComfyUI's selection toolbar while it is selected, or press **Edit** on a label's hover card to open the editor; **Done** goes back to reading. Keys you type in the editor stay there: Delete, Ctrl+Z and ComfyUI's other shortcuts don't reach the canvas.

| Setting | Notes |
|---|---|
| Tone | **Step** (a numbered circle), **Icon** (pick any icon) or **Plain** (no badge). |
| Colour | Presets that follow the theme (Accent, Tip, Info, Warning, Danger, Teal, Violet, Neutral), or any colour from the picker. |
| Look | Card, Sticky or Label. |
| Pinned | ComfyUI's own pin: a pinned note can't be moved or resized by accident. New notes start unpinned; a saved workflow keeps each note's pin. |
| Title | Bold at the top, or on a Label's pill. |
| Text | Markdown, with a formatting bar over it. |

### The formatting bar

![The WP Note editor with the link panel open: WP Label & Grid and its section Set it up, a button with the Th Large icon in green, next to a card with a link in the note's colour and a green one.](Images/wp-note-editor.png)

| Button | Writes |
|---|---|
| Undo / redo arrows | Step back or forward through your changes, typing and the bar's own edits alike (Ctrl+Z, Ctrl+Y or Ctrl+Shift+Z, and the right-click Undo / Redo). Typing counts as one step until you pause, move the caret or start a new line. The steps last while the editor is open |
| **B** / *I* / ~~S~~ | `**bold**`, `*italic*`, `~~strikethrough~~` (Ctrl+B, Ctrl+I) |
| Code | `` `code` ``, for a `$variable` |
| Lists, quote | `- `, `1. ` or `> ` before each selected line |
| Link (Ctrl+K) | A **Docs** page (type to find any page, then a section or the whole page), a **Web** address, a **Library** button (this workflow, or one WP Context) or a **Community** pack (`owner/pack`, or paste the pack's address), as a **Button** with an icon or a **Text link**, in its own **Colour** or the note's. It goes where the cursor is when you press **Insert link**, so you can click in the text after opening the panel |
| Icon | Any PrimeIcons icon, in a colour or the text's own, inserted where the cursor is |
| Pictures | Add a picture from a file (or paste or drop one into the text), or pick one the extension ships; the panel lists the note's pictures with a **Width** slider, **Own size** and **Remove** (see [Pictures](#pictures)) |
| Eye | Preview the note as it will read |

### Links and icons in the text

The bar writes these for you; you can also type them. A note can hold any number of links, anywhere in the text.

| Write | Shows |
|---|---|
| `[Read more](https://example.com)` | A link that opens in a new tab |
| `[Seeds](docs:seeds-and-loops)` | A link to that docs page |
| `[The grid](docs:wp-label-grid#s-the-grid)` | A link to one section of it |
| `[Start here](docs:quick-start){button pi-play}` | The link as a button with an icon (`{button}` for none) |
| `{button pi-play #22c55e}` / `[Read more](https://example.com){#22c55e}` | A button or a text link in its own colour; without one it takes the note's |
| `[Add the pack](wp:library){button pi-download}` | A button that adds this workflow's bundles and modules to your library (below) |
| `[Add these](wp:library#node-12){button}` | The same for one WP Context (its node id) |
| `[Get the pack](wp:community/owner/pack)` | That published pack in the manager's Community tab, where it installs |
| `:pi-heart:` / `:pi-heart:{#ef4444}` | An icon, optionally coloured |
| `![What it shows](wp:image/1a2b3c4d)` | A picture saved in the note (the Pictures panel, a paste or a drop writes it) |
| `![The ? button](wp:asset/toolbar-help)` | A picture the extension ships |
| `![What it shows](wp:image/1a2b3c4d){width=60%}` | The picture as wide as 60% of the note (10 to 100); without it, its own size, never wider than the note |

Any other kind of link shows as plain text, and a picture from anywhere else shows as its description.

### Pictures

A note can show pictures: a screenshot of the step it explains, or the picture the extension ships of the node toolbar with its **?** button, which opens any node's help page. Open **Pictures** in the bar and press **Add a picture…**, or paste or drop a picture into the text. Each one goes on a line of its own where the cursor is, named by what you type in the box (or the file's name).

![A note showing the shipped toolbar picture and a pasted screenshot at 70% of its width, next to its editor with the Pictures panel open: each picture with a Width slider, Own size and a remove button.](Images/wp-note-pictures.png)

A picture is never wider than the note. Its width is a share of the note's, so it grows and shrinks with the note and never makes the note bigger. Set it with the **Width** slider, or **Own size** for its own width up to the note's. **Remove** takes it out (Undo brings it back while the editor is open).

A pasted or dropped picture is saved in the workflow, so a shared workflow shows it too. It is made smaller first: at most 1280 px on its long side and about 400 KB, which also drops camera and location data. A note holds up to six pictures and 2 MB. Pictures never load from a web address, so opening a shared workflow fetches nothing.

### An add-to-library button

A note can carry a button that puts the workflow's bundles and modules into your library, so whoever opens a shared workflow can keep its lists in one press. In the link panel pick **Library**, then **This workflow** or **One WP Context**. The example workflows' **Start here** notes have one.

![The review dialog over the One image example: New, 6 bundles and 15 modules, each with its kind and an EXAMPLE chip, and the Add 6 bundles and 15 modules button.](Images/wp-note-library.png)

The button's tooltip says what it would add ("Add 4 bundles and 12 modules from this workflow to your library"); when everything is there already it says so and stays off. Pressing it opens a review that lists every item:

| Item | Choices |
|---|---|
| Not in your library | Goes in under its own id. |
| In your library with other content | **Use mine** (default, nothing changes), **Replace**, or **Keep both** (added as a copy, and this workflow points at the copy). |
| Its id belongs to another kind of item | **Keep both** or **Leave out**. |

**Add** installs it all in one step with the same checks as the Import tab: if one item is refused, nothing goes in. The EXAMPLE and MISSING marks clear on every Context, and the message that follows has **Undo**, which takes it all back out. Nothing is added before you press Add, and the button only reads the workflow's own rows: no downloads, files or code.

### A note that is also a bookmark

Turn on **Also a bookmark** at the bottom of the editor and the note joins the **Bookmarks** dock: pick where it lands on screen, its zoom and a shortcut, the same settings and clash check as a [WP Bookmark](#wp-bookmark). A new one gets the next free shortcut. The dock shows it in the note's colour and icon, and a small bookmark mark on the note (its tooltip names the key) says it is one. A note can't be hidden on the canvas, and muting it turns its shortcut off without fading it.

![A note open in its editor with Also a bookmark on, a note card with its bookmark mark, and the Bookmarks dock listing both next to a WP Bookmark.](Images/wp-note-bookmark.png)

---

## WP Bookmark


▶ **Video:** [WP Bookmark in depth](https://youtu.be/jxBY9jJYLYc) · [All node videos](https://www.youtube.com/playlist?list=PLD9orcFSB7nI)
Marks a spot on the canvas so you can jump back to it with a shortcut or from the **Bookmarks** dock. It never runs and is left out of the prompt; its settings are saved with the workflow.

![A bookmark open in its edit view (select it and press the pencil in ComfyUI's selection toolbar), next to the KSampler it marks.](Images/wp-bookmark.png)

### What it does

It does more than rgthree's bookmark: you pick where on screen it lands (any corner, edge or the centre), jump to a set zoom or keep yours, and record a shortcut that is checked against everything else holding keys. The jump glides there (instantly with reduced motion), opens the subgraph a bookmark sits in, and lands beside the dock rather than under it. **Back** returns to where you were.

### Adding one

- From the node search (`WP Bookmark`), or right-click the empty canvas › **Add WP Bookmark here**.
- **Bookmark this view** (the dock's edit mode, or a command) adds one at the top-left of the screen with the zoom you're at, so jumping to it brings back this exact view.
- A new bookmark gets the first free shortcut (Alt+1, Alt+2…) and opens in its editor.
- A [WP Note](#wp-note) can be a bookmark too: turn on **Also a bookmark** in its editor.

### Read view and editor

A saved bookmark shows one line: its icon, where it lands and its zoom, its shortcut (with a warning mark when something else uses it), and **Go**. A double-click on the node, or the indigo pencil in ComfyUI's selection toolbar while it is selected, opens the editor; **Done** closes it.

| Setting | Notes |
|---|---|
| Icon, colour, name | Shown in the dock. The colour also tints the node's title bar. |
| Go | Jumps now. |
| Lands at | A 3×3 grid: the corner, edge or centre of the free part of the screen the bookmark goes to, 24 px in from the edge. A jump that would land under the dock, the minimap or the zoom controls moves just enough to clear them (the dock only while **Land clear of the dock** is on). It lands in the same place however often you press the key, selected or not, and nothing that pops up on its own moves it (or the dock): not the job progress panel while a workflow runs, the error card, toasts, menus, tooltips or dialogs. Top left matches rgthree's bookmark. |
| Zoom | **Set** jumps to that zoom (0.1–10×; the magnifier takes the zoom you're at). **Keep current** leaves the zoom alone. |
| Shortcut | Click **Record**, then press the keys. Esc cancels, Backspace clears. The bolt picks a free one. |
| Show on canvas | Off hides the node: it isn't drawn and can't be clicked or selected. Show it again from the dock's eye. |

Muting or bypassing a bookmark turns it off: its shortcut does nothing and the dock greys it.

### Shortcut clashes

While you set a shortcut the node lists who else uses it:

- **Refused**: keys the browser keeps (Ctrl+T, Ctrl+W, Ctrl+1–9, F5…).
- **Warning**: a ComfyUI shortcut (including ones you changed in Settings › Keybinding), another extension's shortcut, another bookmark, or an rgthree bookmark in the same workflow.
- **Note**: a key with no Ctrl or Alt fires whenever the canvas has focus (never while you type).

When you record a key or press the bolt, the node also sends a pretend key press (with the same key codes a real press carries) and lists a key something claims as taken, so extensions like ComfyUI-Easy-Use, which holds Alt+0–9 for its node templates, are seen too. If an extension still takes the key first, the bookmark doesn't jump and a toast names the combo once, so you can pick another.

### The Bookmarks dock

![The Bookmarks dock in view mode beside the canvas: Prompts, Sampler (just jumped to), Upscale hidden on the canvas, and Save and share marked OFF because it is muted.](Images/wp-bookmark-dock.png)

The bookmark button in the top bar shows or hides it; it also opens by itself in a workflow with bookmarks (unless you closed it).

- **View**: each row shows its number, icon, name and shortcut (a mark for one hidden on the canvas or in a subgraph, OFF for a muted one). **Click** a row to jump. **Back** returns to where you were before the last jump; **↑ / ↓** step through the bookmarks in dock order.
- **Grid** (the grid button beside the pencil): the bookmarks as small tiles, four to a line, each with its number, its icon in the bookmark's colour, the name and the shortcut (Shift drawn as ⇧ so a long one fits; point at a tile for the full name and keys). Click a tile to jump; the list button brings the rows back. The dock remembers which you picked, and edit mode always shows rows.
- **Edit** (the pencil): drag the dock by its header and it snaps to the nearest spot of a 3×3 grid on the free canvas; drag the grips to reorder, the **eye** shows or hides a bookmark on the canvas, and **Bookmark this view** adds one at the zoom you're at. The small 3×3 grid beside it picks where on screen the new bookmark sits; it lands there too, so jumping to it brings back that exact view. **Land clear of the dock** (on by default) moves a jump out from under the dock; turn it off and bookmarks land where they would without the dock, behind it (it is see-through). **Done** goes back to view.

![The dock in edit mode with Land clear of the dock switched off, and a bookmark that landed at the top left behind it.](Images/wp-bookmark-behind-dock.png)

The dock follows the layout: the side panels, the bottom panel, the top bar, the minimap and zoom controls, and a floating run bar. It stays put when the job progress panel, the error card, a toast or a menu pops up; those float over it.

The caret folds the dock. Bookmarks inside a subgraph are listed too; jumping opens the subgraph.

### Commands

**Next bookmark**, **Previous bookmark**, **Back**, **Bookmark this view** and **Show or hide the dock** are in Extensions › Wildcard Pipeline › Bookmarks. They have no keys by default: bind them in Settings › Keybinding.
