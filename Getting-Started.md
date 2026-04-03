# Getting Started

Build your first prompt generation pipeline with Wildcard Pipeline.

## Installation
Follow the instructions in the [README installation section](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline#installation) to get the nodes running in your ComfyUI environment.

## Create a Wildcard File
Wildcards are stored as JSON files in `data/wildcards/`. Each file defines a set of options with optional weights and tags.

Example (`data/wildcards/location.json`):
```json
{
  "name": "location",
  "version": "1.0",
  "options": [
    { "value": "misty forest", "weight": 80, "tags": ["nature", "dark"] },
    { "value": "urban rooftop", "weight": 50, "tags": ["urban"] },
    { "value": "desert canyon", "weight": 30, "tags": ["nature"] }
  ]
}
```

## Add WildcardPipeline Node
Search for **WP_WildcardPipeline** in the ComfyUI search menu. This node is the engine that processes your logic.

The `module_config` widget allows you to build your pipeline visually. You can drag to reorder modules and add new ones using the picker.

## Build a Simple Pipeline
A typical pipeline sequence looks like this:

1. **Wildcard Module**: Selects a value from your wildcard file.
   ```json
   { "type": "wildcard", "source": "location", "capture_as": "$location" }
   ```
2. **Combine Module**: Merges the selected value into a larger template.
   ```json
   { "type": "combine", "template": "A cinematic shot of $location", "capture_as": "$prompt" }
   ```

## Connect PromptAssembler
The `WildcardPipeline` node outputs a `PIPELINE_CONTEXT`. Connect this to a **WP_PromptAssembler** node.

In the `PromptAssembler` template field, use the `$variable` syntax to resolve your captured variables:
- Template: `$prompt, highly detailed, 8k`
- Result: `A cinematic shot of misty forest, highly detailed, 8k`

Use `$$` to escape a literal dollar sign.

## Manager SPA
Instead of editing JSON files manually, you can use the built-in Manager SPA. While ComfyUI is running, navigate to `/wp/` in your browser (e.g., `http://127.0.0.1:8188/wp/`).

The manager provides a clean interface for:
- Managing wildcard collections
- Defining weight-modifying constraints
- Designing reusable pipeline configurations
