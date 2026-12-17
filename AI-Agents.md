# AI agents (MCP)

*Let a coding agent (Claude Code, DeepSeek Harness, any MCP client) read, check, run and safely change your workflows and library, without ComfyUI running.*

## What it's for

Agents that edit a workflow file by hand break it in ways you only see when you load it: a cut context wire, a constraint above its source, two rows with one id, a bundle split in half. The extension ships an **MCP server** that gives an agent the same view of a workflow the canvas has, runs its WP nodes for real without a model or GPU, and makes every edit through operations that keep ids, bundles and the chain whole. It runs on its own: ComfyUI doesn't need to be open.

This is separate from the [AI assistant](AI-Assistant) inside the manager. The assistant works on your library in the app; the MCP server is for agents you run yourself on your files.

## Set it up

Install the `mcp` package into the Python ComfyUI uses (the portable build's `python_embeded`, or the venv or conda env you start ComfyUI from), then add the server to your agent. The built-in docs page **AI assistant › AI agents (MCP)** shows the install command and the MCP config already filled in with your install's own Python and extension folder; copy them from there. They look like this:

```
"C:/ComfyUI/python_embeded/python.exe" -m pip install "mcp>=2.3"
```

```json
{
  "mcpServers": {
    "wildcard-pipeline": {
      "command": "C:/ComfyUI/python_embeded/python.exe",
      "args": ["C:/ComfyUI/ComfyUI/custom_nodes/ComfyUI-Wildcard-Pipeline/wp_agent", "mcp"]
    }
  }
}
```

The same page has a **Prompt for your agent**: paste it into Claude Code, DeepSeek Harness or another agent that can run commands, and it installs the package, adds the server to its own config and writes the skill.

It uses the same library as ComfyUI; add `"--library", "<file>"` to the args to use another one. Add `"--allow-write"` to let the agent save modules and bundles to the library; without it the library is read-only and the agent can only change workflow files. Add `"--root", "<folder>"` (more than once for more folders) to keep the workflow tools to those folders; without it they open any path they're given. With Node.js on the PATH the checks include everything the canvas flags; without it the structure checks still run.

> Give the agent the skill too: `python wp_agent skill --to <skills folder>` writes `wildcard-pipeline/SKILL.md` there (Claude Code reads `~/.claude/skills`). It tells the agent to use the tools instead of editing JSON, the order to work in, and the five rules that break workflows.

## The tools

- **wp_guide**: Short teaching cards (the context chain, why order matters, ids, bundles, frames, each module kind with a working example), any built-in docs page, and a search of the docs.
- **wp_library**: Search the library, read a module or bundle (or a module that lives only in a workflow), and see which modules write and read each $variable.
- **wp_workflow_inspect**: The chain in run order: each WP node, what feeds it, and every row of a Context with its bundle and the variables it writes and reads.
- **wp_workflow_check**: Everything wrong with a workflow, with a fix for each: structure (ids, bundles, payloads the engine refuses, nodes that reach no Assembler, two $variables written with nothing between them) and what the canvas would flag.
- **wp_workflow_run**: Runs the workflow's WP nodes with no model, sampler or image: the prompt and negative each Assembler makes per frame, warnings, and any input it had to guess (a seed from another node, the checkpoint for Model Info), which the agent can set.
- **wp_order_explain**: For one row: where its reads are written and its writes are read, up and down the chain, and the rows it may move to.
- **wp_workflow_edit**: Changes a workflow through operations (add, move, remove or switch off a module or bundle, rename a binding, set the settings of one row (such as holding its pick across frames), set a widget, rename a node, add a WP node into the chain, wire two nodes, add the image half after the Assembler: checkpoint, encodes, sampler, decode and save, with WP Model Info reading the checkpoint). It makes every id, keeps bundles whole, re-checks, refuses an edit that adds a problem, and writes a copy named `<name>.edited.json`; later edits of that copy update it.
- **wp_test**: The Test Runner: runs library modules on many seeds and counts what each variable becomes, with stand-ins for a Loop, Toggles, Sliders, Seeds, Model Info, an Injector or plain values.
- **wp_library_write**: Saves modules and bundles to the library, checked by the engine, with ids the library makes. Only with `--allow-write`.

## From the command line

The same runner and checks work without an agent, handy before you load a workflow someone sent you. Run them from the extension's folder, with the Python ComfyUI uses:

```
python wp_agent check "My workflow.json"
python wp_agent run "My workflow.json" --runs 5 --counts
python wp_agent skill --to ~/.claude/skills
```
