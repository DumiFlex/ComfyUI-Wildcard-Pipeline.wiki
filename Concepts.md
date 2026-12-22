# Concepts

How the pieces connect: the syntax, seeds and loops, constraints, negatives and warnings. New words are in the [Glossary](#glossary) at the end.

- [The $variable pipeline](#the-variable-pipeline)
- [Chips & references](#chips--references)
- [Context chaining](#context-chaining)
- [Seeds & loops](#seeds--loops)
- [Per-iteration overrides](#per-iteration-overrides)
- [Constraints in depth](#constraints-in-depth)
- [Hidden variables](#hidden-variables)
- [Negatives](#negatives)
- [Conflicts & warnings](#conflicts--warnings)
- [Warning & conflict types](#warning--conflict-types)
- [Test Runner](#test-runner)
- [Library health](#library-health)
- [Glossary](#glossary)

---

## The $variable pipeline

*How modules fill $variables, and which syntax works where.*

### How it works

A **WP Context** runs its modules from top to bottom. Each one writes a value into a `$variable`: the wildcard picks "a fox" for `$subject`, the fixed value sets `$style` to "watercolor". The finished set of variables goes to the next node. The **WP Prompt Assembler** then swaps every `$name` in your template for its value.

### What you can write

| Write | What it does |
|---|---|
| `$name` | The variable's value. If the wildcard picked several options, all of them, joined by its separator. |
| `$name.0` | One of several picks, counting from 0: `$colors.0` is the first. A number past the end prints nothing. |
| `$name.GROUP` | The tag rolled from an accepts tag group: `$outfit.SHOES` is the shoe that goes with this run's outfit. It's rolled once, so it's the same everywhere. With several picks, `$outfit.0.SHOES` is the first one's. A group that isn't accepts prints nothing and gets a warning. |
| `$name.neg` | The variable's negative words. See [Negatives](Concepts#negatives). |
| `$name.bool` | A [WP Toggles](Nodes#wp-toggles) variable's switch, `true` or `false`, even when the toggle writes its own Value. |
| `$name.num` | A [WP Slider](Nodes#wp-slider) variable's number, even when the slider writes text or a word. For any other variable, its value when that is a number. |
| `$name.prev` | The variable's value on the previous [WP Context Loop](Nodes#wp-context-loop) frame at this node. Empty on the first frame and without a Loop. To carry a value on, see [Keep across frames](Modules#keep-across-frames). |
| `@{…}` | A fresh pick from another wildcard. Type **@** to insert one; it shows as a chip. It can narrow the pick to some tags (`warm or cool`) or leave out the null option. Written out it looks like `@{abcd1234#Mood:calm or intense!null}`: the 8-letter id, then an optional name, filter and `!null`. More in [Chips & references](Concepts#chips--references). |
| `{a\|b\|c}` | Picks one part each run. `{3::cat\|dog}` makes cat three times as likely. |
| `{2$$a\|b\|c}` | Picks two different parts, joined by a comma. `{2$$ and $$a\|b\|c}` joins them with " and "; `{1-3$$a\|b\|c}` picks between one and three. Add `~` (`{2~$$a\|b\|c}`) to allow the same part twice. |
| `{= $w.num * 1.5}` | Math: works the sum out and prints the number, here 768 when the slider says 512. See [Math](Concepts#math). |
| `$$` · `@@` | Print a plain `$` or `@`. Braces need no escape. |

> [!TIP]
> These nest: a part of `{…}` can hold a reference or another choice, such as `{a @{abcd1234} cat|{2$$, $$red|blue|green} sky}`.

**Naming a variable:** letters, digits and underscores, starting with a letter or underscore, up to 64 characters. Names starting with two underscores are kept for the engine.

### Math

Write `{= … }` and the sum inside is worked out when the prompt is built. Each `$variable` in it counts as one number, so a slider, a toggle's `$name.num`, a wired number in a [WP Context Injector](Nodes#wp-context-injector) or a wildcard whose options are numbers all work.

| Write | Gives |
|---|---|
| `+ - * / %` and brackets | `{= (2 + 3) * 4}` gives 20. `%` is the remainder. |
| `^` | A power: `{= 2 ^ 10}` gives 1024. |
| `round(x)` · `round(x, 2)` | Rounds to a whole number or to that many places. Halves round away from zero. |
| `floor` · `ceil` · `abs` · `sqrt` · `pow(x, y)` | Down, up, without its minus sign, square root, x to the power y. |
| `min(a, b, …)` · `max(a, b, …)` · `clamp(x, low, high)` | The smallest, the largest, or x kept between low and high. |
| `< > <= >= == !=` · `a ? b : c` | A comparison gives 1 or 0; `{= $n.num > 5 ? 1.2 : 0.8}` picks one of two numbers. |
| `pi` · `e` | The constants. |

A whole number prints without a point (768); others to at most six places, with no zeros at the end (0.7). It works in every field that reads text, the Assembler template too. Inside it you can also use a pick, a reference or another math block: `{= {10|20} + 1}`.

> [!WARNING]
> A block that can't be worked out prints nothing and WP Debug says why: a word that isn't a number (`{= $outfit * 2}`), a variable with no value, or dividing by zero. It never stops the run. Older versions print the block as written, so packs that use it ask for this version or newer.

### Which syntax works where

Not every field reads everything. Anything a field doesn't read prints as typed, except where the table says "nothing" (it prints nothing and WP Debug notes it).

| Field | `$var` | `@{…}` | `{a\|b}` |
|---|---|---|---|
| Wildcard option | — | ✓ | ✓ |
| Fixed value | — | — | ✓ |
| Combine template | ✓ | ✓ | ✓ |
| Derivation "then" value | ✓ | ✓ | ✓ |
| Derivation "if" value | — | — | — |
| Assembler template | ✓ | nothing | as typed |

> [!WARNING]
> Wildcard options and fixed values can't read a `$variable`, wherever they sit. To build text from earlier picks, use a **Combine** or a **Derivation** below them.

> [!TIP]
> The Assembler doesn't roll anything, so put choices in a wildcard or combine and print its variable. A derivation's "if" compares one variable (`$name.0`, `$name.GROUP` and `$name.neg` work too) with plain text.

### The flow

*Modules produce $vars inside a Context; the Assembler fills the template.*

---

## Chips & references

*The chips in text fields, what a red chip means, @{…} references and how to write a tag filter.*

### Variables and chips

Text fields that understand pipeline syntax colour what they recognise. Two kinds of token matter here:

- **Variables** (`$mood`, `$outfit.SHOES`) read a variable from the Context. They are ordinary text in their own colour, wherever variables can be read: combine and derivation text and the Prompt Assembler template. You edit them like any other word. Each name keeps the same colour everywhere, so `$mood` in a combine matches the one in the Assembler's variable strip. Hover one to see which module writes it, or that it binds at runtime.
- **Ref chips** (`@{abcd1234#Mood}`) embed a fresh pick from another module. They appear where references work: wildcard options, derivation actions and combine templates. A chip shows the target's name, not its id, and it is one unit: the caret steps over it in one move and Backspace deletes it whole, so you can't half-delete a reference and leave broken syntax behind.

Under the chip the field still stores plain text. Copying a chip copies its syntax, and pasting that syntax anywhere turns back into the same chip.

### The three states

- **Resolved**: The chip points at something real. A ref chip is tinted with the colour of the module it points at (violet ✦ for a wildcard) and hovering it shows the target's id and option count.
- **Filtered**: A resolved ref chip that narrows its pool. A funnel icon means it carries a sub-category filter, a ban icon means it excludes the null option. Hover shows the filter as it reads and how many options still match, e.g. "3 of 8 options match". Click the chip to edit the filter.
- **Broken**: A red chip with a ? icon: the reference points at a module id that isn't in your library (a placeholder, a deleted module, or one never imported here). Hover shows the name it carries, when the reference stored one. Click it to point it at another module. The editors also outline the field and mark its row (an option, a derivation branch) in red, so you can find it in a long table. At run time it produces nothing and the run reports a "Reference not found" warning.

> [!TIP]
> In the library a variable never turns red just because nothing sets it yet: an Injector, a loop or an earlier Context may set it when it runs. Its hover says . On the canvas, where the wiring is known, a name nothing before it sets gets a red wavy underline (hover: ). So does `$outfit.SHOES` when SHOES isn't an accepts group, because it would print nothing.

### Inserting variables and chips (and placeholders)

Type **$** to open the variable list, or **@** to open the module list. Keep typing to narrow the list, then pick with Enter or a click.

Picking a wildcard that has sub-categories (or a null option) opens a second step, the **filter picker**, where you can type a filter expression and tick **Exclude null**. Press Enter to insert the chip, or leave the expression empty for an unfiltered reference. You can reopen the same picker later by clicking the chip.

**Placeholders.** To use a variable nothing produces yet, type `$` and the name, e.g. `$lighting`, then a space or a comma (or press Enter when the list is empty). The name is filled in by whatever module later writes `$lighting`. Until then it prints nothing and the Assembler marks it as missing, which is a handy to-do marker while you build a template ahead of its modules.

**Module placeholders.** The same works for a module you haven't built yet. Type **@** and the name, e.g. `@castle`. When no module has that name, the last row of the list is **Placeholder @castle**. Pick it to insert a red broken chip under that name. The row it sits in is marked red too, and the list view shows its warning triangle, so it can't be forgotten. Once the module exists, click the chip and point it at the module.

### @{uuid#name:filter} versus plain @name

A reference is always written with braces and the target's 8-character id. Typing `@name` does **not** make a reference: it stays literal text and goes into the prompt as written. Use the **@** list to insert the chip and the editor writes the full form for you. The long form has four segments, and only the id is required:

| Segment | Example | What it does |
|---|---|---|
| id | `@{abcd1234}` | The module's 8-character id. The reference follows the id, so renaming the wildcard never breaks it. |
| `#name` | `@{abcd1234#Mood}` | A remembered label. Only used for display, and to tell you what a broken chip used to point at. |
| `:filter` | `@{abcd1234#Mood:warm or calm}` | Only options whose sub-categories satisfy the expression can be picked. Grammar below. |
| `!null` | `@{abcd1234#Mood:warm!null}` | Drops the wildcard's null option from the pool. Without it, the null option always stays in, whatever the filter says. |

Where a plain name is enough, reach for a variable instead: `$mood` reads the value a wildcard above already picked, while `@{…}` rolls the referenced wildcard again, on the spot, from its (optionally filtered) pool.

### Writing a filter

A filter is a short sentence of tag names joined by `not`, `and` and `or`. Each option is checked against its own tags and stays in when the sentence is true.

| Write | Keeps options that |
|---|---|
| `warm` | carry the `warm` tag |
| `not warm` | don't carry `warm` (options with no tags at all count) |
| `warm and bright` | carry both |
| `warm or cool` · `warm, cool` | carry either (a comma is short for `or`) |
| `not warm and (low or high)` | don't carry `warm`, and carry `low` or `high` |
| `not (warm or cool)` | carry neither |
| `$model_variant` | carry the tag the variable holds when the prompt runs (e.g. `pony`), plus options with no tag from that tag's group |

- **Order:** `not` goes first, then `and`, then `or`. So `a or b and c` means `a or (b and c)`. Use parentheses whenever you mean something else; they nest to any depth.
- **Operators are lowercase words.** Symbols like `!`, `&` or `|` are not operators, and `!` is reserved for the `!null` flag. Write `not warm`, never `!warm`.
- **Tag names match exactly**, including case. A name can't contain spaces or any of `( ) ! , # : { } @ $`, and `and`, `or`, `not` and `null` are reserved.
- **A `$variable` is read when the prompt runs.** Its value is compared with the tags like a tag name, ignoring case and with spaces as `_` ("Light rain" finds `light_rain`). Options with no tag from the value's group stay, so untagged options work for every value. When the variable isn't set, or its value is no tag here, that part of the filter is left out and the run notes it. A multi-pick list keeps the options tagged with any of its picks. The match count is worked out before the variables.
- **Null is a flag, not a term.** To keep the null option out, tick Exclude null (the `!null` segment); writing `not null` in the expression is an error.

The filter picker checks the expression as you type. It shows how the expression **reads as** (fully parenthesised where it matters), how many options match, and flags an unknown sub-category with a fix. If a valid filter matches no option, the reference prints nothing when you run and raises a warning that lists the tags the wildcard actually has (see [Warning & conflict types](Concepts#warning--conflict-types)).

---

## Context chaining

*Wire one WP Context into another; the later one wins.*

### How it works

Wire a WP Context's `context` output into another Context's `upstream` input. The second Context starts with every variable the first one made, then runs its own modules. If it sets a variable that already exists, its value wins. Everything it doesn't touch passes through as it was.

*WP Context A (rolls $vars) → WP Context B (adds / replaces) → Prompt Assembler (fills template)*

A common setup: one Context for the character and the place, a second that only sets `$style`. Swap or bypass the second to try another style while the rest stays the same. Chain as many as you like.

![Two chained WP Contexts: the first sets $subject and $mood, the second adds $hair and $pose, and one Assembler reads all four.](Images/context-chaining.png)

*Two chained WP Contexts: the first sets $subject and $mood, the second adds $hair and $pose, and one Assembler reads all four.*

> [!TIP]
> To add a single value from the canvas, such as typed text or a caption, a **WP Context Injector** is lighter than a whole Context.

### Good to know

- **Hidden variables** stay hidden down the whole chain, and later Contexts can still read them.
- **Constraints** work across Contexts: a constraint in one Context can change the odds of a wildcard in a later one, as long as the source wildcard comes before the constraint. You can keep all your constraints in a Context of their own, between the one with the sources and the one with the targets.
- WP Debug shows which Context set each variable.

---

## Seeds & loops

*How seeds decide picks, how to keep a pick, and how loops make variations.*

### The seed decides the picks

Every **WP Context** has a `seed`. The seed decides what each wildcard picks. Same seed, same picks; a new seed, new picks. With **control after generate** on (ComfyUI's default), every Generate gives you a fresh set.

Each module rolls on its own, so moving modules around, adding an option to one wildcard or adding a new module never changes what the others picked. To get back a prompt you liked, set the seed back to the number it used (WP Debug shows it).

### No repeats across frames

On its own, every frame rolls without knowing what the others got: with 10 options of equal weight, 8 frames almost always hold a repeat. Switch on **No repeats** in a wildcard's editor (or right-click its row → **No repeats across frames**) and each frame leaves out what the frames before it took.

![WP Context with a no repeats badge on the Place row, beside the six prompts of one loop run, each in a different place](Images/no-repeats.png)

*Six frames, six places. Time of day rolls as usual, so it may repeat.*

- More frames than options? Every option comes up once, then a new round starts. The same option never comes up twice in a row, unless only one is allowed.
- Weights, filters and constraints still count: a frame picks among the unused options they allow. When they leave only used ones, it takes the least used.
- The empty (null) option isn't a repeat. It keeps its own chance on every frame.
- The same seed gives the same set. A frame that wouldn't have repeated keeps the pick it had with the switch off.
- A pick you lock to its value on one frame is left out of the other frames, before and after it. A row with a seed lock on Base keeps its one pick.

### One option after another

To go through a whole list instead of rolling, switch on **In order** in a wildcard's editor (or right-click its row → **Roll in order**) and set the seed's **control after generate** to **increment**. Each Generate then takes the next option.

![WP Context with an in order badge on the Place row and its seed on increment, beside the prompts of three runs, each with the next place from the list](Images/roll-in-order.png)

*Three presses of Generate, three places in list order. Time of day still rolls.*

- The seed is the place in the list: 0 is the first option, 1 the second, and after the last one it starts over. Type a seed to jump to a place. WP Debug says which one you got, such as **in order: 3 of 12**.
- On **randomize** you would land anywhere, so the row warns you. Right-click → **Set the seed to increment** fixes it.
- Inside a WP Context Loop every frame takes the next option, and the next Generate carries on after the last frame. With **Hold across run** on as well, all frames share one option and the next Generate takes the next one.
- Only the options this use allows count: filters, constraints and weight 0 leave options out. Other weights have no effect. The empty (null) option is one place in the list.
- Two rows in order move together. For every combination use **Sweep combinations** on the [WP Context Loop](Nodes#wp-context-loop).

### Keep something steady

Open a module's editor (or right-click its row) and use the **Runtime** buttons:

- **Nothing (default)**: The module rolls again on every Generate and on every loop frame.
- **Hold across run**: The module rolls once per Generate and keeps that result on every loop frame. The next Generate rolls again. Good for keeping one character or outfit through a batch.
- **No repeats**: Wildcards only, and the other way round: no frame of a loop run takes an option another frame already took, until all of them have been used. See [No repeats across frames](#no-repeats-across-frames).
- **In order**: Wildcards only: takes the options one after another, one per Generate or one per frame. Replaces No repeats. See [One option after another](#one-option-after-another).
- **Lock pick / Lock seed**: The module keeps the same result on every frame and every Generate until you unlock it. Good for an art style you've settled on. Wildcards call it Lock pick, other modules Lock seed.
- **Lock value (wildcards)**: Click the row's lock a second time: the wildcard always takes the option it picked last run, whatever the seed, and constraints above it keep their source fitting that option. Everything inside the option holds too: each `@reference` in it (and the references inside those) keeps the pick it had, even when a rule or filter would now narrow it differently, and `{a|b}` choices in its text stay put. If a held option was deleted from its wildcard, that spot rolls again and WP Debug says so. With **Hold across run** also on, every loop frame shows frame 0's text. A third click unlocks. It needs one run first; until then the second click unlocks.
- **Lock value (combines and derivations)**: On a combine or derivation whose text has an `@reference`, the second click keeps what those references picked last run, and its `{a|b}` choices, even when a rule or filter would now narrow them differently. Its `$variables` still read live, and a derivation still picks its branch by its conditions. The row shows how many picks it holds (**2 picks held**). Text with no reference has only the seed lock.
- **From a WP Toggles toggle**: A toggle's **When on** can lock rows of any WP Context while it is on. See [WP Toggles](Nodes#lock-rows-of-wp-context-nodes).

> [!TIP]
> Lock the style and leave the subject free to see how one style looks across many subjects.

**How Hold across run works.** Hold keeps the finished text, not just the seed. A wildcard holds its option even when a constraint changes the odds later in the batch, and a reference inside it is held too: an outfit of `@{color} jeans` that lands on "green jeans" stays "green jeans" for the whole run. It is worked out with the first frame's inputs, so a constraint that follows `$iteration` doesn't move it on later frames.

A held **derivation** still picks its rule from the current inputs on every frame. What it holds is the random part of each rule, so a rule that fires again gives the same text it gave on the first frame.

### Many variations in one click

Put a **WP Context Loop** in front of your first WP Context and set its **count**. One Generate then runs the workflow that many times, each frame with its own picks.

*WP Context Loop (count N) → WP Context (new picks each frame) → Prompt Assembler (N prompts)*

Inside a loop you can use `$iteration` (the frame number, from 1) and `$iteration_total` (the count). Both are hidden from the prompt at first. To print them, switch off the globe button (for `$iteration`) and the Σ button (for `$iteration_total`) next to **Iteration var** on the loop.

### Give each image its own sampler seed

A plain KSampler uses one seed for every frame. If two frames roll the same prompt, you get the same image twice. Add a **WP Seed List** and wire the loop's `loop_config` into it: it gives the sampler one seed per frame and matches the loop's count by itself.

*WP Context Loop (N prompts) → WP Seed List (N seeds) → KSampler (N different images)*

Simpler options: put `$iteration` in the prompt so no two prompts match, or send `$iteration` through **WP Var → Int** into the sampler's seed.

### Make a batch you can repeat

Turn on **Override Context seed** on the loop. The loop then works out every frame's seed from its own seed, so the same loop seed always gives the same batch. The **strategy** buttons choose how those seeds are spread. It only changes which numbers are used; every strategy gives each frame its own picks.

- **hash (default)**: Each frame gets a seed worked out from the base seed. The seeds look random.
- **sequential**: Seeds count up: base, base+1, base+2 … Easy to read out and type back in.
- **stride**: Seeds take large even jumps from the base.

With it off (the default), each WP Context uses its own seed and the loop changes it a little per frame.

### Pick the seed per node

**WP Seeds** holds named seeds, each with its own value for every frame. Put it after the loop and every WP Context gets a **Seed from** chip: Auto, Loop, Own seed or one of the WP Seeds rows. Nothing takes over on its own, so a wired seed or the loop's override is only used where the chip says so. See [WP Seeds](Nodes#wp-seeds).

### Keep the frames you liked

**Per-iteration seeds** (on the loop and on WP Seed List) lists the seed each frame will use. Lock a frame's seed to keep it while the rest keep changing. **Lock all**, **Copy** and **Paste** (as `#N: seed` lines) work on the whole list.

> [!TIP]
> After a run you liked, use **Prev**. The list shows the seeds for the next run, and with randomize on those have already moved. Prev locks the seed the frame used last time. On the loop it needs Override Context seed on.

### Good to know

- **Count 1** or the loop's **Bypass loop** switch runs a single frame without unwiring anything.
- To drive the seed from another node, right-click the node and convert `seed` to an input.
- To compare chosen options instead of random ones, use the loop's **Sweep combinations** (see WP Context Loop).
- To change one frame on its own, see Per-iteration overrides.

---

## Per-iteration overrides

*Give one loop frame its own settings: a fixed pick, a locked seed, a module switched off.*

### What it does

A **WP Context Loop** runs your Contexts several times, one **frame** each. Normally every frame uses the same settings, called the **base**. An override changes something for one frame only. Think of it as a keyframe: most frames follow the base, and you change just the ones that need it.

*Base settings (apply to all frames) → Frame #k override (changes just frame k) → Each frame (base, except where overridden)*

### Editing a frame

The loop has an **Edit frame** row of chips: `base`, then `#1 #2 #3 …`. Click a frame chip and every row editor now edits that frame: what you change is saved for that frame only. Click `base` to go back to editing all frames.

![The loop's Edit frame chips (base, #1 to #4) above the Context it drives.](Images/loop-frames.png)

*The loop's Edit frame chips (base, #1 to #4) above the Context it drives.*

A frame keeps only what you changed. Rows with a change show a badge, and **Revert to base** clears a frame's changes. Adding or removing options, or anything else that changes the module itself, always edits the base.

On **base**, a module that some frames override says so at the top of its window: "Editing base. 2 frames override this module: #2 off, #4 2 changes". A base edit doesn't reach what those frames change; click a frame to edit it.

The picked frame is one for the whole canvas: WP Seeds shows that frame's seeds, WP Debug that frame's run, and the Assembler that frame's preview. Stepping the frame in any of them picks it on the Loop.

### What you can change per frame

- **Wildcard options**: Which options a frame may pick, their weights, or the tag filter. Tick only "red" on frame #3 and that frame is red while the others stay random. A constraint can still rule a ticked option out, so keep a fallback.
- **Combine template or fixed value**: A frame's own text, such as a different caption on the last frame.
- **Constraint**: Its reach and rules for one frame.
- **Lock pick**: Lock a pick on one frame only. See below.
- **On / off**: Run a module on some frames only. See below.

> [!WARNING]
> Frame changes live in the workflow. They aren't saved in bundles, and the Test Runner doesn't use them. For a frame rule you can share, use a wildcard with Match variable on `iteration` plus a constraint, or a derivation that tests `$iteration`. See **Recommended pack structure**.

**Good for:** A few named beats on one canvas (frame #1 is the establishing shot).

**Better with something else:** A pattern over all frames: a derivation on $iteration; Anything you'll share: frame changes aren't saved in bundles.

### Switch a module on or off per frame

The tick box on a row works per frame too. A frame uses its own setting if it has one, otherwise the base. So both of these work:

- **On in the base, off on a frame:** the module runs everywhere except that frame.
- **Off in the base, on on a frame:** the module only runs on that frame, so an extra element shows up just there.

A frame with a module off still makes an image; the module just adds nothing. WP Debug shows whether a module was off for that frame or off everywhere, and a module that is off in the base but on for some frames says where it runs (`off · on #4`).

The **WP Prompt Assembler** knows about this. A variable that only some frames set is not missing: its chip is blue with a dashed edge and a frame tag (`#4`), the variables header counts it as **on some frames**, its underline in the template is a blue dotted line, and pointing at it says which frames set it and which render it empty. The preview shows one frame at a time: the one picked under **Edit frame** (frame 1 while `base` is picked), or step through them with the **‹ 1/4 ›** arrows above it, which move the Edit frame pick too. On a frame that doesn't set the variable, the preview strikes it through and says it is empty there. Run only warns about a variable that no frame sets.

### Lock a pick on one frame

Lock a row while a frame chip is active and only that frame keeps its pick; the others still change. Lock it on `base` to keep it on every frame. Unlocking on one frame while the base is locked frees just that frame.

> [!TIP]
> **Hide from prompt** and **Hold across run** apply to every frame, so they're greyed out while a frame chip is active. Switch back to `base` to change them.

---

## Constraints in depth

*How constraints combine, which uses they reach, and how they work across Contexts.*

### Before you read this

This section builds on [Constraint](Modules#constraint), which covers making a constraint, the rule modes, Only, the preview and the order in the stack. You only need it when one wildcard is used several times, constraints overlap, or you use tag axes.

### Several constraints on one target

Every constraint that reaches a target applies, and their effects multiply: a ×3 boost and a ×0.5 reduce give ×1.5. An Exclude from any of them wins. You can add several constraints for the same source and target, one per rule, each with its own reach.

### How far a constraint reaches

A constraint isn't used up after one pick. By default it changes the odds of *every* use of its target below it in the run, including uses inside references. Each use of a constraint in a Context has a **Target reach** setting to narrow that:

- **All**: The default. Every use of the target below the constraint.
- **First**: Only the first use below it; later ones roll freely.
- **Next N**: The next N uses below it (you set N); the rest roll freely.
- **Pick**: Only the uses you tick from a list of the ones it can reach.

Reach only looks downwards: First and Next N count from the constraint's own position. Pick names each use by its row, or, for a use inside a reference, by the row and option that hold the reference.

> [!WARNING]
> If a constraint reaches nothing (its only target sits above it, the count is larger than what's below, or a picked row is gone), the canvas flags it so a dead pairing doesn't go unnoticed. If it reaches fewer uses than Next N or Pick asked for, WP Debug notes a partial reach after the run.

### Targets used inside references

If the target wildcard only appears inside another wildcard's option text, as an `@{…}` reference, the constraint still applies: it follows the reference to find the target. Each such use counts once for the reach setting, even when several references lead to it.

### Tag axes on either side

A tag group marked **accepts** (an axis, read as `$var.AXIS`) lists alternatives: one of its tags is rolled per pick. Constraints treat it so the tag you read always agrees with the tag the constraint acts on.

- **Accepts source.** The constraint uses the one tag that was rolled, not every tag on the option. An outfit tagged sneakers · heels · sandals that rolls sandals makes a “same tag wins” matrix pin the target to sandals, so `$outfit.SHOES` and the shoe that gets picked match.
- **Classify source** (the default kind): all the option's tags apply together. With a strict diagonal matrix, an option carrying several tags can rule out the whole target.
- **Accepts target.** A target option stays in the pool if the source allows any of its axis tags, and its own axis roll is then limited to the allowed tag. A shoe tagged sandals · heels isn't dropped because heels is excluded; it stays and rolls sandals.

An accepts source, an accepts target and a diagonal matrix together make `$source.AXIS` equal `$target.AXIS` on every run.

### Constraints across chained Contexts

A constraint in one Context also applies to its target in a later, chained Context. You can keep all your pairing rules in a separate "constraints" Context placed before the one with the wildcards.

---

## Hidden variables

*Hide a $variable from the prompt while other modules still use it.*

### What it does

Click the **globe** on a row (or switch on **Hide from prompt** in its editor) and the row's variables print nothing in the prompt. Combines, derivations, constraints and later Contexts can still read them. The docs and older messages also call this .

An example: a hidden `$season` wildcard picks "winter". A combine below it writes `$coat` as "a $season coat", and a derivation sets `$weather` to "snowing" when the season is winter. The prompt gets the coat and the weather, but never the bare word "winter".

**Good for:** A pick that decides other picks but shouldn't print, like a season, a class or a rating level; Numbers a WP Var node reads.

**Better with something else:** Leaving a variable out of one template: just don't write it in that template.

### Good to know

- A hidden variable stays hidden through chained Contexts. Only the Assembler drops it, so a later Context can still read it.
- Hiding belongs to the row that wrote the value. If a later module writes the same variable without hiding it, it prints again.
- Written in an Assembler template, a hidden variable prints nothing and shows as missing. To print something built from it, use a combine and print the combine's variable.
- A hidden variable adds nothing to the Assembler's negative output.
- WP Context Loop's `$iteration` and `$iteration_total` are hidden by default. Click their globe buttons on the loop to print them, for example to caption a frame "1 of 4".
- WP Model Info's variables are hidden by default too; switch them on the same way.

---

## Negatives

*Send words to the negative prompt from the option, value or rule that needs them.*

### The idea

A negative belongs to the `$variable` it came with, and only reaches an Assembler that prints that variable. The main Assembler that prints `$hair`, `$mood` and `$face` gets all three negatives; a face detailer Assembler that prints only `$face` gets only the face words.

*Wildcard option (negative: fruit) → $hair (carries it) → Assembler (prints $hair) → negative output (fruit)*

### Where negatives come from

- **Wildcard option**: Each option has a Negative line under its value. When the option is picked, its words go with the wildcard's variable. With several picks, each pick brings its own. The null option has none.
- **Fixed value**: Same Negative line. A fixed value always applies, so its negative always comes along: a $style of "oil painting" can bring "photo, 3d render". On a Context node each row shows its negative under the value; change it there for that node only, and the reset button brings back the library's.
- **Combine**: A combine brings along the negatives of every variable it reads, with no setup. It can also have a Negative of its own for the phrase as a whole, which you can change per node too.
- **Derivation**: Two extra actions: Add to negative keeps the variable's text and adds words to its negative ("when $mood is gloomy, add smiling"). Replace negative swaps its negative for new words. Use + And to change the text and the negative in one rule.
- **WP Context Injector row**: A row can have a Negative, which can use the row's input. It replaces any negative the variable had before.

### What you can write in a negative

A negative takes the same syntax as the value next to it.

| Field | Accepts |
|---|---|
| Wildcard option negative | text, `{a\|b}`, `@{ref}` (no `$vars`) |
| Fixed value negative | text, `{a\|b}` (no refs, no `$vars`) |
| Combine negative | `$vars`, `{a\|b}` |
| Derivation “Add to negative” value | `$vars`, `@{ref}`, `{a\|b}` |
| Injector row negative | the row's input, like the row template |
| Assembler negative template | `$vars` and `$negatives` (where the collected words go) |

> [!TIP]
> Negatives never change your picks. Adding or editing one leaves every seed's prompt exactly as it was. A reference inside a negative rolls on its own and isn't counted as a pick: it doesn't show in the Test Runner, doesn't trigger constraints, and brings no negative of its own.

### How they follow the variable

- **Setting a variable drops its old negative**: When a module writes a variable again, the old negative goes with the old value. Append and Prepend keep it and add the new one.
- **One pick, one negative**: $props.0 brings only the first pick's negative. $props and $props.GROUP bring every pick's.
- **Hidden variables add nothing**: A hidden variable never prints, so its negative never reaches the negative output. Later modules that read it still get it.
- **Words you type in the negative template**: A $variable you write in the Assembler's negative template adds its text, not its negative.
- **Reading a negative: $name.neg**: $pose.neg is the negative $pose has at that point, and $props.1.neg the second pick's. Use it like any variable: in a combine, in the Assembler's negative template, in a derivation's "if", or to copy one variable's negative to another with Add to negative. Reading .neg doesn't count as printing $pose, so its words don't come in twice.

### The Assembler's negative output

**WP Prompt Assembler** has a second output, `negative`. Wire it into your negative CLIP Text Encode. Its negative template sits in a fold-out section under the preview:

![The Assembler's negative preview and output next to the prompt.](Images/assembler-negative.png)

*The Assembler's negative preview and output next to the prompt.*

- `$negatives` marks where the collected words go, e.g. `lowres, bad anatomy, $negatives`. New Assemblers and new templates start with it.
- Without `$negatives` the collected words are left out: the negative is only your own text, and an empty template is an empty negative.
- Workflows and saved templates from before negatives were opt-in get `$negatives` added when they load, so they print the same negative as before.

Repeated words are dropped, also when written differently: `(blurry:1.2)` counts as `blurry`, and so does one you already typed in the template.

### Cleaning both prompts

**WP Prompt Cleaner** has an optional `negative` input and a cleaned `negative` output. Its rule list has a second column for the negative, which follows the prompt's preset except fuzzy dedupe and the blocklist. Switch on **Drop negative tags also in prompt** to remove a word from the negative when the prompt asks for it; the Last run strip names the overlap on an amber line either way.

### Bulk add

In a wildcard's bulk add, `--` starts an option's negative. Everything after the first `--` is the negative, and `#tag` / `*N` still work at the end of either side:

| Module | Line |
|---|---|
| Wildcard | `strawberry blonde #warm *2 -- strawberry, fruit` |
| Fixed values | `style = oil painting -- photo, 3d render` |

With options checked, bulk edit's **Negative** menu adds words to each checked option, replaces their negative, or clears it.

### Seeing where each word came from

**WP Debug** lists each variable's negative under its value, and names the module when the words came from somewhere else (a derivation, or a combine reading `$hair`). The **Test Runner** shows a NEG line under each output, coloured by the variable each word came from, and a Negative column in Samples.

### Sharing

A pack that uses negatives needs an extension version that knows them. An older version asks you to update instead of dropping the words.

---

## Conflicts & warnings

*Where warnings show, what the colours mean. Nothing here stops a run.*

### Where you'll see them

- **On the node, while you build.** A WP Context shows a small coloured dot and a short label on the row, such as MISSING VAR. Hover it for the message. A subgraph with WP nodes inside gets one badge with the worst issue, so you don't have to open it.
- **In WP Debug, after a run.** The **Warnings** tab lists what came up during the run, one line each.

![The Starter scene combine reads $mood, which nothing sets, so its row shows MISSING VAR. The run still goes ahead.](Images/conflicts-warning.png)

*The Starter scene combine reads $mood, which nothing sets, so its row shows MISSING VAR. The run still goes ahead.*

### What the colours mean

- **Blue:** for your information, usually nothing to fix.
- **Amber:** worth a look; something probably isn't doing what you meant.
- **Red:** something points nowhere, such as a reference to a deleted wildcard. The run still finishes; that piece just does nothing.

> [!TIP]
> None of these ever stops a run. Setting a variable twice is fine, for example; the later one wins and the dot just shows it.

### Common things it flags

- **Shadowed variable**: An earlier WP Context already sets this variable and this one replaces it. Normal when you chain Contexts; shown in blue so you know it's happening.
- **Duplicate variable**: Two modules on the same Context set the same variable, and the lower one wins. Rename one, or reorder them if the wrong value comes through.
- **Set later**: A wildcard's Pool filter or Match variable reads a $variable that only a later row of the same Context sets, so it reads nothing. Move that row above the wildcard.
- **Missing variable**: The Assembler template uses a $variable nothing sets (or a hidden one), so it prints nothing. The token is underlined in the template. Add a module that sets it, or remove the token.
- **Constraint can't reach**: A constraint can't find one of its wildcards, or they're in the wrong order. It must sit after the source wildcard and before the target.
- **Constraint never applied**: The constraint's target never ran after it, so it changed nothing. Often fine; it's just telling you.

The full list is on **Warning & conflict types**.

---

## Warning & conflict types

*Every warning, what it means and what to do.*

On the canvas each one shows as a coloured dot and a short label on the node; hover for the message. After a run they're listed in WP Debug's

**Warnings**

tab. None of them stops a run. Blue is for your information, amber is worth a look.

### As you build (canvas)

These show on the nodes while you build:

| What it flags | Severity | What it means |
|---|---|---|
| Shadowed variable | info | An earlier Context already sets this variable, and this one replaces it. Normal when chaining; shown so you know. |
| Duplicate variable | warn | Two modules on the same Context set the same variable; the lower one wins. |
| Set later | warn | A wildcard's Pool filter or Match variable reads a $variable that only a later row of the same Context sets, so it reads nothing there. Move that row above the wildcard. |
| Missing variable in template | warn | The Assembler template uses a $variable nothing before it sets (or one that is hidden). |
| Constraint source not found | warn | A constraint points at a source wildcard that isn't in your library. |
| Constraint target not found | warn | A constraint points at a target wildcard that isn't in your library. |
| Constraint source not upstream | warn | The source wildcard isn't above the constraint, so there's no pick for it to react to. |
| Constraint target not downstream | warn | The target wildcard isn't below the constraint (or the constraint's reach covers none of its uses), so it can't change anything. |
| Rules out all (no fallback) | warn | For some source picks, every option of the target is ruled out and there's no fallback, so it would print nothing. The hover message names those picks. Allow at least one option for them, or set a fallback. |
| Injector binding unmatched | warn | A WP Context Injector row names a variable that nothing before it sets. |
| Unknown tag group | warn | A $name.GROUP read names a group that isn't an accepts group on that wildcard, so it prints nothing. Make the tag group accepts, or fix the name. |
| Kept later | warn | This node reads a variable that only a node below it keeps across frames. Each node runs every frame before the next one starts, so the read never sees the kept value. Move the keep to this node or one above it. |
| Held rewrite | warn | A derivation rewrites a variable that a row on Hold across run sets in the same node. The loop copies the held value after the rewrite, so the change sticks to every frame. Write the change to another variable instead (a copy such as $shoes_seen). |
| Option missing an accepts tag | info | Some options have no tag from an accepts group, so $name.GROUP is empty when they're picked. Tag them, or leave it if empty is fine. |

### After a run (WP Debug → Warnings)

These show up once you run. The labels match what WP Debug shows.

| What it flags | Severity | What it means |
|---|---|---|
| Unknown variable | warn | A template or combine used a $variable nothing set, so it printed nothing. |
| Reference not found | warn | An @{…} reference points at a wildcard that wasn't found on the node or in the library. |
| Filter matched no options | warn | A reference's tag filter left no options, so it printed nothing. |
| Reference not allowed here | warn | An @{…} reference sits somewhere that can't use one, such as a combine or the Assembler, so it printed nothing. |
| Variable not allowed here | warn | A $variable was written somewhere that can't read one, such as a wildcard option. It printed as typed. |
| Unknown tag axis | warn | A $name.GROUP read names a group that isn't an accepts group on that wildcard, so it printed nothing. |
| Pick has no tag on this axis | info | The picked option has no tag from the accepts group being read, so $name.GROUP printed nothing. |
| References nested too deep | warn | References inside references went too many levels deep, so the deepest ones were left out. |
| Reference cycle | warn | References pointed back at each other in a circle; the circle was cut so the run could finish. |
| Constraint never applied | info | The constraint's target never ran after it (or wasn't drawn this run), so it changed nothing. |
| Constraint partial reach | info | A constraint set to reach the next N (or picked) uses of its target found fewer than that. |
| Constraint source missing | warn | The constraint's source wildcard hadn't run yet when the constraint was reached. |
| Constraint excluded every option | warn | The constraint ruled out every option of the target and there was no fallback, so it printed nothing. |
| Fallback used | info | Nothing was left to pick, so the wildcard's fallback option stood in. |
| Filter variable left out | info | A $variable in a pool or reference filter was unset, or its value is no tag on that wildcard, so that part of the filter narrowed nothing. |
| No option matches the variable | info | A wildcard set to Match variable found no option equal to the variable's value and has no fallback, so it rolled as usual. |
| Pinned option missing | warn | A sweep frame (or other pin) points at an option the wildcard no longer has, so that frame rolled instead. |
| Constraint factor ignored (allow) | info | A rule set to Allow also has a number; Allow ignores it. |
| Unknown constraint mode | warn | A constraint rule has a mode this version doesn't know (probably from a newer pack), so the rule was skipped. |
| Fixed-values overrides malformed | warn | The node-only changes on a Fixed Values row couldn't be read, so the library values were used. |
| Constraint failed to register | warn | A constraint couldn't be set up, usually because its data is damaged. It was skipped. |
| Module failed | warn | A module hit an error and was skipped. The message says which. |
| Invalid injector name | warn | A WP Context Injector row used a variable name that isn't valid. |
| Reserved injector name | warn | A WP Context Injector row name starts with two underscores, which are kept for the engine. |

---

## Test Runner

*Run modules on many seeds, inspect each one, and compare against a baseline.*

### What it's for

The Test Runner, in the manager sidebar, runs a stack of your library modules through the real engine, once per seed, and shows what comes out. Use it to check that a wildcard's options all come up, that a constraint actually fires, or that a combine reads the variables you think it does, before you wire anything on the canvas.

![An empty Test Runner: saved scenarios on the left, the stack and pinned values in the middle, and Range / Random seeds with Run at the top.](Images/test-runner.png)

*An empty Test Runner: saved scenarios on the left, the stack and pinned values in the middle, and Range / Random seeds with Run at the top.*

*Scenario (stack + pins + seeds) → Run (real engine, seeded) → Results (values, traces, warnings) → Baseline (compare after edits)*

### Build a scenario

A scenario is what one Context node would hold, saved so you can run it again. Press **New** in the rail, then **Add module or bundle**. Cards run left to right, like the modules on a Context; drag them (or Alt + arrow keys) to reorder, and use a card's switch to leave it out of a run without removing it.

- **Stack**: The modules and bundles to run, in order. A card warns when it reads a $variable nothing earlier sets, or when a combine template is plain text and will never vary.
- **Pinned values**: One value for what a node further up the graph would pass in, such as $subject from an Injector. They are set before the first card runs; a card or stand-in after it that writes the same variable replaces it.
- **Stand-ins**: WP nodes the scenario pretends are wired in, run for real where their card sits in the stack: a Context Loop (every seed runs on each frame; always first), WP Toggles, WP Slider (2D and 3D pads too), a Context Injector (each socket gets the text you type; templates and negatives work), WP Seeds (the stack can take its seed from a row), WP Model Info ($model_family and friends, no model loaded) and plain values. Add stand-in › Import from a workflow copies them from a saved workflow with every setting.
- **Seeds**: Range runs seeds from N upward; Random draws a fresh set each run. Up to 10,000 seeds per run.
- **Output**: The variable treated as the prompt: the last combine's output unless you pick another on the Outputs tab.

**Save** (Ctrl + S) keeps the scenario, and the pin icon keeps it at the top of the rail. From a module or bundle editor, **Send to Test Runner** opens a quick run with just that item, and **In N scenarios** lists the saved scenarios that use it.

A stand-in runs where its card sits, as if its node were wired between two WP Contexts: the cards before it run first, it sees what they wrote, and the cards after it see what it writes. So a Toggles card placed after a fixed value overwrites it, and a module placed after a Toggles card overwrites the toggle. Drag a stand-in to where its node sits on the canvas. Click it to edit it: one copied from a workflow shows a quick edit of its switches, slider and seed values, and Injector sockets, templates and negatives, while every other setting (values per frame, words, pads, groups) comes along as it was. Muting or bypassing other nodes is the canvas's job, so switch a card off instead.

With a Context Loop stand-in, a run covers seeds × frames: the Samples tab gets a **Frame** column (1 is the first frame, like `$iteration`), held picks stay put across a seed's frames, and a seed's trace says which frame it shows. Keep across frames and `$name.prev` work as they do on the canvas.

### Read a run

The stats row gives runs, unique outputs, warnings and engine time. Below it, each tab answers one question:

- **Variables**: Every $variable and how often it took each value, with values that never changed listed once as constants.
- **Outputs**: The output for the first seeds, tinted by which variable wrote each part, with a NEG line for the negative words it carries.
- **Samples**: One row per seed with every variable (and the output's negative, when there is one); filter by seed or value.
- **Warnings**: Runtime warnings grouped by kind, with the seeds that raised them, and any runs that failed.
- **Compare**: What changed since the saved baseline. See below.

Click any seed to open its **trace**: every card in run order with what it wrote, plus the nested `@{…}` picks it made on the way. **Copy seed** puts it on the clipboard for a canvas Context.

### Inspect a module

Click a stack card to open its inspector: how that module is set up next to what the last run did with it.

- **Wildcard**: Each option's share of the weight next to its share of the picks. Options that were never picked are flagged; picks through @{} references elsewhere in the stack count too.
- **Constraint**: Which pick it listens to, which wildcard it re-weights and how far it reaches, and how many times it applied. Zero usually means the target runs before the source.
- **Combine**: The template, the $variables it reads, and the outputs it produced.
- **Derivation**: Its rules as plain if / else lines, and the values its target ended up with.
- **Fixed values**: Every name and value it sets.
- **Bundle**: Its modules in run order (nested bundles indented) and the values each one wrote.

**Edit** in the inspector opens that module in its editor.

### Baselines: catch what an edit changed

On the **Compare** tab of a saved scenario, **Save as baseline** keeps this run's output for each seed (the first 1,000), plus every variable's spread and the warnings. Edit your modules, run again, and the tab lists each seed whose output changed (with the changed words marked), values that appeared or disappeared, shares that moved, and warnings that came or went. A seed whose negative changed is listed too; a baseline saved before negatives existed says *negative not recorded* until you save it again.

**Re-run all** in the rail's Pinned header runs every pinned scenario against its baseline in one go, and each row then reads *matches* or *N changed*. When the result is the new normal, **Use this run as baseline** replaces it.

> [!TIP]
> Compare needs the same seeds on both sides. A Range scenario always has them; for a Random one, **Run the baseline's seeds** reruns exactly the seeds the baseline used.

---

## Library health

*One page that checks your whole library: what is broken, what looks like a mistake, and what is clutter.*

### What it's for

After a few months of imports, AI packs and deletes, a library collects references to wildcards that are gone, constraint rules for options that were renamed, near-duplicates and items nothing uses. The canvas warnings only look at one chain. **Library health**, in the manager sidebar under Library, looks at everything at once. The sidebar entry shows a red count when there are problems and an amber one when there are only warnings, and the Dashboard shows the same counts with the first problem. The page checks again on its own a moment after you change the library; **Check again** runs it now.

![Library health: the three counts at the top, the filter and search, and one fold-out list per check, each row with Open and Ignore.](Images/library-health.png)

*Library health: the three counts at the top, the filter and search, and one fold-out list per check, each row with Open and Ignore.*

### Problems: print wrong or nothing

- **Points at a wildcard that's gone**: A `@{reference}` in an option, combine, fixed value, derivation, saved template or bundle copy names a wildcard no longer in the library. It prints nothing where it sits.
- **Constraint lost its wildcard**: Its source or target wildcard was deleted, so it never applies.
- **Constraint rule for an option or tag that's gone**: A matrix tag or an exception value the wildcard no longer has. That rule never matches.
- **Bundle holds a bundle that's gone**: A nested bundle was deleted, so inserting the outer one skips it.
- **Empty bundle**: Inserting it adds nothing.
- **Wildcard can't pick anything**: No options, only the empty option, or every option at weight 0 with no fallback.
- **Reads a variable nothing sets**: A `$variable` no library item, WP Model Info, WP Context Loop or the open canvas sets. Unless a WP Context Injector sets it, it prints as empty.

### Warnings: probably a mistake

- **No name**: Hard to find in pickers and references.
- **Same name twice**: Two items of one kind with one name. The row links to both.
- **Wildcards with the same options**: Often a pack imported twice.
- **Same option listed twice**: It rolls twice as often. Raise one option's weight instead.
- **Options that never roll**: Weight 0 and not the fallback.
- **Two wildcards write the same variable**: On one chain the later one wins, which is fine when they are alternatives.
- **Bundle copies of deleted items**: The bundle still runs its copies, but they no longer follow the library. Open the bundle to relink them.

### Tidy up: clutter

- **Not used by any bundle, template or reference**: Nothing in the library uses it, and it is not on the open canvas. **Delete all** removes every one shown, after one confirm.
- **Sets a variable nothing in the library reads**: A combine, derivation or fixed value whose variable no saved template, combine, derivation or open Assembler prints.
- **Bundle holds an older copy**: The library item changed since the bundle was saved.
- **Tag used only once**: With a hint when it looks like a typo of another tag (outfit / outfits).
- **Empty category**: Nothing is filed under it. Delete removes the category only.
- **Newer version on Community**: The author published a newer version of a pack you installed. **Update** opens the same dialog as the list pages.
- **Installed from a newer format**: It came from a newer Wildcard Pipeline, so settings this version doesn't know were left out. Update the extension and reinstall it.

### Open your canvas first

A WP Context keeps its own copy of what you insert, so the library can't tell what sits on a canvas. When a ComfyUI tab is open, the page asks it which library items it holds, which variables its Injectors, Loops and Model Info set, and which `$variables` its Assemblers read, and counts those as used. Ids and names only, never values.

> [!TIP]
> With no canvas open, the page says so: items you only use on a canvas show under **Not used**. Open your workflow in another tab and press **Check again**, or Ignore them.

### Fix, ignore, filter

- **Open**: Opens the item's editor (a tag opens the items carrying it). Rows about two items, like duplicates, link to each one.
- **Delete**: Only on rows where it is safe: unused items and empty categories. Copies on a canvas keep working, and a backup from Settings › Library & data can bring an item back.
- **Ignore**: Hides the row for good and leaves it out of the counts. **Show ignored** brings ignored rows back so you can Unignore them. If the same item turns up for a different reason, it shows again.
- **Filter and search**: All, Problems, Warnings or Tidy up, and a search over item names, details and values.

### Variety check

Under the findings, every bundle has **Check variety**. It runs the bundle 200 times with random seeds through the real engine and shows how many of the results were different, which variables never changed although their wildcard has more options, which options never came up, and the run's warnings. **Open in Test Runner** takes the same bundle to the [Test Runner](#test-runner) for a closer look.

---

## Glossary

*The words you'll see in these docs, one line each.*

### Terms

- **Module**: One piece you build in the manager, such as a wildcard or a fixed value. It lives in your library and you can add it to any WP Context.
- **Library**: Everything you've saved in the manager: modules, bundles and templates.
- **$variable**: A named value, such as $subject. Modules write variables; your template reads them.
- **Wildcard**: A list of options. Each run picks one and writes it to a $variable.
- **Weight**: How likely an option is next to the others. Weight 2 comes up twice as often as weight 1; 0 switches it off.
- **Null option**: A wildcard option that prints nothing, for "sometimes leave this out".
- **Fallback**: The option a wildcard uses when nothing else is left to pick, for example after a constraint ruled everything out.
- **Sub-category (tag)**: A label on a wildcard option, such as "warm". Filters and constraints work with tags.
- **Tag group**: Tags sorted under a name, such as species or temperature. A group is either classify (the tags describe the option) or accepts (see below).
- **Accepts group**: A tag group whose tags are choices the option offers, such as shoes that go with an outfit. One is rolled with each pick, and $outfit.SHOES prints it.
- **Library tag**: A label on a whole module, bundle or template, used only to organise your library. It never changes a pick.
- **Fixed Values**: A module that sets variables to text you type. Nothing is rolled.
- **Combine**: A module that builds a new variable from text and other variables, such as "$style portrait of $subject".
- **Derivation**: A module with if/then rules: when a variable says one thing, set another variable.
- **Constraint**: A module that changes a later wildcard's odds based on an earlier pick, such as "ocean makes stormy likelier".
- **Bundle**: Several modules saved together, so you can add them to a WP Context in one go.
- **Template**: Your prompt with $variables in it, such as "a $style portrait of $subject". The WP Prompt Assembler fills it in.
- **Reference (@{…})**: A fresh pick from another wildcard, written inside an option. Type @ to insert one.
- **Chip**: The small pill a text field shows for a $variable or an @{…} reference. A red one points at something missing.
- **Inline choice ({a|b})**: A quick random choice written straight into an option, fixed value or combine. Picks one of the parts each run. The Assembler prints it as typed.
- **Seed**: The number behind every random pick. Same seed and same modules give the same result.
- **WP Context**: The node that holds your modules, rolls them on every Generate and passes the variables on.
- **Chaining**: Wiring one WP Context into another. The second starts with the first one's variables and can add to or replace them.
- **Hide from prompt**: A variable that prints nothing, while other modules can still use it. The globe button on a row.
- **Lock pick**: Keeps the same pick on every Generate until you unlock it.
- **Hold across run**: The same pick on every frame of one loop run, and a new one next Generate.
- **Negative**: Words that go to the negative prompt when a variable is printed. Options, fixed values, combines and derivations can carry them.
- **Loop**: The WP Context Loop node: runs your pipeline several times in one Generate, one frame each.
