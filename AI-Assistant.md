# AI assistant

Optional, and **off by default**. The assistant uses a model you supply: one running on your own PC (Ollama, LM Studio, llama.cpp or any OpenAI-compatible server) or the Claude or OpenAI API with your own key. Wildcard Pipeline ships no model and sends nothing anywhere until you turn it on.

It writes and edits every kind of module (wildcard options with tags, tag groups, negatives, an empty option and a fallback; fixed values; combines; derivation and constraint rules; prompt templates and bundles), runs what it made on the real engine to check it, explains a Test Runner run, organizes your library and builds whole packs from a description. Every request includes the item's name, description and tags, so a good description points the model in the right direction.

## Set it up

Open the manager, then **Settings → AI assistant**.

| Setting | What it does |
|---|---|
| **Enable** | Turns the assistant on. While it is off, the editors' **AI** button is hidden and the model routes refuse every call. |
| **Provider** | Ollama, LM Studio, llama.cpp, Claude, OpenAI, or Custom for any other OpenAI-compatible server. Each provider remembers its own address, model and key, so you can switch back and forth without typing them again. |
| **Server address** | Filled in for each provider; change it if your server runs on another port or machine. |
| **API key** | Only for Claude, OpenAI or a server that asks for one. Stored on ComfyUI's side (`ai.json` in the user directory) and never shown again. `WP_AI_API_KEY`, `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` in the environment work too. |
| **Model** | Picked from the list your server reports, or typed in. |
| **Unload after** | For local servers: idle seconds before the model leaves the GPU so ComfyUI gets its memory back. 0 unloads right away. |
| **Model size** | How much the assistant asks of the model. Small models (under 20B) get shorter instructions, smaller tool results and steadier settings; large ones and hosted models get everything. Automatic reads the size from the model's name. |
| **Most context to use** | For Ollama: the assistant asks for as much context as each request needs, up to this many tokens (16384 by default). Ollama's own default is far smaller and silently cuts the instructions off. Lower it if the model no longer fits on your GPU. A new chat also checks how much context the model really has (LM Studio and llama.cpp report it) and, when the full instructions and every tool wouldn't leave room to answer, starts leaner: fewer tools up front (the rest stay one call away) and a shorter library summary. If the server still says the request is too long, the chat tries once more with less and otherwise tells you how much context to load the model with. |
| **Test connection** | Lists the models, then asks the chosen one for a tiny JSON answer, and reports whether it worked and how long it took. For LM Studio and llama.cpp it also warns when the model was loaded with under 8192 tokens of context. |

## Add options to a wildcard

In a wildcard's editor, press **AI** above the options and stay on the **Add** tab. Say what you want (for example *more outfits for a rainy city at night*) and how many, then **Draft** (Ctrl + Enter). The model sees the wildcard's name, options and tags, so it writes in the same style and reuses your tags.

You review the list first: untick what you don't want and press **Add**, and the rest go in like pasted options, with new tags marked. **Draft again** asks for another set and **Stop** cancels a slow one. Nothing is saved until you press **Save**.

Options can hold the same syntax you'd type: `{red|blue}` picks one each run, and `@{Colors:warm}` draws from another wildcard (only its options tagged warm). The model names the wildcard; the assistant finds it in your library and writes the reference, so ask for *a scarf in a warm colour from my Colors wildcard* and it points there.

Options that repeat an existing one, read a `$variable` (options can't), point at a wildcard you don't have or a tag it doesn't have, or point back at the wildcard itself are left out and listed under the result, so a draft can never add a broken reference.

## Edit the options you have

The other tabs change options that are already there, on every option or just the ones you selected (tick them in **Bulk edit** first). The model answers with a before/after list, one tick box per change.

| Tab | What it does |
|---|---|
| **Remove** | Finds options matching what you describe ("drop anything modern") and says why. Options other modules point at stay; delete those by hand. |
| **Rewrite** | Changes the wording: tags to sentences, a different style, shorter, typos fixed. A rewrite that would make two options the same is left out. |
| **Retag** | Sets each option's tags ("tag each by the seasons it suits"). The new list replaces the old one; new tags are created when you apply. |
| **Weights** | Makes options rarer or more common. 1 is normal, 0.5 half as likely, 2 twice, 0 never. |

Untick what you don't want and press **Apply** (or **Remove**). The changes land in the editor like your own edits, and nothing is saved until you press **Save**. Up to 300 options go in one request; select some first for a longer list.

## Write rules from a description

The derivation and constraint editors have an **AI** button too. Describe what the rules should do and the model writes them. Each rule shows in plain words with a tick box; nothing changes until you press **Add** or **Apply**, and nothing is saved until you press **Save**.

| Editor | How it works |
|---|---|
| **Derivation** | For example *when $class is mage, set $title to Archmage and add robes to $outfit*. The model sees every variable your library sets and the options of its wildcards, so it uses their real names. A rule that reads a variable nothing sets, or tests for an option the wildcard doesn't have, comes with a warning. Option names are fixed to their exact spelling, since the test is case-sensitive. New rules go to the end of the list. |
| **Constraint** | Pick the source and target wildcards, then press **AI** on the Rule matrix. For example *mages never carry swords, warriors rarely get staves*. Rules between two tags go in the matrix, rules between two options become exceptions, and a tag paired with one option becomes an exception per option. A rule for a pair that already has one is marked **replaces** and takes its place. Switch to **Preview** to see each option's chances with the ticked rules, with arrows on what they change. |

Rules need a model that follows instructions well; if the answer comes back unusable, switch to one of the builder models below.

## Fixed values, combines and templates

The fixed values, combine and template editors have an **AI** button as well. Describe what you want and the model writes it with the variables your library sets.

| Editor | What it writes |
|---|---|
| **Fixed values** | A style preset or quality tags, each with the negative words it should add (an anime preset adds *3d render* to the negative). A value with a name you already have is rewritten in place; the rest are added. Values can use `{a\|b}` picks but not `$variables`. |
| **Combine** | Joins variables into one phrase in the order the model reads best, and can add a negative. Set the output variable first. |
| **Template** | The Assembler prompt from your variables, plus a standing negative with `$negatives` where the negatives of the variables it used go. Choices belong in wildcards, so it never writes `{a\|b}` here (the Assembler has no seed and would print it as is). |

You see the result first, with a warning for any variable nothing in the library sets. **Use** puts it in the editor; nothing is saved until you press **Save**.

## Describe and tag

Every editor's **Identity** card has a **Describe** button. The model reads what the item holds (a wildcard's options, a derivation's rules, a bundle's modules, a template's text) and writes a short description of what it is for, plus tags to find it by. It reuses tags your library already has; new ones are dashed. A note in the box steers it (optional). Untick what you don't want and press **Apply**: the description is replaced, the tags are added, and nothing is saved until you press **Save**.

## Organize the library

Select modules or bundles in any library list (up to 60), then press **Organize with AI** in the selection bar. The model reads each item (its name, description, what it holds and its current category, tags and rating) together with your library's categories and tags, and suggests:

- a **category**, reusing yours where one fits (a new one is dashed and created when you apply; bundles have no category),
- **tags** to add or remove, reusing tags the library already has,
- a **content rating** change, Safe or NSFW, when the content calls for it.

Only items that would change are listed, each with a short reason. Every change is a chip: click one to leave it out, or untick an item to skip it. A note in the box steers it (optional, e.g. "one category per subject"). **Apply** saves right away, and the toast that follows has **Undo**.

## Chat with the assistant

The **AI** button in the top bar (shown once the assistant is on) opens a chat on the right. Ask about your library ("which wildcards set $outfit?", "what's missing for a fantasy pack?"), ask how something works, or ask for a change. The assistant searches and reads your items and the built-in docs itself, and the lines above each reply say what it looked at.

It sees the page you're on. In an editor it reads the item as it is in the editor, unsaved changes included, so "this wildcard" means what you see. In a list it knows the filters and which rows you selected, in the Test Runner the last run's results and warnings, and in the Pack builder the plan.

Every change comes back as a card, and nothing happens until you press **Apply** on it. It can:

- create a wildcard (with tag groups, negatives, an empty option, a fallback and references to other wildcards), or a vocabulary wildcard other options draw from,
- add options to a wildcard, or remove, rewrite, retag and re-weight the ones it has, set their negatives, pick the fallback, change how often the empty option comes up and group tags,
- create or change fixed values, a combine or a prompt template,
- create a derivation, add rules, or replace and remove rules by number,
- create a constraint between two wildcards, or change its rules and its reach,
- create a bundle in the right running order with per-use settings (pick 2-3, a tag filter, never empty, hold for a whole Loop run, internal), or add, remove and change its items,
- change an item's description, tags, category or rating,
- open an item's editor, a docs page or a manager page such as a Settings section.

It can also **run a stack on the engine** before it answers: modules and bundles from your library, with pinned values and a template for sample prompts. It reads each variable's most common values, options that never came up and warnings, and with its own proposals swapped in it reports what moves ("wool coat 40% → 0%"). Ask it to check a change and it tries it first. Running changes nothing in your library.

A change to the item open in your editor goes into the editor, and you keep it with **Save** there as usual. If you edit the item yourself after asking, the card says it's out of date; ask again. Other changes save to the library when you apply them. Options a constraint points at are never removed this way.

The assistant plans before it acts and checks its work: when it proposes changes to modules it runs the stack with them before it answers. It can propose items that depend on each other in one answer (a wildcard and a constraint on it); the later card waits until the first is applied. An answer that comes back garbled is asked for again once, with the problem named.

Each card lists what it changes and warns about anything it left out. **Undo** on an applied card puts back what it replaced, or deletes what it created. **Dismiss** tells the assistant you said no. When two cards change the same item, the second builds on the first, so apply them in order. The chat stays when you close the drawer; **New chat** starts over.

Chat works best with a model that follows instructions well; use one of the builder models below.

## Tidy up an imported wildcard pack

Packs converted from Dynamic Prompts, Prompt Post-Processor or Impact files arrive as flat lists. After an import in **Import / Export → Wildcard packs**, a bar offers **Tag and connect with AI**: the chat opens with the imported wildcards and asks the assistant to tag their options, group the tags, link the lists with constraints (with a fallback where a rule could leave a list empty), gather them into a bundle and run a test. Every change comes back as a card to apply or skip; the option text stays as it was.

## Ask about a test run

After a run in the **Test Runner**, a bar above the results asks the assistant about it: **Explain this run**, **Fix the warnings** (when there are any) or **Why do I never get…** with an option you expected to see. The chat gets the scenario's stack, pins and results, runs it again itself to check its answer, and offers any fix as cards you apply.

## Ask about the docs

The assistant answers questions about Wildcard Pipeline from the built-in docs and says which page it used, with a button to open it. On any docs page in the manager, **Ask the assistant** at the top of the page list opens the chat ready to explain the page in simpler words. Select a part of the page first to ask about just that part. If the docs don't cover something, it says so instead of guessing.

## Build a whole pack

**Pack builder** in the sidebar (shown once the assistant is on) makes a complete pack from one description: wildcards, fixed values, derivation rules, combines, constraints between wildcards and a prompt template, filed into one bundle (with a sub-bundle per section, so each part can be reused on its own). It can also make vocabulary wildcards that other options draw from (`@{Colors:warm}`), give an item per-use settings in the bundle ("pick 2-3", "hold"), and plan inputs: values the pack reads but you set, like the subject, through a WP Context Injector row. A pack holds up to 60 items.

1. **Describe** what the pack makes and the rules between its parts ("elves never use guns, mages get robes"). **Settings and images** holds the pack settings and reference images (drop, paste or pick up to 4; needs a model that sees images):
   - **Your library**: Reuse what fits (wildcards and fixed values you already have, marked **yours**), New, in its style, or Everything new.
   - **Negatives**: Standing + per option (a standing negative in the template and negatives on options that need them), Template only, or None.
   - **Structure**: Sub-bundle per section, or One bundle.
   - **Written as**: Tags or Natural phrases, or let the planner decide.
   - **Rating**: Safe or NSFW, or let the planner decide.
   - **Options per wildcard**: how many options each wildcard gets; Auto lets the planner size each one.
2. **Plan.** The assistant lists every item it will build, grouped by section, and asks what it can't guess. Some questions take several answers; every question has an **Other** box for your own answer and **Decide for me**; **Decide the rest** leaves the open ones to the model. **Send answers** updates the plan. Answered questions show as chips under **You decided** and are never asked again (click one to change it), and the model's guesses are listed under **The assistant assumed**, each one changeable. Click an item to edit it by hand (name, variable, section, tags, what it holds, per-use settings), ask the AI to change just that item, remove it, or **Add an item** (described for the AI, or blank). Your edits are kept when the plan updates. When web search is set up, the planner may ask to search (a franchise's characters, an era's clothing): **Allow and update the plan** runs the searches and revises the plan, **Skip** doesn't.
3. **Plan review.** The plan is checked as you edit it for what would break: a template or rule that reads a variable nothing sets, a constraint keyed on a tag neither wildcard lists, constraints that loop, wildcards that ignore the pack's anchor, picks nothing links. Each finding has **Apply** and **Dismiss**; tick some and press **Fix with AI**, or **Fix all with AI**. **Review with AI** asks the model for a second opinion.
4. **Build & check.** Each item is written in its own request, wildcards first so rules can use their tags; every item has its id reserved in the plan, so references, nested wildcards and linked constraints point at items before they are built. An item that takes longer than 4 minutes is stopped and marked; **Skip this item** moves on right away, and the row's buttons retry it, rebuild it with a note, or leave it out. Then the pack runs 200 seeds on the real engine. An item with a problem (a rule that never applies, a variable nothing sets) is rebuilt with the problem as a note, up to twice. The run also flags options that never came up or take most of the picks. The test run shows each variable's most common values and a few sample prompts.
5. **Install** adds the modules, the template and a bundle that runs them in the right order (with a sub-bundle per section), all tagged with the pack's name so they show up together under Tags, and says how to wire it on the canvas (the bundle in a WP Context, the template in a WP Prompt Assembler, an Injector row per input). **Undo** removes all of it.

The planner reads your library's conventions first (tags or sentences, the tags and tag groups you use, the variables your stacks set, the standing negatives in your templates) so the pack matches what you have. Open **Start from a prompt you like** and paste a prompt to build a pack that makes more like it.

Building a pack takes one request per item, so a local model needs a few minutes. Use a builder model; a small one may leave an item unbuilt, which you can retry, rebuild or leave out.

## Extend a bundle and make sub-bundles

A bundle works with the modules in it, so its editor has two AI tools of its own (save the bundle first):

- **Extend with AI** opens the Pack builder on the bundle: describe what to add ("a weather wildcard the outfits follow"). Its modules are listed as **in bundle** and its variables count as set, so new items read them; its sub-bundles are the plan's sections. Install adds the new modules where they belong (a new constraint goes right before the wildcard it limits) and updates the bundle and its sub-bundles; **Undo** puts the bundle back as it was.
- **Make sub-bundles** gives children a sub-bundle name (typed, picked, or **Suggest with AI**, optionally with how to group them). Children with the same name become one sub-bundle, placed where the first of them was. The AI only groups children that sit next to each other, so the bundle runs in the same order; a hand-made group with a gap is flagged. Save the bundle to keep the change. A bundle inside another can't hold sub-bundles (two levels at most).

## Reference images and web search in Draft with AI

Every **Draft with AI** panel (wildcard Add and edit tabs, derivation and constraint rules, fixed values, combines and templates) takes reference images when the model can see them: paste them into the request box, drop them on the image strip under it, or click it to pick (up to 4). They go with each request of that panel until you remove them. The strip is hidden for a model that can't see images.

When web search is set up (**Settings › AI assistant › Web search**), the wildcard and text panels may ask to search the web for facts the model doesn't know well. The answer shows anyway, with a line naming the searches: **Search and refine** runs them and revises the answer, **No thanks** hides them. Nothing is searched until you press it.

## Refine an answer

You don't have to start over when an answer is close but not right. Once it shows, the request box takes a follow-up: type what to change ("darker", "shorter names", "keep the first three, drop the rest") and press **Refine**. The model gets your earlier requests and its own answers, plus which items you unticked, and sends back a revised answer in full. Your requests so far are listed above the box.

- **Try again** asks the same thing again for another take.
- Every answer is kept: the arrows next to **Answer 2 of 3** flip back to an earlier one, and a refine from there continues from that answer.
- **Start over** drops the conversation and puts your first request back in the box to edit.
- Adding or applying ends the conversation; the next request starts fresh and sees what you added.

A follow-up works on the same rows, rules and options the first request saw, even if you edit the list meanwhile.

## Which model

Hosted models (Claude, OpenAI) follow instructions best but may refuse explicit content. For NSFW packs, run an uncensored model yourself. Not refusing isn't enough, though: a model also has to know the words, so the suggestions come in two groups. Pull one with `ollama pull <name>`, or download it from Hugging Face for LM Studio or llama.cpp. With a 24 GB GPU, one of the 24 GB builders is enough on its own; below 16 GB, Gemma 4 12B heretic is the best single model. "Heretic" and "abliterated" builds are the original model with its refusals removed; heretic ones keep more of the original. None of these is proven to know Danbooru tags, so check a draft before you rely on it.

**Best for writing.** Fine-tuned on creative writing, NSFW included, so they know the words and use them. Pick one of these for drafting and rewriting options.

| Model | GPU | Good for | Get it |
|---|---|---|---|
| `hf.co/TheDrummer/Rocinante-X-12B-v1-GGUF:Q4_K_M` | 10 GB | Explicit option lists on a mid-range GPU (Mistral Nemo 12B); drafting only | [Hugging Face](https://huggingface.co/TheDrummer/Rocinante-X-12B-v1-GGUF) |
| `HammerAI/cydonia-v4.3:24b-q4_K_M` | 16 GB | Richer explicit writing that still follows instructions well (Mistral Small 24B) | [Ollama](https://ollama.com/HammerAI/cydonia-v4.3) · [Hugging Face](https://huggingface.co/TheDrummer/Cydonia-24B-v4.3) |
| `hf.co/bartowski/TheDrummer_Artemis-31B-v1.2-GGUF:Q4_K_M` | 24 GB | The strongest writer here, and tool calls still work (Gemma 4 31B) | [Hugging Face](https://huggingface.co/TheDrummer/Artemis-31B-v1.2) |

**Best for organizing and building packs.** Uncensored (they won't refuse) and strong at following instructions and returning structured answers. The 24 GB ones also write well enough to be your only model.

| Model | GPU | Good for | Get it |
|---|---|---|---|
| `huihui_ai/qwen3.5-abliterated:9b` | 8 GB | Tidying and tagging lists on a small GPU | [Ollama](https://ollama.com/huihui_ai/qwen3.5-abliterated) · [Hugging Face](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-9B-abliterated) |
| `hf.co/igorls/gemma-4-12B-it-heretic-GGUF:Q4_K_M` | 10 GB | The best single model under 16 GB: writes well and builds packs | [Hugging Face](https://huggingface.co/igorls/gemma-4-12B-it-heretic-GGUF) |
| `huihui_ai/gemma-4-abliterated:26b` | 18 GB | Rules and small packs (fast, mixture of experts) | [Ollama](https://ollama.com/huihui_ai/gemma-4-abliterated) · [Hugging Face](https://huggingface.co/huihui-ai/Huihui-gemma-4-26B-A4B-it-abliterated) |
| `HammerAI/gemma-4-31b-heretic` | 24 GB | One model for everything, leaning to writing (Gemma 4 31B) | [Ollama](https://ollama.com/HammerAI/gemma-4-31b-heretic) · [Hugging Face](https://huggingface.co/llmfan46/gemma-4-31B-it-uncensored-heretic-GGUF) |
| `hf.co/llmfan46/Qwen3.6-27B-uncensored-heretic-v2-Native-MTP-Preserved-GGUF:Q4_K_M` | 24 GB | One model for everything: whole packs and the chat (Qwen3.6 27B) | [Hugging Face](https://huggingface.co/llmfan46/Qwen3.6-27B-uncensored-heretic-v2-Native-MTP-Preserved-GGUF) |

With two models, keep a writer selected for drafting and switch to a builder in Settings when you organize a library, chat or build a whole pack. Load local models with at least 16k of context.

## Privacy

With a local server nothing leaves your PC. With Claude or OpenAI, your request and the wildcard's name, options and tags go to that provider under your account. Writing derivation rules also sends the variables your library sets, with the first options of each wildcard; constraint rules send the two wildcards' options and tags; Describe sends what the item holds and the tags your library uses; Organize sends that for every selected item, plus your category names. The chat sends a list of your items (names, types and variables), the conversation so far, the items and docs pages the assistant reads to answer, the results of stacks it runs (they run on your PC), and a short note of what your page shows (the open editor's item, a list's selection, the Test Runner's stack and last results). The fixed values, combine and template panels send the item and the variables your library sets. The pack builder sends your description, your settings and answers, a sample prompt if you gave one, a summary of your library's conventions (option style, tags, variables, negatives and the wildcards worth reusing), the bundle's modules when you extend one, and, for each item, what the pack has built so far. Sub-bundle suggestions send the children's names, types and variables. Reference images go to the model with the request they belong to. A follow-up sends that conversation's earlier requests and answers again; nothing is stored between requests. ComfyUI has no login, so anyone who can reach its port can use the assistant while it is on, which spends your credits on a paid provider. Keep it off on a ComfyUI you share. The full list of outbound requests is in [docs/network-access.md](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/blob/main/docs/network-access.md).
