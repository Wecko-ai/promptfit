---
name: prompt-refinement
description: Pre-process a vague coding request through a local LLM into a structured Claude Code ticket before implementing. Cuts wasted exploratory tool calls and tokens on the cloud agent.
version: 1.1.0
author: wecko-ai
tags: [claude-code, optimization, prompts, tokens, local-ai]
---

# Prompt Refinement Skill

Turns a vague request into a structured, Claude-Code-ready ticket using a free local model (Ollama), so the cloud agent gets a clear spec instead of burning turns figuring out what you meant.

## When to Use
- The request is vague or ambiguous ("fix the nav", "make it faster").
- You want clear, testable acceptance criteria before any code changes.
- You want to spend fewer agent turns (and tokens) on exploration.

## How It Works
1. Take the raw request.
2. Pass it through a local LLM via promptfit (Ollama, runs on your machine, free).
3. Get back a ticket with concrete files, steps, and testable acceptance criteria written for Claude Code.
4. Implement against the ticket instead of the vague prompt.

## Setup
```bash
npm install -g @wecko-ai/promptfit
ollama pull qwen3:8b
```

## Usage
```bash
# Pipe a refined ticket straight into Claude Code
pf 'your vague request' | claude -p

# As a slash command inside Claude Code
/refine your vague request

# With file context for sharper, file:line-aware tickets
pf 'fix the nav' --context src/components/Nav.tsx | claude -p
```

## Why It Saves Tokens
A vague prompt makes the agent explore: read files, grep, guess scope, sometimes redo work. A precise ticket — concrete files, testable done-criteria, explicit out-of-scope — collapses that exploration into a direct implementation pass. The local model does the cheap clarifying work so the expensive cloud agent doesn't.

(Savings vary by task and codebase. Measure on your own prompts rather than trusting a fixed percentage.)

## Configuration
- Default model: `qwen3:8b` (runs on ~8GB RAM)
- API: `localhost:11434` (Ollama)
- Falls back to any OpenAI-compatible API via `--api-url` / `--api-key`
