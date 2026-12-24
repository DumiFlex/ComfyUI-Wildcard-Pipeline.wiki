# How to

Short recipes for the things people ask most.

- [Start from an example](#start-from-an-example)
- [Make variations in one click](#make-variations-in-one-click)
- [Make two picks agree](#make-two-picks-agree)
- [Keep something the same](#keep-something-the-same)
- [Write a JSON prompt](#write-a-json-prompt)
- [Go back to an earlier version](#go-back-to-an-earlier-version)
- [Share a pack or workflow](#share-a-pack-or-workflow)

---

## Start from an example

*Four ready-made workflows that run on an empty library, with notes that walk you through each step.*

### Open one

In ComfyUI, open **Workflow › Browse Templates** and pick **Wildcard Pipeline** in the list of node packs. Each example is a complete workflow: choose your checkpoint in **Load Checkpoint** and press **Run**.

- **1 - One image**: the core chain (two WP Contexts, the Assembler and the Cleaner) with WP Debug. WP Toggles is the switchboard: a LoRA switch bypasses its loader and swaps the trigger words from the Context Injector into the prompt, and another switches the group that reads the image size, sampler and CFG from the loaded model (a Mode Relay passes it on to a Node Group).
- **2 - Batches and grids**: a WP Context Loop sweeps three shots against three lights on one held person, a second Assembler writes the labels and WP Label & Grid lays the images out as an XY plot. WP Toggles in Pick one mode chooses Quick or Full: its value sets the steps through WP Var → Int, and WP Var → Bool picks a smaller image for Quick.
- **3 - Pick and refine**: four drafts of one held person, a pause at WP Image Filter to pick the keepers, then an upscale and a second pass on the picks only; the contact sheet names each look.
- **4 - Sets and stories**: one loop three ways, picked in WP Toggles: every frame different, a photo shoot that holds one person and walks a shot list, or a storyboard of six beats. Each pauses at WP Image Filter so you pick the frames for the Label & Grid sheet.

The packs describe people in plain words and name no style, so they suit anime, illustration or photo models; a Render pack writes the quality words for the loaded model through WP Model Info (Illustrious / NoobAI by default, Pony score tags, none for Flux).

Each workflow reads left to right, one group per step, with the long wires (model, CLIP, VAE, settings) running straight along a lane under the row on wire reroutes. In *Sets and stories* each mode's row splits into **Lists**, **Prompt**, **Image** and **Pick and grid**, fed by one checkpoint on the left.

A **Start here** note lists the steps and links to the docs, the Discord and the Community, and shows the **?** in the node toolbar that opens any node's help. Notes on the canvas explain each step, with links to the docs and to outside guides and checkpoints. The notes that open a step are also bookmarks that frame their whole group: the **Bookmarks** dock lists them, and the number keys 1, 2… jump between them; Start here is a bookmark too.

### The lists come with the workflow

Every list, rule and bundle in an example is stored on its WP Context, so nothing has to be in your library. Bundle headers show a grey **EXAMPLE** chip instead of the red **MISSING** badge: nothing is wrong, the bundle just lives only in this workflow.

To keep one, right-click its header and choose **Push to library…** with **Restore missing references** ticked. It saves the bundle, its sub-bundles and every row in one step, and the chip goes away. See [Modules › Bundles](Modules#bundles).

> [!TIP]
> The **Shared lists** sub-bundle is switched off on purpose. Other lists read its colours through `@{…}` references, so it never adds words of its own.

---

## Make variations in one click

*Several prompts and images from one Generate, or every combination of a few options.*

### Several random variations

1. Add a **WP Context Loop** and wire its `context` output into your first WP Context's `upstream` input.
2. Set **count** to how many variations you want, say 4.
3. Add a **WP Seed List**: wire the loop's `loop_config` into it and its `seed` output into your sampler's seed.
4. Press Generate once. You get four prompts and four images.

![WP Context Loop (count 4) → WP Context → WP Prompt Assembler using $iteration of $iteration_total → one prompt per frame.](Images/wp-context-loop-graph.png)

*WP Context Loop (count 4) → WP Context → WP Prompt Assembler using $iteration of $iteration_total → one prompt per frame.*

> [!WARNING]
> Skip the Seed List and the sampler uses the same seed for every frame, so two frames with the same prompt give the same image.

### Every combination of a few options

To compare options side by side, open **Sweep combinations** on the loop, switch it on and add the wildcards to sweep. Three hair colours against two moods make six frames, one per pair. Keep the sampler on one fixed seed so only the prompt changes. More on [WP Context Loop](Nodes#wp-context-loop).

### Keep one thing the same across the batch

Switch on **Hold across run** on a row, such as the character, and every frame keeps that pick while the rest changes. The next Generate picks a new one. See [Keep something the same](How-To#keep-something-the-same).

### The next option on every Generate

Right-click a wildcard row → **Roll in order** and set the WP Context's **control after generate** to **increment**: every Generate takes the next option in the list. Set ComfyUI's batch count to the number of options to get them all. See [One option after another](Concepts#one-option-after-another).

### Something different on every frame

Switch on **No repeats** on a wildcard row and no frame takes an option another frame already took, until all of them have been used: eight images with eight different hats. See [No repeats across frames](Concepts#no-repeats-across-frames).

### Name the files after the picks

Wire the last WP Context into a [WP File Name](Nodes#wp-file-name) and its **name** into Save Image's `filename_prefix`. `$character/$outfit_%date%` puts each frame in a folder per character, named after its outfit.

### Number the frames

`$iteration` is the frame number and `$iteration_total` the count. They're hidden from the prompt until you click their globe and Σ buttons on the loop. A derivation can also test `$iteration` to tell a story over the frames.

---

## Make two picks agree

*Stop clashes: let one pick steer another with a constraint, an accepts group or a derivation.*

### Pick the right tool

- **Constraint**: One pick changes the odds of another: winter rules out summer clothes, stormy makes moody likelier. The usual answer.
- **Accepts tag group**: The matching choice travels with the option: each outfit lists the shoes that go with it, and $outfit.SHOES prints one of them.
- **Derivation**: Adds or changes text after a pick: if $season is winter, add "a scarf". Use it for text, not for steering another pick.
- **Reference with a filter**: An option draws from another wildcard, narrowed by tags: "@{Color:warm} jeans". Good when the match is always the same.

### With a constraint

1. Tag the options of both wildcards, for example the season wildcard with and , the outfit wildcard with and .
2. Create a **Constraint**. Source: the season wildcard. Target: the outfit wildcard.
3. In the rule matrix set winter × light to **Exclude**, and summer × warm too. Use **Boost** or **Reduce** for a nudge instead of a ban.
4. On the WP Context, put the constraint between the two wildcards: season, then constraint, then outfit.

![Source wildcard, then the constraint, then the target wildcard. The #1 badges link the constraint to its target.](Images/wildcard-constraint-order.png)

*Source wildcard, then the constraint, then the target wildcard. The #1 badges link the constraint to its target.*

> [!TIP]
> Give the target a **fallback** option, so a combination you didn't plan for still prints something. The constraint's **Preview** shows the odds for every pair before you run.

For a strict pairing, such as "maid always wears the frilled apron", use an **Only** rule. More on [Constraint](Modules#constraint).

### When the deciding value isn't a pick

Constraints react to picks. To steer from a variable, such as the loaded model from WP Model Info, make a wildcard whose options spell the variable's values and set **Match variable** on it. It then picks the matching option and can be a constraint's source.

If all you want is to narrow one wildcard by the variable, skip the extra wildcard: tag its options with the values and pick the variable under **By variable** in its Pool (or write `@{Setting:$model_variant}` in a reference). See [Modules › One wildcard, different options per model](Modules#one-wildcard-different-options-per-model).

### Check it

Run the **Test Runner** over a few hundred seeds: the Samples tab shows every pair that came up. Or wire a WP Debug and look at the Trace tab to see which constraint changed which odds. A constraint that did nothing shows ; that usually means it sits in the wrong place. `$season` and `$outfit` here are only examples.

---

## Keep something the same

*Keep a style, a character or a whole prompt while the rest changes.*

### Choose how long it should stay

- **Keep one pick for good: Lock pick**: Click the lock on a row (Lock seed on modules other than wildcards). It keeps its result on every Generate until you unlock it. Good for a style you've settled on.
- **Keep one pick for a batch: Hold across run**: Right-click a row, or switch it on in the row's editor. Every loop frame of one Generate shares the pick; the next Generate picks again. Good for one character through a story.
- **Always the same option: untick the others**: In the row's editor, untick every option but one. Or use a Fixed Values module if it never changes at all.
- **Keep every pick: fix the Context seed**: Set the WP Context's seed to fixed (control after generate). The same seed and the same modules give the same prompt every time.
- **Keep the image too: fix the sampler seed**: The prompt and the sampler have separate seeds. For the same image, fix both. With a loop, lock the seeds in WP Seed List.
- **Keep one frame: lock it on that frame**: With a loop, pick the frame's chip and lock the row there. Only that frame keeps its pick.

> [!TIP]
> Found a prompt you like? In WP Debug, note the Context's seed and put it back in the seed box later, or lock the rows that matter. The Test Runner's **Copy seed** does the same for a seed you found there.

### Good to know

- A lock keeps the module's dice the same. If you edit its options, or a constraint above it changes the odds, the result can still change. Hold across run keeps the finished text instead.
- Hide from prompt and Hold across run apply to every frame, so they're greyed out while you edit a single frame.
- The full story of seeds is on [Seeds & loops](Concepts#seeds--loops).

---

## Write a JSON prompt

*Fill a JSON prompt for Ideogram 4 or FLUX.2 from your wildcards, valid whatever they roll.*

### Switch the Assembler to JSON

1. On a **WP Prompt Assembler**, click **JSON** next to **preview**.
2. Click the page button beside it and pick a layout. The prompt you already wrote goes into its main description; or type your own JSON.
3. Put your `$variables` inside the quotes. The chips and the `$` list work as always.
4. Wire `prompt` into the model's text encoder or prompt box.

![A WP Prompt Assembler set to JSON with a FLUX.2 template, its preview laid out over several lines, and the one-line JSON the node printed.](Images/json-prompt.png)

*A FLUX.2 layout filled from a Context. $companion rolled nothing, so its subject is left out, and the quotes in the sign are escaped.*

### What it does with your variables

- **Values are escaped**: A quote or a line break in a rolled value can't break the JSON.
- **Empty values are left out**: When every variable in a value came out empty, the value goes together with its name. When every variable in a list item did, the whole item goes. What you typed yourself stays.
- **Without quotes: numbers and lists**: `"seed": $n` puts a number in as a number, and `true`, `false`, a list or a JSON object as they are. Any other text gets its quotes. A wildcard that picks several becomes a list.
- **Small slips are fine**: A comma after the last item and a line break inside quotes are accepted. For anything else the preview names the line, and the run stops with the same message.

### The layouts

- **Ideogram 4 · photo**: A description, a style with camera and light, then the background and the elements in it. Ideogram was trained on these names in this order, so keep the order.
- **Ideogram 4 · poster with text**: An art style instead of a camera, and an element of type `text` whose text is lettered in the image exactly as written.
- **FLUX.2**: Scene, subjects, style, lighting, mood and camera. FLUX.2 takes any names you like.

### Good to know

- The `negative` output stays plain text. FLUX.2 has no negative prompt: write what you want to see instead.
- With a loop, a frame's own prompt is JSON too: the switch counts for every frame.
- Loading a library template that is JSON turns the switch on, and loading a text one turns it off.
- [WP Prompt Cleaner](Nodes#wp-prompt-cleaner) recognizes a JSON prompt and cleans each value on its own.

---

## Go back to an earlier version

Every save of a wildcard, fixed values, combine, derivation or constraint keeps the version it replaces. So does a change from an assistant card or a community update.

### See what changed

Open the module and press **History** at the bottom of its editor.

- Each save in the list says what is different now, for example "2 options added, description changed".
- The right side shows only what changed since then: options, values, rules, tag groups, and the name, description, category and tags.
- It compares with what is in the editor, including changes you haven't saved yet.
- **Show saved data** shows the stored version as JSON.

![Version history: each save says what is different now, and the picked one lists what changed](Images/version-history.png)

### Put it back

- **Restore this version** puts all of it in the editor.
- **Restore only the content** leaves the name, description, category and tags as they are; **Restore only the details** does the opposite.
- In a wildcard, the arrow at the end of a line puts back that one option.

Nothing is stored until you press **Save**, and saving keeps the version you had, so you can go back again. You can also ask the assistant: "what did I change in @Outfit?" or "put yesterday's version of @Outfit back".

### How many are kept

The last ten saves. A very large module keeps fewer, but always at least three. Bundles and prompt templates keep no earlier versions, and versions are never published to the community.

---

## Share a pack or workflow

*Share a workflow or a whole pack with a link, or export modules to a file.*

### Share a workflow

Right-click the empty canvas → **WP: Share this workflow** (or **Extensions** › **Wildcard Pipeline** in ComfyUI's menu). The Share window opens with a copy of the open workflow, for people with the link or for everyone, and you can add pictures of what it makes.

- **Keys and passwords are taken out** of the copy, and folders are cut from file paths. The window names what was removed. Your own workflow is not changed.
- It also lists what stays in: names of your pictures, notes and web addresses. Your prompts and settings stay in too. To leave something out, change it and share again.
- Share the same workflow again to send a new version under the same link.
- **Open in ComfyUI** on a shared workflow opens it in a new workflow tab. The ones you have open stay as they are, and nothing runs until you press Run.

Or save the workflow in ComfyUI as usual and send the file, which holds everything as it is, keys too. Every row on a WP Context is a copy of the module, so the workflow runs on another machine even if that library is empty.

- An `@{…}` reference looks on the node first, then in the library. Keep every wildcard a reference needs on the node (switched off is fine) and it works anywhere.
- The person you send it to sees **missing** on rows they don't have. Right-click → **Save to library** adds them.
- Per-frame changes and the loop's settings are saved in the workflow too.

### Share modules as a file

1. In the manager open **Import / Export** → **Export**.
2. Tick what to share: the whole library, a kind, or single modules and bundles. **Select with dependencies** adds the wildcards they reference.
3. Download the file and send it.

To bring one in, use the **Import** tab: pick the file or paste its text, choose what to add, and decide what happens when a name already exists. An import can be undone from the message that follows.

### Share with people who don't use Wildcard Pipeline

**Import / Export** → **Export** → **Wildcard files (.zip)** turns the selection into plain `.txt` wildcard files that Dynamic Prompts, Impact Pack, Prompt-PostProcessor, Easy-Use and A1111/Forge read.

- References and `$variables` become `__pack/file__`, and `{a|b}` choices stay as they are.
- Uneven weights become repeated lines (at most 10 copies, so extreme weights are rounded).
- Templates go in a `templates/` folder, with their negative beside them.
- Things with no plain form (rules, tags, the chance of nothing, negatives, fallbacks) are left out, and the zip's `README.md` lists them per file.

Every pack page on the community site has the same **Wildcard files (.zip)** download.

### Share by link, or with everyone

On a module or bundle, **Share** opens the Share window; the Export tab has the same button for a selection. Everything the item uses travels with it in one pack: the wildcards it references, bundles inside a bundle, and their categories.

1. Pick who gets it. **People with the link** keeps it out of every list and search; **Everyone** also puts it in the **Community** tab.
2. Check the title, the example prompts, the description and the rating, then press **Get link**. The first time, you sign in to the community site there.
3. Copy the link and send it. **List it for everyone** makes it public later, and you can add pictures.

Share the same item again to send an update: the link stays the same, and people who have it are offered the new version.

### Open a link someone sent you

- Press **Add to ComfyUI** on the post's page. It opens in your own **Community** tab, where **Install** adds it. The first time, the page asks where your ComfyUI runs (usually `127.0.0.1:8188`).
- Or paste the link in the manager: **Import / Export** → **Import** → **Paste JSON or a link…**.

Both work for posts only people with the link can see. Things you already have are left alone, and you are only asked about ones that differ from yours. When the author sends a new version, the item shows **v2 available**: **Update in place** replaces it and the items that came with it, and keeps what you had in each module's version history.

### Keep posts together in a collection

On the community site, **Save to a collection** on a post puts it in a list of yours. Give each post a note on why it's there and drag them into order. A collection can be for you alone, for people with its link, or for everyone on the **Collections** page.

> [!TIP]
> A pack that uses a newer feature asks people on an older version to update before it installs, so nothing gets dropped on the way.

### Coming from A1111 or Forge

Text and YAML wildcard packs import directly: see [Import wildcard packs](Modules#import-wildcard-packs).
