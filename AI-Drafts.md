# Draft with AI

*The AI button in each editor: write or change options, rules, values and templates.*

## Add options to a wildcard

1. Open a wildcard and press **AI** above the options. Stay on the **Add** tab.
2. Say what you want and how many, for example *8 more outfits for a rainy city at night*. Press **Draft** (Ctrl + Enter).
3. Untick anything you don't want and press **Add**. The rest go in like pasted options, with new tags marked.

The model sees the wildcard's name, options and tags, so it writes in the same style and reuses your tags. **Draft again** asks for another set, and **Stop** cancels a slow one.

Options can use the syntax you'd type: `{red|blue}` picks one each run, and `@{Colors:warm}` draws from another wildcard. Ask for "a scarf in a warm colour from my Colors wildcard" and the assistant writes the reference for you.

Ask for **tag groups** and it makes them too. "Outfits and the shoes they go with" makes an accepts group (SHOES: loafers, sneakers, boots) and tags each outfit with the shoes that suit it. A constraint on that group then makes your Shoes wildcard agree with the outfit.

> [!TIP]
> Drafts can't add broken options. Repeats, options that read a `$variable`, and references to a wildcard or tag you don't have are left out and listed under the result.

## Change the options you have

The other tabs work on every option, or only on the ones you ticked in **Bulk edit**. You get a before/after list with a tick box per change; press **Apply** (or **Remove**) for the ones you keep.

- **Remove**: Finds options matching what you describe ('drop anything modern') and says why. A removal whose own reason says the option fits is left out, and an answer that removes every option is asked once more (and warns if it still does). Options other modules point at stay; delete those by hand.
- **Rewrite**: Changes the wording: tags to sentences, another style, shorter, typos fixed. Ask for Danbooru tags with a tag list installed and each rewrite names the tags the list doesn't have.
- **Retag**: Sets each option's tags ('tag each by the seasons it suits'). The new tags replace the old ones.
- **Weights**: Makes options rarer or more common. 1 is normal, 0.5 half as likely, 2 twice, 0 never.

Up to 300 options go in one request; select some first for a longer list.

## Rules, values and templates

The other editors have an **AI** button too. Describe what you want in your own words:

- **Derivation**: For example: when $class is mage, set $title to Archmage and add robes to $outfit. It uses the real variable and option names from your library and warns about anything nothing sets, or that nothing reads. New rules go to the end. To change a rule you have ('rogues should be called Shadowblade'), it edits that rule: the card says **Changes rule N**, marks the new lines, and keeps the rule's other branches and its ELSE.
- **Constraint**: Pick the source and target wildcards first, then press AI on the Rule matrix. For example: mages never carry swords, warriors rarely get staves. Switch to Preview to see each option's chances with the ticked rules.
- **Fixed values**: A style preset or quality tags, each with the negative words it should add. Each value is its own row (variable, value, negative) marked New or Changed, with the old text struck through, and a tick box: only the ticked rows change.
- **Combine**: Joins variables into one phrase. Set the output variable first. You see the template and its negative apart, the variables it reads (new ones dashed), and a few lines of what it prints with your own options.
- **Template**: The Assembler prompt from your variables, plus a standing negative with $negatives. Name a model (Pony, Flux) and it writes in that model's style. The prompt and the negative each have a tick box, so you can take one and keep the other.

You see the result first, with a warning for any variable nothing sets. **Add**, **Apply** or **Use** puts it in the editor.

> [!TIP]
> Rules need a model that follows instructions well. If the answer comes back unusable, switch to a builder model.

## Describe and tag

Every editor's **Identity** card has a **Describe** button. The model reads what the item holds and writes a short description plus tags to find it by, reusing your tags (new ones are dashed). Type a note first to steer it: "just a description" or "retag it" keeps it to that. **Apply** replaces the description and adds the tags.

## Close, but not quite? Refine it

Type a follow-up in the request box ("darker", "shorter names", "keep the first three") and press **Refine**. The model gets the conversation so far, including what you unticked, and sends a revised answer.

- **Try again** asks the same request afresh for another take. The new try goes on that request's own line as **try 2 of 2**, so tries never mix with refinements.
- Your requests are listed above the answer, one line per step. A line's arrows flip between its tries, and between different refines of the same answer (**refine 1 of 2**). The lines under it follow the branch you flip to.
- Click an earlier line to see its answer. Refine or Try again from there starts a new branch; nothing is overwritten.
- **Start over** puts your first request back in the box.
- Adding or applying ends the conversation; the next request starts fresh.

## Images and web search

With a model that sees images, paste, drop or pick up to 4 reference images under the request box ("options from this photo"). They go with each request of that panel until you remove them.

With web search set up, the wildcard and text panels may suggest a search for facts the model doesn't know well (a game's characters, an artist's style). Nothing is searched until you press **Search**. Then pick which results to use: **Use what fits and refine**, **Use N ticked**, or **None of these**.

**How it works.** - Changes land in the editor like your own edits, so you can still tweak or undo them.
- Retag on every option that comes back empty is asked once more, unless the model says why nothing changes; that reason shows in the panel. A rewrite that would make two options the same is left out.
- Derivation option names are fixed to the exact spelling, since the test is case-sensitive. Rules split into "when A", "when B", "otherwise" become one rule with IF / ELSE IF / ELSE, and an ELSE that would overwrite an earlier rule warns. "Add 'dry ground' to $season" adds instead of replacing, and an action on `$pose.neg` becomes an add-to-negative on $pose.
- Fixed values: a value that repeats another word for word is left out, repeated negative words are cut, and a negative word the value itself prints is dropped. A value that only adds negatives is kept.
- Combines and templates: `{name}` for a variable becomes `$name`; a combine never reads its own variable; loop and model variables ($iteration, $model_family…) are left out of the text unless you name them, since they are for rules. Words like *bad hands* move to the negative, brackets that don't close and repeated pieces go, a word after a variable whose options already end in it goes ("$hair_color hair"), and a "short" negative is kept short. A Pony template starts with the score tags; a Flux or "natural sentences" template that comes back as a tag list, or one that is only variables when you asked for words around them, is asked once more.
- Text in another writing system than your library (a stray 曝光 in an English list) is left out.
- A number in the request sets **How many** (*6 more, bolder* is 6; *one option each* is not a total). Extra options are cut evenly across the tags you asked for, and an answer that tags nothing when you asked for tags is asked once more.
- Constraint rules between two tags go in the matrix, between two options become exceptions, and a tag paired with one option becomes an exception per option. A rule for a pair that already has one is marked “replaces”.
- Fixed values with a name you already have are rewritten in place. Values can use `{a|b}` but not `$variables`. A template never gets `{a|b}`, because the Assembler has no seed and would print it as is.
- A refine works on the same rows the first request saw, even if you edit the list meanwhile.
- The image strip is hidden for a model that can't see images.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
