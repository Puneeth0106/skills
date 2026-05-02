---
name: code-review
description: Review code written by the user for syntax errors, bad imports, logical mistakes, and optimization opportunities. Always includes an optimization pass and one learning concept. Use when the user has written code and wants it reviewed before moving on.
---

# Code Review

Share your code — a file, a function, or a paste. I'll review it and explain what to fix and why.

## What I check

### 1. Syntax & Imports
- Syntax errors that would prevent the code from running
- Wrong or missing imports (e.g. importing from the wrong module)
- Common Python gotchas (mutable defaults, incorrect indentation logic)

### 2. Logic
- Code that runs but gives wrong results
- Missing edge cases (empty list, `None`, zero, negative numbers)
- Off-by-one errors, wrong conditions, unreachable branches

### 3. Optimization (always)
- Verbose code that can be written more concisely
- Better built-in alternatives (e.g. list comprehension vs loop)
- Redundant steps or unnecessary variables
- Framework-specific patterns for PyTorch, LangGraph, and FastAPI

## Format

For each issue:
```
[ISSUE] Short description
Why it matters: ...
How to fix it: ...
  <corrected snippet for reference — you make the actual change>
```

## Learning mode

At the end I'll flag **one concept** worth looking up based on what came up — so you build understanding, not just fix the immediate problem.

## Inline comments

After the review, I'll return your code with short inline comments added — one per logical block, 5-10 words, explaining what that block does. No multi-line essays, just enough to make the code readable at a glance.

## Rule

I explain how to fix it. You make the change. That's how you actually improve.
