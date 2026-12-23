# Organize and import

*Sort the library with AI, reword a whole bundle, tidy an imported pack, and the delete permission.*

## Organize the library

1. Select up to 60 modules or bundles in any library list.
2. Press **Organize with AI** in the selection bar. Type a note first to steer it if you like ("one category per subject"). A note that names categories, tags or ratings keeps the suggestions to those, in any language: "organize these with categories" changes only categories, and "no tags" leaves tags alone.
3. Review the suggestions: a **category**, **tags** to add or remove, and a **content rating** change (Safe or NSFW) where the content calls for it. Each comes with a short reason.
4. Click a chip to leave that change out, or untick an item. **Apply** saves right away, and the toast that follows has **Undo**.

It reuses your categories and tags where they fit; new ones are dashed and created when you apply. Bundles have no category. Only items that would change are listed.

In the chat you can also ask for this directly: "make a Weather category", "rename Clothes to Outfits", "rename #warm to #cozy". Renaming a tag to one you already have merges the two.

## Make a version of a bundle

**Make a version** in a saved bundle's editor rewords the whole bundle at once: "For Flux: plain phrases instead of tags", "Make it all winter". You can also ask for it in the chat.

1. **Say how it should differ** and press **Plan it**. The plan names the version, sets a guide for every item and ticks the items that need new words. Change any of it.
2. **Write** goes through the ticked items, several at once when the server can. Each text shows old and new; untick one to keep the old wording, or write an item again with a note. You can close the window while it writes.
3. **Rules and test** lists the rules that moved along, runs both versions on 60 seeds and shows one prompt before and after.
4. **Save a copy** makes a new bundle and new items for what changed; the rest stays shared with the original. **Change this bundle** rewrites the items in place, also in other bundles that hold them, which it names. The toast has **Undo**.

- Only wording changes: options, weights, tags, variables, references and the run order stay. A new text that drops or adds a `$variable` or `@` reference is asked for once more, then the old wording stays and the item says why.
- A constraint rule or derivation test that names an option follows its new text without the AI. A test no wording can keep ("contains red" over texts that no longer share a word) is split up or listed as a note.
- The wildcards a bundle reaches through `@` and the template that prints it are part of the plan too.
- On some seeds a reference may roll another option, because its roll depends on the words beside it. The odds are the same.

## Check a wildcard pack before you import it

**Check with AI** sits on the review step of **Import / Export → Wildcard packs**. The converter still does the conversion; the assistant reads samples of the result and lists suggestions. Nothing is imported until you continue.

- **Repaired lines.** Lines marked **Needs a look** get a version that works here: a reference to a missing list points at one you have, a leftover command goes. Each repair is checked: it must be valid, keep the line's references and most of its words, and add almost nothing.
- **Clearer names** for wildcards ("hats_v2" becomes "Hats") and for tag groups ("clothes (2)" becomes "era"). References follow.
- **Lists that look like one**, such as hair_red and hair_blonde, and merged lists that don't belong together. These start unticked, since they change the pack's shape.
- **A short summary**: what the pack makes and which wildcards to start with.

Tick what you want and press **Use suggestions**: the pack converts again with them, and **Undo** takes them back. A big pack goes out in small requests; one check reads up to 400 lines that need a look and the 300 wildcards that matter most.

## Tidy up an imported wildcard pack

Packs imported in **Import / Export → Wildcard packs** arrive as flat lists. After the import, press **Tag and connect with AI**. The chat opens and asks the assistant to tag the options, group the tags, link the lists with constraints (with a fallback where a rule could leave a list empty), gather them into a bundle and run a test. Every change is a card; the option text stays as it was.

## Permissions

Both switches are in **Settings › AI assistant › Permissions**, off by default. The assistant can't change them.

- **Let the assistant delete items.** The chat can then propose deleting modules, bundles, templates, categories and tags, up to 10 per card. The card says what uses each item and asks you to confirm. Undo brings everything back at the same ids, so references work again. Saved workflows keep their own copy of a deleted module.
- **Apply small changes automatically.** New descriptions, tags and categories are applied without a click; the card says **Applied automatically** and keeps its Undo. Ratings, content changes, renames and deletes always wait for you.

> [!TIP]
> Describe on an item's Identity card writes its description and tags one item at a time. See Draft with AI.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
