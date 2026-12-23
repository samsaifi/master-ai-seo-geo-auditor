# Master AI SEO + GEO Auditor

An open-source Agent Skill for evidence-led SEO and Generative Engine Optimization (GEO) audits. Version 1.0.0.

It guides an AI assistant through technical SEO, on-page content, competitors, keyword gaps, entities and AI-search readiness. It separates observed facts from inferences and never invents metrics.

## What's included

- `SKILL.md` — core skill instructions and audit methodology.
- `references/` — focused audit checklists and methodology.
- `templates/` — reusable report, issue register, and page brief templates.
- `platforms/` — setup guidance for Claude Desktop, Claude Code, and ChatGPT.
- `prompts/` — ready-to-use prompts for common audit workflows.
- `examples/` — a short fictional report showing the expected output.

## Install in Claude Code

Replace `YOUR-USERNAME` with the GitHub account that hosts this repository:

```bash
git clone https://github.com/YOUR-USERNAME/master-ai-seo-geo-auditor.git ~/.claude/skills/master-ai-seo-geo-auditor
```

For other platforms, see `platforms/`.

## Important platform compatibility

This package uses the open Agent Skills-style `SKILL.md` convention.

- **Claude Desktop:** Import the ZIP as a custom skill if your Claude Desktop version/account exposes Skills upload.
- **Claude Code:** Install the skill folder under `.claude/skills/` in a project, or under `~/.claude/skills/` for personal use.
- **ChatGPT:** Upload it as a skill if your plan and workspace settings allow skill uploads. Otherwise, use the custom GPT method in `platforms/CHATGPT.md`.

The skill instructions do not create live crawler, SERP, Search Console, GA4, rank-tracking, or AI citation integrations. Connect those tools separately and only report data they actually return.

## Quick start

Give your AI assistant this prompt:

> Use the master-ai-seo-geo-auditor skill to audit https://example.com. Start with a public-site crawl and technical/on-page review. Identify organic competitors and keyword gaps only where reliable data is available. Assess GEO and entity readiness. Cite evidence, label unknowns, and produce a prioritized 30/60/90-day action plan. Do not invent metrics or claim a full crawl unless coverage is documented.

## Privacy

Do not commit API keys, passwords, client credentials, private crawl exports, or confidential customer data to this repository or include them in the skill ZIP. Store real client audits elsewhere.

## Disclaimer

Results depend on the tools and data available to your AI assistant. Review findings before acting on them. This skill does not guarantee rankings, traffic, rich results, or AI citations.

## License

MIT. See [LICENSE](LICENSE).
