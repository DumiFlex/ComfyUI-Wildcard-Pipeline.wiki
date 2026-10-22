# Web search and tag lookup

*Let the assistant search the web or Danbooru, and use your tag list and LoRAs.*

## Set up web search

Open **Settings › AI assistant › Web search** and pick an engine:

- **SearXNG**, your own server. Add `json` to `search.formats` in its `settings.yml`, or it refuses the chat's searches.
- **Brave Search**, **Tavily** or **Kagi** with a key. The key stays on the ComfyUI machine and only goes to that engine.

Once set up, the assistant searches when references would help (a character's outfit, an art style, a new model's tags), not only when you ask. It takes effect in open chats from the next message.

## It asks first

Every search shows the exact words it wants to search for, with **Allow once**, **Allow for this chat** (no more asking in this chat for the next 8 hours) and **Deny**. Only the search words leave your PC. Five short results come back, and the assistant cites them as [1], [2] with the link.

When a result's snippet isn't enough, it can ask to **read that page**. It only reads links its own allowed searches returned, never another address, and asks first.

- **Built in**: The default. ComfyUI fetches the page and keeps its visible text (a few thousand characters). It never opens an address on your own network. Pages that need JavaScript, a login or a browser check give little.
- **Crawl4AI / Firecrawl**: Your own server (or Firecrawl's hosted API with a key) renders pages in a real browser first.
- **Off**: No page reading.

> [!WARNING]
> **Don't ask before web calls** skips the Allow card for searches, page reads and Danbooru lookups. You still see each one above the answer, but a web page or an item could then steer what the chat sends out.

Turning a web feature on shows a short note of what leaves your machine. **Got it** hides it, and **Show dismissed notices again** brings it back.

## Danbooru tag lookup

Off by default. When on, the chat can ask danbooru.donmai.us about one tag: post count, category, alias, what it implies, its wiki text and the tags used with it most. It reads tags and wiki pages only, never posts or images, waits a second between requests and asks you each time.

## Your tags, LoRAs and embeddings

While an autocomplete source is on (**Settings › Autocomplete**), the chat and the pack builder can look in your downloaded **Danbooru tag list** (real spellings and post counts), your **LoRA** files and your **embeddings**. This stays on your PC, apart from what the model reads. For spellings and post counts the chat uses this list instead of the Danbooru lookup.

The assistant also knows how the nodes work (the Loop's `$iteration`, sweeps and holds, Injector rows, WP Model Info's `$model_family`, `$model_variant` and `$model_name`, the Image Filter). With the canvas open in another tab, it knows which variables your canvas sets at run time, so a pack reading them isn't flagged.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
