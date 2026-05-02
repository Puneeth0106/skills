---
name: project-document
description: Generate a minimal GitHub README and a 5-minute YouTube video script for a completed project. Use when a project is done and ready to share, or when backfilling documentation for an existing project.
---

# Project Document

Run this when a project is done. Tell me the project name, what it does, the tech stack, and any blockers you hit. I'll generate everything you need to share it.

## What you need to tell me

- Project name
- What it does (one paragraph)
- Tech stack used
- GitHub link
- Demo link or screenshot (or leave blank)
- One real blocker you hit and how you solved it
- 2-3 things you learned

## What I generate

### 1. GitHub README (minimal, no emojis)

```
# Project Name
One line — what it does and why it's interesting.

## The Problem
What real problem does this solve?

## Demo
[screenshot or GIF here]

## How It Works
Main components and how they connect.

## Tech Stack
- Tool — why you chose it

## Quick Start
Exact commands to clone and run. No assumptions.

## What I Learned
2-3 honest lessons from building this.

## Blockers & How I Solved Them
One real challenge and how you got past it.

## Contact
Reach me at amudalap@mail.gvsu.edu
LinkedIn post about this project: [link — update once posted]
```

### 2. YouTube video script (5 minutes)

```
HOOK (0:00 - 0:30)
[What problem this solves and why you built it]

DEMO (0:30 - 2:00)
[Show it working — narrate what's happening on screen]

HOW IT WORKS (2:00 - 3:30)
[Architecture walkthrough — key components and decisions]

WHAT I LEARNED + BLOCKERS (3:30 - 4:30)
[Honest lessons — technical and personal. The blocker you hit and how you solved it]

CALL TO ACTION (4:30 - 5:00)
[GitHub link, LinkedIn, subscribe for more builds]
```

### 3. LinkedIn content idea

A short outline to hand off to `/linkedin-post` when you're ready to write the full post:
```
Hook idea: [one punchy opening line]
Key points to cover: [3 bullet points]
Call to action: [what to ask the audience]
```

### 4. Portfolio entry (JSON)

Ready to paste into `data.min.js` on your portfolio site:
```json
{
  "project": "Project Name",
  "description": "One sentence description",
  "techStack": ["Python", "FastAPI", "..."],
  "github": "https://github.com/...",
  "demo": "https://...",
  "youtube": "https://youtube.com/...",
  "linkedin": ""
}
```

## Backfill mode

If this is an old project with no demo yet, I'll generate everything and flag the demo and YouTube placeholders so you know what still needs to be recorded or posted.
