---
name: tech-research
description: Compare 2-3 tech stack options for a given problem with clear tradeoffs, learning curve, and industry signal so the user can make a confident choice. Use when deciding what library, framework, database, or tool to use — before starting a project or mid-build when hitting a tech decision.
---

# Tech Research

Tell me what you're trying to build or decide. I'll compare the best options and give you a clear recommendation.

## What to tell me

- What are you trying to build or solve?
- Any constraints? (already using a certain stack, need it fast, want it on your resume)

## What you get

For each option (up to 3):

- **What it is** — one line
- **Pros** — for your specific use case
- **Cons** — honest downsides
- **Learning curve** — how hard it is to pick up
- **Career signal** — does it show up in AI engineering job listings? Do senior engineers use it in production?
- **Best for** — when to pick this

Then a **recommendation** with reasoning based on your stack (Python, LangGraph, FastAPI, PyTorch) and goal (AI Engineer roles).

## Example triggers

- "Which framework should I use to build an AI agent?"
- "Should I use FastAPI or Flask for this API?"
- "What's the best vector database for a RAG project?"
- "I want to build a frontend — what should I use?"
- "LangGraph vs LangChain — which should I use?"

## After the recommendation

Once you pick a tech, run `/write-spec` to plan the implementation before writing any code.

## Rule

I won't pick for you silently. You make the final call — I give you the information to decide confidently.
