# Install in Claude Desktop

1. Extract or keep the ZIP available locally.
2. Open Claude Desktop and navigate to **Settings → Capabilities → Skills** (menu labels can vary by version).
3. Choose the option to upload/add a custom skill, if available.
4. Upload the ZIP package. If the uploader expects a skill-only ZIP, create a ZIP containing the `master-ai-seo-geo-auditor/` folder or just the skill folder contents according to the uploader's instructions.
5. Enable the skill.
6. Start a chat and ask: `Use master-ai-seo-geo-auditor to audit https://example.com`.

If Skills upload is not available in your Claude Desktop build/account, use Claude Code or paste the core `SKILL.md` instructions into a Project/Custom Instructions area that supports persistent instructions.

## Tool expectations

For a full audit, enable appropriate web browsing and connect approved data sources where available. Claude cannot infer Search Console, GA4, Ahrefs, Semrush, or AI citation data unless the relevant data or connector is accessible.
