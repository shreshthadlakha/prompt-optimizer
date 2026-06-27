# Prompt Optimizer ✦

A rule-based prompt linter for ChatGPT and Claude.
Paste your raw prompt, get back a leaner, sharper version —
with a line-by-line explanation of every change and why it was made.

---

## What it does

Runs five passes on your prompt:

1. **Filler removal** — strips greetings, sign-offs, hedging words, politeness phrases
2. **Vague word detection** — flags non-specific words and suggests replacements
3. **RTFC analysis** — checks for Role, Task, Format, Constraints (the four elements of an effective prompt)
4. **Restructuring** — infers and adds a missing role, flags absent format/constraint specs
5. **Change log** — explains every change with a one-line reason

Zero API keys. Zero cost. 100% client-side.

---

## Run locally

```bash
npm install
npm run dev
```

---

## Stack

React 18 + Vite. Zero runtime dependencies beyond React itself.
No backend. No API keys. No tracking.
