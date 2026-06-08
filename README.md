# Claude and OpenClaw Skills

A small collection of generic, reusable agent skills. Each skill lives in its own folder with a `SKILL.md`; packaged `.skill` bundles are included where useful.

## Skills

| Skill | What it does |
|---|---|
| [prompt-amplifier](./prompt-amplifier) | Reframes terse task prompts into well-specified ones in one batched turn, then waits for the user's answer before executing. |
| [openclaw-update-runbook](./openclaw-update-runbook) | Guides OpenClaw update audits, post-update diagnosis, service/plugin drift checks, model-route verification, and sanitized handoff notes. |
| [claw-mechanic](./claw-mechanic) | Diagnoses and repairs OpenClaw hosts with focused or full audits, model/API route checks, cron cost control, approval triage, and clear escalation paths. |

## Installing a Skill

For Claude-compatible skill bundles, use the `.skill` file inside the skill folder, or unzip it into your local skills directory so the path contains `<skill-name>/SKILL.md`.

For folder-based agent skill catalogs, copy the whole skill folder. Do not copy only `SKILL.md` when a skill includes companion files such as `references/` or `agents/`.

Restart the host application if it was already running.

## Customizing

These skills are generic on purpose. Edit each skill's `SKILL.md` and companion files to match the platforms, naming conventions, policies, and workflows used in your environment.

## License

MIT. See [LICENSE](./LICENSE).
