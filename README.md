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

Install the skill with the skills CLI:

```bash
bunx skills add vladchatware/notion-skill --skill notion
# no Bun? npx works the same:
npx skills add vladchatware/notion-skill --skill notion
```

This symlinks `notion/` into your agent's skill directory (opencode by
default; `-a opencode` to be explicit, `-g` for a global install, `--copy`
for copies instead of symlinks). Restart opencode so the skill is loaded.

### Manual install (alternative)

Skip the CLI and add the skill path to your opencode config instead. Copy
`opencode.example.json` into `opencode.json` (project or global), or merge
just the `skills` block manually:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["~/Projects/notion-skill/notion"]
  }
}
```

The skill folder is `notion/` inside the repo — the skill name `notion` must
match its folder name.

### Authenticate the CLI once, outside opencode

```bash
curl -fsSL https://ntn.dev | bash   # or: npm install --global ntn
ntn login                            # browser auth (keychain)
ntn doctor                           # verify auth + network
```

For headless/CI use a personal access token:

```bash
export NOTION_API_TOKEN=ntn_xxx...
```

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

## Notion Workers

Workers are TypeScript programs Notion hosts for you — small services that
extend Notion with **tools** (callable by Notion's Custom Agents / AI),
**syncs** (pull external data into Notion databases on a schedule), and
**webhooks** (receive HTTP events from GitHub, Stripe, etc. and act in
Notion). Requires Node.js 22+ / npm 10+.

### Quickstart

```bash
ntn workers new my-worker     # scaffold a project
cd my-worker
# edit src/index.ts — export a single Worker instance
ntn workers deploy            # build + upload (authenticates on first run)
ntn workers exec sayHello -d '{"name": "World"}'   # run the sample tool
```

The scaffold exports one `Worker` from `src/index.ts`; capabilities are
registered with `worker.tool(...)`, `worker.sync(...)`, and
`worker.webhook(...)` from `@notionhq/workers`. Tool inputs use the `j`
schema builder (`@notionhq/workers/schema-builder`); mark side-effect-free
tools with `hints: { readOnlyHint: true }` and use `context.notion` inside
`execute` to call the Notion SDK with the agent's permissions. Test locally
first with `ntn workers exec <key> --local` (loads `.env`; set
`NOTION_API_TOKEN` there since the runtime Notion client isn't available
locally).

### Lifecycle

```bash
ntn workers list                        # alias: ls
ntn workers get [worker-id]             # details for one worker
ntn workers capabilities list           # deployed capabilities
ntn workers delete [worker-id]          # alias: rm
ntn workers exec <key> -d '{"...":...}' # run a capability (--stream, --local)

ntn workers sync trigger <key>          # run a sync now (--preview to dry-run)
ntn workers sync status                 # live status (--no-watch)
ntn workers sync pause <key> / resume <key>

ntn workers env set KEY=VALUE...        # secrets (write-only)
ntn workers env list / unset <key> / pull / push

ntn workers oauth start <key>           # connect an external provider
ntn workers runs list / runs logs <run-id>
ntn workers webhooks list               # webhook URLs (keep these secret)
```

Worker IDs resolve from `--worker-id`, then `workers.json` in the current
directory. `attach`/`detach` for sync-bound databases prompts for
confirmation — attaching can overwrite or delete rows in the target database.

## Development

- `notion/SKILL.md` — the skill body (source of truth).
- `notion/references/block-types.md` — reference for building/reading block
  JSON via `ntn api v1/blocks/...`.
- `opencode.example.json` — example opencode wiring for the skill.

The skill is plain markdown; edit and push to update all consumers.

## License

MIT
