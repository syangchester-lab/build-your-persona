# build-your-persona

> *Stop explaining yourself to your AI. Build one that already knows.*

This is a generator toolkit. Clone it, follow the process, end up with a `SKILL.md` file — an installable AI thinking partner calibrated to how *you* specifically reason.

No PhD required. No fine-tuning. No expensive setup. Just an honest look at how you actually think, and a structured way to capture it.

---

## Two things you can build

### 🧠 Your own persona
An AI that knows your reasoning patterns, your blind spots, your shortcuts. Loads in any Claude session and monitors your cognitive trajectory — stepping in when it matters, staying quiet when it doesn't.

→ Start here: [`generate/persona-generation/SKILL.md`](generate/persona-generation/SKILL.md)
→ Blank template: [`templates/private-persona-blank.md`](templates/private-persona-blank.md)

### 🎙️ A public figure's stance model
An AI that argues the way a specific expert would — built from their public writing, talks, and interviews. Use it as a sparring partner or bring it into a multi-perspective thinking session.

→ Start here: [`generate/persona-generation-public/SKILL.md`](generate/persona-generation-public/SKILL.md)
→ Blank template: [`templates/public-stance-blank.md`](templates/public-stance-blank.md)

---

## How it works in 3 steps

**Step 1 — Collect your data**
For your own persona: answer 5 questions about how you think (or better — supply real transcripts, decisions, written work).
For a public figure: gather their papers, interviews, talks.

**Step 2 — Run the generator**
Load the appropriate `SKILL.md` from `generate/` into a Claude session and follow the prompts. The generator extracts patterns, builds your inventory, and produces a packaged skill file.

**Step 3 — Install and use**
Drop the output `SKILL.md` into your Claude skills folder. Done. Your thinking partner is live.

---

## What you get

A persona that:
- Knows which domains you're strong in (and stays quiet there)
- Flags when you're operating outside your expertise on something that matters
- Resurfaces concerns you set aside but didn't resolve
- Never tells you what to decide — only helps you see how you're deciding

See it in action: [mind-partner](https://github.com/syangchester-lab/mind-partner) — the companion framework showing what a full persona system looks like once it's built.

---

## Structure

```
build-your-persona/
├── generate/
│   ├── persona-generation/       ← load this to build your own persona
│   └── persona-generation-public/← load this to build a public stance model
├── templates/
│   ├── private-persona-blank.md  ← fill this in manually if you prefer
│   └── public-stance-blank.md    ← blank public stance template
├── cold-start-guide.md           ← step-by-step walkthrough
└── packaging-rules.md            ← formatting rules for the output SKILL.md
```

---

## Compatibility

Designed for Claude (Anthropic). The generator skills run in Claude sessions. Output files are compatible with Claude's skill installer format.

The methodology is model-agnostic — if you want to adapt the templates for another LLM, the structure translates directly.

---

## Related

- **[mind-partner](https://github.com/syangchester-lab/mind-partner)** — the companion framework: recipes, examples, multi-persona Symposium methodology, and more.

---

## License

MIT. Build your persona, share the framework, do what you want with it.

---

Built by [Michael Yang](https://github.com/syangchester-lab)
