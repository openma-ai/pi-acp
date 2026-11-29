# Changelog

## 0.1.9 — 2026-11-29

- The Pi SDK is a peer dependency now: you choose which Pi version runs
  behind the adapter (#13). `@earendil-works/pi-coding-agent` moves from
  `dependencies` to `peerDependencies` with the supported range
  `>=1.3.0 <2`; the direct `pi-ai` and `pi-agent-core` dependencies are
  gone. The adapter loads the installation you installed — `--pi-package-dir`
  / `PI_ACP_PI_PACKAGE_DIR`, the project it runs in, the `pi` executable on
  `PATH`, or the global root next to it — and reports the loaded version as
  `_meta.pi.piVersion`. Without a Pi installation, or with a version outside
  the range, it exits non-zero instead of falling back to the copy npm
  auto-installed as its peer dependency. **Breaking for install and startup:
  install the Pi version you want.**
- Delegated bash terminals now run one at a time, and the adapter waits
  until a client terminal is fully released before starting the next
  (#16, #15). That stops single-terminal ACP clients from rejecting a
  second shell in the same turn. The approach follows #14 by @frozename.

## 0.1.8 — 2026-10-17

Stable release of 0.1.8-beta.0.

## 0.1.8-beta.0 — 2026-10-12

- ACP auth goes only through `authenticate`/`logout`, never the model (#10).
  Typed `/login` and `/logout` get one notice and end the turn with
  `end_turn`; credentials are unchanged. `authenticate` routes `api-key:<provider>`
  (with a loopback url-elicitation key page when no key is sent),
  `oauth:<provider>`, and `gateway`, gated by client capabilities.
  `--terminal-login` runs an in-process login; the `_meta["terminal-auth"]`
  launch spec is `{command: "openma-pi-acp", args: ["--terminal-login"]}`.
  `logout` is scoped to the active provider unless `{all: true}`. Auth errors
  carry `data.authMethods`.

## 0.1.7 — 2026-10-09

- Require the pi 1.1.0 SDK (`@earendil-works/pi-coding-agent`, `pi-ai`, and
  `pi-agent-core`).
- ACP `mcpServers` register on pi's MCP extension with `deferred` exposure.
  `tool_search` loads a tool, then the model calls it. ACP `tool_call` and
  `tool_call_update` events still carry kind, title, raw input, and raw output.
  Stdio and streamable HTTP stay supported, including paginated tool lists,
  literal headers and env, the session cwd, and shutdown of stdio children.
  Legacy SSE is still rejected. Tool names stay `mcp__<server>__<tool>`; pi
  replaces characters other than letters, digits, and `_`, and uses a hash
  suffix when names collide or exceed 64 characters. `mcp.json` is not read.
- Catalog ids renamed in pi 1.1.0 still resolve: `deepseek-v4-flash` and
  `deepseek-v4-flash-vision-exp` to `deepseek-flash`, dotted Claude ids such as
  `claude-haiku-4.5` to `claude-haiku-4-5`, and provider `azure-openai-responses`
  to `azure`.
- Nested tool calls carry `_meta.pi.parentToolCallId`.

## 0.1.6 — 2026-10-03

- Assistant `messageId`s stream with each token. The id is
  `<parentEntryId>:<ordinal>`: the entry already persisted when the assistant
  message starts, plus the 1-based file order of this assistant among that
  parent's assistant children. `session/load` recomputes it, including after a
  process restart. Counter ids (`m<n>` live, `h<n>` on replay) are no longer
  emitted. `session/fork` maps this id back to the pi entry (#6).
- `session/fork` accepts inclusive `_meta.jetbrains.air.fork` v1 and keeps the
  source history through the selected assistant message. `initialize` advertises
  `agentCapabilities._meta.jetbrains.air.fork` as `{ "version": 1, "inclusive": true }`
  beside `sessionCapabilities.fork`. A missing or invalid fork point returns
  JSON-RPC `-32602` instead of copying the whole session. Tool calls on the
  selected message are removed so the copied transcript does not end on an
  unfinished tool turn (#6).
- Model and thinking changes again persist as pi's global defaults
  (`defaultProvider`, `defaultModel`, `defaultThinkingLevel`), matching the pi TUI.
  This restores the behavior kept when issue #3 was closed as not planned (#5).

## 0.1.5 — 2026-10-02

- `session/set_config_option` for `model` and `thinking`, legacy `session/set_model`,
  `/model`, and `/thinking` change the current session only. `settings.json` keeps
  its `defaultProvider`, `defaultModel`, and `defaultThinkingLevel`.
- `_meta.pi.persist: true` on `session/set_config_option` or `session/set_model`
  also stores that choice as pi's global default.

## 0.1.4 — 2026-10-02

- `additionalDirectories` is an opt-in filesystem scope. When the client sends the
  field, including `[]`, extra roots join `cwd` for `read`, `write`, `edit`, `grep`,
  `find`, `ls`, and `bash`. Paths outside that set, including symlink escapes, are
  rejected. Omitting the field leaves tool access unchanged. The primary `cwd` stays
  the only project root for skills and AGENTS.md.
- Filesystem roots and `$HOME` are rejected. Malformed entries reject the whole
  request. When the scope check cannot be probed, the capability is omitted and a
  sent field is warned and ignored.
- The active list is stored on the session and returned by `session/list` as
  `additionalDirectories`. `session/load`, `session/resume`, and `session/fork`
  activate no additional roots when the field is omitted. `[]` is a cwd-only
  boundary. `_meta.pi.restoreAdditionalDirectories: true` restores the last explicit
  list. Responses echo `_meta.pi.additionalDirectories` and
  `additionalDirectoriesEnforced`.
- `_pi/add_directory` appends one root to a live session and turns the boundary on
  (at most 16).

## 0.1.1 — 2026-09-22

- Support client-supplied ACP `mcpServers` through Pi's native custom-tool API,
  including stdio and Streamable HTTP project coordination tools. No MCP extension
  or separate configuration file is needed.
- ACP `session/load` and `session/resume` reconnect using current descriptors and credentials;
  an empty descriptor list removes the previous MCP tools. Session teardown and
  failed initialization release MCP connections.
- Follow paginated tool discovery and normalize names for model providers, including
  dots, length limits, and name collisions across servers.
- Preserve structured tool receipts, propagate MCP tool failures, and forward
  cancellation to in-flight calls.
- Cover the MCP lifecycle with real local HTTP/SSE and stdio servers and faux-model
  ACP session tests. Document client integration in the README.

## 0.1.0 — 2026-09-21

First stable release, promoting the validated 0.1.0-beta.0 adapter without runtime changes.

## 0.1.0-beta.0 — 2026-09-20

Initial release: a full-featured ACP adapter for pi, in-process on the pi SDK.

- Streaming text and thinking with stable message ids; assembled-message boundaries
- Tool calls with kinds, titles, locations, structured diffs, images, and display terminals
- Config options: model (grouped by provider), thinking level, auto-compaction
- Usage accounting: `usage_update` per assistant message, `usage` on `session/prompt`
- Compaction lifecycle (`compaction_update`), auto-retry notices, queue state
- Sessions: `session/list`, `session/load` (full replay), `session/resume`, `session/fork`,
  `session/close`, `session/delete`, silent restore after agent restart, titles
- Client delegation: `fs/read_text_file`, `fs/write_text_file`, `terminal/*`
- Extension UI over ACP: form elicitation with permission-request fallback
- Auth: terminal login through pi, per-provider API-key methods, provider OAuth flows over
  URL/form elicitation, `_auth/status_update` pushes, `logout`
- Capability gating: boolean config options → select fallback, `terminal_output` /
  `terminal_output_delta` display terminals
- Diff `diffStats` + add/update kind, per-turn `file_changes` report, typed `failure` notices
- `/skills`, `/rename`; `commandAction` hints on state commands; legacy `session/set_model`
- Bundled `pi-add-dir` backs ACP `additionalDirectories`
- Extension inventory in session responses, `tool_call._meta.pi.extension`, full
  `custom_message` / `custom_entry` payloads live and on replay
- Extension event bus forwarded as `extension_event` (inferred phase + correlation id); `_pi/emit_event`
- `_session/steering` and `_pi/trust_project` extension methods
- Adapter slash commands plus pi prompt templates, skills, and extension commands

Pre-release validation fixes:

- Apply project trust through pi settings without changing other sessions.
- Preserve image reads when filesystem operations are delegated to the client.
- Handle cancellation during terminal creation.
- Execute delegated shell commands with pi's shell configuration and argument vector.
- Keep native pi tool execution; remove adapter permission modes and MCP server mounting.
