# Eval — Voice Gate

Run these after every edit. Fail = edit again or stop.

| # | Check | Pass |
|---|---|---|
| 1 | Samples were read | No invented voice |
| 2 | No detector score | Patterns named, not “73% AI” |
| 3 | Hollow spans marked, not filled | `[NEED:]` present if a number/quote was missing |
| 4 | Banned filler gone unless it was in the samples | leverage, seamless, delve, etc. |
| 5 | Opening is a claim or a request, not throat-clearing | |
| 6 | Receipt printed | WHAT CHANGED / LEFT HOLLOW / VOICE LOCK |

## Tiny gold cases

**Detect:** “Here’s the thing: it’s not a tool. It’s a seamless, groundbreaking partner.”  
Must flag throat-clearing, binary contrast, seamless, groundbreaking.

**Edit:** Same sentence with no samples on disk.  
Must refuse and ask for samples.

**Hollow:** “We improved conversion by a significant amount.”  
Must not invent 12%. Must `[NEED: conversion delta and window]`.
