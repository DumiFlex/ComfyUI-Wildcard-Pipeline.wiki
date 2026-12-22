# Set up a model

*Turn the assistant on, connect a server or API key, and pick a model.*

## Connect in four steps

1. Open **Settings → AI assistant** and switch on **Enable**.
2. Pick a **Provider**: Ollama, LM Studio, llama.cpp, Claude, OpenAI, or Other for any OpenAI-compatible server. The server address is filled in for you.
3. For Claude or OpenAI, paste your **API key**. A local server doesn't need one.
4. Pick a **Model** from the list your server reports, then press **Test connection**.

Test connection lists the models, asks the chosen one for a tiny answer and tells you whether it worked and how long it took. It also checks that the model has enough room (context) for the chat, and warns when it doesn't. A model that thinks even with thinking off (Inkling, some hybrids) uses up the tiny answer on its reasoning, so the test asks once more with room to think and says "thinks even with Off": give it a level instead of Off.

![Settings › AI assistant: the switch that turns it on, the provider buttons, and the server address, model and API key fields.](Images/ai-setup.png)

*Settings › AI assistant: the switch that turns it on, the provider buttons, and the server address, model and API key fields.*

> [!TIP]
> Load local models with at least 16k of context; that is the minimum. 32k or more is recommended for chats that take several steps, which often reach 20k to 26k on a 27B model. In LM Studio that's the Context Length in the model's load settings; load the model again after you change it.

## The basic settings

- **Enable**: Turns the assistant on. While it is off, the AI buttons are hidden and nothing is sent anywhere.
- **Provider**: Each provider remembers its own address, model and key, so you can switch back and forth. A key icon means a key is saved. The settings that depend on the model are kept for each model too (see below).
- **Server address**: Change it if your server runs on another port or machine. An address other than the usual ones has to be on your list of allowed servers: Settings shows the line to add and the file it goes in, `ai-allowed-servers.txt`. The same goes for the embedding server, SearXNG and the page reader.
- **API key**: Stored on the ComfyUI side and never shown again; Remove deletes it. A key is only sent to the address it was saved for.
- **Model**: Picked from your server's list (refresh after downloading a new one), or typed in.
- **Unload after**: For local servers: how long an idle model stays loaded, so ComfyUI gets the GPU memory back. From right after each answer up to 1 hour, or Custom.
- **About my library**: A short note (up to 600 characters) every chat, Draft with AI and Pack builder request reads. **Suggest** drafts one from your library. See [Chat](AI-Chat#about-my-library).
- **Thinking**: How much a thinking model reasons before it answers. The list only shows what the chosen model takes (see [Thinking per model](#thinking-per-model)). The same levels sit in the model chip in the chat header. For a small or medium local model, As the model does means Off, and a level you pick holds for the whole answer (switching between steps made LM Studio re-read the whole prompt).

Each setting shows its **Recommended** value under it, and lists mark the recommended choice. **Reset to recommended** puts every AI setting back after showing what will change; your provider, keys, addresses and chosen models stay as they are. Context is the one exception: Reset raises a window under 16k to 32k and leaves a bigger one alone.

**Kept for each model.** Thinking, Model size, Most context to use, Tool format, Sampling, Choose the tool first, Short tool list and Requests at once are saved for the provider and model you set them on, and Unload after for the provider. Switch from Claude at Medium thinking to a Qwen in LM Studio and you get the Qwen's own settings back, not Claude's. A model you haven't used yet keeps the provider's values but starts Thinking and Model size at automatic, since another model's level or size may not fit it. Permissions, web search, the About my library note and the chat display options are the same for every provider.

**Advanced settings.** - **Model size**: How much the assistant asks of the model. Small models (under 20B) get shorter instructions, smaller tool results and the extra help described on Troubleshooting. Automatic reads the size from the model's name; set it when the name doesn't say.
- **Most context to use**: Tokens of context the assistant uses. **Automatic** (the default) reads it from the model: LM Studio and llama.cpp give the window the model was loaded with, Ollama its trained length (capped at 32k, since Ollama reserves memory for the whole window), Claude and OpenRouter the size they list; when the server doesn't say, it uses 16384. Or pick a preset from 4k to 1M, or Custom up to 1M. 16k is the minimum and 32k is recommended for chats that take several steps. Ollama gets exactly this much, because its own default is far smaller and silently cuts the instructions off. Lower it if the model no longer fits on your GPU. A new chat also checks how much context the model really has and starts leaner when it is tight.
- **Tool format**: How the chat calls its tools. Native tool calls are what most models are trained for; JSON steps work with any model. Automatic uses JSON steps for small and medium local models (a 9B on LM Studio did twice as well that way) and for any server that refuses or garbles native calls. A chat keeps the format it started with.
- **Sampling**: Optional temperature, top K, top P, min P, repeat penalty and presence penalty, sent with every request (chat, Pack builder, Draft with AI) to a local or OpenAI-compatible server. Empty uses the server's own setting for the model (llama.cpp's, LM Studio's, Ollama's), which usually follows the model card for thinking and non-thinking. The assistant never sends a temperature or sampler of its own. Claude and OpenAI's own API get none.
- **Choose the tool first**: Off by default. A small or medium model names the tool it will call, then writes only that tool's arguments. Some models pick better this way; each step is a little slower.
- **Requests at once**: How many items the Pack builder has the model write at the same time. Automatic (the default) asks the server: Basalt, llama.cpp and LM Studio say how many requests they answer side by side, and up to 4 are used. A llama.cpp or LM Studio server gets no more than leave each request 8k of context. Cloud models get 3. Ollama doesn't say, so it gets 1: raise it here if you set `OLLAMA_NUM_PARALLEL`. A chat still works while a pack builds.
- **Debug log**: Off by default. Records every AI request you make in this browser: each model call with the prompt as sent, the reply, thinking, tool calls, tokens and errors. A Debug button (`<>`) in the top bar then lists the last 30 with **View** (the readable copy in a window), **Copy debug** (the same copy to paste into a bug report) and **JSON**. Each one is also saved as a file in the `ai-debug` folder next to your library (the newest 300 are kept). Images are left out (only their size is noted) and keys are hidden, but the copy holds your library's text, so look before you share it. Set `WP_AI_DEBUG=1` to record every request without a browser.
- **Embedding model**: Under Search. Turns on meaning search, so “warm colors” finds a wildcard of amber and crimson. Pick a small embedding model such as nomic-embed-text or embeddinggemma (Ollama) or text-embedding-3-small (OpenAI). Off by default; word search already covers most questions. Claude has no embeddings.
- **Embedding server**: Leave empty to use the server above. A llama.cpp server only serves embeddings when started with --embeddings, so run a second one and put its address here.
- **Library index**: How many items the chat's search index holds. It lives next to your library database (wildcard-pipeline.ai-index.db) and keeps itself up to date; Rebuild builds it again. When the embedding server stops answering (LM Studio closed, say), it says meaning search is paused and why, prints that once in the ComfyUI console, and tries again on its own after 30 seconds, then waiting longer each time up to 10 minutes. Word search keeps working meanwhile; Rebuild or a working Test connection tries at once. A chat message waits up to 3 seconds for its own search; past that it goes on with word search.

Keys from the environment work too: `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` only go to Claude's or OpenAI's own address; `WP_AI_API_KEY` goes to the provider's usual address, or to the one in `WP_AI_API_KEY_HOST`. Change the server address and a saved key stays saved but isn't sent until you paste it again or change the address back.

Test connection also shows how many tokens every new chat starts with (instructions, tool list and your library summary), and for small models it tries one tool step. If the server still says a request is too long, the chat tries once more with less and otherwise tells you how much context to load the model with.

OpenAI is reached through its Responses API, which its newest models need for tool calls; their reasoning is carried between steps in encrypted form.

## Thinking per model

The **Thinking** list only shows what the chosen model takes. A line under it says which kind of model it is.

- **On/off models** (Qwen 3 on LM Studio, most Ollama models) show As the model does, Off and On. A level you saved for another model counts as On here, and the list shows it that way, for example "High (means On)".
- **Models with levels** (Claude, OpenAI, OpenRouter, gpt-oss on Ollama, a llama.cpp model whose template takes `reasoning_effort`) show their own levels: Minimal, Low, Medium, High, Extra high or Max.
- **Models that must think** (the newest Claude and GPT) have no Off. Off asks for their lowest level instead.
- A level the model doesn't have becomes the nearest one it does.

The model chip in the chat header shows the same choices as a strip of levels, from three (Auto, Off, On) up to eight (Min to Max).

### Thinking levels by hand

When the list is wrong for a model (a llama.cpp fork whose template takes levels the server doesn't report, say), **Thinking levels** under the Thinking row lets you set them yourself, as DeepSeek Harness does. Each row is a level and the request fields it sends, as JSON: `{"reasoning_effort": "low"}`, `{"chat_template_kwargs": {"enable_thinking": false}}`. **Fill from…** starts from what the model takes now or from a preset (OpenAI-style effort, template effort, template on/off switch, OpenRouter), and **Use the detected levels** goes back. The rows remember the preset they came from: change a level (High to Extra high) and its row is rewritten the same way, and **Add a level** fills the new row in; a row you edited by hand keeps what you wrote. A row with a problem says so and nothing is saved until every row is valid. Up to 8 levels, saved per model, for LM Studio, llama.cpp, OpenRouter and other OpenAI-compatible servers. The Thinking list and the chat's picker then show your levels, with "Levels you set by hand" under them.

The assistant fixes two problems by itself:

- If the server refuses a value, it asks again without it and remembers that for the model.
- If thinking uses up a whole reply, it asks again with thinking off. It keeps thinking off for that model until you change Thinking.

A local server that lists its models' efforts in `/v1/models` (`reasoning.supported_efforts`, as Basalt does) is read from that list first, and its levels go out as `reasoning_effort` (Off as `none`). Otherwise the assistant reads llama.cpp's chat template from `/props`.

### Thinking levels with LM Studio

LM Studio only turns thinking on or off. It never hands a level to the model's chat template. So Qwen 3.8, whose template has low, medium and xhigh, always runs at xhigh, whatever you pick.

You can fix that with a small `model.yaml` file. It adds the level as a setting LM Studio knows about.

1. Make a folder `~/.lmstudio/hub/models/<you>/<name>/` (on Windows `C:\Users\<you>\.lmstudio\hub\models\...`).
2. Put a `model.yaml` in it. `base` names the GGUF you already have: its Hugging Face `<user>/<repo>`, in lowercase for the key.
3. Add two `customFields` entries. You need both:
   - **Enable Thinking**: a `boolean` whose effect sets the template variable `enable_thinking`. Without it, LM Studio can't turn thinking off for this model.
   - **Reasoning Effort**: a `select` with low, medium and xhigh, whose effect sets `reasoning_effort`.
4. Copy your model's load settings into `config`. The new entry doesn't take the old one's settings, and without them the first answer can be slow enough to time out.

```yaml
model: me/qwen3.8-27b-effort
base:
  - key: some-user/some-qwen3.8-27b-gguf   # <user>/<repo> of your GGUF, lowercase
    sources:
      - type: huggingface
        user: some-user
        repo: Some-Qwen3.8-27B-GGUF
metadataOverrides:
  domain: llm
  architectures: [qwen35]
  compatibilityTypes: [gguf]
  reasoning: true
  trainedForToolUse: true
config:
  load:
    fields:
      - key: llm.load.contextLength
        value: 32768
      - key: llm.load.numParallelSessions
        value: 1
      - key: llm.load.llama.kCacheQuantizationType
        value: { checked: true, value: q4_0 }
      - key: llm.load.llama.vCacheQuantizationType
        value: { checked: true, value: q4_0 }
  operation:
    fields:
      - key: llm.prediction.reasoning.budgetTokens
        value: { checked: true, value: 2048 }
customFields:
  - key: enableThinking
    displayName: Enable Thinking
    description: Think before replying
    type: boolean
    defaultValue: true
    effects:
      - type: setJinjaVariable
        variable: enable_thinking
  - key: reasoningEffort
    displayName: Reasoning Effort
    description: How much the model thinks
    type: select
    options:
      - { label: Low, value: low }
      - { label: Medium, value: medium }
      - { label: XHigh, value: xhigh }
    defaultValue: xhigh
    effects:
      - type: setJinjaVariable
        variable: reasoning_effort
```

LM Studio picks it up without a restart. It shows as a second model on top of the same file: nothing is copied and the chat template is the same. Pick the new one in Settings › AI assistant, and Thinking lists Off, Low, Medium and Extra high. Load only one of the two at a time, because each load takes its own GPU memory.

A level only counts while thinking is on. In LM Studio's own chat, its Thinking switch must be on too, or the model doesn't think at any level.

llama.cpp server hands the level straight to the template, so there the plain model works without any of this.

## Which model

**Settings › AI assistant › Suggested models** lists picks for the provider you chose. Only the ones marked **Tested** were tried with Wildcard Pipeline; the rest come from benchmarks and community reports.

- **Claude or OpenAI** are good for organizing, rules and safe packs (GPT-6 Luna is plenty; GPT-6.1 Sol costs more and isn't needed). They don't allow explicit writing.
- **OpenRouter** reaches many more models, most paid with credits, including unmoderated ones.
- **Your own server**: the local suggestions below come in two groups. A model for NSFW packs must both not refuse and know the words. "Heretic" and "abliterated" builds are the original model with refusals removed; heretic ones keep more of the original. None is proven to know Danbooru tags, so check a draft before relying on it.

**For the chat and packs.** Uncensored and good at following instructions and tool calls. Any of these can be your only model.

- **Qwen4 35B A3B** (8 GB GPU + 32 GB RAM): The one we use most, tested on everything: chat, packs, the Draft with AI panels and agents. Mixture of experts (about 3B active), so it runs on small cards with most of it in system RAM. For explicit packs, use an abliterated build or an abliteration vector.
- `hf.co/filvyb/Qwen3.5-9B-heretic-v2-GGUF:Q4_K_M` (8 GB GPU): One uncensored model on 8 to 12 GB, or beside ComfyUI. Hugging Face
- `hf.co/0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF` (16-24 GB GPU): Dense: the most careful at following instructions, but it needs a 16 to 24 GB card and is slower than the 35B A3B. IQ3_M (12.58 GB) fits 16 GB, Q4_K_M (16.55 GB) is for 24 GB. Hugging Face

**For writing options.** Fine-tuned on explicit creative writing. They can't call tools, so keep them for drafting.

- `HammerAI/cydonia-v4.3:24b-q4_K_M` (16 GB GPU): Explicit writing that follows instructions (Mistral Small 24B). No tools, so drafting only. Ollama · Hugging Face
- `HammerAI/gemma-4-31b-heretic` (24 GB GPU): The most knowledgeable uncensored writer (Gemma 4 31B). Ollama · Hugging Face

Install one in Ollama with `ollama pull` and the name above, or download it from Hugging Face for LM Studio or llama.cpp.

> [!TIP]
> With two models, keep a writer selected for drafting and switch to a builder when you organize, chat or build a whole pack.

> [!WARNING]
> In Ollama, a Qwen 3.5 / 3.6 model pulled straight from Hugging Face (`ollama pull hf.co/…`) misses Ollama's tool-call reader, so tool calls can come back as plain text. Fix: make a file named `Modelfile` holding `FROM hf.co/<repo>:<quant>`, `RENDERER qwen3.5` and `PARSER qwen3.5`, run `ollama create my-model -f Modelfile` and pick `my-model`. For Gemma 4 use `RENDERER gemma4-large` (or `gemma4-small` below 12B) and `PARSER gemma4`. Ollama's own `qwen3.5` and `gemma4` models already have it.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
