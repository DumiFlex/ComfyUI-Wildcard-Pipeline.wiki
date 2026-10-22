# AI assistant

The assistant is optional and off by default. You bring the model: one on your PC (Ollama, LM Studio, llama.cpp or any OpenAI-compatible server) or the Claude or OpenAI API with your own key.

*Optional and off by default: what the assistant does and where to start.*

## What it does

The assistant uses a model *you* bring: one running on your own PC (Ollama, LM Studio, llama.cpp or any OpenAI-compatible server) or the Claude or OpenAI API with your own key. Wildcard Pipeline ships no model and sends nothing anywhere until you turn the assistant on.

Once it's on, you can:

- **Draft in the editors.** Press **AI** in any editor to write new wildcard options, rules, fixed values, combines or templates, or to rewrite, retag and re-weight what's there.
- **Chat.** Ask about your library or how something works, or ask for a change. Every change comes back as a card you apply or dismiss.
- **Build a whole pack** from one description: the wildcards, rules, template and a bundle, tested on the engine before you install them.
- **Organize your library:** descriptions, tags, categories and ratings.
- **Ask about a Test Runner run:** why an option never comes up, or how to fix a warning.
- **Look things up** on the web or on Danbooru, if you set that up. It asks before each search.

> [!TIP]
> Every request includes the item's name, description and tags, so a good description points the model the right way.

## Start here

1. [Set up a model](AI-Setup): pick a provider and a model, then press **Test connection**.
2. Open a wildcard and press **AI** above its options. [Draft with AI](AI-Drafts) shows the rest of the editor tools.
3. Press **AI** in the top bar to open the [chat](AI-Chat).
4. When you're ready for more, try the [Pack builder](AI-Pack-Builder).

## You stay in control

- Nothing is saved until you press **Apply**, **Add** or **Save**. Most changes have **Undo**.
- It can't delete anything unless you allow it in Settings, and every delete asks you first.
- It only goes online through web search, and asks before each search.

Details are on [Privacy and safety](AI-Privacy).

## Which model?

Any model can draft options. Rules, chat and the pack builder need a model that follows instructions well. A 9B model on a 16 GB card can run the chat. Claude and OpenAI don't write explicit content, so for NSFW packs run an uncensored model yourself. [Set up a model](AI-Setup) lists suggestions, and [Troubleshooting](AI-Troubleshooting) helps when a small model struggles.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
