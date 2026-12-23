# Modules

Modules are the pieces you build in the manager and add to a WP Context. Each one sets or changes `$variables`.

- [Wildcard](#wildcard)
- [Import wildcard packs](#import-wildcard-packs)
- [Fixed Values](#fixed-values)
- [Combine](#combine)
- [Derivation](#derivation)
- [Constraint](#constraint)
- [Bundles](#bundles)
- [Templates](#templates)

---

## Wildcard

*A list of options; each run picks one into a $variable.*

### What it does

A wildcard holds options such as "a cat", "a dog", "a fox" and picks one each run. The pick goes into a `$variable` you name, so your template and later modules can use it. Weights make some options more likely, and tags let constraints and filters work with groups of options.

**Good for:** Any choice something else reacts to: a constraint, a derivation, Match variable, a sweep; Any list you want weights, tags, a fallback or Test Runner counts on; A shared vocabulary with no variable, drawn through @{} references.

**Better with something else:** Always-on text: use Fixed Values; A tiny variant inside one option: an inline {a|b}; A phrase built from other picks: use a Combine.

![The Starter subject wildcard: four options with weights, chances and categories, and the Runtime buttons (Lock pick, Hide from prompt, Hold across run, Match variable).](Images/wildcard-editor.png)

*The Starter subject wildcard: four options with weights, chances and categories, and the Runtime buttons (Lock pick, Hide from prompt, Hold across run, Match variable).*

### Make one

1. In the manager, use **Quick create → Wildcard** on the dashboard, or the new button on the Wildcards page.
2. Give it a name. The variable name follows it (`$subject`).
3. Add options, one per row, or paste a list with **Bulk edit**.
4. Save, then add it to a WP Context with **Add module**.

Open a saved item of any kind and its details (name, category, tags and description) sit on one line, so the options are what you see first. **Edit details** opens them, **Fold** closes them again. The sub-categories fold the same way, and their line names each group with how many options carry each tag. To have them start open, set **Details at the top** and **Sub-categories panel** in **Settings → Editing**.

### Option fields

- **Value**: The text that goes into the prompt, such as "a cat". It can hold {a|b} choices and @{} references to other wildcards.
- **Weight**: How likely the option is next to the others: weight 2 comes up twice as often as weight 1. 0 switches it off without deleting it.
- **Sub-categories (tags)**: Labels on an option, such as "feline" or "warm". An option can have several. Constraints and the category filter work with them, and you can sort them into groups (species, temperature).
- **Null option**: An option that prints nothing, for "sometimes leave this out". At most one per wildcard.
- **Fallback**: Hover an option's probability and click "set as fallback". It rolls like any other option, and is also used when nothing else is left to pick (constraints ruled everything out, or every weight is 0). Give it weight 0 if it should only ever stand in. One per wildcard. WP Debug and the Test Runner say "Fallback used" when it kicks in.

### Change it for one node

Open the row's editor on the node to change how this one use behaves. The library entry stays as it is.

- **Variable binding**: The variable this use writes. It starts as the library's; change it to use the same wildcard twice ($hair and $hair_b) without one overwriting the other.
- **Option toggles**: Untick options this use may not pick. Leaving one ticked fixes the value, though a constraint can still rule it out (keep a fallback for that).
- **Per-use weights**: Change an option's weight for this use only. The library editor doesn't show them.
- **Category filter**: Only pick options with certain tags, e.g. "feline and warm, not lynx" (a comma means or). Click the tag pills or type it under Advanced. Pick a variable under **By variable** (or type `$model_variant`) to filter by its value when the prompt runs. A wildcard whose options have no tags says so in the Pool, since there is nothing to filter by.
- **Pick, separator, Allow repeats**: Pick several options at once. See below.
- **Exclude null**: Leaves the null option out for this use, so something always prints.
- **Fallback**: Untick the fallback to switch it off for this use; then nothing prints when nothing is left.
- **Match variable**: Instead of rolling, pick the option whose text equals a variable's value (case doesn't matter), e.g. $model_variant from WP Model Info. An option with a reference matches as the editor shows it (`red @Hat`), and an option that is only a reference (`@Places`) matches when one of its options does, then takes that option. No match uses the fallback, or rolls as usual. This is how a variable can drive a constraint.
- **Lock pick**: Keeps the same pick on every Generate and loop frame until you unlock it (it locks the seed). Good for an art style you've settled on.
- **Locked value**: Shown while the row's lock is on its second click: the wildcard always takes the option it picked last run, whatever the seed. On a row that picks several options it locks all of them, in last run's order (the row shows "= hat, scarf"). Switch it off to unlock.
- **Hold across run**: The same pick on every frame of one loop run, a new one next Generate. Good for a character who stays the same through a story.
- **Hide from prompt**: The variable prints nothing, but constraints, combines and derivations can still use it.

> [!TIP]
> To fix one value on a node, untick every other option or use Lock pick.

### Pick several at once

Set **Pick** to a range, e.g. 2–3, and the wildcard picks that many options, joined by the **separator**. **Allow repeats** lets the same option come up twice. `$colors` prints them all ("red, blue, green"); `$colors.0` is just the first ("red").

> [!TIP]
> When picking several, the null option is left out. Set the lower end to 0 for "maybe none".

### Wildcards inside wildcards

An option can hold a reference to another wildcard: type **@** and pick it. Picking "`@{color}` jeans" then also picks a color. A reference can narrow what it draws, such as only the warm colors. See [Chips & references](Concepts#chips--references).

> [!WARNING]
> Option text can't read a `$variable`: `$mood` in an option prints as typed. To build text from other picks, use a Combine.

### Tags you can read as variables

Each tag group has a kind, set on its header:

- **classify (default)**: The tags describe what the option is: casual, t-shirt, skirt. All of them are true at once, and a constraint on the group uses them together.
- **accepts**: The tags are choices the option offers: an outfit that goes with sneakers, heels or sandals. One of them is rolled with the pick, you can print it as $outfit.SHOES, and a constraint reacts to that one tag.

Ask what the tag says about the option. "Is this outfit casual?" is classify. "Which shoes go with this outfit?" is accepts.

**Reading an accepts group.** If `$outfit` has an accepts group named `SHOES`, then `$outfit.SHOES` is the shoe rolled with this run's outfit. It is rolled once, so it reads the same everywhere. With several picks, `$outfit.0.SHOES` is the first pick's. Only accepts groups can be read this way; anything else prints nothing and gets a warning. The group name must be letters, digits and underscores, and renaming it breaks templates that read it.

### With constraints

A **Constraint** can change this wildcard's odds based on another pick, such as making "stormy" likelier when the subject is "ocean". It must sit after the source wildcard and before this one.

![Source wildcard, then the constraint, then the target wildcard. The #1 badges link the constraint to its target.](Images/wildcard-constraint-order.png)

*Source wildcard, then the constraint, then the target wildcard. The #1 badges link the constraint to its target.*

Constraints react to picks, not variables. To steer one from a variable (such as the loaded model), give a wildcard options that spell the variable's values and set **Match variable** on it. WP Model Info has an example.

### One wildcard, different options per model

To let a variable narrow a wildcard directly, tag its options with the variable's values and add the variable to the Pool's filter. For example, tag a Setting wildcard's options `pony` or `illustrious` (in a `model` tag group), then pick `$model_variant` under **By variable** in the Pool. Each run keeps the options tagged with the loaded model; options with no model tag stay for every model. Constraints on the wildcard still apply to what is left, so a Hero → Setting constraint keeps working.

The same works in a reference: `@{Setting:$model_variant}`. If the variable isn't set, or its value is no tag on the wildcard, that part of the filter is left out and WP Debug notes it. **Match variable** is still the way to make a variable the source of a constraint. See [Concepts › Writing a filter](Concepts#writing-a-filter) for the filter rules.

### Coming from A1111 or Forge?

Your wildcard packs can be imported: see [Import wildcard packs](Modules#import-wildcard-packs).

---

## Import wildcard packs

*Bring in A1111, Forge, Dynamic Prompts, PPP, Impact Pack or Umi AI wildcards.*

### Import a pack

1. Open **Import / Export → Wildcard packs**.
2. Choose a folder, files or a `.zip`, or drop them on the page. It reads `.txt` lists and `.yaml`, `.yml` and `.json` files. Wildcard folders of extensions installed in ComfyUI (Impact Pack, Dynamic Prompts, Easy-Use, PPP, LoRA Manager) are listed below: click **Convert** to use one.
3. Review the plan: what each list becomes and how well it carries over.
4. Pick what to import (everything starts selected) and import.

Importing the same pack again finds the wildcards you already have instead of adding copies.

![Billions of Wildcards in review: 2,653 lists become 935 wildcards, 1,896 of them merged into 190 tagged wildcards. Open here is clothings/regular, 12 lists merged into one wildcard with a gender tag group (female, male, unisex) and a garment group; each list shows the tags that pick it, and Keep these lists separate undoes the merge.](Images/wildcard-import.png)

*Billions of Wildcards in review: 2,653 lists become 935 wildcards, 1,896 of them merged into 190 tagged wildcards. Open here is clothings/regular, 12 lists merged into one wildcard with a gender tag group (female, male, unisex) and a garment group; each list shows the tags that pick it, and Keep these lists separate undoes the merge.*

### What you get

- **Folders of small lists become one tagged wildcard.** hair/colors/red.txt and hair/colors/blonde.txt become one hair/colors wildcard whose options are tagged red and blonde. Untick **Merge related lists** to keep every list separate.
- **Logic becomes stacks.** A line that rolls variables, a template reference with arguments or an if-condition becomes a bundle of modules that run together: wildcards that roll each variable once, constraints that keep picks consistent, and a Combine that writes the prompt. Drop it on a Context.
- **You see what it makes.** Each stack and entry point is rolled a few times on the real engine before you import, and the review shows those prompts.
- **References keep working.** `__name__` becomes an `@{}` chip pointing at the imported wildcard, and `{a|b}` choices work as before.
- **Everything gets the pack's tag** and a category per top folder, so the pack stays together in your library.

> [!WARNING]
> Rows marked **Needs a look** list what changed. An `if` on something the pack never rolls once is removed (the choice stays), an `if` inside a `{…}` choice keeps only its else branch, a variable read inside a `{…}` choice rolls its own value, and a reference to a list the pack doesn't contain stays as text.

### The details

**How each part of a pack is converted.** - **Lists and their names**: Each list is named by its path the way __name__ finds it: animals/cats.txt is animals/cats, and a YAML key clothing: { tops: [...] } is clothing/tops. A list that isn't merged becomes its own wildcard, and its variable is the last part ($cats, $tops).
- **Merging related lists**: With Merge related lists ticked (the default), a folder of small lists becomes one wildcard, like one you'd build by hand: hair/colors/red.txt, hair/colors/blonde.txt and hair/colors/dark.txt become one hair/colors wildcard whose options are tagged red, blonde and dark. Each folder level is a tag group, and lists with the same name in sibling folders share a tag: female/footwear and male/footwear give a gender group (female, male) and a footwear tag, like the axes of a hand-built wildcard. A folder merges when it holds at least two lists and up to 1,000 options over at most three levels; a bigger folder is split into its subfolders. Entry points stay separate, and so does a list that points at another list in the same folder, because a wildcard can't reference itself.
- **Tables**: When the subfolders of a folder repeat the same list names (beings/elf/prompt.txt, beings/orc/prompt.txt, …) each list name becomes one table wildcard, tagged by the folders in between, so the folder becomes a tag group you can filter or steer. The row shows a table chip.
- **Tag groups**: Open a merged row to see its tag groups. Each one is named after the folder level it came from; type a better name and the pack converts again with it.
- **Keep separate**: Merged rows show a lists chip. Open one to see each list with its tag and the tag groups, and click Keep these lists separate to import that folder as one wildcard per list again; Merge again under the settings undoes it. Untick Merge related lists to keep every list separate.
- **Roles**: The review sorts every wildcard by what it does in the pack. Entry points build a prompt from other wildcards and nothing else uses them. Stacks are modules that run together as one bundle. Compositions build on other wildcards and are used by one. Vocabulary is a plain list. Groups are made for globs and folder references. Copies and stack parts are small wildcards the import built for template references and stacks.
- **Carries over**: Each wildcard is marked Exact, Close (same outputs, but a setting or label didn't carry over) or Needs a look (some text no longer renders as it did). Open a row to see why.
- **Sample rolls**: The import rolls each stack and entry point a few times on the real engine. Open a row to see what it makes. A warning from those rolls marks the row Needs a look.
- **Domains**: The top folders (or YAML top keys) of the pack. Pick one to review it on its own. Each wildcard goes in a category named after its domain, unless you type one category for all.
- **Library tag**: Every module gets the library tag, which starts as the pack's name, so the whole pack sits together on the Tags page.
- **Bundles**: Stacks only (the default) makes one bundle per stack and nothing else. Stacks + entry points by folder also puts the entry points into one bundle per domain, inside one pack bundle. None makes no bundles. Lists always stay in the library, where references reach them.
- **References**: __other__ references become @{} chips that point at the imported wildcard. A reference to a list that was merged points at the merged wildcard, filtered by that list's tags, so it still draws from that list only. A glob like __animals/*__, or a parent key like __clothing__ in Impact packs, becomes a group wildcard that picks one of the matching wildcards, weighted by how many options each has. PPP filters such as __colors'warm'__ become a category filter on the chip. A reference to a wildcard from an earlier import of the pack links to the one in your library.
- **Variables**: A line that sets variables and then uses them (Dynamic Prompts ${season=!{winter|summer}}, PPP <ppp:set>) becomes a stack: a wildcard that rolls each variable once, then a Combine that writes the line into a variable. ${x=v} without ! rolls again at each use, as in Dynamic Prompts. Defaults like ${x:dry} become a derivation that fills the variable only when nothing set it. A variable nothing sets is left for you to fill upstream of the stack.
- **Template arguments**: __outfit(season=winter)__ makes a copy of the outfit list with the variable filled in. When several entry points are copies of one template that differ by one value, Fold template copies (on by default) turns them into one wildcard plus a choice that picks the value, with constraints that keep each pair together. Pin the choice to get one of the originals back.
- **If-conditions**: A PPP <ppp:if> that tests a variable the line rolls becomes a constraint: the options behind each branch only show when the condition holds. A test on the model (_is_sdxl, _is_pony, …) becomes a model check stack: put it after a WP Model Info node and it leaves out what the pack rules out for the loaded model. Conditions on anything else are removed, and the choice stays.
- **Negatives and LoRAs**: PPP <ppp:stn>…</ppp:stn> and Umi **text** go to the option's negative, so the Assembler's negative output carries them. PPP <ppp:ext lora …> becomes <lora:name:weight> text.
- **Umi AI packs**: In Umi YAML the key is the prompt and Tags: lists its tags. Tag queries like <[female][casual|--formal]> become a pick from the matching entries, weighted the same way. Yaml Tags.txt names the tag groups. {20%a|b} weights carry over.
- **Choice syntax**: {a|b}, weights like {2::a|b} and multi-pick like {2$$a|b|c} keep working, and so does __2$$name__: it picks two different values of name. Open ranges like {-2$$a|b} get their missing end filled in, samplers like {~a|b} pick at random, and the default separator is a comma.
- **Weights, labels and fallbacks**: Weighted lines (3::text), PPP labels ('summer, casual'::text) and PPP's else choice carry over as option weights, sub-categories and the wildcard's fallback. A line written twice becomes one option with twice the weight, so the odds stay the same.
- **Comments and encoding**: Lines starting with # are skipped and kept as the module's description, as is the # text inside multi-line YAML prompts. Text after a # with a space before it is cut (so C# survives). Files saved as UTF-8 or Windows-1252 both read correctly.

---

## Fixed Values

*Set $variables to text you type.*

### What it does

Fixed Values sets each `$variable` to the text you typed, every run. Nothing is picked at random unless you write a `{a|b|c}` choice in the value.

Use it for text that stays the same: a style like "oil painting", quality tags like "8k, masterpiece", or words you always want in the negative. Put it at the top so every module below can read it.

![The Starter style fixed value: $style = oil painting, with a + negative button for negative words.](Images/fixed-values.png)

*The Starter style fixed value: $style = oil painting, with a + negative button for negative words.*

**Good for:** Style and quality tags that never change; A model's required prefix or a standing negative; A switch you flip by hand.

**Better with something else:** Real variety: use a Wildcard (it has weights, tags, constraints and Test Runner counts); Text built from other picks: use a Combine.

> [!WARNING]
> Don't let a fixed value and a wildcard write the same variable: whichever runs later wins, without a warning.

### Row fields

- **Name**: The variable to set: "style" sets $style.
- **Value**: The text. A {a|b|c} choice adds a little variety; other $variables can't be read here (use a Combine).
- **Enable / disable**: Switch a row off without deleting it, such as an optional quality booster.

### Change it for one node

- **Value override**: Change a row's value, or its negative, on this node only. An empty negative clears it.
- **Row toggles**: Switch rows on or off on this node only.
- **Lock seed**: Keeps any {a|b|c} choice the same on every Generate.
- **Hold across run**: Keeps the choices the same for one loop run, and rolls again next Generate.
- **Hide from prompt**: The variables print nothing; other modules can still read them.

> [!TIP]
> A fixed value can't read `$variables` other modules set. To build a value from earlier picks, use a Combine.

---

## Combine

*Build a new $variable from text and other variables.*

### What it does

Write a template such as `$style portrait of $subject, $mood lighting`. The combine fills in the variables set above it and writes the result to one new variable, such as `$shot`, for the Assembler or later modules.

You can also sprinkle `{a|b|c}` inline picks directly inside the template for any on-the-fly variation that doesn't need its own wildcard, and draw from another wildcard with an `@{}` reference.

![The Starter scene combine: '$mood $subject' resolves to 'serene cat' and is stored as $scene. The Negative field sends words to the Assembler's negative.](Images/combine.png)

*The Starter scene combine: '$mood $subject' resolves to 'serene cat' and is stored as $scene. The Negative field sends words to the Assembler's negative.*

**Good for:** Joining picks into one phrase: “wearing $outfit and $shoes”; Printing a hidden driver inside a phrase; Reading an accepts group as text.

**Better with something else:** Making a pick: a combine isn't a pick, so nothing can constrain it. Use a Wildcard; Text that depends on a condition: use a Derivation.

### What you type in the template

- `$name` prints what that variable holds at this point. A module above must set it.
- `{a|b|c}` picks one part each run, for small variations that don't need a wildcard.
- `$$` prints a plain `$`.
- `$name.0`, `$outfit.SHOES` and `$name.neg` read one pick of a multi-pick, an accepts group, or a variable's negatives.
- `@{Colors}` draws a fresh pick from another wildcard each run, as in a wildcard option: type `@` to pick one. Its filters (`@{Colors:warm}`), `!null` and multi-picks (`{2$$, $$@{Colors}}`) work too, and its option negatives go into the combine's negative. A reference sets no variable, so if anything else needs the same pick, make it a wildcard above and read its `$var`.

A constraint whose target is used only inside the combine's references still reaches it: pick the combine row in the constraint's reach list. Publishing a combine with a reference lists the wildcard it points at as a dependency, and needs the community site on schema 17.

> [!TIP]
> The variables your template reads show as chips under it. A chip marked missing means no module above sets that variable.

### Change it for one node

- **Template override**: Change the template on this node only.
- **Output variable**: Write to a different $variable on this node.
- **Negative override**: Change the combine's negative on this node. An empty one clears it.
- **Lock seed**: Keeps the template's {a|b} choices and its references' picks the same on every Generate.
- **Lock value**: Click the lock again (template with an @reference, after one run): keeps what its references picked last run even when rules or filters around them change. $variables still read live.
- **Hold across run**: Keeps the result the same for one loop run.
- **Hide from prompt**: The result prints nothing; other modules can still read it.

---

## Derivation

*If/then rules: when a variable says one thing, change another.*

### What it does

A derivation checks variables that earlier modules set and changes others to match. For example: IF `$subject` equals "ocean", append ", with crashing waves" to `$mood`.

![The Starter accent derivation: when $mood is dramatic, $accent becomes cinematic lighting.](Images/derivation.png)

*The Starter accent derivation: when $mood is dramatic, $accent becomes cinematic lighting.*

**Good for:** Text that follows from a pick (“if winter, add a scarf”); A pick that only happens sometimes (an action holding @{Accessories:winter}); A LoRA or injected value replacing a rolled pick; Story text on $iteration, and negatives that depend on a pick.

**Better with something else:** Changing the odds of another pick: use a Constraint; A long lookup from one pick to another: a constraint on a tagged list; Overwriting a variable a constrained wildcard sets: the pick is thrown away.

### How rules run

A derivation can hold several rules, and every rule is checked, top to bottom, even when an earlier one fired. Inside one rule only the first branch that matches runs: IF, then each ELIF, then ELSE. Several small rules are easier to read than one big one.

### Tests

- **equals**: The value is exactly this text. Capitals count.
- **contains**: The text appears somewhere in the value. Capitals count.
- **matches**: The value fits a regular expression (a text pattern). A broken pattern never matches.
- **exists**: The variable is there at all. A second switch narrows it: any, is empty (there but empty, such as a wildcard that rolled its null option) or has value.
- **is set / is unset**: Is set: there and not empty. Is unset: missing or empty.
- **is above / is below**: Both the value and your number are numbers and the value is greater or smaller, for example `$detail.num` is above 0.5 (a WP Slider's number). Text on either side never passes, and these two take no NOT: use the other one. They need this version or newer.
- **NOT**: The NOT switch turns any test around: equals becomes not equals, contains does not contain, and so on. Does not contain and does not match need this version or newer.

A test compares with plain text. `$variable`, `@{}` and `{a|b}` written there are not read. To compare two variables, test one and write the other's values as branches. You can test `$colors.0`, `$outfit.SHOES` or `$hair.neg` like any variable.

### Several tests in one branch

Click **+ Condition** to add another test. The word between them reads **AND** (all must match); click it to make it **OR** (any may match). AND groups tighter than OR, the way it reads, and tests joined by AND are drawn in a box so you see what goes together.

**+ Group** adds a box yourself: IF `$time` equals "night" AND (`$weather` equals "rain" OR `$weather` equals "fog"). Groups nest up to three deep.

### Actions

- **Replace**: The variable becomes the action text.
- **Append**: Adds the text at the end. Nothing goes in between, so start it with its own comma (", with a scarf").
- **Prepend**: Adds the text at the start. End it with its own comma ("wet, ").
- **Add to negative**: Leaves the variable's text alone and adds the words to its negative, so they go wherever the variable is printed.
- **Replace negative**: Like Add to negative, but the words replace whatever negative the variable had.

Click **+ And** under an action to add another. They run in order, and each sees what the one before wrote: IF `$tier` equals "warmup", set `$pose` to `$pose_portrait` AND add `$pose_portrait.neg` to its negative.

An action's text can hold `$variables`, a `{a|b}` choice or a `@{}` reference with a filter, so a rule can pull a fresh pick: `cinematic lighting, @{Lighting:dramatic}` writes "cinematic lighting," plus a pick from the dramatic lights.

It can also do math: `(intricate details:{= round($detail.num / 10, 2)})` writes "(intricate details:0.7)" when the slider says 7, and `{= $width.num * 1.5}` works out a size. See [Math](Concepts#math).

**What happens to negatives.** Replace swaps the variable's negative for those of the variables its new text read; Append and Prepend keep the old one and add. A reference inside Add to negative never changes a pick.

### Keep across frames

In a [WP Context Loop](Nodes#wp-context-loop) every frame starts fresh: a rule on frame 3 can't see what it wrote on frame 2. Tick **Keep across frames** under an action and the next frame starts with the value it wrote. A small loop mark shows on the rule. Use it for counters, a story that builds up, or a mood that changes once and stays.

Start the value with a normal branch. A counter is one rule: IF `$count` exists, replace `$count` with `{= $count + 1}` (kept); ELSE replace it with 1 (kept). Frame 1 writes 1, frame 2 reads 1 and writes 2, and so on.

`$name.prev` reads what a variable held on the previous frame at this node, kept or not: `was $mood.prev, now $mood`. It is empty on the first frame, and the previews show it as written because only a run has a previous frame.

![The derivation editor: both actions of a frame counter have Keep across frames ticked, and the next rule reads $mood.prev.](Images/derivation-keep-across-frames.png)

**Set a kept variable only here.** The keep belongs to the variable, not to the rule: the next frame starts with whatever the variable holds when this node finishes. If something else writes it too:

| Written by | What happens |
|---|---|
| A row above, in the same node | It runs on every frame and replaces the kept value before your rule reads it. A wildcard that rolls `$count` does this, so a counter on it never climbs. |
| A row below, in the same node | Its value is the one the next frame starts with. |
| A node above | From the second frame on, the kept value wins, unless that node keeps the variable as well. |
| A node below | Changes the variable from there on, but isn't carried back to the next frame. |

> [!NOTE]
> - Without a Loop, Keep across frames is a plain write.
> - Frames the Loop skips (bypassed in Edit frame) still count: the node runs them quietly, so frame 4 continues from frame 3.
> - Each node runs every frame before the next node starts, so a node can't read a value only a node below it keeps. The canvas warns with "kept later".
> - Keep does nothing on Add to negative and Replace negative, which write no value.
> - A pack that uses either one needs this version or newer.

### Start from an example

**Examples**, beside **Add rule** in the editor, adds a ready-made rule under the ones you have. Swap its variables and words for your own.

| Example | What it adds |
|---|---|
| Add a detail that fits a pick | If `$season` is winter, append a scarf to `$outfit`; if summer, sunglasses. |
| Only when two things match | If `$time` is night AND `$weather` is rain, append neon reflections to `$lighting`. |
| Fill in when nothing was picked | If `$background` is missing or empty, write a plain background. |
| Keep things out of the picture | If `$place` contains indoors, add sky and trees to its negative. |
| Character LoRA replaces the subject | If `$lora_character` is true, write `$lora_character_words` over `$subject`. Switched off, the rolled subject stays. |
| Outfit LoRA replaces the outfit | The same for `$lora_outfit`, `$lora_outfit_words` and `$outfit`. |
| Style LoRA adds to the style | If `$lora_style` is true, append `$lora_style_words` after the rolled `$style`, so both print. |
| LoRA by model | For WP Model Info: sets `$loras` to a Pony or Illustrious LoRA tag by `$model_variant`, otherwise nothing. Put your LoRA names in, add a branch per model you use, and write `$loras` in your template. |
| Quality words by model | For WP Model Info: sets `$quality` to the words Pony or Illustrious knows, and plain ones for the rest. |
| Count the frames | For WP Context Loop: `$count` goes 1, 2, 3 with Keep across frames. |

The LoRA rules read two variables. `$lora_character` is the switch: a toggle in WP Toggles, or a Boolean wired into a WP Context Injector. `$lora_character_words` holds the LoRA's trigger words, wired into the Injector. Put both nodes above the derivation. If the toggle writes its own text, test `$lora_character.bool` instead. To keep part of the rolled text, write it after the words: `$lora_outfit_words, $accessories`.

### Change it for one node

- **Switch off a rule or branch**: Skip one rule, or one IF, ELIF or ELSE, on this node only.
- **Change a value**: Change what an action writes, or the text a test compares with, on this node only.
- **Rule order**: Reorder the rules on this node.
- **Lock seed**: Keeps the {a|b} and @{} rolls inside the actions the same on every Generate.
- **Lock value**: Click the lock again (actions with an @reference, after one run): each action keeps what its references picked last run. Conditions still choose the branch and $variables still read live.
- **Hold across run**: Keeps those rolls the same for one loop run. The tests still run every frame, so a frame can still take another branch.
- **Hide from prompt**: The variables the rules set print nothing; other modules can still read them.

---

## Constraint

*Let one pick change the odds of another.*

### What it does

A constraint watches the pick of a *source* wildcard and changes the odds of a *target* wildcard below it, before the target rolls. The target still picks at random; you're only shifting the odds.

Example: when `$weather` picks "stormy", boost "dramatic" and "moody" in `$mood` and reduce "sunny" and "cheerful".

![The Starter pairing constraint: feline subjects lean intense, canine subjects lean calm. Below are exceptions and the target reach (First, Next N, All, Pick).](Images/constraint-matrix.png)

*The Starter pairing constraint: feline subjects lean intense, canine subjects lean calm. Below are exceptions and the target reach (First, Next N, All, Pick).*

**Good for:** Two picks that must agree (winter rules out summer clothes); Whole families of options with the tag matrix, single pairs with exceptions; Allow-lists with Only.

**Better with something else:** Adding text: use a Derivation; A narrowing that never changes: a category filter or @{X:tag}.

### Make one

1. Create a constraint and pick the **Source wildcard** (the one that decides) and the **Target wildcard** (the one that follows).
2. In the **Rule matrix**, set a rule for whole tag pairs: rows are the source's tags, columns the target's. For example, winter × summer clothes = Exclude.
3. Add **Exceptions** for single option pairs. An exception wins over the matrix.
4. Check the **Preview**, save, and add the constraint to your WP Context between the two wildcards.

*Source wildcard (its pick) → Constraint (reweights) → Target wildcard (picks to match)*

> [!WARNING]
> Order matters: the source sits above the constraint, and the target below it. The source must be a wildcard in the stack; a pick made only inside a reference sets no variable, so a constraint on it never applies.

### Rule modes

- **Neutral**: No rule. The pair rolls as if the constraint weren't there.
- **Boost**: Makes the target options more likely, by the factor you set.
- **Reduce**: Makes them less likely, without removing them.
- **Exclude**: Removes them from the pool for this source pick.
- **Only**: Makes the row a guest list. When the source picks this, the target can only pick options this row says something about: the ones set to Only, plus any you boosted or reduced (they keep those odds). Everything the row doesn't mention is off, including options you add later.

### Linking picks with Only

Only ties one wildcard's pick to another's. Add an exception maid → frilled apron in Only mode, and whenever the source picks "maid" the target can only pick "frilled apron". You don't list every outfit to rule out.

- Several Only exceptions for the same source value make a short list: "maid" can pick "frilled apron" or "kimono" and nothing else.
- In the matrix, Only works on tags: summer → open means a summer pick can only reach targets tagged open. The rest of that row shows a faint × so you can see what's shut out. A Neutral cell doesn't count as a rule.
- Boost and Reduce in the same row stay on the guest list with their odds. Formal → Only heels, Boost loafers ×2: a formal outfit gets heels or loafers (loafers twice as often), never sneakers or boots.
- Other source values are unaffected: a "biker" pick still rolls every outfit.

### When the target is narrowed first

A constraint runs forward: the source picks, then the target follows. But the target's pool can be narrowed before it rolls: a locked value (the row lock's second click), **Match variable**, a Pool filter (including one that reads `$variables`, like place chips on WP Toggles), the node's option toggles, or a per-use weight of 0. Then the source looks ahead: right before it rolls, it drops every option that no option left in the target accepts, and the rest keep their usual odds. Lock the place to a bed and the pose only picks poses that go with a bed.

- If a module between the two sets a variable the target's filter reads, the source runs it ahead to see what it will be. When that variable comes from the source's own pick, nothing can know it in advance: that part is not counted and WP Debug warns (`backward_late_variable`).
- It follows chains (mood → pose → place) and every reach setting. A seed-locked source still rolls inside what fits; a value-locked source is never changed, and WP Debug warns when it clashes (`locked_value_conflict`). When nothing fits, the source takes its fallback, or rolls as usual with a `backward_no_fit` warning.
- Rules between them count too. When a derivation between the source and a narrowed target sets what the target's filter or Match variable reads from the source's pick, the source tries each of its options (up to 32) and keeps the ones that lead somewhere the target can follow. That also covers a chain with no constraint from the source itself: the pose sets `$pose_need`, a mirror wildcard matches it, and a constraint from the mirror rules the place.
- It looks into later WP Context nodes too: a target locked, filtered or toggled in a Context further down a straight line of WP nodes (up to four Contexts; a branch, a Loop or an Image Filter ends the line) keeps the source here fitting. A variable that something in between sets (a rule in either Context, WP Toggles, a slider) isn't run ahead, so it doesn't narrow the target there; its lock, toggles and the variables already set still do. (This keeps runs quick: following rules into the next Contexts made a long chain take seconds per queue.)
- A target nothing narrows never pushes back, so those runs roll exactly as before. WP Debug marks the dropped options "doesn't fit $place".

### Preview

The **Preview** card shows the constraint in numbers: one row per source option, one column per target option, and in each cell the chance of that target option when the source picked that row. A dash means ruled out. A row marked **nothing left** would leave the target empty, and **fallback** means the target's fallback option stands in. Other constraints, filters and toggles aren't included.

### When it rules out everything

If, for some source value, every target option is excluded or shut out, the target would come out empty. The constraint row then shows a **rules out all** badge before you run; hover it to see which source values do it. Allow an option for those values, or mark one of the target's options as its **fallback**.

### A missing source or target

If the constraint's source or target isn't in your library (you installed it without its wildcards, or deleted one), the editor shows the missing wildcard's name and locks the matrix. **Reattach** points it at a wildcard you have, or **Download from community** fetches the missing one. The rules are then mapped onto the new wildcard's tags; rules for tags it doesn't have are dropped, and the editor shows how many first.

---

## Bundles

*Several modules saved together, added in one go.*

### What a bundle is

A bundle is a saved group of modules: a character, a wardrobe, a whole pack. Drop it into a WP Context and all its modules arrive at once, in order. In the stack it shows as one frame you can collapse to keep long setups tidy. A collapsed bundle still warns you: when a row inside has a problem (a missing variable, a conflict, a module gone from the library), its header shows that row's coloured dot, and hovering the dot names the rows. Hidden rows never make the node wider.

When the pipeline runs, a bundle's modules run exactly as if they sat in the stack on their own. The bundle itself adds nothing; it only groups.

![A WP Context with the Starter set bundle expanded and a loose Pose module below it.](Images/bundles.png)

*A WP Context with the Starter set bundle expanded and a loose Pose module below it.*

**Good for:** A set of modules you reuse together: a character, a wardrobe, a whole pack; Sub-bundles for the sections of a pack.

**Better with something else:** Keeping two copies apart: a bundle doesn't scope its variables. Insert it twice and rename the second copy's variables.

### Make a bundle

- On the canvas, select rows in a WP Context, right-click and choose **Save as bundle**.
- In the manager, create one on the **Bundles** page and add modules to it.
- Drop a saved bundle into a Context with **Add Bundle**.

### When you edit a module later

A bundle keeps its own copy of each module. What happens when you edit the original:

- **Bundles in the library** follow. Saving a module updates it in every library bundle that holds it, and each bundle keeps its own settings for it.
- **Bundles already on a canvas** don't change by themselves. Their header shows **library updated**. Right-click the bundle and choose **Reset to library snapshot**, or **Refresh from library** on one row, to pull the change.
- **Push to library…** goes the other way: it saves your canvas edits into the library.

If a module is deleted from the library, the bundle keeps working from its copy, and the row shows a **MISSING** badge. When you delete a wildcard, the manager lists the bundles that hold it and offers to clean up its other uses.

### Two copies of one bundle

Inserting a bundle twice gives two independent sets of rows, still linked to the library, and references and constraints inside it keep working. But both copies write the same $variables, and the later one wins. To keep both, rename the second copy's variables (each row's Variable binding), or use **Duplicate** on single rows, which renames for you ($hair becomes $hair_2).

**Extract to library** in the bundle editor makes the modules into new stand-alone library modules (a copy you can change freely), points the references between them at the new copies, and leaves the per-use settings behind.

### Bundles from an example workflow

The example workflows (**Workflow › Browse Templates › Wildcard Pipeline**) keep their bundles on the canvas, so they run on an empty library. Their headers show a grey **EXAMPLE** chip instead of **MISSING**; sub-bundles and rows inside show nothing. Right-click the header and choose **Push to library…** with **Restore missing references** to keep the bundle, its sub-bundles and its rows; the chip goes away. Delete it from the library later and it reads as MISSING like any other. See [How to › Start from an example](How-To#start-from-an-example).

### Switch a bundle off

Each bundle has an enable toggle. Turning it off silences all its modules without touching their own settings; turn it back on and everything is as it was. Handy for testing.

---

## Templates

*Save an Assembler template and load it anywhere.*

### What a template is

A template is the text you write in the **WP Prompt Assembler**: words and `$variables`, such as `$scene, $style, $accent, masterpiece, highly detailed`. The Assembler fills in each variable every run.

Saved templates live in your library next to modules, but they don't go on a Context. A bundle reuses a set of modules; a template reuses the wording around their variables.

**Good for:** A prompt skeleton you reuse, one per model family (tags or prose); A fixed system prompt a model needs.

**Better with something else:** Variety: a template rolls nothing, and {a|b} prints as typed in the Assembler. Put choices in wildcards.

See **Writing prompts for your model** for the order each model family wants.

### How it pairs with the Assembler

The Assembler's toolbar has **Save** and **Load**. Save puts its template in your library; Load replaces the template with one from the library.

> [!TIP]
> A variable in the template needs a module before the Assembler that sets it. If none does, it prints nothing and is underlined in the preview; add the module or fix the name.
