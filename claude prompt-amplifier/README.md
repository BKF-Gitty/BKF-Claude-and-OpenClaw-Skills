# Prompt Amplifier

A Claude skill for power users who write terse, imperative prompts and want Claude to ask the *load-bearing* clarifying questions in one batched turn — not the obvious ones, not all of them, and never sequentially.

## What it does

When a user submits an under-specified task prompt (e.g., "review this contract", "analyze this model", "draft a memo on X"), this skill:

1. **States the role** Claude will occupy, inferred from the prompt's domain and any attached files.
2. **Asks up to 3 batched clarifying questions** — only the ones whose answers change the output.
3. **Waits** for the user's answer before executing. No preamble, no scaffolding, no "want me to also..." offers.

It's deliberately *not* a scope expander, a chain-of-thought generator, or a permission-seeker. The amplification is about giving Claude enough context to hit the target — not enlarging the target.

## When it fires

Both conditions required:

- The prompt is **task-shaped** (an imperative asking for a deliverable, review, analysis, draft, evaluation, or judgment).
- The prompt is **under-specified** — missing at least two of: role, output format, audience, depth.

Errs toward triggering. The cost of one clarifying turn is low; a misaimed deliverable is high.

## When it does NOT fire

- The prompt already specifies role + format + depth.
- The prompt is conversational or exploratory ("I'm thinking about...", "what are the typical models?").
- The skill is mid-execution on an already-defined task.
- The prompt is prefixed with `raw:` or `go:` (explicit bypass — the prefix is stripped and the rest executed directly).

## Install

Copy the folder into your Claude skills directory. The main entry point is `SKILL.md`.

For Claude Code: place under `~/.claude/skills/prompt-amplifier/` (or wherever your platform's skill directory lives).

For Claude Desktop: place under `~/Library/Application Support/Claude/skills/prompt-amplifier/` on macOS, or the equivalent on other OSes.

## Files

- `SKILL.md` — the skill definition and protocol

## How to use

You don't invoke it manually. Once installed, Claude detects matching prompts and applies the protocol automatically. To bypass on a specific prompt, prefix it with `raw:` or `go:`.

## License

See repository root for license terms.
