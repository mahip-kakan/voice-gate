# Voice Gate

A **taste compiler** for Claude Code, Cursor, and any agent that loads `SKILL.md`.

It does not guess whether a human wrote the draft. It does not “humanize” into a fake personality. It checks named tells, preserves *your* voice samples, and refuses to invent a claim to fill a hollow sentence.

Install the skill, paste 2–3 unedited samples of how you actually write, then run:

```
/voice-gate is this slop? [draft]
/voice-gate [draft]
```

Detect quotes every tell. Edit makes the minimum change and prints a **receipt** (what changed, what was left hollow).

## Why this exists

Most slop tools are a public word list. That makes every repo sound the same.

Voice Gate is the opposite: **your samples are the spec.** If you have not pasted samples, it stops and asks. Matching “generic professional English” is a fail.

## Two jobs

| Command | What you get |
|---|---|
| Detect | Named pattern, quoted line, one-line fix. No rewrite. No AI-detector score. |
| Edit | Same draft, sharper, in *your* register. Hollow spans flagged `[NEED: …]`, never filled with invented facts. |

## Install

```bash
git clone https://github.com/mahip-kakan/voice-gate.git
cp -R voice-gate/skills/voice-gate ~/.claude/skills/voice-gate
```

Cursor: copy `skills/voice-gate` into `.cursor/skills/`. Then add 2–3 raw writing samples to `voice/SAMPLES.md` (or point the skill at your own `references/voice.md`).

## What it catches (examples, not a closed list)

- Binary contrast: “It’s not X. It’s Y.”
- Throat-clearing: “Here’s the thing,” “Let me be clear”
- Colon-reveal as fake insight
- Importance puffery: pivotal, testament, groundbreaking
- Weasel attribution: “experts agree,” “studies show” with no name
- Banned filler: leverage, synergy, robust, streamline, seamless, cutting-edge, delve
- Uniform sentence length and bullet addiction where a paragraph should exist

The list is a **candidate surfacer**. Your samples decide what stays.

## Receipt (edit mode)

```
WHAT CHANGED
- Cut binary contrast in graf 2
- Replaced “seamless experience” with the actual action

LEFT HOLLOW
- [NEED: the number from finance] — did not invent a metric

VOICE LOCK
- Matched short sentences + lead-with-recommendation from samples
```

If it cannot name three voice signals from your samples, it must not edit. Ask for samples instead.

## Inspired by

Mechanism — named tells, detect vs edit — from [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (~5.3k stars). Corpus, receipts, and fail-closed hollow spans are original to this repo. See `CREDITS.md`.

## License

MIT. Built by Mahip Kakan.
