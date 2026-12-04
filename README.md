# ChatGPT Local Sync

A Chrome extension for syncing saved ChatGPT conversations to a local SQLite
database through a Chrome Native Messaging host.

## Current behavior

- **Sync latest 10 chats (validation)** is the default scope. The extension
  requests one conversation-list page with `offset=0&limit=10` and fetches
  details for at most those ten entries. It does not page further or rank the
  complete account history. ChatGPT ordering is unverified, so this is a small
  validation sample, not guaranteed account-wide latest chats. Choose **All
  chats** to scan and sync the full list.
- Every request to ChatGPT is serialized and separated from the preceding
  request by at least two seconds after its response is read.
- Sync results report new chats and newly added message IDs, along with
  updated, unchanged, and failed chat counts.
- **Stop** finishes the current request/upsert and preserves conversations
  already committed. A later run starts the list scan again from the beginning.
- **Open local viewer** launches the read-only archive in a browser tab.
  **Open** expands the local-sync details, including **Sync this chat**,
  connection status, and diagnostics.
- A safe-URL-only change refreshes conversation metadata without rewriting
  message rows; an identical payload is a no-op.
- ChatGPT credentials stay in the extension and are not sent to the local host.
- Sync is manual and always user-started; there is no scheduled or live sync.
  Project/archive reconciliation is not included yet.
- Optional **Include images & files** (off by default) also downloads the files
  that saved chats reference: uploaded and generated images, attachments, and
  code-interpreter outputs. Files are stored once by SHA-256 under
  `%LOCALAPPDATA%\ChatGPTBackup\assets`. Limits: 5 MB per file, 10 MB and 50
  files per run; remaining files, including those of earlier chats, download
  over later runs. File problems never fail the chat sync. The ChatGPT login
  token is only sent to chatgpt.com, and signed download URLs are never logged.
  Requires host v0.7.0 (schema 5).

For local setup, host registration, verification, and removal, see the
[local development waves](./docs/local-sync-development-waves.md#run-wave-1-locally).
The [Wave 3 plan](./docs/local-sync-wave-3-plan.md) records all-chat behavior
and remaining live acceptance checks.

## Inspect the local database

The read-only CLI can report row counts and recent sync outcomes:

```powershell
node .\local-app\scripts\db-query.mjs counts
node .\local-app\scripts\db-query.mjs runs
```

`list` shows compact conversation IDs; `show <id>` displays a selected
conversation. These commands open the database read-only.

## Local archive viewer (Wave 6A)

Build the viewer UI once from the repository:

```powershell
corepack pnpm viewer:build
```

With the local native host registered, choose **Open local viewer** in the
extension. Node.js 24 or newer is required. The viewer binds only to
`127.0.0.1` on a randomly assigned port, not your LAN. It reads
`%LOCALAPPDATA%\ChatGPTBackup\sync.db`; set `CHATGPT_SYNC_DATA_DIR` before
starting the host to use another archive directory. It never creates a missing
database, migrates its schema, or starts a sync. The extension keeps the viewer
available while at least one viewer tab remains open; closing the last tab
stops the local server within about 30 seconds.

To start it manually instead, run `corepack pnpm viewer` and open the full
private URL printed by the command. Keep that terminal running; press Ctrl+C
to stop the viewer.

- Select an archive account and a conversation to read its active branch.
  Message order follows the saved mapping tree, not timestamps.
- The sidebar shows saved project names when a project catalog has been synced.
  Projects without saved names and custom GPTs use provisional **Unnamed project**
  and **Unnamed custom GPT** labels, plus **No project marker**. Unknown marked
  metadata appears under **Other marked chats**, not as an inferred project.
  **All conversations** preserves the complete account list. Folder counts and
  pagination are account-scoped; switching folders clears the open chat.
- Project grouping uses conversation-root `gizmo_type = "snorlax"` with a
  `g-p-` gizmo ID; custom GPTs use `gizmo_type = "gpt"` with a `g-` ID.
  These are observed API conventions. Wave 4A stores project names/basic
  information from the sidebar separately; the catalog does not change saved
  chat membership. Provisional numbers may renumber when groups change.
  Saved projects with no local chats show a zero-count folder. Select a named
  project for its saved description, archive/update information, and freshness.
  Older saved information is retained when absent from a newer sidebar result.
  Grouping never writes to the DB.
- Use **Load more conversations/messages** for longer archives and chats.
- Use **Refresh archive** to reread saved data. If a sync changes a conversation
  between message pages, choose **Reload conversation** rather than mixing
  different versions.
- The private launch token is removed from the address bar and retained only
  in tab memory. Browser reload loses authorization; reopen the printed URL.
  Do not share it or terminal screenshots containing it.
- The app works without ChatGPT access or a running extension. Viewing is
  read-only and does not finalize or interfere with sync runs.
- Messages render Markdown (including tables, lists, quotes, tasks, and code)
  and sanitized HTML such as tables and expandable details. Fenced `html`/`htm`
  blocks keep their source visible and offer an opt-in **Preview HTML** button.
  Stored code messages and code examples remain escaped, not executed.
- HTML scripts, event handlers, inline styles, forms, and embedded pages are
  disabled. Images become labeled placeholders without downloading anything;
  external links open only after a click in a separate tab. No automatic remote
  requests are made.
- Saved images show inline (PNG, JPEG, GIF, WebP) and other files appear as
  download buttons; SVG and unknown types are never rendered. Files not yet
  downloaded show their state. Files are read through the authorized viewer API
  and displayed from local `blob:` URLs, so no remote request is made. Alternate
  branches are counted but not shown. Branch navigation and search are later
  Wave 6 milestones.
- **Export Markdown** (on an open conversation) downloads that chat's active
  branch as one `.md` file, or as a `.zip` with an `assets/` folder when the
  chat has saved files. **Export folder to Markdown** (under the folder
  picker) saves one `.md` file per conversation in the selected folder (plus one
  shared `assets/` subfolder when needed): Chrome
  and Edge ask for a destination directory and write into a subfolder named
  after the viewer folder; other browsers download a `.zip` of the same files.
  Files contain YAML front matter, role/model headings, and the saved message
  Markdown verbatim. Tick **User messages only** (above the folder button) to
  export just your own messages, with their uploaded files, for either export;
  the front matter records `included_roles: "user"`, file names end in
  ` - user messages`, and a folder export goes to a `<folder> - user messages`
  subfolder or `.zip`. Exporting re-reads saved data and never changes the DB.
  Re-exporting into the same directory overwrites files with the same name.

The viewer supports archive schemas 3, 4, and 5; older schemas retain provisional labels
until the host upgrades the archive on its next connection. It reads at most 50 chats or
100 messages per default page (maximum 100 / 200), with explicit errors for
responses over 8 MiB (64 MiB for a single Markdown export) or saved raw
conversations over 60 MiB. Content is never
silently truncated.

### Project information sync (Wave 4A)

Both **Latest 10** and **All chats** first sync sidebar project information;
renames refresh even when all chat update tokens match. Latest-10 still fetches
at most ten selected conversation details. Sidebar conversation previews are
not imported as full chats or used as remote totals.

Reload the built extension and re-register the host after updating. The
extension-launched viewer requires host v0.6.0 or newer (v0.7.0 for files). Host v0.5.0 introduced
the transactional schema 3 -> 4 migration; older hosts are rejected before an
incremental run starts. Existing chats/messages are preserved.

Project sync checks the session user/workspace/token before and after fetching
metadata and rejects non-null project workspace mismatches. This detects scope
changes; it does not establish endpoint coverage across every workspace.
If a root continuation cursor is returned, the unverified continuation request
fails explicitly and the previous catalog is retained. Useful chat sync can
continue after a non-auth project failure, but the overall result reports
failure and shows project status separately from failed-chat counts.

Full project-chat enumeration, archived coverage, missing/deleted reconciliation,
and a profile chooser remain unimplemented Wave 4B/4C work; archived coverage and
scheduled/live sync are descoped. No deletion or automatic-sync behavior is enabled.

Checks:

```powershell
corepack pnpm test:viewer
corepack pnpm test:viewer:browser
```

Build the viewer first for the browser check. That check uses a disposable
Chrome profile and synthetic archive, then cleans up both; no ChatGPT login
or real chat content is used. Set `CHROMIUM_PATH` to override Chrome's path.
See the [Wave 6 plan](./docs/local-sync-wave-6-plan.md) for the staged scope.

## API diagnostics

To investigate ChatGPT API behavior, open a signed-in ChatGPT tab, choose
**Open** in the extension, expand **Developer diagnostics**, and select
**Probe ChatGPT API**. It makes bounded read-only requests and records a
sanitized report in
`%LOCALAPPDATA%\ChatGPTBackup\logs\host.log`. Review only the `API_PROBE`
entries when sharing probe results. Failed sync runs add a sanitized
`SYNC_RUN_FAILURE` category summary to the same log; it excludes chat IDs and
failure text.

All-chats sync reads list pages until an empty page confirms the
end. Validation requests only the first ten entries and logs `validation-limit`
without claiming full-list completion. ChatGPT's `total` can grow with the offset (for example, 51 then 101);
it is not treated as an exact count or a consistency check. Short pages do
not stop listing. Duplicate IDs still trigger one restart, and persistent
duplicates fail explicitly. Listing progress shows the number read without
an assumed total.

Sync also writes full conversation-list and conversation-detail HTTP response
bodies to `%LOCALAPPDATA%\ChatGPTBackup\logs\api-debug.jsonl`, including
non-success responses and invalid JSON before validation. This private local
debug log includes chat titles, IDs, message contents, request URLs, HTTP status,
attempt numbers, and pagination checks with exact rejection reasons. Session
responses, request headers, and cookies are not captured; occurrences of the
active access token in response bodies or network errors are redacted.

Each JSONL line contains `runId`, `entryId`, zero-based `part`, `parts`, and
`data`. Group by `(runId, entryId)`, sort by `part`, verify all `parts` are
present, concatenate `data`, then parse the resulting JSON to reconstruct an
event. Large bodies are chunked, not truncated. The log is append-only and
has no automatic rotation; delete it manually when debugging is finished.
**Do not share this file without reviewing and redacting private content.**
A debug-log write failure explicitly fails the affected sync operation.
Rebuild/reload the extension and restart any existing native-host connection
after updating so both sides support debug logging.

## Multi-source sync research

The [ChatVault API and extraction findings](./docs/multi-source-sync-api-findings.md)
document Claude, Gemini, Grok, and Perplexity support in the reference exporter,
its internal message/JSON contracts, and the changes needed for provider-aware
local sync. The new-source paths are DOM snapshots, not verified history APIs.
This is research only; this extension still syncs ChatGPT only.

## Development checks

```powershell
corepack pnpm compile
corepack pnpm test:local-sync
node --test .\tests\messaging-bugs.test.mjs
corepack pnpm build
```
