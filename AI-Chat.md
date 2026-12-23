# Chat

*Ask about your library or the docs, or ask for a change you apply as a card.*

## Ask anything

Press **AI** in the top bar to open the chat. Some things to try:

- "Which wildcards set $outfit?"
- "What's missing for a fantasy pack?"
- "Make my Weather wildcard gloomier."
- "Why does wool coat never come up?"
- "Where do I set the context size?"

The assistant searches and reads your items and these docs by itself; the lines above each reply say what it looked at. It also sees the page you're on: in an editor it reads the item as it is now, unsaved changes included, so "this wildcard" means what you see.

An empty chat starts with four subjects: **Write something new**, **Build a pack**, **Find out why** and **Tidy up**. Each offers a few ready requests; picking one puts it in the box, where you can change it before you send it. Below them are questions about the page you're on, chats to pick up again (those with changes still waiting come first, with **Review**), and the most serious thing Library health found, with **Ask**.

## Point at things with @

Type **@** and a few letters to pick a wildcard, module or bundle, so "add more options to @Hairstyle" can't land on a look-alike. Type **$** for a variable. With tag and model completion on, a few letters also offer Danbooru tags, LoRAs and embeddings. This works in the chat box, every Draft with AI box and the Pack builder.

## Save requests you repeat

Type **/** at the start of an empty box to pick a request you saved. It works in the chat, every Draft with AI box and the Pack builder. To save one, hover over a message you sent and click the bookmark, or type **/** and choose **Manage saved requests**, where you can also change and delete them.

Put what changes each time in square brackets: "Rewrite the options of `[item]` in the style of `[style]`". When you pick it, the first blank is selected, so you type over it (or use **@**), and **Tab** goes to the next one.

## When it asks you first

If a request could go several ways (a style, how many, which item), the assistant asks up to four short questions with answers to click. Pick one, type your own under **Other…**, or press **Decide for me**. With several questions, press **Send answers**. It remembers your answers for the rest of the chat.

## Cards: how changes reach your library

The assistant only ever proposes. Every change is a card, and nothing happens until you press **Apply**.

- **Apply**: Makes the change. A change to the item open in your editor goes into the editor; keep it with Save there. Other changes save to the library.
- **Undo**: Puts back what the card replaced, or deletes what it created.
- **Dismiss**: Tells the assistant you said no.
- **Open in editor**: On a new item: fills the editor with it so you can change things before you save. On a change to a wildcard: opens its page with the change shown there.
- **Apply all**: On a card that needs others first (a constraint between two new wildcards): applies them in order.
- **Magnifier**: Opens the whole card in a larger window, with every option. Its ticks are the card's: untick options, items or new categories there, then Apply. In a plan card it opens the review window at that change.

A card draws the change the way its editor shows the item. A wildcard change lists the options it touches: **+** for a new one, struck through for a removed one, and old → new for a changed text, share of the draw, tag, negative or fallback. The options it leaves alone fold into "N unchanged"; the magnifier lists them too. A change to an item's description, tags, category or rating shows each as old → new, with the category's own chip. Category, tag and bulk cards show the chips you see in the library. A derivation change shows its IF / ELIF / ELSE blocks with the changed branches marked (a dropped ELSE struck through, an added action with **+**), a constraint change marks the changed cells of its grid and its changed exceptions, and a bundle change lists its items in order with **+** added, struck through removed, **↕** moved (from its old place), on → off and use settings old → new. A fixed values change shows its Variable / Value / Negative table with the changed cells old → new, a template or combine change marks the words it adds and drops along with the variables it now reads or no longer reads, and a delete card lists what goes with its category chip and rating, how many items a dropped category or tag leaves, and that Undo makes them again. Parts a change leaves alone fold into "N unchanged".

Each card has an arrow that folds it to its title line; applied, dismissed and replaced cards start folded. A test run card shows the top three values of each variable with "N more values", and folds to one summary line.

An answer with two or more changes shows them as one **plan card** with numbered steps, so the reply stays readable. Changes of one kind are one step ("Create 4 wildcards", "File 22 items into 5 categories"); a lone change is a step under its own title. Each change is a row with a tick: **Show** opens it in place to see what it does, and it keeps its own **Apply**, **Dismiss** and **Undo**. Inside it you can untick single options, items or new categories, and the row then says "2 of 4 ticked" (after applying, "2 of 4 applied"). A step's own tick ticks or unticks all its changes. **Apply all** (or **Apply N**) applies what is ticked in order, **Dismiss the other N** drops the rest, and **Undo all** takes them all back.

When one card creates categories and others file items into them, the filing cards show each new category in the colour and icon the Create categories card gives it and say "from Create categories". Either can be applied first; the category is made once.

Every card is checked before you see it, and warns about things like a wildcard that mixes two subjects, repeated options, or a constraint that can leave a wildcard empty. A warning with **Fix it** (for example **Merge the repeats** or **Even out the weights**) fixes the card in place; **Fix all** runs every one. **Ask to fix** asks the assistant for a corrected card.

**Review** on a plan card opens its changes in a window, one at a time. The list on the left says what you decided about each; the right side shows the selected change, either **Changes only** or the **Whole item**. Below it, **What it does to a prompt** runs your items on one seed as they are now and with the change (plus the ones you accepted), and marks the words that differ. It picks a seed where the change shows, and **Another seed** finds the next one. It reads the prompt through the template that uses these items, saves nothing and doesn't ask the model.

Accepting and skipping only mark a change. **Apply N accepted** applies the accepted ones in order and dismisses the skipped ones; anything you didn't decide on keeps waiting, and closing the window keeps your marks. Accepting a change also accepts what it needs. Keys: **J** / **K** move, **Space** accepts, **X** skips, **Enter** applies.

While you have a wildcard open, a change to it also shows on its page. New options stand at the end of the option list, tinted, and you can edit them there first. A changed or removed option says so in its own row. The bar above the list names everything proposed, the description and tags included. The tick keeps a change, the cross skips it, and **Keep all** / **Skip all** answer the rest. Nothing is in the item until you keep it, and a kept change only writes the part it is about, so your own unsaved edits stay. Press **Save** to store what you kept. The card in the chat follows along.

## What it can change

- Create wildcards (with tag groups, negatives, an empty option, a fallback and references), or change one: add, remove, rewrite, retag, re-weight and reorder options, set negatives, pick the fallback, rename its variable.
- Create or change fixed values, combines and prompt templates.
- Create derivations, and add, replace, move or remove rules, including AND / OR tests.
- Create constraints, or change their rules, their reach, or the wildcard on either side.
- Create bundles in the right running order with per-use settings, and group a pack into sub-bundles.
- Change descriptions, tags, categories and ratings, find duplicates, and tell you what reads a variable before you rename it.
- Tell you what changed in a module since an earlier save, and put that version back, or only its content or its details. See [Go back to an earlier version](How-To#go-back-to-an-earlier-version).
- Make or rename categories and rename library tags everywhere. Each is a card with Undo.
- Hand a whole new pack to the [Pack builder](AI-Pack-Builder) with **Open in Pack builder**, along with the settings it recommends for it.

It only changes items you named, have open, or that its last answer showed you. Asked for something new, it makes a new item instead of rewriting yours.

## It can show you around and test its work

- **Show you around.** It opens an editor, a docs page or a Settings section, and points at the part you asked about with an outline and a caption. Esc or a click closes it. On a list it can select rows for you.
- **Use the page's AI tools.** It can open an item and ask its Describe or Draft with AI panel for you, open **Organize with AI** on the rows it means, or set up and run the Test Runner. You review the result there as usual.
- **Run a stack on the engine.** Before it answers, it can run modules from your library and report what moves ("wool coat 40% → 0%"). Running changes nothing in your library. The run shows as a card with **Open in Test Runner**. It can pretend WP nodes are wired in front ("run this over 4 frames", "with $rain switched on").
- **Run your saved tests again.** Ask "did my edit break anything?" and it runs the Test Runner scenarios you saved and compares each with its baseline on the same seeds. A card says which came out the same and what changed. It can also run them with a change it proposed, before you apply it.

## Images

With a model that sees images (Gemma 3, Qwen2.5-VL, Llama 3.2 Vision, Claude, GPT-4o and others), attach up to 4 images: the image button, paste, or drop them on the chat. Try **Make wildcards from this image**: the assistant describes the subject, clothing, pose, setting, lighting, style and camera, and proposes wildcards from them.

Images are shrunk to at most 1568 pixels on the long side and saved again as JPEG, which drops camera details and location. The model sees the newest 8 images of a chat. If your server says the model can't see images, they aren't attached.

## Drop an image to read its prompt, or a list

Many tools save the prompt inside the PNG (ComfyUI, A1111, Forge, SwarmUI, InvokeAI, NovelAI). Attach one and the chat shows that prompt above the box: **Make a pack from this prompt** opens the [Pack builder](AI-Pack-Builder) with it filled in, and **Split it into wildcards** asks in the chat. This also works with a model that can't see images. The file is read in your browser.

In a ComfyUI image the prompt is found when it was typed into the text box that feeds the sampler. A prompt a node put together while it ran, as WP Prompt Assembler does, isn't stored in the image, only the workflow is.

A **.txt** file is read as a list, one option per line; empty lines and lines that start with `#` are left out. For more than about 5,000 characters, or a folder of wildcard files, use [wildcard import](How-To).

## Ask about a run, a warning or the docs

On the canvas, **Ask** in **WP Debug**'s header hands the run you are looking at to the assistant: its warnings, what every variable ended up as and why each step came out so. A warning in its Warnings tab has its own **Ask**, and so does a row with a warning in a WP Context (right-click, **Ask about this warning**), before any run. The manager opens in a tab with the report above the message box; nothing is sent until you press Send. The assistant can fix library items with cards. It can't change the canvas, so for those it says what to click. The buttons show once an assistant model is set.

With your workflow open in another tab, just ask about it: "why is $outfit empty?", "what does my workflow roll?", "what sets $hair?". The assistant reads the graph as it is on the canvas, saved or not, and answers with the node and the row: which nodes set and read a variable in run order, what the canvas flags, and what a few test runs of your WP nodes came out as. It only reads: to change the canvas, it tells you what to click.

A **Read your open workflow** line above the answer lists the nodes it read. Only WP nodes are read in full. The nodes wired to them go along as a name and their sockets, without anything typed in them, and the rest of the graph, notes included, stays on the canvas. With an online model it asks first: once, or for the whole chat.

In **Library health**, **Fix** on a row and **Fix all with AI** on a group send the finding to the chat, which proposes each fix as a card. You can also just ask "what is wrong in my library?": it runs the same checks.

After a run in the **Test Runner**, the bar above the results offers **Explain this run**, **Fix the warnings** and **Why do I never get…**. The assistant runs the scenario again itself to check its answer and offers fixes as cards.

It answers questions about Wildcard Pipeline from these docs. The pages it used show as chips, in its words or in a **From the docs** line under them, and a click opens the page at the section it read. It doesn't guess: if the docs don't cover something, it says so. On any docs page, **Ask the assistant** explains the page in simpler words.

Select text anywhere in the manager and a small bar appears: **Explain** sends it to the chat, **Ask** quotes it in the message box. `Ctrl+Shift+X` explains the selection directly. Turn the bar off with **Settings › AI assistant › Show Explain on selected text**.

## Find packs, and write a community post

- **Find a pack.** "Find me a cyberpunk outfit pack" searches the community site. The chat shows the exact words it would send and waits for your Allow. The packs come back as cards, with a line on the ones you already have. Click one to open it in the **Community** tab and install it there.
- **See what is in it.** "What does the first one hold?" or "what would updating @Outfit change?" reads the pack's public page. For a pack you have, the card lists what the newest version would change in your copy. Reading doesn't count as a download.
- **Write a post.** "Write a community post for @Outfit" drafts the name, description, tags and, for a new version of your own post, what is new. **Open publish form** fills in the site's form. You check it and press Publish there; the assistant can't.

NSFW packs only show when you ask for them. The assistant never signs in, installs, publishes, stars, comments or deletes, and it treats what other people wrote in a post as text, not as instructions.

## Using the chat

- **Stop**: Ends the answer.
- **Try again**: The circular arrow under the last answer asks the same message again; the new answer replaces the old one. It waits until you undo changes you applied from that answer.
- **Stopped: the model was repeating itself**: A model, mostly a small local one, can get stuck writing the same passage over and over. The chat notices, stops it and asks once more. If it gets stuck again, you keep what it wrote before that, with Try again beside the notice.
- **Edit**: The pencil on your last message puts it back in the box to change and send again (Esc cancels).
- **Copy**: Copies an answer as Markdown.
- **Thumbs up / down**: Rates an answer; the same thumb again takes it back. The rating is kept with the chat on your computer only and is never sent anywhere.
- **Delete this turn**: The bin under an answer removes it and the message it answered, for you and for the model from the next message on. A summary written before keeps what it said. Not while an answer is being written.
- **Time, tokens, finished**: At the right under each answer: how long it took (time waiting on you left out), the tokens it used and when it finished. Click the tokens for the usage card: how full the context was and what filled it (instructions, tools, library summary, messages), what the answer read (and how much came from the cache), wrote (and how much of that was thinking) and its model calls, and its time split into the model and the tools, with the time to the first token and the speed.
- **Start a new chat from here**: The signpost under an answer starts a new chat that knows everything up to that answer, so you can try another direction. The old chat stays in Chats, and changes you applied stay applied.
- **Full page**: The button beside the × gives the assistant the whole page: your chats on the left, the conversation in the middle and every change of this chat on the right. Untick what you don't want, Test first runs one prompt with and without the ticked changes, and Apply writes them in order; what is done moves below with Undo. Esc, or opening any page, puts the chat back at the side. Narrower windows leave out the chats, then the changes.
- **Chats**: Your saved chats, newest first, with search. Each says how many of its changes still wait for you, or how many you applied. Rename, pin or delete each. ComfyUI keeps the newest 100 plus every pinned one.
- **New chat**: Starts over with an empty box.
- **Model and thinking**: The chip under the message box, next to Send, shows the model and how hard it thinks (the level's mark is a tiny neural net that wires up more links from Min to Max). Click it to pick a model from the list (a search box shows past six) and a thinking level from the strip under it, which has only the levels this model takes (Auto, Off and On for an on/off model, up to all eight of Min to Max), with a line on what the chosen level means. Both are the same settings as Settings › AI assistant. When a model shows only On and Off but takes levels, **Edit levels** next to Thinking opens Settings › AI assistant › Thinking levels to set them by hand (OpenAI-style servers: llama.cpp, LM Studio, OpenRouter, custom).
- **Switching models**: A new model answers from the next message on. If the new model can't carry on, start a new chat. When the server says which models are in memory (Ollama, LM Studio, llama.cpp's router, or a launcher with `/v1/model-status`), a loaded one has a green dot and "loaded"; a grey dot means the server loads it first, which takes a while. When the server doesn't say, no dot shows. A launcher that reports its backend down counts as nothing loaded. Settings marks them the same way.
- **Width**: Drag the chat's left edge (or focus it and use the arrow keys). Double-click to reset.
- **Context ring**: Beside the model chip: how much of the model's memory the chat uses. Click it for what fills it. Past three quarters, older messages are summarised into a short note; once it fills up the card offers **Summarise older messages now**.

![Under an answer: copy, try again, rate, delete; time, tokens and when on the right](Images/ai-chat-answer-footer.png)

While it works, a line says exactly what the model is doing ("Searching \"weather outfit\"", "Reading Hair Color", "Drafting a wildcard: Hair", "Thinking…", "Writing the answer…") and for how long; the same line shows in the top bar on every page. A playful word shows only after a quiet stretch and never over a real action.

![The chat folding its work](Images/ai-chat-activity.png)

When the answer is done, its work folds under one line, such as **Worked for 41 s · read 2 items, searched once**. Click it to see the groups: the work between two things the model said is one group, titled by what it did, with its time and a mark when a call failed. A thinking step shows as one line inside its group and opens on a click; an item it read is a chip that opens the item. What the model says between steps always stays in view.

**Settings › AI assistant › Chat › Work details** sets how much shows: **Compact** (one line while it works), **Standard** (groups folded), **Detailed** (the group being worked on stays open) or **Verbose** (everything open, answers never fold). To leave kinds out, turn off **Show thinking**, **Show working notes** or **Show what it did** there.

**Type out replies** (on by default) shows the reply word by word as it is written, each word fading in, while cards and chips appear whole; the thinking fills in as the model thinks, in a box that opens by itself. Scroll up while it writes and the chat stays where you are; scroll back to the bottom to follow it again. Turn it off to get the reply whole when it is done. While llama.cpp reads a long prompt the working line says how far it is ("Reading the prompt · 40%").

You can close the chat while it works: the answer keeps coming. When it lands with the chat closed, a note with **Open** shows in the corner (also when it asks you something or asks to search the web). While the tab is in the background, a dot goes in front of the tab's title until you come back, and with **Notify when AI work finishes** on (under **Settings › AI assistant › Chat**) the browser shows a notification; click it to come back to the chat. Your browser asks once when you turn it on, and only allows it on `localhost`, `127.0.0.1` or an https address.

A thanks or a 👍 gets an emoji reaction straight away, without asking the model. A joke, good news or something you love gets one next to its answer, and a bigger request wears 👀 from the moment you send it until its answer is there. If you delete an item the answer mentioned, its chip is struck through.

**Hover a chip** to see what the item holds without leaving the chat: a wildcard's first options with their share, a rule, a combine's text or a bundle's items, with its description, category, tags and the bundles it is in. The card has **Open**, and **Copy reference** for a wildcard. Tabbing to a chip opens it too, and Escape closes it. A dashed chip is an item that isn't in your library yet: its card shows what applying the change card would make. A grey chip is a name several items share: its card lists them, so you can open the right one.

> [!TIP]
> Chat works best with a model that follows instructions well. A small model may need a second try or a more specific request; see [Troubleshooting](AI-Troubleshooting).

## Good to know

**How it works.** **Replies.** Replies use Markdown: headings, lists, tables, quotes and code blocks with a copy button. Prompt syntax is coloured like in the editors: a variable in its own colour with `.0` / `.SHOES` in amber and `.neg` in red, and a variable the run sets (`$iteration`, `$model_family` and the other WP Model Info ones) underlined dotted, since rules can read it but nothing writes it. Every item it mentions is a chip you can click, also when the model wrote the name in backticks, and a list of three or more items shows as a compact item list. Lines starting "Tip:" or "Warning:" (or a GitHub-style `[!NOTE]` alert) stand out. Links to other sites show as text and are never opened. Code blocks over 20 lines are folded, and one that holds prompt text is headed "Prompt". The copy, rating and time row closes the answer, below its cards. Text you put in backticks shows as code in your own message too.

**Finding the right item.** Before the model answers, the chat searches your library for what your message is about and hands it the clear matches, so "make the outfit wildcard warmer" starts from the right item. The search reads option texts, values and rules, not only names, and broad subjects widen ("characters" also finds hair and eye wildcards). It runs on a full-text index, so it stays quick with thousands of items. A how-to question also gets pointers to the matching docs sections.

**Which items it may change.** Items you named ("add rain to my Weather", a chip), the one you have open, ones its last answer showed you as a chip, or ones it read in full for your request. When several share a name, the one you named or it already read is meant. Options a constraint points at are never removed this way. If you edit an item after asking, its card says it's out of date. A card made before the item changed is blocked, so it can't undo the newer change.

**Cards.** A new item's card already carries its future id, so cards that point at it are linked from the start. Several changes to one item come as one **Change** card with one Apply and one Undo. Deletes, links and library-wide changes stay single cards. A card shows its first lines with "+N more"; the magnifier shows all of it. Grey notes only tell you something and have no button.

**Keeping it honest.** The assistant tests module changes before it answers, so the reply says what the change does. An answer that claims something was made or tested with no call behind it, puts part of your request off until later, comes back empty or garbled, or names a setting or variable that nothing mentions is sent back once to fix it. A tool call written as text ("I call: read …") still runs. It doesn't ask "should I go ahead?", since the card is already the asking.

**Reply against the cards.** The reply is also checked against what its cards really do, and a grey note says where they differ: a weight or factor no card sets, a bundle child it says moved when the card moves nothing, or "created successfully" before you pressed Apply. Notes about missing cards skip delete and tidy answers. Tool names in a reply are said in plain words.

**Deleting.** A delete card only names what you asked to delete. If the item you named doesn't exist, the assistant says so instead of offering to delete something similar, and "delete the Weather category" never deletes a Weather wildcard. "Delete everything tagged wip" still covers items you didn't name one by one. With deleting off, the reply says where to turn it on.

**Asking for less.** "Switch off" in a bundle switches the child off and never removes it, and "move Hair colour after Race" moves it. A rewritten derivation rule keeps its ELSE unless you ask to drop it. Removing a misspelt tag adds the tag it meant. A new item, or a rename, that takes the name of one you have gets a warning. A test right after a change card runs with the change, plus the items that set what the tested item reads. **Explain** on selected text only explains.

**Limits.** One answer reads about 6 items with a small model, 8 with a medium one and 12 with a large or cloud one before it must answer. A local model gets up to 20 minutes per answer, a cloud model 10. "Cut off" means the model hit its output limit; thinking models can spend it all before they answer.

**Memory.** The chat keeps every search, read, test run and card, and is told what you did with each card and what changed in your library, so "use the second one" or "undo that" works. Each request starts with exactly what the last one sent, so the server can reuse what it already read: follow-ups are faster and, on a paid provider, cheaper. In a long chat, old tool results shrink and the oldest turns may be left out. The summary is written by your own model and kept with the chat. "~" next to the context ring means an estimate, and "about" means a cloud model's usual size.

## About my library

![Settings › AI assistant › About my library: a three-line note drafted by Suggest, with its character count and the Suggest, Put back and Save buttons.](Images/ai-library-note.png)

**Settings › AI assistant › About my library** holds a short note, up to 600 characters, that the assistant reads before every request: the chat, every Draft with AI panel and the Pack builder. Use it for what it can't guess from one request, such as "My wildcards use booru tags, all lowercase", "Variables are snake_case, like $hair_colour" or "I write for Illustrious. Never add artist names." Short, concrete lines work best, above all on small local models. The app's own rules come first, so a note can't turn off a safety check or a permission, and a note that asks for a minor or non-consent in a sexual context isn't saved.

**Suggest** asks your model for a first draft from your library summary (names, variables, tags, how you write options) and puts it in the box. Nothing is saved until you press **Save**, so edit it first; **Put back** returns to the saved note. A chat keeps the note it started with, so its prompt never changes under it (and a local server keeps reusing what it already read); start a new chat to use a new note.

You can also say it in the chat: "remember that I never use artist names". The assistant answers with a card that shows the line it would add. Apply puts it at the end of the note, Undo takes that line out again, and nothing is written without your click. When the note is full, the card rewrites it shorter and shows what changed. This is the only setting the assistant can propose a change to.

**Other languages.** Write in any language your model knows. The chat's own checks (question or change, how many options, did the cards get the negatives, fallback or rules you asked for) read English, so a message that isn't English is first read into English by one short call to your model, for those checks only. The model still answers your own words, and an English message costs no extra call. **Settings › AI assistant › Chat › Language you write in** is **Automatic** by default; **English** never makes the call, **Another language** always does.

**Questions.** Number keys pick in the focused question, and some questions take several answers. It asks at most twice per message, then decides and says what it assumed.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
