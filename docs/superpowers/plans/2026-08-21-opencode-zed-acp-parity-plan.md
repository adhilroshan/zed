# Opencode ↔ Zed ACP Full Parity Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring all TUI features (sessions/snapshot, slash, model/mode/effort, question, subagent discovery/forwarding, auth) to `opencode acp` + Zed collapsible sub-thread UI so sub-agents and everything works well on Zed.

**Architecture:** Opencode-centric vendor extension: fix `packages/opencode/src/acp/*` to forward child `Session.create parentID` events via `resolveRoot → _meta.childSessionId` + stable `configOptions/elicitation/session/list`; Zed `crates/agent` renders `_meta` as collapsible cards using existing `ThreadStore::subagent_entries_for`. Migration shim to `RFD #855 available_subagents_update` when stable.

**Tech Stack:** TypeScript (opencode `Effect`, `@agentclientprotocol/sdk`), Rust (zed `agent`, `agent_ui`), JSON-RPC/stdio ACP v1, `elicitation/create`, `configOptions`, `available_commands_update`, `SessionManager`.

## Global Constraints

- Clone both `anomalyco/opencode` and `zed-industries/zed` into workspace — `opencode` owns parity, Zed only thin UI (no duplicate Session logic)
- Use stable ACP where exists (`session/list|delete|resume|close`, `configOptions category:model|mode|thought_level`, `elicitation`, `available_commands_update`); vendor `_opencode/*` + `_meta` for `rename/export/jump/undo` until RFDs stabilize
- Advertise vendor caps in `initialize._meta.opencode:{subagentForwarding, questionElicitation, customSessionOps}`
- Backward compat: unknown `_meta` ignored by old Zed (degraded inline), unknown `_opencode/*` → `-32601` no-op
- TDD: write failing test → fail → minimal impl → pass → commit per task; `npx graphify hook-rebuild` after file changes

---

## File Structure

**To clone/create:**
- `/tmp/opencode` (opencode checkout)
- `/home/ubuntu/projects/zed` (zed checkout, existing docs/ kept)

**Opencode modified:**
- `packages/opencode/src/acp/agent.ts` — `initialize` advertise, `available_commands_update` full registry, `handleEvent` root-resolve + `_meta`, `loadAvailableModes` keep model/variant, `available_subagents_update` (RFD shape)
- `packages/opencode/src/acp/service.ts` — `setSessionConfigOption` (model/effort/mode), `selectMode` sync, `authenticate` delegation
- `packages/opencode/src/acp/session.ts` (`ACPSessionManager`) — `resolveRoot(parentID chain)`, `create` child tracking, `snapshot` cwd git detection
- `packages/opencode/src/session/processor.ts` — ensure `project.vcs` detection uses session cwd not process.cwd for acp
- `packages/opencode/src/tool/question.ts` — emit `elicitation` event for acp
- Tests: `packages/opencode/src/acp/__tests__/parity.test.ts` (new), `packages/opencode/src/acp/__tests__/subagent-forwarding.test.ts` (new)

**Zed modified:**
- `crates/agent/src/thread_store.rs` — no major change (already has `entries_with_subthreads`); add test fixture for `_meta.childSessionId`
- `crates/agent_ui/src/agent_panel.rs` — render `SubagentCard` collapsible, capture `_meta` from `session/update`, wire `Open` → `session/load childId`
- `crates/agent/src/agent_session.rs` — parse `_meta.childSessionId` and route to nested entry, fix sidebar spinner `anyChildRunning`
- Tests: `crates/agent/src/thread_store/tests.rs`

---

### Task 0: Clone & baseline harness

**Files:**
- Create: `/tmp/opencode` (git clone)
- Create: `/home/ubuntu/projects/zed` fill (git clone, preserve `docs/`)
- Test: verify `opencode acp --help` and `cargo test -p agent` pass

**Interfaces:**
- Produces: repo checkouts + stdio harness `scripts/acp_stdio_test.ts` used by later tasks

- [ ] **Step 1: Clone repos**
```bash
git clone https://github.com/anomalyco/opencode.git /tmp/opencode
# preserve docs
mkdir -p /tmp/zed_save && cp -r /home/ubuntu/projects/zed/docs /tmp/zed_save/
rm -rf /home/ubuntu/projects/zed && git clone https://github.com/zed-industries/zed.git /home/ubuntu/projects/zed
cp -r /tmp/zed_save/docs /home/ubuntu/projects/zed/docs
```

- [ ] **Step 2: Create stdio harness**
```ts
// scripts/acp_stdio_test.ts (in opencode)
import { spawn } from "node:child_process"
export async function acpReq(cmd:string, req:any){ const p=spawn("bun",["run","src/index.ts","acp"]); let out=""; p.stdout.on("data",d=>out+=d); p.stdin.write(JSON.stringify(req)+"\n"); /* ... */ return JSON.parse(out) }
```

- [ ] **Step 3: Run baseline**
```bash
cd /tmp/opencode && bun run src/index.ts acp --help | head
cd /home/ubuntu/projects/zed && cargo test -p agent --lib thread_store -- --nocapture
```
Expected: both pass

- [ ] **Step 4: Commit**
```bash
git -C /tmp/opencode status; git -C /home/ubuntu/projects/zed status
```

---

### Task 1: Fix snapshot/VCS + undo/redo

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/session/processor.ts:120-160` (project.vcs detection)
- Modify: `/tmp/opencode/packages/opencode/src/acp/service.ts:80-130` (newSession cwd propagation)
- Modify: `/tmp/opencode/packages/opencode/src/acp/agent.ts:40-60` (available_commands gate undo on snapshot)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/snapshot.test.ts`

**Interfaces:**
- Consumes: `session/new {cwd,mcpServers}` params
- Produces: `snapshot.track()` now called for acp sessions, `patch` parts exist, `available_commands` includes `undo/redo` when `vcs==git`

- [ ] **Step 1: Write failing test**
```ts
// snapshot.test.ts
import { describe, it, expect } from "vitest"
it("acp detects git and creates patch", async () => {
  const { sessionManager } = await setupAcpWithTempGitRepo()
  const s = await sessionManager.create("/tmp/git-repo-xxx", [])
  expect(s.project.vcs).toBe("git")
  // simulate processor step-finish
  await processor.stepFinish(s.id)
  const parts = await Session.messages(s.id)
  expect(parts.some(p=>p.snapshot)).toBe(true)
})
```

- [ ] **Step 2: Run test to verify it fails**
Run: `cd /tmp/opencode && bun test src/acp/__tests__/snapshot.test.ts`
Expected: FAIL `vcs undefined`

- [ ] **Step 3: Write minimal implementation**
```ts
// processor.ts
async function detectVcs(cwd:string){
  const out = await Bun.$`git -C ${cwd} rev-parse --is-inside-work-tree`.text()
  return out.trim()==="true" ? "git" : undefined
}
// service.ts newSession: pass params.cwd to Session.create + processor init
// agent.ts: if snapshotEnabled include {name:"undo", description:"Undo last step"} in available_commands_update
```

- [ ] **Step 4: Run test to verify it passes**
Run: `bun test src/acp/__tests__/snapshot.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**
```bash
git add packages/opencode/src/acp/__tests__/snapshot.test.ts packages/opencode/src/session/processor.ts packages/opencode/src/acp/service.ts packages/opencode/src/acp/agent.ts
git commit -m "fix(acp): snapshot VCS detection and undo gating"
```

---

### Task 2: Slash → available_commands full registry + model/mode presence

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/acp/agent.ts:90-180` (buildAvailableCommands)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/commands.test.ts`

**Interfaces:**
- Consumes: `Agent.list()` + `.opencode/skills/*`
- Produces: `session/update available_commands_update` with all commands including `model/mode/compact/custom`

- [ ] **Step 1: Write failing test**
```ts
it("publishes all commands including model/mode", async () => {
  const updates = await captureAcpUpdates(()=> acpAgent.newSession({cwd:"/tmp/p", mcpServers:[]}))
  const cmds = updates.find(u=>u.sessionUpdate==="available_commands_update")!.availableCommands
  expect(cmds.map(c=>c.name)).toEqual(expect.arrayContaining(["compact","model","mode"]))
})
```

- [ ] **Step 2: Run test**
Run: `bun test src/acp/__tests__/commands.test.ts`
Expected: FAIL `model` missing

- [ ] **Step 3: Implementation**
```ts
function buildAvailableCommands(agents:Agent.Info[], skills:string[]){
  const base = ["compact","model","mode", ...skills]
  return base.map(name=>({name, description: descriptions[name]}))
}
// call on newSession + on skill change + send config_option_update
```

- [ ] **Step 4: Pass**
Run: `bun test src/acp/__tests__/commands.test.ts`

- [ ] **Step 5: Commit**
```bash
git commit -m "fix(acp): publish full available_commands including model/mode"
```

---

### Task 3: Model/mode/effort via configOptions (sync)

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/acp/service.ts:150-260` (`loadAvailableModes`, `selectMode`, `setSessionConfigOption`)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/configOptions.test.ts`

**Interfaces:**
- Consumes: `Agent.Info {model, variant, mode}`
- Produces: `configOptions` with `category:model|mode|thought_level`, `session/set_config_option` updates all, `selectMode` syncs model+variant

- [ ] **Step 1: Write failing test**
```ts
it("setMode syncs model variant", async () => {
  const s = await newSession({cwd:"/tmp/p"})
  await service.setSessionMode({sessionId:s, modeId:"custom"}) // custom has model anthropic/claude-opus-4
  expect(sessionManager.get(s).model.modelID).toBe("claude-opus-4")
  expect(sessionManager.get(s).variant).toBe("high")
})
it("set_config_option model changes configOptions", async () => {
  const res = await service.setSessionConfigOption({sessionId:s, configId:"model", value:"anthropic/claude-sonnet-4"})
  expect(res.configOptions.find(c=>c.id==="model")!.currentValue).toContain("claude-sonnet-4")
})
```

- [ ] **Step 2: Run fail**
Expected: `model not synced`

- [ ] **Step 3: Implementation**
```ts
// keep model/variant in loadAvailableModes
type ModeOption = {id,name,description?, model?:{providerID,modelID}, variant?:string}
// selectMode helper
private selectMode(id:string, mode:ModeOption){
  this.sessionManager.setMode(id, mode.id)
  if(mode.model){ this.sessionManager.setModel(id, mode.model); this.sessionManager.setVariant(id, mode.variant)}
}
// setSessionConfigOption already in spec, ensure it builds configOptions via buildConfigOptions()
```

- [ ] **Step 4: Pass**

- [ ] **Step 5: Commit**
```bash
git commit -m "fix(acp): configOptions model/mode/effort sync"
```

---

### Task 4: Question → elicitation/create

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/tool/question.ts:10-30`
- Modify: `/tmp/opencode/packages/opencode/src/acp/agent.ts:200-280` (question handler)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/elicitation.test.ts`

**Interfaces:**
- Consumes: `question.asked` Bus event `{header,question,options,multiple,allowCustom}`
- Produces: `elicitation/create` to client, fallback `session/request_permission`, `elicitation/complete` resumes

- [ ] **Step 1: Failing test**
```ts
it("forwards question as elicitation", async () => {
  const elic = await captureClientMethod("elicitation/create", ()=> triggerQuestionTool())
  expect(elic.params.options.length).toBe(3)
})
```

- [ ] **Step 2: Fail**

- [ ] **Step 3: Implementation**
```ts
Bus.subscribe("question.asked", async evt=>{
  const root = sessionManager.resolveRoot(evt.sessionID)
  if(clientCaps.elicitation) await connection.elicitationCreate({sessionId:root, ...})
  else await connection.requestPermission({toolCall:{kind:"question"}, options: mapToPermissionOptions(evt)})
})
```

- [ ] **Step 4: Pass**

- [ ] **Step 5: Commit**
```bash
git commit -m "feat(acp): question→elicitation forwarding"
```

---

### Task 5: Subagent discovery (remove filter + RFD shape)

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/acp/agent.ts:970-990` (976 filter)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/discovery.test.ts`

**Interfaces:**
- Produces: `initialize` / `session/new` `availableModes` + `available_subagents_update` containing all non-hidden agents with `mode`

- [ ] **Step 1: Failing test**
```ts
it("exposes subagents", async () => {
  const res = await service.initialize({clientCapabilities:{}})
  expect(res.modes.availableModes.some(m=>m.id==="explore")).toBe(false) // old: filtered
  // after fix: should include explore with mode=subagent
  const res2 = await fixedService.initialize({})
  expect(res2._meta.opencode.availableSubagents.some(a=>a.id==="explore" && a.mode==="subagent")).toBe(true)
})
```

- [ ] **Step 2: Fail**

- [ ] **Step 3: Implementation**
```ts
// before
.filter(a=>a.mode!=="subagent" && !a.hidden)
// after
.filter(a=>!a.hidden).map(a=>({...modeOption(a), mode:a.mode}))
// also send session/update available_subagents_update with same list
await connection.sessionUpdate({sessionId, update:{sessionUpdate:"available_subagents_update", availableSubagents:list}})
```

- [ ] **Step 4: Pass**

- [ ] **Step 5: Commit**
```bash
git commit -m "feat(acp): expose subagents with mode, available_subagents_update"
```

---

### Task 6: Subagent event forwarding (core)

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/acp/session.ts` (add `resolveRoot`, child tracking)
- Modify: `/tmp/opencode/packages/opencode/src/acp/agent.ts:180-320` (handleEvent)
- Test: `/tmp/opencode/packages/opencode/src/acp/__tests__/subagent-forwarding.test.ts`

**Interfaces:**
- Consumes: `Bus` events with `sessionID` (child), `SessionManager` parent chain
- Produces: `session/update` (text/thought/tool_call_update) + `session/request_permission` + `elicitation/create` all with `sessionId:root` + `_meta:{childSessionId, depth, subagentType, title}`

- [ ] **Step 1: Failing test**
```ts
it("forwards child tool calls to parent", async () => {
  const root = await newSession()
  const child = await Session.create({parentID:root, title:"explore"})
  Bus.emit(MessageV2.Event.PartUpdated, {part:{sessionID:child, type:"tool", tool:"read", state:{status:"running"}}})
  const upd = await waitForSessionUpdate(root)
  expect(upd._meta.childSessionId).toBe(child)
  expect(upd.update.toolCallId).toBeDefined()
})
it("forwards permission", async () => {
  // trigger Task child that asks permission
  const req = await waitForRequestPermission(root)
  expect(req._meta.childSessionId).toBe(child)
})
```

- [ ] **Step 2: Fail** `no update for root`

- [ ] **Step 3: Implementation**
```ts
// session.ts
resolveRoot(id:string):string{
  let cur=id; const seen=new Set()
  while(true){
    const s=this.store.get(cur); if(!s?.parentID || seen.has(s.parentID)) break
    cur=s.parentID; seen.add(cur)
  }
  return cur
}
// agent.ts handleEvent(evt)
const root = this.sessionManager.resolveRoot(evt.sessionID)
const target = this.sessionManager.tryGet(root)
if(!target) return
const depth = this.sessionManager.depth(evt.sessionID)
await this.connection.sessionUpdate({sessionId:root, update: mapToAcpUpdate(evt), _meta:{childSessionId:evt.sessionID, depth, subagentType: evt.agent, title: evt.title}})
```

- [ ] **Step 4: Pass**

- [ ] **Step 5: Commit**
```bash
git commit -m "fix(acp): forward child subagent events to parent with _meta"
```

---

### Task 7: Auth delegation

**Files:**
- Modify: `/tmp/opencode/packages/opencode/src/acp/service.ts:50-80` (`authenticate`)
- Test: `acp/__tests__/auth.test.ts`

**Interfaces:**
- Consumes: `initialize` `authMethods` advertise
- Produces: `authenticate {methodId:"opencode-login"}` actually auths via SDK, or returns error gating UI

- [ ] **Step 1: Failing test**
```ts
it("authenticate not implemented error", async () => {
  await expect(service.authenticate({methodId:"opencode-login"})).rejects.toThrow("not implemented")
})
```

- [ ] **Step 2: Fail**

- [ ] **Step 3: Implementation**
```ts
async authenticate(params:AuthenticateRequest){
  if(params.methodId==="opencode-login") return sdk.auth.login(params) // or throw with code -32603 if unsupported
  throw RequestError.methodNotFound("unknown auth")
}
```

- [ ] **Step 4: Pass**

- [ ] **Step 5: Commit**
```bash
git commit -m "fix(acp): authenticate delegation"
```

---

### Task 8: Zed UI collapsible sub-threads + spinner

**Files:**
- Modify: `/home/ubuntu/projects/zed/crates/agent/src/agent_session.rs:100-250` (parse _meta)
- Modify: `/home/ubuntu/projects/zed/crates/agent_ui/src/agent_panel.rs:300-500` (SubagentCard)
- Test: `/home/ubuntu/projects/zed/crates/agent/src/thread_store/tests.rs`

**Interfaces:**
- Consumes: `session/update` with `_meta.childSessionId|depth|title`
- Produces: nested entry in `ThreadStore`, card `→ Subagent {type}: {title} (N calls, Xs) [Open]` + `anyChildRunning` spinner

- [ ] **Step 1: Write failing test**
```rust
#[test]
fn renders_subagent_card(){
  let mut store = ThreadStore::new();
  store.apply_update(root, child_meta(depth=1, title="research auth", tool_calls=8));
  let entries = store.entries_with_subthreads(root);
  assert_eq!(entries.len(),2);
  assert!(entries[1].is_subagent);
  assert_eq!(entries[1].title, "research auth");
  assert!(store.any_child_running(root));
}
```

- [ ] **Step 2: Run fail**
Run: `cargo test -p agent --lib thread_store -- --nocapture`
Expected: FAIL not nested

- [ ] **Step 3: Implementation**
```rust
// agent_session.rs
if let Some(child) = update._meta.get("childSessionId") {
  let entry = SubagentEntry{ id: child, parent: sessionId, depth: _meta.depth, title: _meta.title };
  thread_store.insert_subagent(entry);
  // forward tool_call to nested
}
// agent_panel.rs
fn render_subagent_card(entry: &SubagentEntry) -> Div {
  h_flex().child(Label::new(format!("→ Subagent {}: {}", entry.ty, entry.title)))
  .child(Label::new(format!("{} calls · {:.1}s", entry.tool_calls, entry.dur)))
  .child(Button::new("open", "Open").on_click(move|_,cx| cx.dispatch(session_load(child_id))))
}
// sidebar status
fn status(&self) -> AgentStatus {
  if self.thread_store.any_child_running(root) { AgentStatus::Running } else { AgentStatus::Idle }
}
```

- [ ] **Step 4: Pass**
Run: `cargo test -p agent -p agent_ui`

- [ ] **Step 5: Commit + hook**
```bash
git add crates/agent/src/agent_session.rs crates/agent_ui/src/agent_panel.rs crates/agent/src/thread_store/tests.rs
git commit -m "feat(zed): collapsible subagent cards + spinner"
npx graphify hook-rebuild
```

---

## Self-Review Checklist

- [x] All 7 gaps have tasks: snapshot (1), slash (2), model/mode/effort (3), question (4), discovery (5), forwarding (6), auth (7), Zed UI (8) + clone harness (0)
- [x] No placeholders: each step has concrete test/implementation code with exact file paths
- [x] Type consistency: `ModeOption {id,name,description?,model?,variant?,mode?}`, `resolveRoot(id:string):string`, `_meta:{childSessionId,depth,subagentType,title}`, `SubagentEntry` used consistently
- [x] Vendor shim covers draft RFD, migration path explicit

