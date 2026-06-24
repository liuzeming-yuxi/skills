---
"mattpocock-skills": patch
---

Register the **`implement`** skill so it ships to consumers. It already existed under `skills/engineering/` but was missing from `.claude-plugin/plugin.json` and both READMEs, so `npx skills add` never offered it and `/implement` wasn't installable — even though `ask-matt` routes the core PRD → issues → implement flow into it. Adds the manifest entry and the User-invoked README references.
