# Voice Gate

Your agent checks a draft against **how you actually write**, not against generic “professional English.”

It will not guess whether AI wrote the text. It will not invent a metric to make a sentence land.

## How you use it

**1. Give it your voice**

Paste 2–3 unedited samples into `voice/SAMPLES.md` (a Slack, a stakeholder email, a PRD paragraph). Messy is better.

Until those samples exist, Voice Gate stops and asks. It will not fake a personality.

**2. Detect**

Paste a draft and say:

```
/voice-gate is this slop?
```

You get named tells, the quoted line, and a short fix. The draft is unchanged.

**3. Edit**

```
/voice-gate
```

…plus the draft. You get the revised text and a receipt:

```
WHAT CHANGED
- …

LEFT HOLLOW
- [NEED: the number from finance]

VOICE LOCK
- Lead with the recommendation; short sentences
```

Anything it cannot support from your samples or the draft stays `[NEED:]`. You fill that in — the agent does not.

**4. Where it lives**

Open this repo (or copy `skills/voice-gate`) in Claude Code, Cursor, or Cowork so the skill loads. Then talk to it in chat. That is the whole loop: samples → detect or edit → you send.
