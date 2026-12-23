# Install in Claude Code

## Project-specific installation

From the root of the website repository, create:

```text
.claude/skills/master-ai-seo-geo-auditor/SKILL.md
```

Copy the package's `SKILL.md` into that location. Optionally copy `references/`, `templates/`, and `prompts/` beside it.

## Personal installation

Copy the complete skill directory to:

```text
~/.claude/skills/master-ai-seo-geo-auditor/
```

## Use

In Claude Code, ask:

```text
Use the master-ai-seo-geo-auditor skill to audit the public production site
https://example.com. First inspect the live site, then inspect this repository
for implementation context. Do not modify files until you present findings
and receive approval. Never invent SEO metrics or claim a full crawl without
coverage evidence.
```

For implementation tasks, request a plan first. Review diffs and run tests before deploying.
