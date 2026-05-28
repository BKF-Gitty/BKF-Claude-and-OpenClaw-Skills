# prompt-amplifier

A Claude Code skill that reframes terse task prompts into well-specified ones — in a single batched clarifying turn — before executing.

If you write fast, your prompts ("review this contract", "look at this model", "analyze this") often leave out the load-bearing context: what role Claude should occupy, what the output should look like, who reads it, how deep to go. This skill closes that gap with one short batched question, then executes. No ceremony, no permission-seeking, no scope creep.

## How it works

When you submit a task-shaped but under-specified prompt, the skill triggers and Claude will:

1. State the role it's stepping into (one sentence).
2. Ask up to 3 batched clarifying questions about output format, depth, and audience.
3. Wait for your answer, then execute.

If the prompt is already well-specified, conversational, or prefixed with `raw:` / `go:`, the skill stays out of the way.

## Install

Download [`prompt-amplifier.skill`](./prompt-amplifier.skill) and either:

- Drag it into Claude Code / Claude Desktop, or
- Unzip it into `~/.claude/skills/prompt-amplifier/` so the path looks like `~/.claude/skills/prompt-amplifier/SKILL.md`.

Restart Claude Code if it was running.

## Customize

The skill ships generic on purpose. Open [`SKILL.md`](./SKILL.md) and tailor:

- The inferred-role examples in Step 1 — point them at the domains you actually work in.
- The "Standard to apply" list — add your jurisdiction, internal frameworks, governance standards.
- The example prompts — swap them for the kinds of tasks you typically hand to Claude.
- The bypass prefixes if `raw:` / `go:` don't suit you.
