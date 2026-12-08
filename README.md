# nano-banana-3-best-practices

An agent skill that makes coding agents prompt Google's Nano Banana 3 (`gemini-nano-banana-3`) properly: pick the task, set the parameter that does the mechanical work, then write the prompt.

```
npx skills add CloudAI-X/nano-banana-3-best-practices
```

Works with Claude Code, Codex, Cursor, Gemini CLI and every other agent the [skills](https://skills.sh) CLI supports.

## What the agent learns

- Which lever fits which job: transparent background, hard mask, soft mask, multi-turn edit, layer decomposition, object cutout, layered SVG, upscale, search grounding.
- What belongs in a parameter and never in the prompt (ratio, size, thinking level, transparency).
- How to write the prompt for each: scenes in sentences, quoted copy with a font, references with a stated role, edits that say what stays.
- The traps Google documents: "checkerboard" paints squares into a transparent PNG, a described background leaves fringes on a cutout, text on an upscale request returns 400, `max_output_tokens` breaks image requests.
- Request shapes for every task in `references/requests.md`.

## Sources

Built from Google's own pages, read on 2026-12-09:

- [Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)
- [Nano Banana image generation, Gemini API docs](https://aistudio.google.com/docs/image-generation)
- [Gemini Nano Banana 3 model page](https://aistudio.google.com/docs/models/gemini-nano-banana-3)
- [The ultimate Nano Banana prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)

Not affiliated with Google. If a page and the skill disagree, the page wins; open an issue.

## License

MIT
