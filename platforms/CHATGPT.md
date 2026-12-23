# Use with ChatGPT

## Important

ChatGPT supports skills in the Agent Skills format, but access depends on your plan, workspace settings, and product availability. Check the [OpenAI Help Center](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) for current eligibility. If you cannot upload skills, use Option B.

## Option A — Upload as a skill

1. Create a ZIP containing the `master-ai-seo-geo-auditor/` folder.
2. In ChatGPT, go to **Skills → Create → Upload from your computer** (labels can change).
3. Select the ZIP and wait for the scan to finish.
4. Start a chat and ask: `Use master-ai-seo-geo-auditor to audit https://example.com`.

## Option B — Custom GPT instructions (manual)

1. Open the GPT builder in ChatGPT, if available on your plan.
2. Create a private GPT.
3. Add the root `SKILL.md` and the files in `references/` and `templates/` as knowledge files. `SKILL.md` may be too long for the Instructions field.
4. In the Instructions field, write: `Follow the methodology in SKILL.md for every audit. Consult the reference files when needed. Never invent metrics.`
5. Keep the GPT private / only me.
6. Enable only the tools actually required and available, such as web search or data analysis.
7. Test with a public website and check that it reports coverage limits and never fabricates metrics.

## Option C — Private MCP/plugin integration

If you want real crawling, exports, Search Console/GA4 access, or provider-based keyword data, build or connect a private MCP/plugin server. Implement secure server-side tools for:
- `crawl_site`
- `inspect_page`
- `get_search_console_data`
- `get_analytics_data`
- `get_keyword_metrics`
- `get_serp_competitors`
- `validate_structured_data`
- `export_audit_report`

Use OAuth or securely stored credentials. Never expose provider secrets to the model or place them in this package.

## Suggested Custom GPT description

Evidence-led website SEO and GEO auditor. Reviews technical SEO, on-page content, organic competitors, keyword opportunities, entity signals, structured data, and AI-search readiness. Reports observed evidence, provider data, recommendations, confidence, and unknowns separately.
