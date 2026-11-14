# Wildcard Pipeline

Wildcard Pipeline builds a different prompt every run from lists and rules you set up once. Pick a subject, an outfit and a place at random, make the picks fit together, and get a matching negative prompt, all inside ComfyUI.

![A finished pipeline](Images/introduction-graph.png)

*A WP Context holding the Starter set bundle, then WP Prompt Assembler, CLIP Text Encode and KSampler.*

## Start here

- **[[Quick Start]]**: your first working pipeline in a few minutes.
- **[[Video tutorials|Video-Tutorials]]**: every feature shown in narrated videos, in six YouTube playlists.
- **[[How to|How-To]]**: make variations in one click, make two picks agree, keep something the same, share a pack.
- **[[Troubleshooting]]**: something prints nothing, never changes, or won't install.

## Reference

- **[[Nodes]]**: every WP node, what it does and how to wire it.
- **[[Modules]]**: wildcards, fixed values, combines, derivations, constraints, bundles and templates.
- **[[Concepts]]**: the `$variable` syntax, seeds and loops, constraints, negatives, warnings and a glossary.
- **[[AI assistant|AI-Assistant]]**: the optional assistant that works with a model you choose.

The same docs are built into the extension: open the manager and click **Docs**, or press **?** on any WP node. The built-in docs also have three longer guides: recommended pack structure, writing prompts for your model, and adult (NSFW) packs.

## How it fits together

1. In the **manager** you build modules: a wildcard of hair colours, a fixed style, a rule that adds a scarf in winter.
2. On the canvas a **WP Context** holds those modules and rolls them every run into `$variables`.
3. A **WP Prompt Assembler** fills your template, such as `a photo of $subject, $style`, and gives you the prompt and its negative.

## Links

- 📦 [Main repository](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline)
- 💬 [Discord](https://discord.gg/BFYR9WQdVR)
- 💭 [Discussions](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/discussions)
- 🐛 [Report an issue](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/issues)
- 📝 [What changed in 2.21](Changes-in-2.21)
