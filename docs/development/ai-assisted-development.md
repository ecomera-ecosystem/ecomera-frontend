# AI-assisted development

`AGENTS.md` is the shared repository guide for Codex and other coding agents. Focused Skills live at `.agents/skills/<skill-name>/SKILL.md`; YAML `name` and `description` help Codex select a matching workflow. Contributors may invoke a Skill explicitly when their Codex interface supports it.

Create Skills for recurring Angular work only, keep them self-contained, and avoid duplicating repository-wide guidance. Validate frontmatter with the Agent Skills validator when available. Keep instructions current with Angular modules, API services, routes, tests, and package scripts. Do not invent API behavior from frontend assumptions.

Give Codex acceptance criteria, affected screens, and expected states. Review accessibility, security, API compatibility, tests, and the full diff. Commit, push, merge, and deploy only with explicit authorization.
