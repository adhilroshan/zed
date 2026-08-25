# Opencode ↔ Zed ACP Full Parity — Design

**Date:** 2026-08-21  
**Status:** Approved (brainstorming sections 1–5)  
**Scope:** Full parity pack — 7 gaps: sessions/snapshot+VCS, slash, model/mode/effort, question/elicitation, permissions, subagent discovery, subagent forwarding — across `anomalyco/opencode` ACP + `zed-industries/zed` Agent Panel  
**Approach:** A. Opencode-centric vendor extension, minimal Zed patch, `_meta` now → migrate to `RFD #855` when stable

## 1. Context

Prior research (2026-08-21 searches) found TUI vs `opencode acp` gaps:
- Sessions: switch/new/rename/fork/export/jump/compact only `/compact` via ACP (`#8931`)
- Snapshot/VCS: `project.vcs=="git"` fails in `acp` headless → no `patch`, `revert 200 {0 files}`, `/undo` hidden (`#33503`)
- Slash: `Available commands: none` initially, modal `/help|models|agents` unsupported, `/model|mode` dropped from `available_commands_update` (`#3377/#27942`)
- Model/mode/effort: `session/set_mode` not syncing `model/variant` (`#18620`), per-session `model` not settable (`#31750`), effort switch missing (`#8973`)
- Question: `question.asked` disabled for ACP → hang/silent drop (`#30343`), needs `elicitation`
- Auth: `authenticate` not implemented (`#24846`)
- Subagents: filtered from `modes` (`#11576`), child `Session.create parentID` events dropped → permission hang (`#21802`), TUI threaded view vs Zed inline dump (`zed#59678`, `#54602`, `#57481`)

ACP v1 now stabilizes `session/list|delete|resume|close`, `configOptions`, `elicitation`; `RFD #855` subagents still Draft.

Workspace: `/home/ubuntu/projects/zed` empty → clone both `anomalyco/opencode` + `zed-industries/zed`.

## 2. Architecture

```
Zed (client)  --agent_servers:{command:opencode, args:[acp]}--> stdio JSON-RPC --> Opencode ACP Adapter
 cradles/agent::{ThreadStore, AgentPanel}                 packages/opencode/src/acp/{agent.ts, service.ts, session.ts}
      ↕   ThreadStore::subagent_entries_for / entries_with_subthreads     ↕   Bus MessageV2
 AgentPanel collapsible cards ← session/update + _meta.childSessionId ← handleEvent: resolveRoot(parentID)
```

Principles:
- Opencode owns session state; Zed renders. No duplicate Session logic.
- Use stable ACP where exists (`configOptions`, `elicitation`, `session/list/resume/close`, `available_commands_update`); vendor `_opencode/*` + `_meta` for `rename/export/jump/undo` until RFDs stabilize.
- Advertise in `initialize`:
  ```json
  { "agentCapabilities": { "loadSession": true, "sessionCapabilities": {"resume":{}, "close":{}, "list":{}, "fork":{}},
    "_meta": {"opencode": {"subagentForwarding": true, "questionElicitation": true, "customSessionOps": ["rename","export","jump","undo"]}}}}
  ```
- Migration shim: if `clientCapabilities._meta.subagents` (future stable) use `available_subagents_update`; else `_meta.childSessionId` fallback; both code paths.

## 3. Components (files)

1. **Session + Snapshot/VCS** — `acp/service.ts` (`loadSessionMode`, `newSession` cwd) + `session/processor.ts` (`project.vcs` detection). Fix headless git detection (cwd passed from `session/new` params, not `process.cwd`), ensure `Snapshot.track()` called → `step-finish.snapshot` + `patch` parts + revert works. Gate `/undo|/redo` visibility on snapshot capability.
2. **Slash / Available Commands** — `acp/agent.ts:available_commands_update` publish full registry: built-ins (`/compact` etc.) + user skills from `.opencode/skills` + `_meta`. Fix hardcoded `compact` only (`#27942`). Modal commands map to `configOptions` selectors.
3. **Model/Mode/Effort** — `acp/service.ts:setSessionConfigOption` handles `id:model|effort|mode`, `loadAvailableModes()` preserves `model/variant` from `Agent.Info`, `selectMode()` atomically sets `mode+model+variant` (`#18663`). `buildConfigOptions()` emits `category:model|mode|thought_level` ordered list; `unstable_setSessionModel` deprecated but shimmed.
4. **Question → Elicitation** — `tool/question.ts` `asked` event → `client:elicitation/create` (stabilized) with schema `{header, question, options[], multiple, allowCustom}`; fallback to `session/request_permission` for old clients. `elicitation/complete` → resume turn.
5. **Subagent Discovery** — `acp/agent.ts:976` remove `mode!=subagent` filter; include `mode` in `ModeOption` (`PR#12563`). Emit `available_subagents_update` (RFD shape) + `_meta` compat. `@mention` works via `@general` parsing existing.
6. **Subagent Event Forwarding** — `acp/agent.ts:handleEvent` change:
   ```ts
   const root = sessionManager.resolveRoot(sessionID) // walk parentID chain
   const target = sessionManager.tryGet(root) ?? sessionManager.tryGet(sessionID)
   if (!target) return
   connection.sessionUpdate({sessionId: root, update: mappedUpdate, _meta:{childSessionId:sessionID, depth, subagentType, title}})
   ```
   Map all: `text|thought|tool_call_update|permission.asked` (as `request_permission` with `_meta`). Child `session/close` forwarded.
7. **Zed UI** — `crates/agent/src/thread_store.rs` (`entries_with_subthreads`, `subagent_entries_for`) + `crates/agent_ui/src/agent_panel.rs` render per-child card: `→ Subagent {type}: {title} ({calls} calls, {dur}s) [Open]` collapsible, parallel cards stacked. Sidebar `anyChildRunning` drives spinner (`#54602`). Clicking `[Open]` does `session/load childId` replay in side pane/drawer (`#57481`).
8. **Auth** — `acp/service.ts:authenticate` remove `"not implemented"` stub → delegate to `opencode auth` SDK (`#24846`); if no `opencode-login` method, hide auth prompt via `agentCapabilities.auth`. Graceful `-32601` for old clients.

## 4. Data Flow

Example: user prompts `refactor auth @explore` via Zed:

1. `session/prompt [{text:"refactor auth @explore"}]` → `Agent.prompt`.
2. `TaskTool {subagent_type:"explore", prompt:"research auth"}` → `Session.create parentID:ses_root child:ses_child01` → `SessionPrompt.prompt {agent:"explore"}`.
3. Child `Bus PartUpdated tool:read status:running` → `handleEvent ses_child01` → `resolveRoot → ses_root` → `session/update tool_call_update _meta:{childSessionId:ses_child01,depth:1}` → Zed `ThreadStore` creates nested entry, spinner on.
4. Child `permission.asked shell:"grep *" ` → `session/request_permission _meta:childSessionId` → Zed dialog anchored to card (not hung).
5. Child completes → `TaskTool` returns `summary` → parent `tool_call_update completed metadata:{summary, sessionId:ses_child01}` → `agent_message_chunk` → card collapses to `✓ 8 calls [Open]`.
6. Parallel `task` x3 → 3 childIds, 3 cards, concurrent updates.

## 5. Error Handling & Compat

- **VCS fail:** `git rev-parse` error surfaces as `session/update notice` not silent `.nothrow()`; `snapshot:false` hides undo commands.
- **Unknown subagent:** `Agent.get` miss → `RequestError invalidParams` → `tool_call_update failed "Unknown agent: foo"` with `_meta` → parent continues.
- **Mode miss:** same, keep current mode.
- **Permission timeout:** 30s no client reply → `Bus cancel` child + `session/update interrupted`.
- **Compat:** new Zed reads `_meta.childSessionId` + future `available_subagents_update`; old Zed ignores `_meta` but still gets forwarded updates inline (degraded, not hung). Unknown `_opencode/*` → `-32601` handled as no-op. `_meta` advertise gates UI.

## 6. Testing

- **Unit** (`packages/opencode/src/acp/__tests__`): mocked `SessionManager`+`Bus` — (a) child → root `_meta` forwarding, (b) subagent discovery `mode` field, (c) `setMode` syncs `model/variant`, (d) full `available_commands` + custom skills, (e) VCS detection with fixture git repo, (f) `question→elicitation` mapping.
- **Integration** (stdio): spawn real `opencode acp`, `session/new → prompt @explore → assert session/update child _meta + tool_call_update → request_permission round-trip → cancel` — 3 cases (single, parallel x3, depth 2 nested).
- **Zed** (`cargo test -p agent`): `entries_with_subthreads` with parallel + nested fixtures; `agent_ui` card rendering. Manual: `zed --dev` with `agent_servers:{command:"/tmp/opencode/target/debug/opencode", args:[acp]}` → spawn 2 parallel tasks, verify cards+spinner+[Open] loads `session/load childId`.
- **Regression:** `agent:available_commands` snapshot, `graphify hook-rebuild` after changes.

## 7. Rollout

Phase within spec (cross-cutting, not subsystem-split): fix bugs (`VCS`, `setMode`, `available_commands`) + `configOptions` → `elicitation` → subagent forwarding → `rename/export/jump` vendor → Zed cards. Each step additive, backward compat, independently verifiable via `cargo test` / `acp` stdio harness.

## 8. Open Questions

- `rename/export/jump` need Zed product decision: modal vs command palette vs card menu.
- Max depth: respect `MAX_SUBAGENT_DEPTH=4` (`zed#54084`) or opencode unlimited? Propose cap 4 and flatten deeper.

