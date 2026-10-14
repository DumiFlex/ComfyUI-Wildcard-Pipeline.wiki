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

Each card lists what it changes and warns about anything it left out. A warning the assistant can act on has **Ask to fix**, which asks it for a corrected card; notes that only tell you something (what was kept, which card to apply first) show in grey with no button. **Undo** on an applied card puts back what it replaced, or deletes what it created. **Dismiss** tells the assistant you said no. When two cards change the same item, the second builds on the first, so apply them in order. The chat stays when you close the drawer; **New chat** starts over.

Chat works best with a model that follows instructions well; use one of the builder models below.

## Tidy up an imported wildcard pack

Packs converted from Dynamic Prompts, Prompt Post-Processor or Impact files arrive as flat lists. After an import in **Import / Export → Wildcard packs**, a bar offers **Tag and connect with AI**: the chat opens with the imported wildcards and asks the assistant to tag their options, group the tags, link the lists with constraints (with a fallback where a rule could leave a list empty), gather them into a bundle and run a test. Every change comes back as a card to apply or skip; the option text stays as it was.

## Ask about a test run

After a run in the **Test Runner**, a bar above the results asks the assistant about it: **Explain this run**, **Fix the warnings** (when there are any) or **Why do I never get…** with an option you expected to see. The chat gets the scenario's stack, pins and results, runs it again itself to check its answer, and offers any fix as cards you apply.

## Ask about the docs

The assistant answers questions about Wildcard Pipeline from the built-in docs and says which page it used, with a button to open it. On any docs page in the manager, **Ask the assistant** at the top of the page list opens the chat ready to explain the page in simpler words. Select a part of the page first to ask about just that part. If the docs don't cover something, it says so instead of guessing.

## Build a whole pack

**Pack builder** in the sidebar (shown once the assistant is on) makes a complete pack from one description: wildcards, fixed values, derivation rules, combines, constraints between wildcards and a prompt template, filed into one bundle (with a sub-bundle per section, so each part can be reused on its own). It can also make vocabulary wildcards that other options draw from (`@{Colors:warm}`), give an item per-use settings in the bundle ("pick 2-3", "hold"), and plan inputs: values the pack reads but you set, like the subject, through a WP Context Injector row. A pack holds up to 60 items.

1. **Describe** what the pack makes and the rules between its parts ("elves never use guns, mages get robes"), and add reference images if you have them (drop, paste or pick up to 4; needs a model that sees images). With several, the thumbnails are numbered, so you can say "the skirt in image 2".
2. **Settings.** **Next: pack settings** opens the pack settings, each with a line saying what the chosen option does. They are kept in this browser, so next time **Plan it** is the only click needed:
   - **Your library**: Reuse what fits (wildcards and fixed values you already have, marked **yours**), New, in its style, or Everything new.
   - **Negatives**: Standing + per option (a standing negative in the template and negatives on options that need them), Template only, or None.
   - **Structure**: Sub-bundle per section, or One bundle.
   - **Written as**: Tags or Natural phrases, or let the planner decide.
   - **Rating**: Safe or NSFW, or let the planner decide.
   - **Options per wildcard**: how many options each wildcard gets; Auto lets the planner size each one.
3. **Plan.** The assistant lists every item it will build, grouped by section, and asks what it can't guess. Some questions take several answers; every question has an **Other** box for your own answer (it grows as you type) and **Decide for me**; **Decide the rest** leaves the open ones to the model. **Send answers** updates the plan. Answered questions show as chips under **You decided** and are never asked again, and the model's guesses are listed under **The assistant assumed**. Clicking a decision or a guess puts it in **Change the plan** (the box lights up and says so); a clicked decision stays listed, crossed out, until the plan updates, and a second click keeps it as it was. With reference images attached, what the planner took from them is listed under **From your images**, so you can see it read them. Click an item to edit it by hand (name, variable, section, tags, what it holds, per-use settings), ask the AI to change just that item, remove it, or **Add an item** (described for the AI, or blank). Your edits are kept when the plan updates.
   - After an update, each item says whether it is **new** or what changed (options, description…), and a line above the plan sums up the round, removed items included.
   - **Settings and images** under **Change the plan** changes the settings and images for the next update, which reworks the plan to follow them. Images go with the first plan and again only when you add or remove one, when your update mentions them ("like the photo"), or when you tick **Show the images again**; each costs about 1,000 tokens a request. A removed image isn't sent again, but what the planner took from it stays unless you ask it to drop that.
   - When web search is set up, the planner may ask to search first (a franchise's characters, an era's clothing). The ask sits at the top, and answers, plan updates and Build wait until you choose: **Search and update the plan** runs the searches and revises the plan (answers you picked go along), **Skip the search** doesn't.
   - Under the request, a meter shows how much of the model's context the last plan request took; every update sends the whole conversation again, so it grows.
   - **Plan 2 of 3** flips between plans. Updating an earlier one adds a new plan after the others (it says which plan it came from), so nothing is overwritten. **Start over** drops the plans and goes back to Describe.
4. **Plan review.** The plan is checked as you edit it for what would break: a template or rule that reads a variable nothing sets, a constraint keyed on a tag neither wildcard lists, constraints that loop, wildcards that ignore the pack's anchor, picks nothing links. Each finding has **Apply** and **Dismiss**; tick some and press **Fix with AI**, or **Fix all with AI**. **Review with AI** asks the model for a second opinion.
5. **Build & check.** Each item is written in its own request, wildcards first so rules can use their tags; every item has its id reserved in the plan, so references, nested wildcards and linked constraints point at items before they are built. An item that takes longer than 4 minutes is stopped and marked; **Skip this item** moves on right away, and the row's buttons retry it, rebuild it with a note, or leave it out. Then the pack runs 200 seeds on the real engine. An item with a problem (a rule that never applies, a variable nothing sets) is rebuilt with the problem as a note, up to twice. The run also flags options that never came up or take most of the picks. The test run shows each variable's most common values and a few sample prompts.
6. **Install** adds the modules, the template and a bundle that runs them in the right order (with a sub-bundle per section), all tagged with the pack's name so they show up together under Tags, and says how to wire it on the canvas (the bundle in a WP Context, the template in a WP Prompt Assembler, an Injector row per input). **Undo** removes all of it.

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

## See what the model is doing

While a request runs, one line shows our sparkles animated, a changing word and the time so far. Every few words, and whenever it changes, the word is what the model is really doing: reading the prompt, thinking, or writing (with about how many tokens so far). Hover it for the whole status. It shows in the chat, every Draft with AI panel and the Pack builder, and the same line sits in the top bar on every page while any AI request runs, so you can leave the page and still see it working. On a local model, reading a long prompt can take a while before anything is written; that is normal.

## Which model

**Settings › AI assistant › Suggested models** lists picks for the provider you chose. They come from benchmarks and community reports; only the ones marked **Tested** were tried with Wildcard Pipeline.

- **Claude**: `claude-sonnet-5-5` (the default: chat, packs and rules), `claude-haiku-5-5` (cheapest, for organizing and bulk work), `claude-opus-5-5` (only worth it for very large packs).
- **OpenAI**: `gpt-6-luna` is plenty for this work; GPT-6.1 Sol costs more and isn't needed.
- **OpenRouter** reaches many more models; most need credits, and `anthropic/*` and `openai/*` models are moderated there. Prices change there, so each pick links to its OpenRouter page. Unmoderated picks with tool support: `qwen/qwen3.6-35b-a3b` (also sees images), `z-ai/glm-5.3-flash` (very cheap input), `deepseek/deepseek-v3.2` (fast answers), `deepseek/deepseek-v4-flash` (cheapest output).
- **A server you run yourself** (Ollama, LM Studio, llama.cpp): uncensored models, below.

Claude and OpenAI don't allow explicit writing, so use them for organizing, rules and safe packs. For NSFW packs, run an uncensored model yourself or use an unmoderated OpenRouter model. Not refusing isn't enough, though: a model also has to know the words, so the local suggestions come in two groups. Pull one with `ollama pull <name>`, or download it from Hugging Face for LM Studio or llama.cpp. "Heretic" and "abliterated" builds are the original model with its refusals removed; heretic ones keep more of the original. None of these is proven to know Danbooru tags, so check a draft before you rely on it.

**For the chat and packs.** Uncensored and good at following instructions and tool calls. Any of these can be your only model.

| Model | GPU | Good for | Get it |
|---|---|---|---|
| `hf.co/SC117/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved-APEX-GGUF:APEX-I-Mini` (**Tested**) | 16 GB | One model for chat, packs and writing. Fast mixture of experts: about 50 tok/s on a 16 GB RTX 5060 Ti with 32 GB RAM. Files: APEX-I-Mini (14.27 GB) or APEX-I-Compact (17.02 GB); in Ollama the tag after the colon must match the file | [Hugging Face](https://huggingface.co/SC117/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved-APEX-GGUF) |
| `hf.co/filvyb/Qwen3.5-9B-heretic-v2-GGUF:Q4_K_M` | 8 GB | One uncensored model on 8 to 12 GB, or beside ComfyUI | [Hugging Face](https://huggingface.co/filvyb/Qwen3.5-9B-heretic-v2-GGUF) |
| `hf.co/0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF` | 16-24 GB | The smartest instruction follower. IQ3_M (12.58 GB) fits 16 GB, Q4_K_M (16.55 GB) is for 24 GB; on 16 GB the 35B-A3B is steadier | [Hugging Face](https://huggingface.co/0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF) |

**For writing options.** Fine-tuned on explicit creative writing. They can't call tools, so keep them for drafting.

| Model | GPU | Good for | Get it |
|---|---|---|---|
| `HammerAI/cydonia-v4.3:24b-q4_K_M` | 16 GB | Explicit writing that follows instructions (Mistral Small 24B) | [Ollama](https://ollama.com/HammerAI/cydonia-v4.3) · [Hugging Face](https://huggingface.co/TheDrummer/Cydonia-24B-v4.3) |
| `HammerAI/gemma-4-31b-heretic` | 24 GB | The most knowledgeable uncensored writer (Gemma 4 31B) | [Ollama](https://ollama.com/HammerAI/gemma-4-31b-heretic) · [Hugging Face](https://huggingface.co/llmfan46/gemma-4-31B-it-uncensored-heretic-GGUF) |

With two models, keep a writer selected for drafting and switch to a builder in Settings when you organize a library, chat or build a whole pack. Load local models with at least 16k of context.

In Ollama, a Qwen 3.5 / 3.6 model pulled straight from Hugging Face (`ollama pull hf.co/…`) misses Ollama's own tool-call reader, so the chat's tool calls can come back as plain text. Make a copy with it switched on: a file named `Modelfile` holding `FROM hf.co/<repo>:<quant>`, `RENDERER qwen3.5` and `PARSER qwen3.5`, then `ollama create my-model -f Modelfile` and pick `my-model`. For Gemma 4 use `RENDERER gemma4-large` (or `gemma4-small` below 12B) and `PARSER gemma4`.

## Privacy

With a local server nothing leaves your PC. With Claude or OpenAI, your request and the wildcard's name, options and tags go to that provider under your account. Writing derivation rules also sends the variables your library sets, with the first options of each wildcard; constraint rules send the two wildcards' options and tags; Describe sends what the item holds and the tags your library uses; Organize sends that for every selected item, plus your category names. The chat sends a list of your items (names, types and variables), the conversation so far, the items and docs pages the assistant reads to answer, the results of stacks it runs (they run on your PC), and a short note of what your page shows (the open editor's item, a list's selection, the Test Runner's stack and last results). The fixed values, combine and template panels send the item and the variables your library sets. The pack builder sends your description, your settings and answers, a sample prompt if you gave one, a summary of your library's conventions (option style, tags, variables, negatives and the wildcards worth reusing), the bundle's modules when you extend one, and, for each item, what the pack has built so far. Sub-bundle suggestions send the children's names, types and variables. Reference images go to the model with the request they belong to. A follow-up sends that conversation's earlier requests and answers again; nothing is stored between requests. ComfyUI has no login, so anyone who can reach its port can use the assistant while it is on, which spends your credits on a paid provider. Keep it off on a ComfyUI you share. The full list of outbound requests is in [docs/network-access.md](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/blob/main/docs/network-access.md).
