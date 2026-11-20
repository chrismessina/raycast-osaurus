# Contributing to Osaurus

Thanks for helping. This guide covers running Osaurus locally and sending a change.

## Where changes go

Osaurus is published in the [Raycast Store](https://www.raycast.com/chrismessina/osaurus).
Open pull requests against [`raycast/extensions`](https://github.com/raycast/extensions/tree/main/extensions/osaurus),
not this repository: Raycast reviews every change there, and merged changes come back here in a
sync pull request. Open [issues](https://github.com/chrismessina/raycast-osaurus/issues) here or in
`raycast/extensions`, whichever you prefer.

## Run it locally

You need [Raycast](https://www.raycast.com/) and Node.js 22.22.2 or later.

1. In Raycast, find Osaurus in the Store and choose **Fork Extension** from the action panel.
   Raycast checks out only this extension's folder from `raycast/extensions`.
2. In that folder, run `npm ci`, then `npm run dev`. Raycast opens the development version, and
   saving a file reloads it.

You also need the [Osaurus](https://osaurus.ai) app on an Apple Silicon Mac, with at least one
model downloaded. The extension talks to its server at `http://localhost:1337` (the **Server URL**
preference). To test the Raycast AI provider, use Raycast 2.5 or later and turn Osaurus on in
Raycast's AI settings.

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Run the extension in Raycast and reload on save |
| `npm run build` | Build the distribution bundle |
| `npm run lint` | Run Raycast's ESLint and Prettier checks |
| `npm run fix-lint` | Fix what the linter can fix |
| `npm run publish` | Open or update the pull request in `raycast/extensions` (`ray publish`) |
| `prepublishOnly` | Stops `npm publish`: the extension goes to the Raycast Store, never to the npm registry |

## How it works

```
src/
├── ask-osaurus.tsx          # Ask Osaurus command
├── manage-models.tsx        # Manage Models command
├── search-models.tsx        # Search Models command
├── search-history.tsx       # Search History command
├── models.ts                # Raycast AI model provider
├── components/              # Ask chat, forms, empty views
├── hooks/                   # Chat streaming, selection detail
└── lib/                     # Osaurus API, Hugging Face, history database
assets/                      # Extension icon and runtime images
media/                       # README images
```

- `src/lib/osaurus.ts` wraps the Osaurus server's HTTP API: listing and inspecting models,
  installing one, and streaming chats from `/v1/chat/completions`. It also picks which Osaurus app to
  start (`appToStart()`) and quits it (`quitApp()`); `src/lib/server-toast.ts` starts or restarts the
  app when the server is down.
- `src/models.ts` is the `ai.modelProvider` entry in `package.json`. It registers each Osaurus chat
  model with Raycast AI and streams requests through `ai` and `@ai-sdk/openai-compatible`.
- `src/lib/huggingface.ts` searches Hugging Face for MLX models and parses pasted model links.
- `src/lib/history.ts` reads Osaurus's own chat store, `~/.osaurus/chat-history/history.sqlite`,
  read-only through the system `/usr/bin/sqlite3`, so no database driver is bundled. Its schema is
  undocumented, so it reads only the columns it needs.

## Before you open a pull request

- `npm run build`, `npx tsc --noEmit` and `npm run lint` all pass.
- You tried the change in Raycast, including its error and empty states.
- `CHANGELOG.md` has a new entry at the top, dated `{PR_MERGE_DATE}`. Raycast fills in the date
  when the pull request merges.
- New or changed screenshots go in `metadata/`, taken with Raycast's Window Capture.
