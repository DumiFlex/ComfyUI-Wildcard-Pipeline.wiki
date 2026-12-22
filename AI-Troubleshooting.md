# Troubleshooting

*Fixes for common assistant problems, and how it helps small local models.*

## Common problems

- **It can't connect**: Press Test connection in Settings › AI assistant. Check the server is running and the address and port are right. A saved key is only sent to the address it was saved for, so paste it again after changing the address.
- **This server isn't on your allowed list**: The assistant only calls servers you approved. Copy the line Settings › AI assistant shows into `ai-allowed-servers.txt` (the path is shown too), save the file and press Check again. An address you used before this check was added needs it once.
- **Refused when using a domain**: Requests that don't come from a local address are refused. If you reach ComfyUI through your own domain name, add it to WP_AI_ALLOWED_HOSTS and restart ComfyUI.
- **Tool calls show as text**: In Ollama, Qwen 3.5 / 3.6 models pulled from Hugging Face miss the tool-call reader. Make a Modelfile copy as described on Set up a model.
- **It forgets or ignores instructions**: The model probably has too little context. Load it with at least 16k, or 32k for chats that take several steps (LM Studio: Context Length in the load settings). Ollama gets the Most context to use setting. Test connection warns when it is too small.
- **The reply ends with “Cut off”**: The model reached its output limit. Thinking models can spend it all before they answer. Answers asked with a thinking level get extra room for the reasoning (up to 32k, at most half the context window). If one is still all thinking, the assistant asks again with thinking off and keeps it off for that model until you change Thinking. You can also set Thinking to Off or Low yourself.
- **A thinking level does nothing**: The server may not hand the level to the model. LM Studio only turns thinking on or off, so a Qwen 3.8 model thinks the same at every level. See [Thinking levels with LM Studio](AI-Setup#thinking-levels-with-lm-studio) for a small file that fixes it.
- **It's slow**: Turn Thinking off, use a smaller model, or keep the model loaded longer with Unload after. A pack takes one request per item, so a few minutes with a local model is normal.
- **Answers are poor or it gets stuck**: Use a builder model for chat, rules and packs. Check Model size matches your model. Try Choose the tool first under Advanced. If you also have a cloud provider set up, the chat says once when switching would likely help.
- **The image button is off**: Your server says the model can't see images. Pick a vision model.
- **A card says it's out of date**: The item changed after you asked. Ask again for a fresh card.
- **The answer stopped because the model was repeating itself**: It wrote the same passage over and over twice in a row. Try again, ask for one part at a time, or pick another model. If it happens often, look at the sampling set on your server or under Settings › AI assistant › Advanced: a very low temperature makes models repeat themselves. Drafts and the Pack builder are watched the same way. A server that can't stream its answers can't be watched; there the output limit ends it.
- **Try again is unavailable**: Undo the changes you applied from that answer first.
- **Tracing a wrong answer**: Turn on Debug log in Settings › AI assistant › Advanced and ask again. The Debug button in the top bar then lists the request with every model call it made; Copy debug gives the prompt as sent, the reply, thinking and tool calls to paste into a bug report.
- **Explicit content is refused**: Claude and OpenAI don't allow explicit writing. Run an uncensored model yourself or use an unmoderated OpenRouter model.

## Small local models

A 9B model on a 16 GB card can run the chat. With **Model size** on small or medium, the assistant works differently so a small model makes fewer wrong turns. You don't need to do anything for this.

**What changes for small and medium models.** - **Fewer tools at a time.** The model starts with the tools for the page you're on (medium models also get the wildcard, rule, constraint and test tools everywhere) and loads more one group at a time. On a local server each step also offers a shortlist of tools that fit your message. Every tool says when to use it, which look-alike to use instead, and shows a sample call.
- **Decide, then write.** Each step first decides what to call next, then writes the reply with the tools out of reach, so it can't stop halfway to ask. Tool steps run with thinking off.
- **One item per step.** A request for several items is listed first and then made one per step, with the code keeping count.
- **Worked examples.** The model gets up to three calls that worked for similar requests: from cards you applied (kept in `ai-examples.json` beside `ai.json`) plus a few built-in ones.
- **Recipes.** Common asks (an option never comes up, fixing warnings, negatives, weights, how-to questions) come with a short list of steps, and a docs question can be answered with one **explain** call.
- **A progress note.** Each later step gets one line saying what the answer has done so far.
- **Shorter memory.** The chat is summarised sooner (at half the window for a small model).
- **JSON steps.** Tool format Automatic uses JSON steps, where the server also checks each call's arguments as the model writes them.

Test connection tries one small-model tool step and says whether it worked.

---

**AI assistant pages:** [AI assistant](AI-Assistant) · [Set up a model](AI-Setup) · [Draft with AI](AI-Drafts) · [Chat](AI-Chat) · [Pack builder](AI-Pack-Builder) · [Organize and import](AI-Organize-and-Import) · [Web search and tag lookup](AI-Web-Search) · [Privacy and safety](AI-Privacy) · [Troubleshooting](AI-Troubleshooting)
