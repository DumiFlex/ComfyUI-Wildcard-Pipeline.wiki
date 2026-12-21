# Fix common problems

*Something prints nothing, never changes, or won't install: causes and fixes.*

Start with a

**WP Debug**

on the Context's output. Its Variables tab shows every value and who set it, and the Warnings tab names most of the problems below.

### Something prints wrong

- **A $variable prints nothing (MISSING VAR)**: Nothing before the Assembler sets it, the name is misspelt, or it's hidden (the globe on its row is on). WP Model Info and the loop's $iteration are hidden by default.
- **A wildcard prints nothing**: It picked its null option, a constraint ruled out every option, or a tag filter matched none. Give it a fallback option; WP Debug's Warnings tab says which it was.
- **{a|b} prints as typed**: The Assembler doesn't roll anything. Put the choice in a wildcard, fixed value or combine and print its variable.
- **@{…} prints nothing**: References work in wildcard options, derivation actions and combine templates. In a fixed value or the Assembler they print nothing.
- **$name in a wildcard option prints as typed**: Options and fixed values can't read variables. Use a Combine below them.
- **Commas or words go missing around an empty variable**: The Assembler tidies the commas and joining words around a variable that came out empty. Write the template so it still reads well when something is empty.

### The run stops

- **The run stops and only "Job failed" flashes**: A WP node stopped it, for example WP Var → Choice set to stop the run when nothing matches. The reason now shows on that node in red (Var → Choice puts it on its last execute line, other WP nodes in a strip at the top) and in a WP message at the corner of the canvas. It goes away when the next run gets past the node, or press its ×.

### Picks don't change the way you expect

- **The same prompt every Generate**: The Context's seed is set to fixed, or the rows are locked or hold their pick. Set the seed to randomize, or unlock the rows.
- **Every loop frame gives the same image**: The sampler uses one seed for all frames. Add a WP Seed List between the loop and the sampler.
- **A constraint does nothing**: Check the order: source wildcard, then the constraint, then the target. WP Debug's Trace tab shows whether it applied; Constraint never applied means the target didn't run after it.
- **An option never comes up**: Its weight is 0, it's unticked on the node, a constraint excludes it, or a filter leaves it out. The Test Runner shows each option's share over many seeds.
- **A later Context undoes my pick**: When two Contexts set the same variable, the later one wins. The row shows a blue dot for this.

### Library and packs

- **A row says missing**: The module isn't in your library, often because the workflow came from someone else. It still works; right-click → Save to library to keep it.
- **A row says drift (library updated on a bundle)**: You changed the library entry after adding it. Right-click → Refresh from library (Reset to library snapshot on a bundle) to take the change.
- **A pack won't install and asks for an update**: It uses a feature from a newer version. Update Wildcard Pipeline and try again.
- **A constraint shows a missing wildcard**: Open it and use Reattach to point it at a wildcard you have, or Download from community.
- **Undo a change to the library**: Settings › Library & data › Backups lists every backup; Restore puts one back right away, no restart, after backing up the current library as a Before restore backup; the toast's Undo puts it back. A backup from a newer version of Wildcard Pipeline, or a damaged one, is refused and nothing changes. Backups to keep keeps the newest ones, the ones you make yourself too. Pin a backup (the bookmark button) to keep it for good: pinned ones are never deleted for you and don't count toward the limit. A row marked Removed at next backup goes the next time a backup is made. Type a short note next to Back up now to tell your own backups apart.

### In a subgraph

- **A WP node's panel isn't on the subgraph node**: Panels with no socket (Context, Toggles, Label Grid, Debug …) stay inside. Show it with the eye beside its name in the subgraph's **Parameters** panel (Hidden / nested parameters), the eye in the toolbar over the selected node inside the subgraph, or right-click that node → **Show on subgraph node**. That puts a copy of its panel on every subgraph node made from that subgraph. Changes on either side reach the other, the node inside is still what runs, and the subgraph node remembers it when you save. The sliders button on the copy's header (**Choose what shows**) picks which parts show there, such as only Label Grid's Font and Title, a few toggles or some Context modules; the node inside keeps the whole panel. Its **Move up** / **Move down** items order the WP panels on the subgraph node (they sit below ComfyUI's own promoted widgets). The × (or any of the eyes, or **Hide from subgraph node**) takes the copy off again.
- **The Assembler's prompt box is empty on the subgraph node**: Drag its `template` or `negative_template` dot to the subgraph's input. The subgraph node then shows the same editor, with the `$` list of the variables upstream of the Assembler inside.

### How WP nodes look

- **WP nodes don't match my ComfyUI color palette**: WP nodes follow ComfyUI's Color Palette (Settings › Appearance): on Solarized, Arc, Nord, Github, a palette another extension adds (Obsidian, Milk White …) or one you imported, their rows, fields and text take the palette's node, widget and text colors, and a light palette counts as light even when it doesn't say so. Text stays readable on any palette, and the accent, module kind and variable colors keep their meaning. If they still show the Wildcard Pipeline colors, check **Wildcard Pipeline › Sizing › Canvas colors** is on **Follow ComfyUI palette**; pick **Wildcard Pipeline colors** there to keep our own dark or light colors on every palette. High contrast wins over the palette.
- **The manager should match my ComfyUI palette too**: In the manager, Settings › Appearance › Colours › **ComfyUI palette** dresses it in the palette ComfyUI is using, imported ones included, and follows when you switch it in ComfyUI (with no canvas tab open, it catches up when you come back to the manager tab). Dark and Light wear Native; the palette also decides dark or light, so the Mode setting rests while it is chosen.

### Installing

- **Only some Wildcard Pipeline nodes show up, or none**: Your ComfyUI is older than 0.11. Update ComfyUI; the nodes use parts of it that came in 0.11, and the Manager warns before installing on an older one.

### Still stuck?

Every warning is explained on [Warning & conflict types](Concepts#warning--conflict-types). Problems with the AI assistant have their own page: [Troubleshooting](AI-Troubleshooting).
