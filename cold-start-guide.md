# Cold Start Guide

The fastest path from zero to a working persona.

---

## Option A — Generator-assisted (recommended)

Load the generator skill into Claude and let it walk you through extraction.

**For your own persona**:
1. Open a new Claude session
2. Load [`generate/persona-generation/SKILL.md`](generate/persona-generation/SKILL.md) — copy its contents and paste as your first message, or install it as a skill
3. Choose Express or Rigorous mode
4. Follow the prompts
5. At the end, ask: "Produce the complete SKILL.md output now"
6. Save the output as `SKILL.md` in a new folder (e.g., `my-persona/SKILL.md`)
7. Install in your Claude skills directory

**For a public figure**:
1. Open a new Claude session
2. Load [`generate/persona-generation-public/SKILL.md`](generate/persona-generation-public/SKILL.md)
3. Tell it who you're building and share your source material
4. At the end, ask: "Produce the complete SKILL.md output now"
5. Save and install

---

## Option B — Manual (fill in the template)

If you'd rather build it yourself without a guided session:

1. Copy the appropriate blank template from `templates/`
2. Fill in every `[Replace with...]` section
3. Check your output against `packaging-rules.md` before installing
4. Install

Manual takes longer but gives you more control over exactly what goes in.

---

## Installing your persona

**Find your skills directory**:
```bash
find ~ -type d -name "skills" -path "*/Claude/*" 2>/dev/null
```

**Create a folder and drop in your SKILL.md**:
```bash
mkdir -p "[your-skills-path]/my-persona"
cp path/to/your/SKILL.md "[your-skills-path]/my-persona/SKILL.md"
```

Restart Claude. Your persona should appear in your skills list.

---

## First session with your new persona

Load your persona and give it a real task — not a test, an actual piece of work you need to do.

Watch for:
- Does it stay quiet in your strong domains? (Good sign)
- Does it flag something in a weak domain you were about to gloss over? (Excellent sign)
- Does it feel like it knows you, or like it's reading from a script? (If the latter, the specialty inventory needs work)

If it feels off, go back to the generator and add more data. Rigorous mode typically produces a better result than Express on the first try.

---

## Maintenance

Personas degrade when your patterns change and the file doesn't. Plan to revisit:
- Every 6-12 months
- After a major role or context shift
- When you notice the persona keeps getting things wrong

When you update: add a new entry to the Patch Log. Don't overwrite old entries. A persona with a revision history is more trustworthy than one that looks frozen in time.
