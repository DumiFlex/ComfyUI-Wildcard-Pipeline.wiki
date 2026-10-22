# Quick Start

*Build the smallest working pipeline in a few minutes: one wildcard, one template, one prompt. Then see [[How To|How-To]] for the next steps.*

### Step 1: Make a wildcard

In the manager open **Docs → Quick start** and click **Create a starter wildcard**, or go to **Wildcards → New** and fill it in yourself. You get a "subject" wildcard with *a cat*, *a dog* and *a fox*, all equally likely. Change the options if you like, then click **Save**.

![The New wildcard form filled in by the button: a subject wildcard with a cat, a dog and a fox. Nothing is saved until you press Save.](Images/quick-start-starter.png)

*The New wildcard form filled in by the button: a subject wildcard with a cat, a dog and a fox. Nothing is saved until you press Save.*

### Step 2: Wire it up in ComfyUI

On the ComfyUI canvas:

1. **Add a WP Context.** Double-click the canvas and search "WP Context", or right-click → Add Node → wildcard-pipeline → WP Context.
2. **Add your wildcard to the context.** Click **Add module** on the WP Context and pick the "subject" wildcard you just saved.
3. **Add a WP Prompt Assembler** and wire the Context's `context` output into it. Type the template `A photo of $subject`.
4. **Wire the Assembler's `prompt`** into your CLIP Text Encode's text input.
5. **Generate.** Each run picks a subject and writes the prompt.

![The finished chain: a WP Context with one wildcard, a WP Prompt Assembler ('A photo of $subject'), CLIP Text Encode and KSampler.](Images/quick-start-graph.png)

*The finished chain: a WP Context with one wildcard, a WP Prompt Assembler ('A photo of $subject'), CLIP Text Encode and KSampler.*

### Step 3: See what was picked

> [!TIP]
> Wire a **WP Debug** to the Context's `context` output to see what `$subject` picked on each run.

### What to try next

Add more modules: a Fixed Values for a style that stays the same, a Combine to join two variables, or a Constraint so two picks agree. A WP Context Loop makes several variations in one Generate.
