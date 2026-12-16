# Changelog

## 0.1.0-beta.10

- Name the sender of every message the agent receives: `<@U…>: text`, in Slack's own mention syntax. Every human member of a channel shares the agent's scope, so the agent could not tell who wrote a message or whether a mention was of itself or of a teammate: it answered a person tagging a colleague as an empty mention to itself, and tagged itself while meaning to tag the person it answered. The help and skill point to `ez slack doctor --json`'s existing `botUserId` for the bot's own ID. A message must fit core's 16000-character limit with its sender. Receipts still hash only the message text.

## 0.1.0-beta.9

- Remove the channel AI controls `!ez ai`, `!ez ai list`, `!ez ai CLI MODEL [EFFORT]`, `!ez ai effort EFFORT`, `!ez model` and `!ez select` (and their slash forms). To change the AI of a channel or thread, ask the agent there: with core 0.81.0 it switches its own AI for that conversation from the next message. Controls are now `help`, `status`, `new` and `stop`; `status` still shows the channel's AI.

## 0.1.0-beta.8

- Remove the eight `pnpm audit --prod` advisories (4 high, 4 moderate) in `undici` below 7.30.1. `undici` is only a peer of the pinned `@slack/socket-mode` 3.0.1, so the lockfile had kept 7.30.0; `pnpm-workspace.yaml` now pins `undici` 7.30.1, and the lockfile changes only by that override and the `undici` entry. A newer `@slack/socket-mode` (3.1.1) was the larger change: it also moves `@slack/web-api` and, on a fresh resolve, installs `undici` 8.
- `SECURITY.md` no longer says every message subtype is ignored: a file upload and a thread reply sent with "Also send to #channel" are admitted.

## 0.1.0-beta.7

- Admit a thread reply sent with "Also send to #channel". Slack delivers it as a `thread_broadcast` message, which was ignored without a trace, so the agent in that thread never saw the person's answer. It now enters its thread scope like any other reply; bot messages and every other subtype are still ignored.

## 0.1.0-beta.6

- Accept a file of any format, not only PDF, JPEG/PNG/WebP and `.txt`/`.md`. The plugin only downloads the Slack-hosted file (10 MiB at most, Slack URL pinned, size verified) and passes the bytes to Ez core, which stores them for the agent to open and refuses programs and scripts. An `.html` or `.docx` upload no longer fails with "Attachment could not be read". Requires an Ez core with that change (the PR "Accept any chat attachment except programs and scripts"); on older cores core still refuses unknown types.
- When core refuses a file (HTTP 400: program, script or over 10 MiB) the sender now gets a clear reply and the receipt closes as `attachment_rejected`, instead of an unanswered message with an unconfirmed admission. The unreadable-file reply no longer says only that the Slack app needs `files:read`.

## 0.1.0-beta.5

- Carries every change that was built as `0.1.0-beta.4.rc.N`. Version `0.1.0-beta.4` itself was never released: SemVer sorts each `beta.4.rc.N` above `beta.4`, so a `beta.4` release would count as a downgrade for an installation running one of those builds.
- Accept the text and Markdown attachments Slack stores in `snippet` mode. Slack reports an uploaded `.txt`/`.md` file as `mode: "snippet"`, so every such file was rejected as "Attachment could not be read" even with `files:read` granted. Posts, canvases and external files are still refused, and the name and content checks still decide the type.
- Add `ez slack post --channel C… --key KEY --text TEXT [--thread ROOT_TS]`: any run can post one message (3900 characters at most) into a channel the bot belongs to. It is once-only per key while its receipt is retained (reuse returns the first result, concurrent calls share one send, an uncertain or rejected send is never replayed), refuses channels shared outside the workspace and Slack special mentions (`<!…>`), and records only a hash in `post:KEY` receipts; a rejected post closes its row, unconfirmed ones age out after 24 hours and are capped at 50 so a failing loop cannot fill receipt capacity. `--text` accepts values that start with `-`. The first reply in a thread under the bot's own message is admitted with that message quoted, so the agent knows what is being answered; this reads the root through `conversations.replies` with the existing history scopes. The first-reply lookup is marked `quote_pending` while it runs. The manifest description now mentions posting; its example stays a read.

- Post the replies of a schedule created in a channel or thread into that channel or thread. Core already binds such a schedule to its Slack scope and queues its replies for this application; the plugin never read them, so scheduled work finished silently. A sweep every 15 seconds lists the binding's newest 100 runs and renders each Slack-scoped run that no Slack message admitted, once, through the same receipts, chunking and no-resend rules as a reply. A run core re-queues under the same ID (quota retry) still delivers its later reply. Scheduled runs stay background work: `!ez stop` and `!ez status` ignore them.
- The first sweep ignores runs that had already finished, so an upgrade does not replay old results (`scheduled-baseline.json` in the private volume).
- A definite scheduled send failure and a run that left the newest 100 close their receipts (an uncertain one too, keeping its issue and send states) so they are evicted instead of filling the 1000-receipt capacity that blocks inbound messages.
- A message counts as delivered only when every chunk is accepted, so a half-sent or unconfirmed scheduled reply resumes or is flagged instead of being closed. A finished run baselined at the first sweep is released if core re-queues it.
- `doctor` reports `scheduledReplies: {sweep, needAttention}`. Still no arbitrary send.

## 0.1.0-beta.3

- Requires Ez core 0.1.0-beta.50 or newer for the manifest example.
  Older cores refuse the update and retain the installed version.
- Add a representative manifest example for tool discovery.

- Exit configured startup failures so the existing service supervisor can recover, rather than leaving Slack permanently disconnected behind healthy IPC. Report only a fixed startup stage, without provider error details or tokens. Missing initial configuration remains inert for setup.
- Accept one inbound Slack attachment through the shared core staging path, preserving captions and thread scope. Authenticate bounded private downloads; reject unsupported/multiple files without native admission. Add files:read to the setup manifest.
- Download attachments one at a time into a single pre-sized buffer to bound memory. Mark the receipt `attachment_pending` (unconfirmed) before the download and clear it afterwards, so a crash is visible in status/receipts instead of silently dropping the input. Transient failures (HTTP 5xx/429/408, timeouts, network errors) reply "temporary, please resend" and record `attachment_unavailable`; only bad files record `attachment_rejected`.
- A file caption beginning with `!ez` is sent to the agent as an ordinary prompt; it is never executed as a channel control. Send controls as text-only messages.

## 0.1.0-beta.2

- Show the loaded Slack transport revision and Ez runtime/version summary in `!ez status`.

- Simplify channel/thread AI controls to `ai`, `ai list`, `ai CLI MODEL [EFFORT]` and `ai effort EFFORT`. Show concise canonical selections, preserve CLI/model/provider for effort-only changes, and keep new-channel inheritance unchanged. Previous controls remain accepted but are omitted from primary help.

- Include native Slack controls by default in the generated linking manifest, with an app-specific command name derived from its name. One plugin command registry owns setup, registration hints and help; `slack manifest --name NAME` returns the same manifest offline.
- Read channel/thread status from canonical settings, live pending runs and durable transport receipts without creating a native turn.
- Admit native slash controls durably, pin the workspace/app, verify channel membership and deduplicate before deterministic core operations.
- Verify bot and caller against the actual member list using Slack's GET read contract and supported page size, without requiring optional conversation metadata. Diagnose channel access through read-only `doctor --channel` and sanitized provider error codes in receipts.

## 0.1.0-beta.1

- Connect trusted Slack channels to an existing native Ez agent through Socket Mode and the standard application channel.
- Preserve channel conversations and separate each thread by its parent timestamp; replies and controls stay in their original channel or thread.
- Acknowledge input only after durable admission. Duplicate envelopes remain replayable if the first persistence attempt fails.
- Keep credentials and deterministic transport receipts in private plugin state; preserve uncertain admissions and sends without replay.
- Support per-channel and per-thread native AI controls, read-only identity/receipt checks, and the local credential setup form.

Beta limits: text and channel controls only; no DMs, attachments, reactions, approval buttons or Slack Marketplace distribution. Automated clean installation and existing-account native/provider acceptance are verified. Fresh-account onboarding on a clean host and reboot acceptance remain deferred under the core beta policy; they are required before a stable release.
