# Packaging Rules

Your generated SKILL.md needs to pass these checks before installing. Two minutes now saves a confusing error later.

---

## Checklist

**1. Starts with `---`**
The very first line must be `---`. No blank lines before it, no spaces.

**2. Has `name:` and `description:` fields**
Both required. Name in kebab-case. Description as one paragraph.

**3. Description ≤ 1000 characters**
Check yours:
```bash
python3 -c "
import re
txt = open('SKILL.md').read()
m = re.search(r'^description:\s*(.+)$', txt, re.MULTILINE)
print(len(m.group(1)), 'chars')
"
```
If over 1000: trim in this order — sub-domain lists first, dated details second, redundant adjectives third.

**4. No `#` after a space in the description**
`episode #2219` → becomes a YAML comment, silently truncates your description. Write `episode 2219` instead.

**5. No `: ` (colon + space) inside the description**
Interpreted as a YAML key-value separator. Rewrite the phrase to avoid it.

**6. Has a Patch Log section**
Even if it's just the initial entry. A skill with no history looks abandoned.

**7. Has a Coexistence Protocol block**
Required if you ever want to run this alongside another persona. Include it by default.

---

## Quick pre-install check

```bash
# Check description length
python3 -c "import re; txt=open('SKILL.md').read(); m=re.search(r'^description:\s*(.+)$', txt, re.MULTILINE); print(len(m.group(1)),'chars')"

# Check for YAML landmines
grep -n " #\|: " SKILL.md | head -10

# Check it starts with ---
head -1 SKILL.md
```

All clear? Install it.

---

## Safe characters in the description

These work: `— ( ) ; , / & + = " '`

These break things: `#` after space, `: ` (colon-space), unbalanced `[ ]` or `{ }`
