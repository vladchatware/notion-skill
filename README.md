# notion-skill

An opencode skill that turns any agent into a Notion power user through
Notion's official **`ntn` CLI** — no API-key ceremony, no hand-built HTTP
requests.

The skill teaches the agent the current `ntn` surface: browser and
personal-access-token auth, `ntn api` inline request syntax, `ntn pages`
markdown read/write, `ntn datasources query`, `ntn files create` uploads, and
the full Notion Workers lifecycle (tools, syncs, webhooks, env, OAuth, runs).

Built and verified against Notion's current docs
(`https://developers.notion.com/llms.txt`, `Notion-Version: 2026-03-11`).

## Install

1. Clone this repo somewhere stable, e.g. `~/Projects/notion-skill`.

2. Add the skill path to your opencode config. Copy `opencode.example.json`
   into `opencode.json` (project or global), or merge just the `skills` block
   manually:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "skills": {
       "paths": ["~/Projects/notion-skill/notion"]
     }
   }
   ```

   The skill folder is `notion/` inside the repo — the skill name `notion`
   must match its folder name.

3. Install and authenticate the CLI once, outside opencode:

   ```bash
   curl -fsSL https://ntn.dev | bash   # or: npm install --global ntn
   ntn login                            # browser auth (keychain)
   ntn doctor                           # verify auth + network
   ```

   For headless/CI use a personal access token:

   ```bash
   export NOTION_API_TOKEN=ntn_xxx...
   ```

4. Restart opencode so the config is reloaded.

## Use

Ask in natural language:

- "Read my roadmap page and summarize it."
- "Create a page under my Notes for this meeting agenda."
- "Query the Bugs data source for open items."
- "Upload this PDF and attach it to the Contracts page."
- "Deploy a worker with a sync that pulls GitHub issues."

The skill teaches the agent the CLI's auth model, inline request syntax, the
page/data-source/file subcommands, Notion-flavored markdown, and Workers
deployment.

## Development

- `notion/SKILL.md` — the skill body (source of truth).
- `notion/references/block-types.md` — reference for building/reading block
  JSON via `ntn api v1/blocks/...`.
- `opencode.example.json` — example opencode wiring for the skill.

The skill is plain markdown; edit and push to update all consumers.

## License

MIT
