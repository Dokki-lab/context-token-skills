# Context Engineering & Token Reduction Agent Skills

Plain-Markdown Agent Skills for cutting wasted token spend, keeping long sessions sharp, and running diff-first code reviews in coding agents.

Works with **Claude Code**, **OpenAI Codex**, **Cursor**, **OpenClaw**, **Antigravity**, **Gemini CLI**, and **Dokki Skill Hub**.

Browse online with pinned commit provenance: [dokki.one/skills/category/agent-tooling](https://dokki.one/skills/category/agent-tooling)

## Skills

| Skill | Source | What it handles | Dokki Skill Hub |
|---|---|---|---|
| **reduce-token-usage** | [`skills/reduce-token-usage/SKILL.md`](skills/reduce-token-usage/SKILL.md) | Avoids whole-file dumps, caps noisy command output, batches reads, and runs narrow checks first | [View](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/reduce-token-usage) |
| **diff-first-code-review** | [`skills/diff-first-code-review/SKILL.md`](skills/diff-first-code-review/SKILL.md) | Reviews PRs for authz, data bugs, and race conditions first, with line-anchored findings and no style nits | [View](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/diff-first-code-review) |
| **context-window-hygiene** | [`skills/context-window-hygiene/SKILL.md`](skills/context-window-hygiene/SKILL.md) | Keeps long sessions clean with progressive reads, scratch files, subagent isolation, and 7-part handoffs | [View](https://dokki.one/skills/Dokki-lab/context-token-skills/skills/context-window-hygiene) |

## Install

### Dokki Skill Hub
Open **Workspace → Agents → Skills** in [Dokki](https://dokki.one/skills/category/agent-tooling), pick **Install from GitHub**, and paste:
`https://github.com/Dokki-lab/context-token-skills/tree/main/skills/reduce-token-usage`

### Claude Code / Codex / Cursor
```bash
git clone https://github.com/Dokki-lab/context-token-skills.git /tmp/context-token-skills
cp -r /tmp/context-token-skills/skills/* ~/.claude/skills/
```

## More Dokki Skill Repositories
- [Dokki-lab/marketing-seo-skills](https://github.com/Dokki-lab/marketing-seo-skills) — PMM, SEO audits, GEO checks, launch announcements
- [Dokki-lab/writing-research-skills](https://github.com/Dokki-lab/writing-research-skills) — Anti-AI-slop editing (EN/ZH), research briefs, executive memos
- [Dokki-lab/community-skills](https://github.com/Dokki-lab/community-skills) — Index of Dokki public skills and contributor guide

## License
MIT. See [LICENSE](LICENSE).
