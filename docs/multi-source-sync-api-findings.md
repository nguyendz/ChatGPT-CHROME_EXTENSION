# Multi-source sync: ChatVault API and extraction findings

**Status:** source-code research and integration proposal only. No new provider
is implemented in ChatGPT Local Sync by this document.

**Reviewed:** 2026-10-27.

**Reference checkout:** `C:\Work\github\ChatVault-Exporter-Chrome-Extension`,
version **0.9.11**, commit `1e61ba6cbcc2e86cff9a92815ec8a49e71227d08`.
The source links below resolve against that sibling checkout; they are local
research references, not files shipped in this repository.

## 1. Main finding: an extraction interface, not provider history APIs

ChatVault supports **five provider families through six platform adapters**:
ChatGPT, Claude, Gemini, Grok on its own site, Grok on X, and Perplexity.

For conversation text, it reads the authenticated website's rendered DOM and,
where available, clicks copy controls and reads the clipboard. It does **not**
implement HTTP APIs for listing or fetching Claude, Gemini, Grok, or Perplexity
history. There are no verified endpoint URLs, authentication payloads,
pagination contracts, remote update tokens, or account/workspace identity
contracts for those providers in this checkout.

Consequently:

- This research is enough to design **manual current-chat snapshot sync** for
  additional sources, subject to live validation and account isolation.
- It is **not** enough to implement lossless, account-wide incremental sync for
  those sources.
- Do not substitute model inference APIs for consumer conversation-history
  APIs; they are different capabilities.
- Do not treat DOM text as the provider's raw conversation payload or invent a
  ChatGPT `mapping` to make it pass the current host validator.

The explicit network requests found in ChatVault's background worker are
ChatGPT attachment filename probes (`HEAD`, then a range `GET` fallback).
Normal website loading, copy actions, and native download controls can still
cause browser traffic. "DOM extraction" does not mean the website works offline.

### Evidence map

| Reference | Relevant behavior |
|---|---|
| [Manifest](../../../ChatVault-Exporter-Chrome-Extension/manifest.json) | Version, allowed origins, content-script injection, extension permissions |
| [Content script](../../../ChatVault-Exporter-Chrome-Extension/content.js), `detectPlatform`, `platformToDisplayName` (lines 38-60) | Platform keys and canonical display names |
| Same content script, `extractClaudeRowDomConversation` (467), `extractClaudeConversation` (547) | Claude virtualized and legacy transcript handling |
| Same content script, `extractGeminiConversation` (1827) | Gemini extraction; no history endpoint |
| Same content script, `extractGrokConversation` (2113), `extractGrokXConversation` (2320), `extractPerplexityConversation` (2591) | Remaining provider adapters |
| Same content script, `serializeToJSON` (3147), `resolveExportFlags` (3384) | Export schema and format options |
| Same content script, Claude project helpers (3775-3880) | Rendered project/chat discovery |
| Same content script, message listener (3982), `handleExtraction` (4072), `skipDownload` branch (4209) | Request/response interface |
| [Background worker](../../../ChatVault-Exporter-Chrome-Extension/background.js), `fetchWithHeadersForFilename` (618), `handleProjectExport` (747) | Attachment probes and sequential batch navigation |
| [ChatVault README](../../../ChatVault-Exporter-Chrome-Extension/README.md) | Declared support, disabled Spaces batch export, usage constraints |

The checkout contains built JavaScript with original `src/...` section markers;
those original source directories are not present. Line references apply only
to the pinned commit. These are static code findings, not signed-in API tests.

## 2. Provider and capability inventory

| Platform key | Accepted website | Current-chat text | Project/batch discovery exposed | Attachment download |
|---|---|---|---|---|
| `chatgpt` | `chatgpt.com`, `chat.openai.com` | DOM/clipboard | ChatGPT Projects | Yes, current chat only |
| `claude` | `claude.ai` | DOM; clipboard fallback path in legacy layout | Claude Projects and rendered Recents | No |
| `gemini` | `gemini.google.com` | DOM/clipboard | No | No |
| `grok` | `grok.com` | DOM/clipboard | No | No |
| `grok-x` | `x.com`, pathname beginning `/i/grok` | Separate DOM adapter; assistant clipboard | No | No |
| `perplexity` | `perplexity.ai`, `www.perplexity.ai` | Direct DOM text | No; Spaces helpers exist but public dispatch disables them | No |

All these hosts are allowed by ChatVault's manifest. OpenAI attachment downloads
also allow HTTPS `*.oaiusercontent.com`. Those permissions belong to ChatVault,
not this extension.

Neither Grok surface should be assumed to share conversation IDs, accounts, or
history. Keep distinct source keys initially, even if the viewer later groups
them under one provider label.

## 3. Claude extraction contract

### Current virtualized transcript

- Transcript root: `[data-testid="transcript-list"]`.
- Rows: `[data-testid="transcript-row"]`, with numeric `data-index`.
- Role signals: `data-perf-row="human"` / `"assistant"`, and nested
  `[data-testid="user-message"]` / `[data-testid="assistant-message"]`.
- Assistant text prefers `.standard-markdown` and `.progressive-markdown`
  blocks, excluding nested duplicates. Tool/artifact UI between those blocks
  is not a lossless tool or artifact export.
- Optional row timestamp comes from `time[datetime]`.
- Extraction sweeps rendered windows into an index-keyed collection, sorts
  collected rows, checks for missing indices, and restores the original scroll
  position. It handles ordinary and reversed scrollers.
- A hidden tab fails with a keep-the-tab-visible error. Failure to reach the
  end or missing indices marks the extraction partial.
- Exported turn IDs are synthetic `row-<index>:<role>`, not verified persistent
  Claude message identifiers.

### Legacy layout

The fallback handles `div[data-test-render-count]` pairs, user-message role
signals, assistant streaming markers, copy buttons such as
`button[data-testid="action-bar-copy"]`, and direct text. Layout support is
heuristic and must be tested against the signed-in page.

### Projects and chat discovery

- Project links: `a[href*="/project/"]`; IDs are parsed from
  `/project/<hex-and-hyphen-id>`.
- Chat links prefer `a[href^="/chat/"]`, with
  `a[data-dd-action-name="conversation-cell"]` as another selector.
- On a project page, discovery excludes sidebar/navigation links and scans
  main-page chat links. It does not establish complete project pagination.
- Outside a project page, it scrolls Recents and scans sidebar roots.
- Results are `{ projects: [{ id, name, url }] }` and
  `{ chats: [{ id, title, url }] }`.
- `getCurrentProject` returns `{ project: { id, name: null } }` for a matching
  project route, otherwise `{ project: null }`.

These are DOM routes, **not REST endpoints**. Discovered links prove only that
those chats were rendered/discovered, not that the entire account was listed.

## 4. Gemini extraction contract

- Preferred pair container: `div.conversation-container[id]`.
- A pair contains `user-query` and `model-response`.
- Scroll root strategies include
  `infinite-scroller[data-test-id="chat-history-container"]`, `#chat-history`,
  `.chat-history-scroll-container`, or a scrollable ancestor.
- User copy control: `button[aria-label="Copy prompt"]`.
- Assistant copy controls: `button[data-test-id="copy-button"]` or
  `button[aria-label="Copy"]`.
- Direct user text prefers `.query-text-line`, then `.query-text`.
- Direct assistant text prefers `.markdown.markdown-main-panel`, then
  `message-content`, with a broader text fallback.
- The direct assistant path strips source footnotes/chips/carousels, avatar,
  processing, and other decorative elements. Citation structure is therefore
  not preserved.
- The containing pair's DOM ID becomes `turn_id` for **both** user and assistant.
  It is not unique per message; uniqueness needs at least role plus position.
- User timestamps are read from `time[datetime]` when present. There is no
  verified remote conversation update time.
- Legacy `ms-chat-turn` extraction guesses alternating roles with confidence
  `0.60` and always returns `partial: true`.
- No project enumeration, history listing, stable conversation-ID parser, or
  account resolver is supplied.

Do not specify Gemini private RPC names or `batchexecute` payloads from this
repository: none are implemented or validated here.

## 5. Other sources and important limitations

### Grok on grok.com

Uses `div[id^="response-"]` containers. Role detection combines alignment,
buttons, bubble styling, edit/regenerate controls, and response-time signals.
Text is copied when possible, otherwise taken from
`.message-bubble .response-content-markdown`, `.markdown`, or cleaned container
text. The DOM response ID becomes `turn_id`; its cross-session stability has
not been established. Tied role signals can cause a container to be skipped.

### Grok on X

Uses a different flat DOM, not the grok.com selectors. Assistant boundaries
come primarily from `button[aria-label="Copy text"]`; sibling blocks before
assistants are treated as user content, with follow-up/composer exclusions.
User text is direct-only. There are no reliable per-turn IDs in this path.
Boundary inference can omit messages, including a trailing user message without
a following assistant boundary.

### Perplexity

Uses query-copy buttons (`aria-label="Copy query"` / `"Copy Query"` or
`data-testid="copy-query-button"`) and assistant `aria-label="Copy"` buttons,
excluding code-block buttons. Turns are sorted by vertical position.

User text selectors include the user bubble's
`.whitespace-pre-wrap.break-words`; answers prefer `.prose.dark\:prose-invert`,
`.prose.text-pretty`, and answer/assistant test IDs. Clipboard extraction is
skipped for speed. The broad assistant fallback removes `pre` and `code`, so
code can be lost on that fallback.

Deduplication uses role, the first 150 content characters, and content length.
Distinct repeated messages can therefore be collapsed. No stable message IDs
or complete citations/assets contract is supplied. Spaces discovery functions
exist but are not enabled by the message listener; do not advertise Spaces
batch sync based on those helpers.

### Shared limits and completeness

Shared settings target 500 turns, 60 seconds, 100 generic scroll iterations,
three stable-count observations, and a 2-second clipboard wait. Claude's row
sweep has a separate 400-step bound. Oversized content is flagged at more than
100,000 JavaScript string units; this is not a byte-size guarantee or truncation
limit. These are circuit breakers, not proof of complete export or uniformly
enforced hard limits across every path.

The generic scroll helper stops when the rendered element count stabilizes.
A virtualized list may keep the same count while replacing messages, and the
helper does not itself report a completeness error. Thus `partial_export: false`
means only that the extractor did not flag partial output. It does **not**
prove all remote messages, branches, edits, artifacts, files, or citations were
captured.

## 6. ChatVault's internal message API

This is an interface inside the **ChatVault extension**, not a public HTTP API
or an external-extension API. Requests target an injected content script through
`chrome.tabs.sendMessage`. Copying this caller into our service worker would
not let it message another extension's content script. Integration requires our
own reviewed adapter or an explicitly designed import/bridge.

| Request `action` | Options | Response |
|---|---|---|
| `ping` | None | `{ alive: true }` |
| `detect` | None | `{ platform, supported }`; unsupported platform is `null` |
| `waitForConversation` | `options.timeout` (default 15000 ms), `options.pollInterval` (default 400 ms) | `{ ready: true, waitedMs }` or `{ ready: false, error, waitedMs? }` |
| `extract` | `options.includeJson`, `includeMarkdown`, `includeSdoc`, `skipDownload`, `userProjectName` | Success object below, or `{ success: false, error, errors? }` |
| `discoverProjects` | None | `{ projects }` for ChatGPT/Claude; unsupported response includes `error` |
| `discoverChats` | None | `{ chats }` for ChatGPT/Claude; failures/unsupported responses include `error` |
| `getCurrentProject` | None | `{ project }` or `{ project: null }` |
| `listChatGPTAttachments` | None | ChatGPT-only result with `files`; errors include `success: false, error, files: []` |

Use `includeJson: true`, `includeMarkdown: false`, `includeSdoc: false`,
`skipDownload: true` when obtaining structured text without saving files.
At least one format must be enabled. If any explicit include flag is supplied,
only flags exactly equal to `true` are enabled. With no include flags, the
legacy `format` option defaults to Markdown.

Successful `skipDownload` responses contain:

- `success: true`;
- `json`, `markdown`, `sdoc`: serialized **strings**, or `null` for disabled
  formats; `json` must be parsed and validated separately;
- `chatName`, `chatId`, `chatStartedYyyyMmDd`;
- `metadata`: export metadata plus `extraction_time_ms`, `formats_exported`,
  `source_url`, and `chat_started_yyyy_mm_dd`;
- `integrityWarnings`: warning strings from enabled serializers.

`chatId` is not reliably populated for Claude, Gemini, or either Grok adapter.
Their extraction pipeline resolves a title but does not set `resolvedChatId`.
Batch export can fall back to the previously discovered chat ID. JSON output
itself has no dedicated conversation-ID or title field.

`success: true` can contain a partial export. Inspect the JSON's
`export_metadata.partial_export`, `extraction_errors`, and `integrity_warnings`,
as well as per-turn flags. Extraction may write to the clipboard; the original
clipboard is restored only best-effort.

Batch export in the background worker navigates a tab through selected URLs,
waits for readiness, and calls `extract` with `skipDownload: true`. It uses up
to three attempts with a 3-second retry delay. This is not background history
pagination or an incremental sync engine.

## 7. JSON export schema 1.0

`serializeToJSON` emits the following structure. This is a synthetic example,
not a captured conversation:

```json
{
  "schema_version": "1.0",
  "export_metadata": {
    "source_platform": "gemini.google.com",
    "source_url": "https://gemini.google.com/EXAMPLE_ONLY",
    "export_timestamp": "2026-10-27T07:00:00+11:00",
    "chat_started_yyyy_mm_dd": null,
    "extension_version": "0.9.11",
    "total_turns": 2,
    "flagged_turns": 0,
    "partial_export": false,
    "extraction_errors": [],
    "integrity_warnings": []
  },
  "conversation": [
    {
      "turn": 1,
      "role": "user",
      "content": "Synthetic question",
      "classification_confidence": 0.99,
      "classification_source": "structural",
      "extraction_method": "direct",
      "turn_id": "example-pair"
    },
    {
      "turn": 2,
      "role": "assistant",
      "content": "Synthetic answer",
      "classification_confidence": 0.99,
      "classification_source": "structural",
      "extraction_method": "direct",
      "turn_id": "example-pair"
    }
  ]
}
```

`source_platform` uses the display names in the capability table's website
column, canonicalizing ChatGPT to `chatgpt.com`, Perplexity to `perplexity.ai`,
and Grok-on-X to `x.com/i/grok`. `chat_started_yyyy_mm_dd` is inferred and may be
`null`; `export_timestamp` is capture time, not remote modification time.

Optional turn fields are `timestamp`, `flagged`, `flag_reason`,
`extraction_method`, `turn_id`, `model`, and `needs_user_resolution`.
Content can be clipboard Markdown or plain DOM text; it is not uniformly
Markdown and carries no explicit content-format field. Confidence values are
heuristic labels, not calibrated correctness or completeness probabilities.

## 8. Relationship to our current ChatGPT API sync

Our extension already uses actual authenticated ChatGPT web endpoints through
[chatgpt-client.ts](../lib/chatgpt-client.ts):

| Method | Path on `https://chatgpt.com` | Purpose |
|---|---|---|
| GET | `/api/auth/session` | Access token and candidate user/workspace identity |
| GET | `/backend-api/conversations?offset=<n>&limit=<n>` | History-list pages and update tokens |
| GET | `/backend-api/conversation/<encoded-id>` | Raw mapping-tree conversation |
| GET | `/backend-api/gizmos/snorlax/sidebar?conversations_per_gizmo=5&limit=20&owned_only=false` | Project metadata; root continuation is unverified |

These are consumer website endpoints, not a supported public provider API.
See [ChatGPT API findings](./local-sync-api-findings.md),
[the sidebar note](./side-bar.md), and [Wave 5](./local-sync-wave-5-plan.md) for
evidence limits and the separate file-download flow. Retain this API-backed
ChatGPT path instead of downgrading it to ChatVault-style DOM capture.

Current integration barriers:

| Surface | Existing assumption | Required multi-source work |
|---|---|---|
| [Extension configuration](../wxt.config.ts) | Only `https://chatgpt.com/*`; `activeTab` and `nativeMessaging`; no provider content scripts | Add deliberately scoped origins and extraction execution/injection |
| [Protocol](../lib/sync/protocol.ts) | `AccountScope = { userId, workspaceId, email? }`; no source discriminator | Version/advertise a provider-aware contract; reject unsupported combinations explicitly |
| [Host database](../local-app/host/db.ts) | Account key is JSON of user/workspace IDs; conversation and message IDs are global primary keys | Namespace identities by provider/account; migrate keys and all foreign-key references safely |
| Same database, `upsertConversation` | Requires matching `raw.conversation_id`, valid `raw.mapping`, and matching SHA-256 | Add provider-specific payload validation and normalization, not fake ChatGPT payloads |
| [ChatGPT parser](../lib/chatgpt-parse.ts) | Mapping tree, branches, ChatGPT content types | Keep the existing parser; add a separate linear-transcript normalizer |
| [Asset references](../lib/asset-refs.ts), [asset sync](../lib/sync/assets.ts) | ChatGPT file identities and download flow | Gate by provider capability; do not reuse ChatGPT credentials or URL rules on other sites |
| [Viewer archive](../local-app/viewer/archive.ts), [Markdown export](../local-app/viewer/markdown.ts) | Current archive is ChatGPT-oriented | Carry provider, provenance, text format, and snapshot completeness through viewing/export |

The host computes SHA-256 over `JSON.stringify(raw)` encoded as UTF-8.
ChatVault's pretty-printed JSON string is not directly interchangeable with
that contract. Preserve source bytes if importing exports, but explicitly
define which representation is hashed for storage and change detection.

## 9. Proposed multi-source sync boundary (not implemented)

### Identity and provenance

Use distinct source keys `chatgpt`, `claude`, `gemini`, `grok`, `grok-x`,
`perplexity`. Scope conversations by `(source, accountScopeId,
remoteConversationId)` and scope native message IDs to their conversation.
Use surrogate local keys or compound keys consistently, including project,
asset, run, failure, and viewer references.

For DOM-only captures:

- Require a verified account/tenant resolver before unattended sync. ChatVault
  does not supply one.
- A manual prototype may use an explicitly user-selected local account scope,
  clearly labeled **not remotely verified**, with confirmation on account
  changes. Never silently assign a default account or merge by email/title.
- Validate source host and conversation route together. Remove unnecessary
  query/fragment data from stored canonical URLs without losing identity.
- Add live-verified route parsers; only Claude's `/chat/<id>` discovery is
  demonstrated for the new sources here. Do not invent Gemini/Grok ID rules.
- If stable conversation identity cannot be established, save a clearly
  separate imported snapshot, not an update to an existing conversation.
- Preserve the original payload/export and capture provenance. Mark
  `captureKind` as API payload, DOM snapshot, or imported export; DOM data
  must never be labeled a complete remote mapping tree.

### Capability-based behavior

Represent capabilities explicitly: current-chat capture, history listing,
remote update token, project discovery, assets, stable message IDs, and
branch preservation. "Unsupported" must be distinct from a supported operation
returning an empty result.

For the initial Claude/Gemini DOM adapters, enable only manual current-chat
capture after validation. Keep account-wide incremental sync, remote deletion
detection, and assets disabled. Claude project discovery can be a later,
separate capability with explicit coverage warnings.

### Snapshot persistence and change detection

- Track `capturedAt` separately from remote creation/update time. Unknown remote
  timestamps remain `null`.
- Preserve `partial`, errors, integrity warnings, and an independent
  completeness state such as **unknown**, **partial**, or **verified within a
  defined scope**. A false ChatVault partial flag alone is still **unknown**.
- Do not overwrite a known better/full snapshot with a failed or partial one.
  Retain degraded attempts separately or require explicit user acceptance.
- DOM row indices, pair IDs, and ordinal positions are snapshot-local unless
  proven stable. Do not interpret changed indices as remote additions/deletions.
- Keep storage-integrity hashes separate from semantic change hashes. A semantic
  hash excludes volatile capture timestamps/durations and uses a documented,
  deterministic representation of content and meaningful metadata.
- Without stable provider message IDs, replace/version a validated snapshot
  atomically; do not claim accurate "new message" counts from guessed identities.
- Never infer remote deletion from an absent sidebar link, rendered-window
  omission, failed request, hidden tab, or bounded extraction.

### Browser, credential, and rendering boundaries

Keep cookies, access tokens, session responses, and clipboard contents out of
Native Messaging and diagnostic reports. New provider cookie/page-context
requirements need separate validation; do not copy ChatGPT's bearer-token flow.
Use narrowly scoped injection and host permissions, explicit user initiation,
visible-tab guidance, cancellation, and account-change checks.

Preserve plain-text versus Markdown provenance where known. Escape/sanitize all
new-provider content in the viewer, prohibit automatic remote media loads, and
keep attachment support off until provider-specific fetch/redirect allowlists
and file identities are verified.

## 10. Remaining verification before implementation

For each new provider, collect sanitized shape evidence and synthetic fixtures,
not account details, chat contents, cookies, tokens, or private diagnostic logs.

1. **Identity:** stable conversation route, account identity, tenant/workspace
   semantics, multiple accounts, and mid-run account switching.
2. **Current-chat fidelity:** short and long chats, virtualization, hidden tabs,
   streaming responses, edited prompts, regenerations, repeated identical
   messages, non-English UI, code blocks, and attachment-only turns.
3. **Failure visibility:** login expiry, DOM changes, clipboard denial, missing
   rows, timeout/limit exit, cancelled extraction, and unknown roles must not
   become successful complete snapshots.
4. **History APIs, if pursued:** observe actual read requests in the signed-in
   browser; document method, path, auth mechanism, sanitized response schema,
   pagination termination, ordering, archive/project coverage, and throttling.
   No such new-provider endpoint is verified by this research.
5. **Storage:** duplicate remote IDs across providers/accounts, repeat-capture
   idempotence, volatile metadata, partial-after-full capture, migration
   rollback/recovery, and existing ChatGPT data preservation.
6. **End-to-end:** provider-aware protocol, database, viewer filters, exports,
   local assets, and diagnostics must agree on identity and completeness.

**Suggested sequence:** provider-aware storage/protocol design and migration;
manual Claude capture; manual Gemini capture; viewer/export provenance;
then independently verified history APIs and remaining providers. This is a
proposal for later work, not a claim that multi-source sync is already enabled.
