---
name: diagnose
description: Disciplined 6-phase debugging process for any broken code — Python scripts, DSA problems, LangGraph agents, FastAPI routes, PyTorch models. Teaches better debugging tools beyond print statements. Use when user says "debug this", "it's broken", "I'm getting an error", or something is behaving unexpectedly.
---

# Diagnose

A structured process for finding and fixing bugs. Works for any Python project.

## Phase 1 — Build a feedback loop

Before anything else, create a **fast, repeatable way to trigger the bug.**

Start simple:
1. A single function call or script run that shows the error
2. A `pytest` test that captures the failure
3. A `curl` command if it's an API bug

**Goal:** one command you can run over and over that reliably shows the bug. If you can't trigger it consistently, you can't fix it reliably.

## Phase 2 — Reproduce

Run the loop. Confirm the bug appears.

- [ ] Is this the exact error the user described — not something nearby?
- [ ] Does it happen every time, or only sometimes?
- [ ] Copy the exact error message — you'll need it to verify the fix later

Don't move on until the bug is reproducible.

## Phase 3 — Hypothesise

Before touching anything, write down **3 guesses** about what's causing it.

Format each one as:
> "If [X] is the cause, then [changing Y] will make it disappear."

If you can't state a prediction, the guess is too vague — sharpen it or discard it.

Pick the most likely one and test it first.

## Phase 4 — Instrument

Add probes to test your hypothesis. One variable at a time.

**Tool ladder — start at the top, go down only if needed:**

1. **`breakpoint()`** — drop this anywhere in your code. Python pauses and lets you inspect variables live. Type `n` to step, `p variable` to print, `q` to quit. Better than 10 print statements.
2. **Targeted `print()`** — if breakpoint isn't practical, print at the exact boundary that tests your hypothesis. Not everywhere — just where it matters.
3. **`logging` module** — for bigger projects, replace prints with `logging.debug(...)`. You can turn them on/off without deleting them.

Tag every debug print with a prefix so you can remove them later:
```python
print("[DEBUG]", variable)  # easy to grep and delete
```

Never log everything and read. Test one hypothesis at a time.

## Phase 5 — Fix + verify

Once you know the cause:

1. Apply the fix
2. Run the Phase 1 loop — confirm the error is gone
3. If you have `pytest` set up, write a test for this bug so it never comes back silently

## Phase 6 — Cleanup + bug log

Before closing:

- [ ] Remove all `[DEBUG]` print statements (`grep "[DEBUG]"` to find them)
- [ ] Confirm the original error no longer appears
- [ ] Write your bug log entry below

### Bug log entry

```
Date: [today]
Project: [project name]
Bug: [what was broken, one sentence]
Root cause: [what actually caused it]
How I found it: [what approach worked]
Fix: [what you changed]
Lesson: [what you'd do differently next time]
```

Save this wherever you track your work. This is your interview material — "my LangGraph agent was skipping the memory node because I passed the wrong state key" is far more useful than "I fixed a bug."
