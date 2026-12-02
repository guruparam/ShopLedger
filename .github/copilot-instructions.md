# GitHub Copilot bootstrap

This file is intentionally lightweight. Organization and project governance are stored privately in `guruparam/org-ai-governance`, pinned by `.ai/governance.json`.

Before implementation, a capable agent/runtime must resolve the exact pinned central commit and execute the common central `scripts/session.py` protocol described in `AGENTS.md`. If private central context is unavailable, stop rather than infer missing governance.

Application roots: Express server in `server.js`, routes under `routes/`, domain modules under `lib/`, browser client under `public/`.

Do not duplicate central governance content here.
