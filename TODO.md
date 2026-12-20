# TODO

## Download manager

Download models into Osaurus from Raycast and watch them land, as the oMLX extension does
(`download-model.tsx` + `manage-downloads.tsx` in raycast/extensions#31527).

**Blocked on Osaurus:** it can start a download but can't report on one. Upstream request:
[osaurus-ai/osaurus#2957](https://github.com/osaurus-ai/osaurus/pull/2957) (draft).

### What works today (verified 2026-09-29 against Osaurus 0.25.14)

- **Start:** `POST /admin/config/apply` with `{"yaml": "version: 1\nmodels:\n  - \"owner/name\"\n"}`
  starts the download in the background. It returns `status: applied_downloads_running`, or
  `no_changes` if the model is already installed. Loopback only, so a remote Server URL can't use it.
  Wrapped as `installModel()` in `src/lib/osaurus.ts`; the `download-model` AI tool uses it.
- **Done:** the model appears in `GET /api/tags` once the download finishes.
- A repo that doesn't exist fails as "not MLX-compatible", not "not found".

### Missing upstream

- Progress: bytes downloaded, total, and state per download. `/health` has nothing, and
  `osaurus status` only reads `/health`.
- Cancel.

### When Osaurus ships a status endpoint

1. **Add to Osaurus** (Search Models) calls `installModel()` instead of opening `huggingface://` in
   the app. Keep the app link as the fallback for an older Osaurus. A remote Server URL can't use
   either: the app link opens Osaurus on this Mac, not the server's, so say to install it there.
2. A **Manage Downloads** command: a list of downloads with a progress accessory, polling while any
   is active, with Cancel if the endpoint supports it.
3. AI tools: `get-download-progress` and `cancel-download` (oMLX has both), with `ai.yaml` evals.
4. Update AGENTS.md's "Osaurus has no API for these" section: download progress (and cancel, if it
   ships) now have one.
