# AGENTS.md

Notes for whoever works on this extension next, human or agent. Paths are repo-relative.

## What it is

A Raycast client for [Osaurus](https://osaurus.ai), which runs MLX models on Apple Silicon and
serves an OpenAI- and Ollama-compatible API at `http://localhost:1337` (API docs:
<https://docs.osaurus.ai/api>). Four commands (`src/ask-osaurus.tsx`, `src/manage-models.tsx`,
`src/search-models.tsx`, `src/search-history.tsx`), a Raycast AI model provider (`src/models.ts`,
declared by `"ai": { "modelProvider": "models" }` in `package.json`), and AI tools in `src/tools/`
with their instructions and evals in `ai.yaml`. `ray build` merges `ai.yaml` over `package.json`'s
`ai` key, so don't put `modelProvider` in `ai.yaml`.

| File                      | Holds                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------- |
| `src/lib/osaurus.ts`      | the HTTP API, and finding, opening and quitting the Osaurus app                    |
| `src/lib/server-toast.ts` | starting Osaurus when it's down, and opening `osaurus://` / `huggingface://` links |
| `src/lib/huggingface.ts`  | Hugging Face search, download sizes, and model cards                               |
| `src/lib/history.ts`      | the chat-history API (`/sessions`), and the Markdown export                        |
| `src/hooks/use-chat.ts`   | Ask's streaming chat                                                               |

## Osaurus has no API for these, so don't look for one

- **Download progress, or deleting one model.** Starting a download does have an API:
  `installModel()` posts a `models:` list to `/admin/config/apply` (loopback only), and the
  `download-model` tool uses it. Nothing reports progress; the model appears in `/api/tags` when
  done. So Add to Osaurus still opens `huggingface://?model=<repo>` in the Osaurus app, which shows
  its own download UI. The newer `osaurus://open_from_hf` link doesn't exist in every build. Hide
  Model only hides it in this extension. (Applying with `prune: true` deletes every installed model
  the list leaves out, and Osaurus asks for a high-risk confirmation; nothing here uses it.)
  `TODO.md` has the download manager this is waiting on.
- **Loading or unloading a model.** Osaurus loads a model on its first request and unloads it
  itself; there's no `keep_alive`.
- **Reading the chat database.** Osaurus 1.0 keeps chats in `~/.osaurus/sync/sync.db`, which is
  encrypted; the old `~/.osaurus/chat-history/history.sqlite` is a frozen pre-1.0 copy. Search
  History uses the API instead: `GET /sessions?q=` (title or message text) and `GET /sessions/{id}`
  (`turns`, each with `role` and `content`). 1.0 and Classic 0.25.15 return the same shapes
  (`SessionSummaryDTO`, `SessionTurnDTO` in the Osaurus repo). Both routes are owner-only.
- **Opening a specific chat.** There is no link for one, up to 1.0.24. `osaurus://chats/all` (1.0.9+)
  opens the All chats page, which Search History uses; an older build reads it as an agent-pairing
  link, so `openInOsaurus()` takes a minimum version and just opens the app below it.

`exportMarkdown()` copies the format of Osaurus's own Markdown export, `ChatSessionExporter.markdown`
in the Osaurus repo, for the conversation's text: it leaves out attachments, tool calls and the
capabilities line, which Osaurus's own export includes. Keep the shared parts in step.

## Access keys

Osaurus trusts callers on the same Mac without a key, until **Expose to Network** is on: then it stops
trusting loopback and every route needs `Authorization: Bearer <key>`, even from `localhost`.
"Require Access Key for Local Admin Routes" separately protects only `/sessions`, `/agents` and
`/admin/config/*` (`LocalAPIKeyPolicy.swift`). After 1.0.24 (osaurus-ai/osaurus#3851) that setting is
gone: a keyless local caller reaches inference, model listing, `/health` and a few read-only routes
(`isOpenLocalRoute`), and everything else is locked by default, so Search History and the `download-model` tool need a key. The **Access Key** preference reaches Osaurus two
ways, and an auth change must cover both: `request()` adds `authHeaders()` to every call it makes,
and the Raycast AI provider (`src/models.ts`) passes `accessKey()` to the AI SDK as `apiKey`. On
loopback without a requirement the key is ignored. A 401 becomes `AccessKeyError`, whose message
says what to fix: `request()` throws it, and the provider's stream wrapper swaps it in for the AI
SDK's own 401 error part.

## Starting and stopping Osaurus

People often have two builds installed: stable (`com.dinoki.osaurus`) and Beta
(`com.dinoki.osaurus.beta`). Every "start Osaurus" path goes through `appToStart()`, which
picks, in order: a build that's open now (the one that served last, if open), the **Osaurus
App** preference, the build that served last, then any installed build, stable first.

- **Open apps and links by app path, never by bare scheme.** macOS routes `osaurus://` to
  whichever build registered last, and a bare `osaurus://` is read as an agent-pairing link.
  `openInOsaurus()` passes the app path to `open`.
- **Don't use the `osaurus` CLI.** `osaurus serve` launches a second copy of the app, and
  `osaurus stop` stops the server but leaves the app running with no server. The only reliable
  restart is quit, then relaunch. `openOsaurus()` does that for an app that is running but not
  serving.
- A remote **Server URL** can't be started from here; the empty views only offer Try Again.

## Chat sessions

**Osaurus 1.0 keeps API chats out of History** (osaurus-ai/osaurus#3480, in 1.0.9), so on 1.0 nothing
below shows up there; Search History lists only chats made in Osaurus itself. On Classic (0.25):

Ask sends a `session_id` so a Raycast conversation shows up as one chat in Osaurus's History.
**Each request replaces that session's stored turns with the messages it sends.** So
`useChat()` starts a new session after a stopped or failed turn, because that turn is never sent
as history and reusing the session would erase it from Osaurus's History.

The model provider (`src/models.ts`) sends Raycast's `providerOptions.raycast.sessionId` (new in
`@raycast/api` 2.6.0) as `session_id` too, so on Classic a Raycast AI Chat conversation is one Osaurus chat.
Raycast owns that id, so the stopped-turn workaround above can't apply there. Osaurus saves a turn
to History only when its stream finishes; a stopped turn is dropped, and the next turn's save
replaces the chat with whatever messages Raycast sends. The provider logs each turn's roles and its
outcome (finished, stopped, or failed), which shows what Raycast resent.

## Raycast gotchas already hit here

- **The model dropdown fires `onChange` with its first item when it mounts**, ignoring `value`.
  Ask lists the model it opens on first, so that call picks the same model. Remove the sort
  and the default model set in Manage Models stops taking effect.
- **`tintColor` didn't render on an asset in `List.EmptyView`**, neither SVG nor PNG. The logo
  there is a themed pair with the color drawn in: `assets/osaurus-logo.svg` and
  `assets/osaurus-logo@dark.svg`.
- **Saved state lives in `useCachedState` keys**, some shared across commands: `default-model`
  (set in Manage Models, read by Ask), `last-model` (Ask's last pick), `hidden-models` (Manage
  Models), `recent-model-searches` (Search Models), and the sidebar toggles `show-detail-models`
  and `show-detail-history`. Renaming a key silently resets it for users.
- **Hugging Face download sizes** come from the repo's `model.safetensors.index.json`
  (`metadata.total_size`), or the `x-linked-size` header of a single `model.safetensors`, or else the
  sum of the `.safetensors` files in the API's file list (`?blobs=true`). Don't
  derive size from the API's parameter count: it counts quantized weights unpacked, so an 8-bit
  27B model reads as ~100 GB instead of 29.5 GB.
- **`potion-base-4m` is Osaurus's built-in embedding model**, used by its memory feature.
  `/api/show` returns 404 for it; Manage Models explains it rather than showing an error.
  `foundation` is Apple's on-device Foundation Model and reports no size, quantization, or
  context, so Manage Models shows only the rows a model actually reports.

## Checks

There is no test suite. Before submitting, run `npx tsc --noEmit`, `npm run lint`, and
`npm run build`; `ray build` doesn't typecheck. `npx ray evals` runs `ai.yaml`'s evals against
mocked tools, so it checks the model's calls, not the tools; ask the questions live too.
