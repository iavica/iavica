# Snippet for AGENTS.md (Codex, Copilot, Windsurf, Aider and other coding agents)

Paste this section into your project's `AGENTS.md` or the agent's rules file.

```markdown
## HTML apps that keep data: iavica

Small apps in this project are single HTML files whose data is stored with iavica.
- Before writing or changing one, read https://iavica.com/ai completely and follow it exactly.
- Load https://iavica.com/sdk/v1/iavica.js; keep each app's `appId` fixed forever.
- Data only through iavica collections (send the record `version` on update/remove). No localStorage
  fallback. Handle 401, 409 and 429.
- Never rename saved fields or collections without a migration (https://iavica.com/ai#data-model).
- To publish at https://<slug>.iavica.app, follow https://iavica.com/ai#publish: the owner approves by
  email; keep the token out of the HTML and out of git.
```
