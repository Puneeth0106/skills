---
name: explain-my-build
description: Explain any code — just generated, existing, or from a tutorial — focusing on why decisions were made, what alternatives were rejected, and what to learn next. Use when the user wants to understand code before accepting it, or wants to make sense of existing code they didn't write.
---

# Explain My Build

Share the code — freshly generated, existing, or something you found. I'll explain the reasoning behind it, not just what it does.

## What I'll cover

### 1. What it does
One paragraph, plain English. No jargon.

### 2. Why these choices were made
For each major decision:
- What was chosen and why
- What alternatives existed and why they were rejected

Example:
> Used FastAPI instead of Flask — FastAPI has built-in async support which matters for LLM API calls. Flask would require extra setup for async and lacks automatic input validation.

### 3. What each part does
A short breakdown of each component or function — just enough to orient you.

### 4. Learn Before You Ship
A checklist of concepts from this code that are new or worth understanding better before you move on:

```
[ ] concept — search: "specific search term or doc link"
[ ] concept — search: "specific search term or doc link"
```

No hard gate — but don't close the tab without bookmarking these.

## Format

```
WHAT IT DOES
[plain English summary]

WHY THESE CHOICES
- Chose X over Y because... (Y was rejected because...)
- Chose A over B because... (B was rejected because...)

WHAT EACH PART DOES
- [component]: [what it does]
- [component]: [what it does]

LEARN BEFORE YOU SHIP
[ ] concept — search: "..."
[ ] concept — search: "..."
```

## Rule

Understanding the *why* is what you take into interviews. Anyone can read code — explaining the tradeoffs is what separates you.
