# /refine — Structured Prompt Refinement

Before implementing anything from the request below, run promptfit to turn it into an actionable Claude Code ticket:

```bash
pf '$ARGUMENTS'
```

Use the structured ticket as your implementation spec. Follow the acceptance criteria exactly, respect the "Do NOT" section, and do not skip any criteria.

If `pf` is not installed:
```bash
npm install -g @wecko-ai/promptfit
```

If Ollama is not running or no model is available, fall back to structuring the ticket yourself in this format, then implement it:
- `## Task:` clear title
- `### Context` — what to read first, existing patterns to follow
- `### Requirements` — what must change
- `### Steps` — ordered actions, each with a verify checkpoint
- `### Acceptance Criteria` — testable checkboxes (prefer a runnable command)
- `### Do NOT` — out of scope, over-engineering to avoid
