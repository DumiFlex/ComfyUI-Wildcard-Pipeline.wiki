# Pack builder

*Describe a pack; the assistant plans, builds, tests and installs it as one bundle.*

## What you get

**Pack builder** in the sidebar (shown once the assistant is on) makes a complete pack from one description: wildcards, fixed values, rules, combines, constraints and a prompt template, filed into one bundle with a sub-bundle per section. A pack holds up to 60 items.

## The five steps

1. **Describe** what the pack makes and the rules between its parts ("elves never use guns, mages get robes"). Add up to 4 reference images if your model sees them, and refer to them by number ("the skirt in image 2").
2. **Settings.** **Next: pack settings** shows the options below. They're kept in this browser, so next time **Plan it** is the only click. Above them, **Recommended for this pack** lists the settings your description points to (and any the chat suggested), each with its reason, and **Use recommended** takes them all.
3. **Plan.** The assistant lists every item it will build, grouped by section, and asks what it can't guess. Answer, edit items, or ask for changes until the plan looks right.
4. **Build & check.** Each item is built, then the pack runs 200 seeds on the real engine. Items with problems are rebuilt, up to twice.
5. **Install** adds everything, tagged with the pack's name, and tells you how to wire it: the bundle in a WP Context, the template in a WP Prompt Assembler, an Injector row per input. **Undo** removes all of it.

> [!TIP]
> Building takes one request per item, so a local model needs a few minutes. When the server answers several requests side by side (Basalt, llama.cpp or LM Studio with parallel slots, a cloud model), items that don't depend on each other are written at the same time; see Requests at once in [AI Setup](AI-Setup). Use a builder model. If an item fails, you can retry it, rebuild it or leave it out.

## Pack settings

- **Planner**: Pack graph (the default): the model plans the picks and how they relate, and the code writes every rule and the template from that. Items one by one: the older planner, where the model writes each rule itself.
- **Plan drafts**: One (the default) drafts the plan once; on our tests it planned the cleanest packs, since the code checks and repairs the plan. When needed drafts once more only when the code sees a problem in the first, keeping the better one. Best of three drafts the first plan three times and keeps the one that fits your request best; about three times as long.
- **Thinking**: how much the model thinks before each plan, item and review of this pack. Off on local models (the default) answers without thinking on a local server and uses Settings › AI assistant › Thinking on Claude or OpenAI: on our tests a local 35B planned as cleanly with thinking off and about three times faster. Same as the chat uses Settings › AI assistant › Thinking everywhere; any other choice replaces it for the pack only, and the list shows the levels your model takes. Off or Medium suits most local models: a high level can spend an answer's whole room thinking. Plans think even on Auto, with room set aside for it (a plan is where thinking pays); a plan that spends its whole room thinking is asked again without. Claude plans with its thinking on and the answer held to the plan's shape.
- **Your library**: New, in its style (the default), Reuse what fits (your existing wildcards and fixed values, marked yours), or Everything new.
- **Negatives**: Standing + per option, Template only, or None.
- **Structure**: Sub-bundle per section, or One bundle.
- **Written as**: Tags, Natural phrases, or let the planner decide.
- **Rating**: Safe or NSFW, or let the planner decide.
- **Options per wildcard**: How many options each wildcard gets: 12 by default. Empty is Auto, which sizes each one.
- **Your canvas**: Standalone (the default): the pack sets everything it reads, so it works in any workflow; toggles, sliders and Injector rows on your open canvas are not counted. Use my canvas: the variables your open canvas sets at run time (WP Toggles, WP Slider, Injector rows, the Loop, Model Info) count as set, so the pack reads them instead of rolling its own. The pack bundle then lists them as its needs, and once it sits in a WP Context its header shows an amber "needs $rain" badge for each one nothing above that Context sets.
- **Model**: Any model, or Per model family: quality and negative tags per model (Pony score tags, Illustrious / NoobAI tags), chosen from $model_variant set by WP Model Info.

These are preferences for any pack. What the pack is about (its subject, LoRAs, a story) comes from your description.

**Recommended for this pack** reads your description: the image models it names set **Written as** (Pony, Illustrious, NoobAI, Animagine and SD 1.5 read tags; Flux, Krea 2, SD3, Chroma, Qwen-Image, HiDream, Z-Image, Wan, LTX, MiniMax H3 and SDXL read phrases), **Model** (two or more models means Per model family) and **Negatives** (None when every named model ignores the negative prompt, as Flux does). "sfw" or an explicit word sets **Rating**, "my wildcards" sets **Your library** to Reuse, "a small pack" or "one bundle" sets **Structure**, and "8 options each" sets **Options per wildcard**. **Planner** and **Plan drafts** are recommended for the assistant's model. Nothing changes until you press **Use recommended**; when your settings already fit, it says so.

## Working on the plan

- **Questions.** Answer by clicking, type your own under **Other**, or press **Decide for me** (**Decide the rest** for all open ones). Then **Send answers**. Your answers show under **You decided** and the model's guesses under **The assistant assumed**; click either to change it.
- **List or Map.** **Map** draws the items as boxes and the rules between them as lines that say what each rule does, such as *elven never gun*. Click a box or a line to edit that item under the map. Items no rule touches are listed below as **On their own**. **One prompt in outline** shows the kinds one image could combine under those rules; **Another** picks again.
- **What the pack must meet.** Under your request, the assistant lists what you asked for as a checklist: the subject, each part that varies, each rule ("elves never carry guns"), each share ("a hat 30% of the time") and the style. The planner must meet every line, each item reads them, and the test run checks them: a rule line needs a rule between the parts it names, a part line a slot or words in the sample prompts. One that isn't met shows as a problem that comes from the plan. Click a line to change it, × takes it out, **Add** adds one; the next **Update plan** sends the changed list.
- **Edit an item.** Click it to change it by hand, ask the AI to change just that item, or remove it. **Add an item**, **Add a slot** or **Add a relation** adds your own. What you edit by hand is marked "yours" and kept through every update.
- **Change the plan.** Type what to change and press **Update plan**. Each item then says whether it's new or what changed. **Plan 2 of 3** flips between versions, and nothing is overwritten.
- **Runs as** under the title: **Single images**, **Story over a Loop** (a WP Context Loop plays a story beat per frame from `$iteration`, with the character and outfit held) or **Sweep sheet** (2 or 3 short wildcards as Loop sweep axes). The planner reads it from your description, and you can change it.
- **Inputs.** A subject you give it ("my OC") or a LoRA you name becomes an input you wire from a WP Context Injector. A character LoRA gets a rule that swaps it in for the rolled character when set.
- **How it fits together** under the title is the planner's own account of which pick decides which, and why each rule is there.
- **Edit a slot by hand.** Each axis has an **×** to remove it and an **Auto / Accepts / Classify** picker for how the code reads it: **Accepts** rolls one value per pick (what an only, agree, accepts, derive or append rule needs), **Classify** lets an option be several values at once. A warning shows when Classify clashes with a rule that reads one value of the axis. Once you change a slot, a note at its top says so, and **Put back as planned** there puts the slot back as the model planned it.
- **Web search.** If it's set up, the planner may ask to search first (a franchise's characters, an era's clothing). **Search and update the plan** shows what was found; then **Use what fits**, **Use N ticked** or **None of these**. **Skip the search** doesn't search.

## Plan review and fixes

The plan is checked as you edit it: a variable nothing sets, a rule on a tag that doesn't exist, two constraints that loop, a story without beats, a LoRA input nothing reads. Each finding has **Apply** (when there's a ready fix) and **Dismiss**. Tick findings and press **Fix with AI**, or **Fix all with AI**. **Review with AI** asks the model for a second opinion on the design; what it finds are suggestions, never problems that hold the plan back.

Before you see a plan, the code checks it the same way, plus your checklist and any rule that names a part the plan doesn't have. What fails goes back to the planner as edits to make, up to two rounds, and the plan you get says "Fixed what the plan check found" under How this plan was made. A round that changes nothing ends it. When the code itself changes a plan (a rule it adds, a slot it folds or drops), the planner is told on the next round, so it doesn't undo it.

After the build, every problem says who can fix it. A problem with the item's own options (two items saying the same words, a missing tag) has **Fix with AI**, which rebuilds the item with the problem as a note and keeps every option the problem doesn't touch, word for word. A problem that comes from the plan (a rule that leaves an item with nothing, a pick the prompt never reads, an item the code wrote from the plan, a checklist line not met) has **Fix in the plan**: it goes back to the planner with the problem, which answers with edits to the plan as it is (take out or change a slot, add or remove a rule, change the template) instead of writing a new plan, so the rest stays as it was; you build again from there. A problem the builder itself made is marked **Builder's own** and has no fix button; it is in the AI debug log. Every problem also has **Explain** and **Dismiss**. The test run also shows each variable's most common values, options that never came up, and a few sample prompts. A story pack plays every frame of its Loop. A problem marked **still** after a fix says why under it. **Fix all with AI** under the test run rebuilds every item with a problem of its own at once (wildcards first, then the rules on them) and tests again; **Fix in the plan** beside it sends every plan problem to the plan at once.

Every item the builder writes also reads your request and the checklist, not just its own line of the plan.

The quick checks under the plan only look at names: an empty list means every rule names slots and values the plan has, not that the rules do what you meant. The test run is what checks them on real prompts.

## More ways to start

- **Start from a prompt you like.** Paste a prompt and the planner splits it into parts, one wildcard each, to make more like it.
- **Extend with AI** in a bundle's editor opens the Pack builder on that bundle: describe what to add ("a weather wildcard the outfits follow"). New items are installed where they belong, and Undo puts the bundle back. **Add to the bundle** waits until at least one new item (not just the template) has built.
- **Make a version** in a bundle's editor rewords all of it for another model, season or style, as a copy. See [Organize and import](AI-Organize-and-Import).
- **Make sub-bundles** in a bundle's editor groups its children by a name you type, pick or let **Suggest with AI** choose. The AI only groups children that sit next to each other, so the run order stays the same.
- **Open in Pack builder** on a chat card fills the Describe step with the pack the chat suggested, and any settings it suggested show as recommended. It doesn't start planning, so you can add reference images and check the settings first.

The planner first reads your library's style (tags or sentences, your tags, variables and standing negatives) so the pack matches what you have.

## Leaving the page while it works

A plan, a build, a review or a fix keeps going when you open another page. Come back and the Pack builder is where you left it, on the same step with its working line and **Stop**, even while the first plan is still being asked from the Settings step.

When a job ends with the page closed, a note in the corner says how it went ("Pack plan ready", "Pack built: 9 built, 1 to look at", or what went wrong), and **Open** brings you back. In a background tab a dot goes in front of the tab's title, and with **Notify when AI work finishes** on (**Settings › AI assistant › Chat**) the browser shows a notification too. A job you stopped says nothing.

## Good to know

**How the pack graph planner works.** With **Pack graph**, the model writes a small graph instead of the items: a **slot** per choice the image makes (one wildcard each, with how many options, whether it prints or only feeds rules, "pick 2", hold, a share of "none"), each slot's **axes** (the ways its options differ, like Season: winter, summer), the **relations** between slots (never gets, only gets, favours, rarely gets, agrees with on an axis, accepts, sets a variable, adds to a variable, draws from) and the **template order**. The code then writes every constraint, derivation and the template from the graph, so a rule can only name a slot and value that exist.

- A relation naming something the graph doesn't have is dropped and listed as "Left out a rule"; the model is asked once to write it again. **Fix with AI** on the note asks for just that rule.
- Each relation names the words it's about ("sandals" for "no sandals in winter"), so the target wildcard gets options with those words and the test run checks the prompts for them.
- What the run and settings need is wired by the code, not asked of the model: the story beat derivation from `$iteration`, sweep axes, holds, and the per-model quality rule. **How this plan was made** on the plan lists what it did, grouped by what each change was for ("Matched to your request", "Image model", "Your settings"). Those rules can't be changed with AI; change the run or the setting instead.
- Settings land on the plan without an AI call: Options per wildcard caps every slot, Style and Rating replace the planner's, One bundle folds the sections. **Runs as** stays as you set it.
- The code asks its own questions when the graph has an open fork, marked "applied by the code": **Story or single** and **Sweep axes**. Their answers apply at once.
- "Change with AI" on an item changes just that slot, value, rule or the template. An image added after the plan is read on its own. **Fix all with AI** sends each finding about one item as a change to that item.
- For a model that reads natural language (Flux, Krea 2, Z-Image, Qwen-Image, Wan, LTX, MiniMax H3) the planner writes the prompt as sentences with the picks in them, and each wildcard's options are written to fit their sentence. A pick the sentences forget is added. MiniMax H3 gets its three labelled fields, shot times and speech tags from the code. Name the model in your request, and open the template on the plan to change the sentences, the sounds or the music by hand.
- In a video pack something always happens. If the plan has no action and its sentences only say how things look, the code adds an **Action** slot ("Added Action" in the plan's notes). Take it out and it stays out.
- The template reads every printed slot, fixed value and derived variable. Defect tags written in its lead (ugly, bad anatomy) move to the negative, and "1girl, solo" is taken out when the request names no person.
- Things your request names that the plan says nowhere ("sandals", "parka") become a finding, sent back to the planner once; if there's still no place, a note to add by hand.
- An option tagged with two axis values (a mountain that is cold and temperate) rolls one of them each run, so two rules never empty the pool together. The test run names rules that left a slot empty in three runs out of ten or more.
- A rule writing a bare number ("1.5" for "long styles more common") is a weight on the tagged options, not text. A Quality slot becomes fixed values; a Negative slot becomes the template's negative. The per-model quality rule gets an "otherwise" with the pack's own quality words, so `$quality` is set even without WP Model Info, and only has rows for the model families the pack runs on.
- An "adds to" rule joins its words with a comma ("scarf, mittens"), never glued onto the last word.
- A slot nothing reads is shown in the prompt, and the template never prints loop or model variables (`$iteration`, `$model_family`); those only feed rules. Rating tags follow the pack's rating and style (no Pony `rating_*` tags on a pack that isn't just for Pony), and negatives drop words that are the pack's own options or repeat.
- A library wildcard is reused only when it fits what the slot is about, and the planner sees only library items that match the request unless you ask for the whole library. A couple pack asks who the two people are.
- "Drop the hoods" in Change with AI keeps hoods out of that slot's options, and a change can't add a rule against what it asked for ("more scarves" never adds a rule that keeps scarves out).

**How building and checking work.** - Each item is built in its own request, wildcards first so rules can use their tags. Every item's id is reserved in the plan, so references point at items before they're built. On a graph plan only wildcards ask the model; everything else is written by the code.
- Each option must carry one of its slot's axis values. When a value a rule needs is missing, the model is asked only to add options with it.
- Before each test, words the prompt says twice are removed from the later item, but only when every test run reads the same without them.
- The test run checks every relation on real runs ("never gets" that still happened, a rule that never fired) and says how many held. It also reads the prompt text, so a rule that held on the picks but whose banned words still show up (through another item) is broken, with what the prompt showed. A constraint with no rules, or a rule that prints a second pick of a one-pick slot, is a problem too. An item with a problem (a rule that never applies, a variable nothing sets, a prompt showing what a rule keeps out, like snow in a desert) is rebuilt with the problem as a note, up to twice.
- An item or review cut off at the output limit is asked once more for a shorter answer. A plan or item that was all thinking (Thinking on a high level) is asked once more with thinking off.
- An item that takes longer than 4 minutes is stopped; **Skip this item** moves on. If the template fails twice, a plain one that reads every pick is written for you.
- Findings are known by what they're about, not their wording, so a dismissal holds. One the AI hands back unchanged twice is marked as something it couldn't change and isn't sent again unless you tick it. After Fix all, Review with AI adds at most two new findings.
- Images go with the first plan, and again only when you add or remove one, mention them, or tick **Show the images again**; each costs about 1,000 tokens a request. What the planner took from them is listed under **From your images**.
- A meter under the request shows how much context the last plan request took; every update sends the whole conversation again. A thinking model that spends its whole output reasoning is asked once more with thinking off, and the plan, item and Draft with AI calls stay that way for that model.
- While a plan is made or updated, or one part is changed with AI, a panel under the working line lists each step as it happens ("Writing the plan", "Another draft to compare (2 of 3)", "Checking the plan") and shows the model's reasoning as it arrives. It follows the chat's **Show thinking** and **Type out replies** settings.
- Once it lands, **How this plan was made** on the plan keeps the steps with their times, each model call (what it was for, seconds, tokens, whether it ran out of room) with its reasoning folded, the drafts and their scores when it wrote more than one, and the code's changes. Each item still has a folded **Thinking**, so you can see whether the model misread the request.
- A variable a WP Slider, Toggles, Context Injector, Loop or Model Info sets at run time is never planned as a wildcard or asked for as an input; it is left out with a note.
- Pack builder suggestions use your tag list when its autocomplete is on; tags your list doesn't have get a note, never an error. Your LoRA files reach the planner only when the request mentions LoRAs or names one of them.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
