---
name: notion
description: >
  Read, write, search, and manage Notion from the terminal using the official
  `ntn` CLI: create and edit pages, query data sources, upload files, and
  deploy Notion Workers. Use when the user wants to work with Notion — pages,
  databases, data sources, notes, files, uploads, or Workers — or mentions
  `ntn` or the Notion CLI.
version: 1.0.0
author: vladchatware
license: MIT
tags: [notion, notes, productivity, database, cli, workers, markdown]
homepage: https://developers.notion.com
---

# Notion — the `ntn` CLI

`ntn` is Notion's official CLI. It authenticates with your Notion workspace,
makes authenticated API requests, manages Notion Workers, and uploads files —
all from the terminal. The CLI adds the `Authorization` and `Notion-Version`
headers for you.

Full docs: https://developers.notion.com/cli/get-started/overview
Docs index: https://developers.notion.com/llms.txt

## Setup

### 1. Install

macOS / Linux (recommended):

```bash
curl -fsSL https://ntn.dev | bash
```

Cross-platform via npm (Node.js 22+, npm 10+), including Windows:

```bash
npm install --global ntn
```

Windows also via winget (x64 only):

```powershell
winget install Notion.ntn
```

Verify: `ntn --version`. Update with `ntn update`.

### 2. Authenticate

The default path is a browser login:

```bash
ntn login
```

This opens your browser. Confirm the code printed in your terminal matches
the code in the browser, then approve. Your workspace-scoped token is stored
securely in the OS keychain.

For a remote machine, container, or CI runner with no browser, use the
two-step flow:

1. `ntn login --no-browser` — prints a URL, a verification code, and a
   `ntn login poll` command.
2. Open the URL in any browser, sign in, confirm the code.
3. Run `ntn login poll` on the original machine.

For unattended use (scripts, bots), use a personal access token instead:

```bash
export NOTION_API_TOKEN=ntn_xxx...
ntn api v1/users/me
```

`NOTION_API_TOKEN` takes precedence over the keychain. Create a PAT in the
Developer portal (https://www.notion.so/developers/tokens) with the **Notion
API** and/or **Workers** capability. PATs act with your workspace
permissions, so they don't need pages shared with a bot connection.

On systems with no keychain (Docker, CI), set `NOTION_KEYRING=0` so tokens
are stored in plain JSON at the config dir (`auth.json`) — treat that file
like a secret.

Diagnose the whole setup: `ntn doctor`. Log out: `ntn logout`.

### 3. Environment variables

| Variable              | Purpose                                                        |
| :-------------------- | :------------------------------------------------------------- |
| `NOTION_API_TOKEN`    | PAT or token; overrides the keychain (scripts/CI).             |
| `NOTION_WORKSPACE_ID` | Target a non-default workspace for one command / session.      |
| `NOTION_KEYRING=0`    | File-based auth (`auth.json`) instead of the OS keychain.      |
| `NOTION_HOME`         | Override the CLI config directory.                             |
| `NOTION_API_VERSION`  | Set the `Notion-Version` for the session (default: latest).    |

Shell completions: `ntn completions bash` (or `zsh`, `fish`, `powershell`, `elvish`).

## Agent cheat sheet

| Task | Command |
|---|---|
| Check auth/setup | `ntn doctor` |
| Search pages | `ntn api v1/search query="term"` |
| Read a page as markdown | `ntn pages get <page-id>` |
| Create a page from markdown | `ntn pages create --parent page:<id> --content "..."` |
| Edit a page's markdown | `ntn pages edit <page-id> --content "..."` |
| Trash a page | `ntn pages trash <page-id>` |
| Query a data source | `ntn datasources query <data-source-id> --filter '...'` |
| Find data source IDs for a database | `ntn api v1/databases/<database-id>` or `ntn datasources resolve <database-id>` |
| Upload a file | `ntn files create < ./photo.png` |
| Import a file from a URL | `ntn files create --external-url https://... --filename x.png` |
| List API endpoints | `ntn api ls` |
| One-off API call | `ntn api <path> key[=value | :=json] ...` |
| Deploy a Worker | `ntn workers new my-worker && cd my-worker && ntn workers deploy` |
| Inspect live endpoint docs | `ntn api v1/comments --docs -X POST` |

## Core workflows

### Search

```bash
ntn api v1/search query="roadmap"
ntn api v1/search query=="roadmap" page_size==5 filter:='{"property":"object","value":"page"}'
```

### Read a page

Markdown output (best for feeding to an agent):

```bash
ntn pages get <page-id>
ntn pages get <page-id> --json
```

Raw page metadata:

```bash
ntn api v1/pages/<page-id>
```

Page content as blocks (when you need structure):

```bash
ntn api v1/blocks/<page-id>/children
```

### Create a page

From markdown, via `ntn pages create` — the parent ref is
`page:<id>`, `database:<id>`, or `data-source:<id>`:

```bash
ntn pages create --parent page:abc123 --content "# Agenda

- Q3 roadmap
- Hiring"
```

Or via the API with `markdown` as a body param:

```bash
ntn api v1/pages \
  parent[page_id]=abc123 \
  properties[title][0][text][content]="Meeting notes" \
  markdown="# Agenda

- Q3 roadmap
- Hiring"
```

### Edit a page

Replace a page's content with markdown:

```bash
ntn pages edit <page-id> --content "## Update

Shipped the prototype."
```

Pass markdown via stdin when it's long:

```bash
cat notes.md | ntn pages edit <page-id>
```

### Query a data source

A data source is a table of pages under a Notion database. The dedicated
command:

```bash
ntn datasources query <data-source-id> --limit 50
ntn datasources query <data-source-id> --filter '{"property":"Status","select":{"equals":"Open"}}'
ntn datasources query <data-source-id> --start-cursor <cursor>   # from next_cursor
```

For sorts, compound filters, or `filter_properties`, use the API directly:

```bash
ntn api v1/data_sources/<data-source-id>/query \
  filter:='{"and":[{"property":"Status","select":{"equals":"Open"}},{"property":"Priority","number":{"greater_than_or_equal_to":2}}]}' \
  sorts:='[{"property":"Priority","direction":"descending"}]' \
  page_size:=25
```

Paginate until `has_more` is false; results cap at 10,000 pages. For large
data sources, narrow with filters or use webhooks instead.

### Find a data source ID

Data sources live under a database. Retrieve the parent database and read the
`data_sources` array:

```bash
ntn api v1/databases/<database-id>
```

Or resolve a database ID to its data source IDs:

```bash
ntn datasources resolve <database-id>
```

### Upload a file

`ntn files create` handles the whole lifecycle (create → send bytes →
complete) and prints the upload ID:

```bash
ntn files create < ./photo.png
```

Script-friendly output (`--plain` puts the upload ID first):

```bash
FILE_UPLOAD_ID=$(ntn files create --plain < ./photo.png | cut -f1)
ntn files create --json < ./photo.png
```

Override inferred filename / MIME when piping generated bytes:

```bash
generate-report --format pdf \
  | ntn files create --filename weekly-report.pdf --content-type application/pdf
```

Import a file already hosted at a public HTTPS URL (async — poll with
`ntn files get` until `uploaded`):

```bash
FILE_UPLOAD_ID=$(ntn files create --plain \
  --external-url https://example.com/photo.png --filename photo.png | cut -f1)
```

Attach the upload within one hour of its `expiry_time` by referencing its ID
in a page/block payload:

```bash
ntn api "v1/blocks/$PAGE_ID/children" -X PATCH \
  children[0][type]=image \
  children[0][image][type]=file_upload \
  children[0][image][file_upload][id]="$FILE_UPLOAD_ID"
```

List or fetch uploads: `ntn files list`, `ntn files get <upload-id>`.

## `ntn api` — full request syntax

`ntn api` is a general authenticated client for the Notion REST API. Pass a
path (leading slash optional); a GET is sent unless you add a body or `-X`.

```bash
ntn api v1/users
ntn api v1/users/me
ntn api "v1/pages/$PAGE_ID" -X PATCH archived:=true
```

### Inline input forms

| Form           | Meaning                        | Example                                        |
| :------------- | :----------------------------- | :--------------------------------------------- |
| `path=value`   | Body field, string value       | `parent[page_id]=abc123`                       |
| `path:=json`   | Body field, JSON-typed value   | `archived:=true` `properties[Priority][number]:=2` |
| `name==value`  | Query parameter                | `page_size==100` `start_cursor==<cursor>`      |
| `Header:Value` | Request header                 | `Accept:application/json`                      |

- `=` keeps a value a string; `:=` keeps its JSON type (boolean, number,
  array, object, `null`).
- Nested objects: bracket or dot notation,
  `properties.Name.title[0].text.content="..."`. Use explicit array indexes
  when order matters, `[]` to append repeated values in order, and brackets
  for keys with spaces or punctuation.
- Body present (inline, `--data`, or stdin JSON) makes `POST` the default —
  use `-X` to override.

### JSON from a file or stdin

Use inline inputs for small bodies; use JSON when the body is complex.

```bash
ntn api v1/pages < create-page.json
ntn api v1/search --data '{"query":"roadmap","page_size":10}'
jq -n '{"parent":{"page_id":"'$PARENT'"}}' | ntn api v1/pages
```

Use only one body source per request (stdin, `--data`, or inline). Headers
and query parameters combine with any one body source.

### Inspect endpoints before calling

```bash
ntn api ls                 # list the public API surface
ntn api ls --json          # machine-readable
ntn api v1/comments --help # live endpoint help
ntn api v1/comments --spec -X POST      # OpenAPI fragment
ntn api v1/comments --docs -X POST      # official docs for the operation
```

### Debug

`ntn --verbose api <path>` prints method, URL, headers, body, status, and
response to stderr (the `Authorization` header is redacted). Never use
`--unsafe-verbose` outside a controlled local environment.

## Notion-flavored markdown

The `ntn pages` commands and the `/markdown` endpoints use an extended
CommonMark format. Tabs are used for indentation; child blocks are indented
one tab deeper.

Rich text: `**bold**` `*italic*` `~~strikethrough~~` `` `code` `` `[link](URL)`
`$math$` `<br>`. Underline/color: `<span underline="true">text</span>`,
`<span color="blue">text</span>`.

Block colors: append `{color="Color"}` to the first line of a block. Colors:
`gray brown orange yellow green blue purple pink red` plus `*_bg` variants.

```md
# Heading {color="blue"}
## Heading {color="gray_bg"}

> Quote with a <br> line break

- [ ] Unchecked todo
- [x] Checked todo

<callout icon="🎯" color="blue_bg">
	Ship the MVP by **Friday**.
</callout>

<details color="gray">
<summary>Toggle title</summary>
	Children indented one tab
</details>

<columns>
	<column>Left</column>
	<column>Right</column>
</columns>

<table_of_contents color="gray"/>

![Caption](https://example.com/photo.png)
```

Mentions: `<mention-user url="..."/>`, `<mention-page url="...">Title</mention-page>`,
`<mention-date start="2026-05-15"/>`. Custom emoji: `:name:`. Citations: `[^URL]`.

Headings 5/6 collapse to H4. Multiple `>` lines render as separate quote
blocks — use `<br>` inside a single `>` for multi-line quotes. Escapes: `\`
`*` `~` `` ` `` `$` `[` `]` `<` `>` `{` `}` `|` `^` (not needed inside code
blocks). Full reference:
https://developers.notion.com/guides/data-apis/enhanced-markdown

## Notion Workers

Workers are TypeScript programs Notion hosts for you. A worker can expose
**syncs** (pull external data into Notion databases on a schedule), **tools**
(callable by Notion's Custom Agents / AI), and **webhooks** (receive HTTP
events from GitHub, Stripe, etc.). Requires Node.js 22+ / npm 10+.

### Quickstart

```bash
ntn workers new my-worker
cd my-worker
# edit src/index.ts, add secrets with ntn workers env set
ntn workers deploy          # prompts to authenticate on first run
ntn workers exec sayHello -d '{"name": "World"}'
```

`src/index.ts` exports a single `Worker` instance; capabilities are registered
with `worker.tool(...)`, `worker.sync(...)`, and `worker.webhook(...)`:

```typescript
import { Worker } from "@notionhq/workers";
import { j } from "@notionhq/workers/schema-builder";

const worker = new Worker();
export default worker;

worker.tool("sayHello", {
  title: "Say Hello",
  description: "Returns a friendly greeting",
  schema: j.object({
    name: j.string().describe("Who to greet"),
  }),
  execute: ({ name }) => `Hello, ${name}!`,
});
```

`ntn workers deploy` builds and uploads the worker in the current directory.
It creates a new worker when `workers.json` is missing, otherwise updates it
(`--name` is required when creating, forbidden when updating). Worker IDs
resolve from `--worker-id`, then `workers.json` in the current directory.

### Writing tools

Build the input schema with the `j` schema builder from
`@notionhq/workers/schema-builder` — it generates the JSON Schema and types
the `execute` input. It marks properties required and sets
`additionalProperties: false`; make optional fields `.nullable()` and handle
them explicitly in `execute`.

```typescript
worker.tool("searchTickets", {
  title: "Search Tickets",
  description: "Search the support queue for the user's tickets.",
  schema: j.object({
    query: j.string().describe("The search query."),
    limit: j.number().describe("Max results to return.").nullable(),
    status: j.enum("open", "closed").describe("Status to search."),
  }),
  outputSchema: j.object({
    results: j.array(j.object({
      id: j.string().describe("The ticket ID."),
      title: j.string().describe("The ticket title."),
      url: j.string().describe("A URL for the ticket."),
    })),
  }),
  execute: async ({ query, limit }) => {
    const tickets = await searchTickets({ query, limit: limit ?? 10 });
    return { results: tickets };
  },
});
```

- **Title / description** — keep the title short; write the description as an
  instruction boundary (what it does and when to use it). Narrow beats broad.
- **`.describe()` every field** — field descriptions tell the agent what each
  value means.
- **Structured output** — return JSON-serialisable objects (not just strings);
  add `outputSchema` when the shape is predictable so the worker validates it.
- **Read-only tools** — set `hints: { readOnlyHint: true }` when there are no
  side effects. They can be auto-executed without prompting; unmarked tools
  are treated as writes and ask the agent's user for permission.
- **Calling Notion / external APIs** — `execute(input, context)` gives you
  `context.notion`, a preauthenticated Notion SDK client with the same
  permissions as the Custom Agent running the tool. For external APIs use
  worker secrets (`process.env`, set via `ntn workers env set`) or OAuth.

### Test tools locally

Run a capability against your local code with `--local` before deploying:

```bash
ntn workers exec lookupCustomer --local -d '{"email":"ada@example.com"}'
ntn workers exec lookupCustomer --local --dotenv .env.local -d '{"email":"ada@example.com"}'
ntn workers exec lookupCustomer --local --no-dotenv -d '{"email":"ada@example.com"}'
```

The CLI loads `.env` by default. Note: the runtime's preauthenticated Notion
client is NOT available locally — set `NOTION_API_TOKEN` (a personal access
token) in `.env` so the SDK client works during local testing. After
deploying, run the hosted version with the same command minus `--local`, then
add the tool to a Notion Custom Agent from its tool configuration.

### Lifecycle commands

```bash
ntn workers new [dir]                  # scaffold (--force, --no-git, --no-install)
ntn workers deploy                     # build + upload
ntn workers list                       # alias: ls
ntn workers get [worker-id]            # details for one worker
ntn workers create --name <name>       # create without deploying code
ntn workers delete [worker-id]         # alias: rm (--yes to skip prompt)
ntn workers exec <key> -d '{"...":...}'# run a capability (--local to test locally)
ntn workers capabilities list          # deployed capabilities
ntn workers tui                        # interactive terminal UI
```

Most worker subcommands accept `--json` / `--plain` output.

### Syncs

```bash
ntn workers sync trigger <key>                 # run now, bypass schedule
ntn workers sync trigger <key> --preview       # run without writing to target
ntn workers sync pause <key>
ntn workers sync resume <key>
ntn workers sync status [key]                  # live status (--no-watch)
ntn workers sync state get <key>               # cursor + stats
ntn workers sync state reset <key>             # restart from scratch
```

Declared databases are bound to existing Notion databases with
`ntn workers databases attach <key> <database-url-or-id>` (detach with
`ntn workers databases detach <key>`; `attach` can overwrite or delete rows —
it prompts for confirmation).

### Env / OAuth / runs / webhooks

```bash
ntn workers env set KEY=VALUE...
ntn workers env list                  # keys only, values are write-only
ntn workers env unset <key>
ntn workers env pull                  # to local .env (--file, --no-file)
ntn workers env push                  # from local .env

ntn workers oauth start <key>         # start provider OAuth flow
ntn workers oauth show-redirect-url   # configure with your provider
ntn workers oauth token <key>         # print access token (--plain to pipe)

ntn workers runs list                 # recent runs
ntn workers runs logs <run-id>

ntn workers webhooks list             # webhook URLs for the worker
```

Webhook URLs are secrets — anyone with the URL can POST events unless you add
signature verification. Syncs/workers may be gated by workspace plan; see the
Workers docs for current plan requirements.

## Notes

- Page, database, and data source IDs are UUIDs (dashes optional).
- `ntn api` uses the latest supported `Notion-Version` by default; override
  per-request with `--notion-version 2026-03-11` or per-session with
  `NOTION_API_VERSION`.
- API rate limits still apply — the CLI doesn't bypass them.
- The API cannot set database **view** filters (UI-only). Views are managed
  separately via the views endpoints.
- Use `ntn api ls` and `ntn api <path> --docs -X <METHOD>` to discover the
  exact request schema for any endpoint before building a body.
- For a streaming in-session alternative, Notion also ships an MCP server —
  but `ntn` covers one-shot and scripted work with no extra setup.
