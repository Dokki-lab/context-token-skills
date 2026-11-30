# Context Engineering & Token Reduction Agent Skills

Practical, instructions-only Agent Skills to **reduce token usage**, **prevent context window bloat**, and run **high-signal diff-first code reviews** in AI coding agents.

Built by [Dokki](https://dokki.one) and compatible with **Claude Code**, **OpenAI Codex**, **Cursor**, **OpenClaw**, **Antigravity**, **Gemini CLI**, and **Dokki Skill Hub**.

> Browse agent-tooling & coding skills online: **[dokki.one/skills/category/agent-tooling](https://dokki.one/skills/category/agent-tooling)**

## Included Skills

| Skill | Path | What it does | Dokki Skill Hub |
|---|---|---|---|
| **reduce-token-usage** | [`skills/reduce-token-usage/SKILL.md`](skills/reduce-token-usage/SKILL.md) | Cut coding-agent token burn by 40–70% using targeted search, line-windowed reads, bounded diffs, and compact outputs | [View on Dokki](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/reduce-token-usage) |
| **diff-first-code-review** | [`skills/diff-first-code-review/SKILL.md`](skills/diff-first-code-review/SKILL.md) | Review PRs by blast radius, authz, concurrency, and data integrity first — line-anchored findings, zero style nitpicks | [View on Dokki](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/diff-first-code-review) |
| **context-window-hygiene** | [`skills/context-window-hygiene/SKILL.md`](skills/context-window-hygiene/SKILL.md) | Prevent long-session degradation with progressive disclosure, scratchpad offloading, and structured 7-part handoffs | [View on Dokki](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/context-window-hygiene) |

## Quick Install

### Dokki Skill Hub
Open **Workspace → Agents → Skills** in [Dokki](https://dokki.one/skills/category/agent-tooling), click **Install from GitHub**, and paste:
`https://github.com/Dokki-lab/context-token-skills/tree/main/skills/reduce-token-usage`

### Claude Code / Codex / Cursor
```bash
git clone https://github.com/Dokki-lab/context-token-skills.git /tmp/context-token-skills
cp -r /tmp/context-token-skills/skills/* ~/.claude/skills/
```

## Related Dokki Open-Source Skill Repositories
- [Dokki-lab/marketing-seo-skills](https://github.com/Dokki-lab/marketing-seo-skills) — PMM, SEO audits, GEO AI visibility, launch announcements
- [Dokki-lab/writing-research-skills](https://github.com/Dokki-lab/writing-research-skills) — Anti-AI-slop writing (EN/ZH), deep research briefs, executive memos
- [Dokki-lab/community-skills](https://github.com/Dokki-lab/community-skills) — Community Skills index & contribution hub

## License
MIT — see [LICENSE](LICENSE).
