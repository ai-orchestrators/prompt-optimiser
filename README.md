# prompt-optimiser

A Claude Code / Claude Cowork skill that diagnoses and rewrites underperforming prompts across any AI platform.

## Why this exists

Most "prompt engineering" tutorials hand you templates. They don't tell you why your specific prompt failed. The result: you copy a new template, hit the same problem, blame the model.

This skill takes the prompt you're already running, identifies the failure mode (vague instructions, missing context, wrong format, conflicting constraints, model mismatch), and rewrites it. It works across ChatGPT, Claude, Gemini, Perplexity, and any other LLM that accepts text input.

## What you get

A two-stage process:

1. **Diagnosis.** The skill reviews the prompt against 12 common failure patterns and tells you which ones apply.
2. **Rewrite.** It produces a tuned version, with the changes explained line-by-line so you can apply the same patterns elsewhere.

The output works for:

- System prompts in Claude API / OpenAI API workflows
- Slash commands and skills in Claude Code / Cowork
- Custom GPTs and Claude Projects
- Cursor / Windsurf / IDE prompt files
- n8n / Zapier / Make AI nodes
- One-shot prompts you paste into ChatGPT or Claude.ai

## Use cases

| Situation | Outcome |
|---|---|
| Prompt produces wrong format | Identifies missing format anchor, adds explicit example |
| Output is vague or generic | Spots missing concrete context, adds it back |
| Model ignores instructions partway through | Finds instruction conflict or attention drift, restructures |
| Works for some inputs, fails on others | Identifies coverage gap, adds edge-case handling |
| Output sounds robotic | Adds voice/style anchor without bloating the prompt |
| Prompt is fine on Claude but bad on GPT (or vice versa) | Adapts for platform-specific behaviour |

## Installation

### Claude Code (CLI)

User-level:

```bash
git clone https://github.com/ai-orchestrators/prompt-optimiser.git ~/.claude/skills/prompt-optimiser
```

Project-level:

```bash
git clone https://github.com/ai-orchestrators/prompt-optimiser.git .claude/skills/prompt-optimiser
```

### Claude Cowork (Desktop)

Drop the `prompt-optimiser/` directory into `~/.claude/skills/`.

### Verify

Paste a prompt into Claude Code and say "optimise this prompt" or "this prompt isn't working". The skill should auto-trigger.

## Trigger phrases

- "optimise prompt"
- "improve prompt"
- "prompt not working"
- "review prompt"
- "fix prompt"
- "why does this prompt fail"

## License

MIT
