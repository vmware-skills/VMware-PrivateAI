## v2.5.5 (2026-12-21) — DirectPath SDK filter compatibility

Pass an empty pyVmomi FilterSpec to ListDirectPathProfiles instead of None. Local regression:225 passed,1 skipped; independent SDK/targeted checks and exact-head CI passed. New final-package vCenter replay remains pending.

中文：ListDirectPathProfiles传入空pyVmomi FilterSpec，修复None不被SDK接受的问题。本地225通过、1跳过，独立SDK/定点检查与准确head CI通过；最终包新vCenter复验待做。

- Prepare the bounded session-cleanup worker before stop signals are installed; a stop while the main thread holds Python's thread registry lock still runs atexit callbacks. Keep the existing 5-second cleanup deadline and add a deterministic lock-held regression.
- 提前准备会话清理线程，避免停止信号打断线程登记临界区时无法运行退出回调；保持原 5 秒清理期限，并补充确定性回归。

## v2.5.4 (2026-11-19) — Compatible MCP result contracts

Keep existing truncated/hint values and add next_offset. Requires vmware-policy>=1.26.0. Tool names, arguments, defaults and confirmation checks are unchanged.

中文：保留旧 truncated/hint，只新增 next_offset。 依赖 vmware-policy>=1.26.0。工具名、参数、默认值和确认机制不变。

## v2.5.3 (2026-11-11) — Refuse unrecognized PAIS collection responses

Malformed or unrecognized PAIS collection bodies and non-object rows raise an authored PaisError instead of being reported as a measured empty inventory. Recognized empty arrays remain valid. No PAIS appliance validation is claimed.

Validation: focused before-fix reproductions and repository regression suites; synthetic API contracts do not establish a positive 9.1/PAIS/Horizon appliance result.

## v2.5.1 — Security documentation and Gemini extension packaging

Released 2026-11-09.

Clarify actual capability, credential, local-write and transport boundaries where applicable.
Pin documented setup/fallback tools and make credential examples owner-only before writing,
without overwriting existing files. Runtime permissions, TLS defaults and approval behavior are unchanged.
These edits do not establish a new ClawHub scan verdict.

Add the root Gemini CLI extension manifest and discovery metadata, using the existing canonical skill and exact MCP package version. No duplicate skill entrypoint is introduced.

Runtime infrastructure operations, permissions, TLS defaults and confirmation behavior are unchanged. No new vSphere/VCF 9.x or live product compatibility is claimed. ClawHub skill and bundle verdicts are checked separately after publication; documentation corrections are not a clean-scan claim.

## v2.5.2 (2026-11-10) — Preserve opaque PAIS gallery cursors

Stop continuation on repeated, unsafe or overlong cursors with partial coverage and no next cursor; never sanitize or truncate an opaque token into a different token. Keep valid tokens unchanged through query encoding. Add HTTP contract checks for progress, completeness and cursor preservation.

Validation: existing suites, complete CLI/MCP surface comparison, structural guard checks and security scanning; exact results are retained in the private release record. Live 9.1/Supervisor, PAIS, NSX and Horizon validation is not established by synthetic tests.

中文：本轮修复和重构范围见上述说明；保留既有 Policy、审计及确认门。合成测试不代表 9.1/Supervisor、PAIS、NSX 或 Horizon 正向真机验证。

## v2.5.0 — read-only PAIS MCP gallery and dependency security (2026-11-08)

* Update public author/project contact metadata to `zhouwei008@gmail.com`.

### dependency security and PAIS MCP gallery
* The PAIS REST client now honors system proxy bypass rules for the configured origin while preserving TLS verification and CA environment settings.

* Require certifi 2026.10.19 or later (GHSA-6q48-6c7w-9gw2) and PyJWT 2.15.1 or later (the 2.13 and 2.14 security advisories) for the MCP HTTP/auth dependency chain. The development lock resolves those safe versions.
* Added read-only `list_pais_mcp_servers` and `list_pais_mcp_tools` (CLI:
  `pais mcp-servers` / `pais mcp-tools`) using the official PAIS MCP gallery
  list routes. Responses omit URLs, headers, descriptions and raw schemas;
  malformed or incomplete pages never imply an empty registry. Approval state
  is visibility metadata, not a backend authorization grant. The API contract
  is covered by synthetic tests; live PAIS compatibility remains unverified.


## v2.4.2 — a login refused for lack of a vSphere role says so (2026-10-19)

(2.4.1 was not used for this package; this release follows 2.4.0.)

* **A login vCenter refuses with `NoPermission` gets the role error, not the raw fault.** Found on a vCenter 8.0.3
  lab (follow-up to AIops#47): for an SSO account with no permission anywhere, vCenter refuses the login itself
  (`System.View` on the root folder), so the post-login no-role check never ran and `doctor` and every tool showed
  the raw fault with a connectivity hint. It now raises the no-role error: the "no vSphere role / Global
  Permissions" remedy only for a vCenter target and `System.View`; an ESXi target or another privilege gets a
  neutral text naming the (sanitized) privilege. A wrong password (`InvalidLogin`) is unchanged. Same text as
  vmware-monitor.

## v2.4.0 — roles for network callers (HLD §18)

* Declares the role metadata vmware-policy ≥ 1.24.0 needs to apply **roles** to this server over HTTPS
  (HLD §18): how a missing target resolves. With an older vmware-policy nothing changes. Once an operator runs
  `vmware-audit roles enable`, a token's role decides which tools and targets it may use here; a refused call is
  audited as `denied`. See vmware-policy's README, "Roles for network callers".
* A target-limited role is checked against the same config the connection uses: the copy the server's connection manager loaded on its first connection. Edit `config.yaml` and restart for both to see the change.
* README and setup guide: one endpoint for several people or roles.

## v2.3.2 — tools may not touch this server's own control files

* **Security fix (HLD §18 step 0).** the `verify_pais_bundle` manifest path could name this server's own files, so over HTTPS a token holder could
  overwrite `$OPS_HOME/mcp-tokens` or `rules.yaml`, or read a skill's `.env`. A path that resolves into `$OPS_HOME`,
  a `~/.vmware-*` directory, a `VMWARE_*_CONFIG` directory, or the server's token file or TLS key/certificate is now
  refused before anything is read or written. Over a network transport these tools read and write host files only
  inside `VMWARE_MCP_FILE_ROOT` (unset: refused). Needs vmware-policy 1.23.1.

## v2.3.1 — a login with no vSphere role is named as such (AIops#47)

* An account that logs in but has no vSphere role (vCenter shows no session for it) is now refused at connect time
  with a message naming the missing role (assign Read-Only or higher), on `doctor`'s "vCenter reachable" row (shown
  whole, not cut at 80 characters), the CLI and every MCP tool. The session is logged out and never cached.
* Refused only when two signals agree: no session, **and** vCenter refuses a view of the root folder
  (`NotAuthenticated` / `NoPermission`). An account scoped to one folder can also show no session, and still
  connects; anything the check cannot read lets the login through.
* `NotAuthenticated` raised later (session expired, or a role removed while running) now says both causes, on the
  CLI (it was a raw traceback) and over MCP (it was "an unexpected error occurred").
* Requires vmware-policy 1.23.0.

## v2.3.0 — calls run side by side on one target; `get_access_info`

**Concurrent calls (HLD §16 D-13(2)).** On a shared HTTPS server, calls no longer wait for each other:

* Each call holds its own vCenter/ESXi session for as long as it runs, so two calls never share one connection.
  Calls on the same target, or naming no target, now run side by side.
* The server keeps up to `VMWARE_MCP_POOL_SIZE` (default 2) sessions per target. Each session is a login on the
  target. A call waits at most 300 s for a free session, then fails with a message naming the setting.
* PAIS calls are unchanged: each call already opens its own PAIS client.
* The CLI and stdio are unchanged: one session per target.

**Check what the account may do (HLD §17 D-17).** New read tool `get_access_info` (CLI: `vmware-privateai
access-info [--tool NAME] [--target T]`) reports which account the server uses and, per tool, whether it holds the
vSphere privileges the tool needs on the root folder. `not_granted_at_root` is not "no access"; `undetermined` is
never read as granted. The PAIS tools use a bearer token, so they show as needing no vSphere privilege;
`assign_vgpu` is checked for the device change and resource change it makes. 18 MCP tools (17 read, 1 write).

Requires `vmware-policy>=1.22.0`.

## v2.2.0 — serve MCP over HTTPS

`vmware-privateai mcp` can now serve the network as well as stdio (HLD §16, via vmware-policy 1.21.0):

```bash
vmware-audit token create alice          # once per caller; shown once
vmware-privateai mcp --transport https --host 0.0.0.0 --port 8443 \
    --cert server.pem --key server-key.pem --public-name mcp.example.com
```

Connect a client and manage callers (Claude Code shown; any MCP client with streamable HTTP and custom headers works):

```bash
claude mcp add --transport http vmware-privateai https://mcp.example.com:8443/mcp \
    --header "Authorization: Bearer $VMWARE_MCP_TOKEN"
vmware-audit token list                  # names only
vmware-audit token revoke alice          # refused from its next request, no restart
```

* Every request needs `Authorization: Bearer <token>`; the server will not start without a token, refuses Host or
  Origin values outside `--public-name`, and checks itself (unauthenticated requests must get 401) before it
  binds. `--transport http` binds loopback only, for a TLS-terminating reverse proxy.
* Audit rows record the caller as `token:<name>` and the surface as `mcp-https`. Calls naming different targets
  run in parallel; calls naming no target run one at a time.
* stdio remains the default; the `vmware-privateai-mcp` console script and `python -m` are unchanged.
* Everyone who can reach the endpoint acts with this server's account; run one endpoint per privilege level.
* Requires `vmware-policy>=1.21.0` and `mcp>=1.28`.

## v2.1.0 — offer only read tools, plus chosen write tools

`vmware-privateai mcp` can now offer a subset of this server's tools (HLD §17 D-16, via vmware-policy 1.20.0):

```bash
vmware-privateai mcp --expose read --allow-write assign_vgpu
```

* `--expose read` (or `VMWARE_PRIVATEAI_MCP_EXPOSE=read`) keeps only tools annotated `readOnlyHint: true`; `--allow-write a,b`
  (or `VMWARE_PRIVATEAI_MCP_ALLOW_WRITE`) keeps chosen write tools on top. The default is unchanged: every tool.
* A bad value, or a name that is not a write tool of this server, stops the server before it serves (exit 2).
  Flags and environment variables are not mixed; a blank flag counts as not given. Pre-2.0 names are accepted.
* This limits what clients are offered; it is not authorization. See "Limiting which tools are offered" in
  `references/setup-guide.md`, which also notes that an agent with a shell can bypass MCP, so the account itself
  must be least-privilege.
* Requires `vmware-policy>=1.20.0`.

## v2.0.0 — MCP tools renamed verb-first

**Breaking for MCP clients: every tool has a new name.** The family now follows one convention — the verb
comes first (`list_`, `get_`, `check_`, `verify_`, `advise_`, `validate_`, `assign_`), with a domain word
kept where two skills would otherwise collide (`list_pais_models`, `get_gpu_utilization`). Before this, each
skill named its tools its own way (`gpu_host_list` here, `vm_list_snapshots` elsewhere), so an agent working
across skills had to guess the shape of every name.

| Old name | New name |
|---|---|
| `directpath_profile_list` | `list_directpath_profiles` |
| `gpu_consumer_list` | `list_gpu_consumers` |
| `gpu_device_list` | `list_gpu_devices` |
| `gpu_host_get` | `get_gpu_host` |
| `gpu_host_list` | `list_gpu_hosts` |
| `gpu_host_readiness` | `check_gpu_host_readiness` |
| `gpu_utilization` | `get_gpu_utilization` |
| `pais_bundle_verify` | `verify_pais_bundle` |
| `pais_data_source_list` | `list_pais_data_sources` |
| `pais_knowledge_base_list` | `list_pais_knowledge_bases` |
| `pais_model_catalog` | `get_pais_model_catalog` |
| `pais_model_list` | `list_pais_models` |
| `pais_monitoring_summary` | `get_pais_monitoring_summary` |
| `pais_sizing_advise` | `advise_pais_sizing` |
| `vgpu_assign` | `assign_vgpu` |
| `vgpu_profile_list` | `list_vgpu_profiles` |
| `vgpu_profile_validate` | `validate_vgpu_profile` |

Parameters, annotations, results and behaviour are unchanged. `assign_vgpu` keeps its HLD §7 confirm gate
exactly as before: a bare call returns `blast_radius` and changes nothing; `confirm=True` applies it.

**CLI commands are unchanged.** The CLI now records its MCP twin under the new name in `~/.vmware/audit.db`
(e.g. `gpu vgpu-assign` is audited and authorised as `assign_vgpu`).

Deny rules in `~/.vmware/rules.yaml` written with old names keep working with vmware-policy ≥ 1.18.0 (it
matches both names); `vmware-audit policy` lists any rule that now matches more.

## v1.4.0 — the MCP instructions name the configured targets

`initialize` hands the client this server's `instructions`, and for a skill whose every tool takes a target that
text is the only place the client learns which targets exist. Until now this one shipped no instructions at all. The model then
called tools with no target, got whatever the default was, and answered confidently about the wrong system —
measured in vmware-monitor on 2026-09-15, where a standalone ESXi host was the default, so "how many VMs does the
vCenter have" was answered from that host.

The instructions now carry, built from the loaded config on every server start:

* **`Configured targets:`** — each configured target with its host, and which one answers when none is named.
* **`Choosing a target:`** — how to pick one from what the user asked, and to ask rather than guess when the
  request does not say and the targets would answer differently.

**A config that cannot be read is said out loud, not dropped.** On a machine that has not run `init` yet — every
new install — this server now reports `Configured targets: could not be read (FileNotFoundError) — run `vmware-privateai doctor`.` instead of falling silent. A client shown no listing cannot
tell "this skill has no targets worth naming" from "this skill could not read them", and only the first reading
produces a confident answer about a system nobody chose. Only the error's type is included; its text quotes the
config path.

No tool, parameter or result shape changed. A new family gate (`mcp_instructions_name_targets.py`, in
`family_smoke`) probes every server under an empty HOME, so the check runs in the state a new user is in rather
than the one the developer happens to be in.

## v1.3.0 — vgpu_assign states its blast radius and refuses to act blind

**Behaviour changes for callers (breaking first):**

* `confirm=True` is now **refused** — a teaching error, on MCP `{"error": ...}` audited as a failure — in
  three cases that used to go ahead:
  * a **suspended** VM (it was only refused when powered on);
  * **several VMs with the same name** (the first one vCenter returned was reconfigured);
  * a VM whose **power state or device list could not be read**. An unread device list was treated as
    "no vGPU", so the reconfigure *added* a vGPU device next to the one it could not see.
  The CLI calls the same function, so `gpu vgpu-assign` refuses in the same cases.
* The powered-on refusal now ends "then preview again" instead of "then re-run with confirm=true".
* The preview now includes `"action": "preview"`; the acting response `"action": "applied"`.

**Additive:**

* Preview and acting responses carry a `blast_radius` dict: `vm`, `vm_id`, `same_name_vm_ids`,
  `power_state`, `current_profile`, `target_profile`, `device_change` (`edit` the existing vGPU device or
  `add` one), `other_passthrough_devices` (left untouched), `memory_reservation_locked_to_max`,
  `requires_power_off`, `blockers`, `unmeasured`.
* The top-level `current_profile`, `target_profile`, `power_state`, `requires_power_off` and `applied`
  keys are still returned. **Deprecated: removed in the next minor release** (except `applied`) — read
  `blast_radius`.
* Wording (HLD §7): the `confirm` parameter reads "False (default) returns the blast radius and changes
  nothing. True applies it"; the description tells the model not to set `confirm=True` on its own
  because the user asked earlier. The preview hint says to show `blast_radius` to the user and re-run
  with `confirm=True` only after they agree; `vgpu_profile_validate`'s "Ready" hint no longer says
  "run vgpu_assign(..., confirm=true) to apply".
* Requires `vmware-policy>=1.17.0`, which audits a `confirm=False` preview as `dry_run` and redacts long
  audit text in linear time.

## v1.2.3 — a stopped MCP server exits within five seconds, even if its logout hangs

A correction to 1.2.2, from an independent review on 2026-09-15. 1.2.2 made the server log out when Claude Code
stops it: the first stop signal ignored further stop signals and ran the `atexit` logout. The logout had no time
limit. pyVmomi connects with `httpConnectionTimeout=None`, so a logout to a vCenter that stopped answering, or
one waiting on the SOAP connection lock a tool call held when the signal arrived, kept the server running and
deaf to every further stop signal until something sent SIGKILL. Before 1.2.2, SIGTERM at least ended it.

* The logout now runs on a worker thread and gets 5 seconds. If it has not finished, the server writes one line
  to stderr without blocking (a full pipe cannot hold the exit) and exits with 128 + signal anyway; vCenter or
  ESXi ends that session when it idles out.
* New test: the real server with stdin held open, an `atexit` callback that blocks for ten minutes, then SIGINT
  and SIGTERM. The server must exit within 15 seconds and say it gave up on the logout. It failed on 1.2.2.
* Correction to the 1.2.2 notes: "conversations against the lab left no session behind" was not measured for this
  server. It is now, on this code: a conversation that called `gpu_host_list`, `gpu_device_list`,
  `vgpu_profile_list` and `gpu_consumer_list` against vCenter 8.0.3 left no session behind.

## v1.2.2 — stopping the MCP server logs out its vCenter session

Measured in real Claude Code conversations against the lab vCenter 8.0.3 / ESXi 8.0.3 on 2026-09-15:
Claude Code stops a stdio MCP server with SIGINT and then SIGTERM about a millisecond later, with stdin still
open. Python's default SIGTERM ended the server before `atexit`, so the vSphere logout the connection layer
registers never ran and every conversation left its session open — 13 root sessions on one ESXi host and 11
Administrator sessions on vCenter in about eleven minutes.

**The server now logs out when it is stopped.** The first stop signal ignores the rest, runs the `atexit`
callbacks (the `Disconnect`), and exits with status 128 + signal. Raising `SystemExit` from the handler was tried
first and is not enough: the interpreter then waits on the thread reading stdin and hangs without logging out.
The new test starts the real server with stdin held open, completes the MCP handshake and sends the same two
signals; it failed on the `SystemExit` version. After the change, conversations against the lab left no session
behind.

## v1.2.1 — CLI reads are audited

No CLI read wrote `~/.vmware/audit.db` — only MCP calls and CLI writes (`@guarded`) did. A live
`vmware-aria resource list` left the audit row count unchanged while the same read over MCP added a row.

Every CLI command that reaches vCenter now passes the same `guard()` as its MCP twin and writes one
audit row under that tool's name (15 commands, `@audited`). Commands that reach nothing remote say so, with a reason (4, `@cli_local`).
A family gate now fails any CLI command that declares none of `@guarded` / `@audited` / `@cli_local`.

**Behaviour change:** a deny rule in `~/.vmware/rules.yaml` whose `operations` name a read tool now stops
that CLI command too, as it already stopped the MCP call.

Requires `vmware-policy>=1.15.0`.

## v1.2.0 — CLI writes answer to the same rules as the MCP tools

A write refused by a policy rule ended in a traceback; it now prints which rule refused it and
exits 1.

**CLI writes are authorised and audited under their MCP tool names.** `gpu vgpu-assign` is now `@guarded("vgpu_assign", risk_level="high")`. It was
guarded under its Python function name, `vgpu_assign_cmd`, so a policy rule
naming the MCP tool — `operations: ["vgpu_assign"]` — refused the agent and let
the identical reconfigure through the CLI, and the shared audit database
recorded the two surfaces under two names. One deny rule now scopes both.

Audit rows for this command carry `vgpu_assign` from this release on; rows
written earlier say `vgpu_assign_cmd`. A rule that was written against the old
CLI name should be changed to `vgpu_assign`.

New regression test `tests/eval/regression/test_cli_writes_guarded.py`: every
CLI command that calls a `[WRITE]` ops function must be `@guarded`, under the
name and risk level of the MCP write tool that calls the same ops function
(derived by AST, with a floor so a scan that matches nothing fails), plus an
end-to-end check that a deny rule naming `vgpu_assign` stops the CLI command
before it connects.

**Environment-scoped deny rules now apply to CLI writes.** The skill's environment resolver was
registered only when the MCP server was imported, which the CLI never does — so a
`freeze-production-writes` rule stopped the MCP tool and not the CLI command doing the same
thing. It now lives in `policy_environment.py`, imported by both surfaces. (With vmware-policy
1.13.1 the CLI's `--config` file is the one whose labels are judged.)

**`VMWARE_PRIVATEAI_CONFIG` is honoured by every reader, not only by policy.** The environment
resolver read the file the variable names, while `load_config()` — and with it the CLI, the MCP
server's connection, the PAIS tools and `doctor` — always opened `~/.vmware-privateai/config.yaml`.
With the variable set, a write could be judged by one file's `environment` label and connect to a
target defined in the other: a production vCenter labelled `lab` passes a
`freeze-production-writes` rule. One function, `resolve_config_path`, now decides for all of
them (explicit `--config`, then the variable, then the default), and a leading `~` in the variable
is expanded — the setup guide's MCP snippets use one, and unexpanded it named no file at all. **If
you set the variable, the CLI and the MCP tools now use that file.**

**OpenClaw could not show this skill to the model.** `metadata.openclaw.requires` listed
config *file paths* under `requires.config`, which OpenClaw reads as `openclaw.json` keys that
must be truthy — so the skill was "needs setup / not visible to the model" whatever was on disk
(verified on OpenClaw 2026.6.35). `requires.env` named an optional override and `requires.bins`
demanded a CLI that a plugin install (uvx) never has. `requires` is now `anyBins: [<cli>, "uvx"]`;
the variables are still declared, under `optional.env`.

**Install commands in the skill pin this release.** ClawHub reviews SKILL.md and references/,
not the package they install, so an unpinned `uv tool install` vouched for code nobody reviewed.
Every install command for this package in the skill now names this version.

## v1.1.1 — a dropped connection no longer keeps itself alive

Every `connect()` registered an `atexit` cleanup that closes over the
ServiceInstance, and `atexit` held that closure — and so the SI, its stub and
its socket — until the process exited. Nothing ever unregistered it. A
long-running MCP server that reconnects after each session expiry therefore
pinned one dead connection per reconnect, and at exit would run a `Disconnect`
against every session it had ever opened.

Measured before the fix: 20 evict-and-reconnect cycles left all 20 evicted
ServiceInstance objects reachable. The `id(si)` side stores were correctly down
to one entry throughout — the side-store discipline was never the leak, the
registration was.

`_release_si()` now takes the handler back off at both points that drop a
connection: the eviction inside `connect()` and `disconnect()`. Five repos had
the identical shape, so `family_smoke` gained a gate for it (154 → 155).

Not `WeakKeyDictionary`, which looks like the obvious fix and is a regression:
pyVmomi's `ManagedObject.__eq__` compares moId, class and serverGuid, and every
ServiceInstance carries moId `'ServiceInstance'` with serverGuid `None`. Two
vCenters collapse into one entry — connecting to the second silently hands the
first one's `verify_ssl` to both. Keying by `id()` is right precisely because
it is identity.

## v1.1.0 — a doctor, so a failure has somewhere to look

This was the only skill in the family with no self-check of any kind. An operator
whose config or credentials were wrong had nowhere to start: the first symptom
was a failing tool call, with no way to tell a bad password from an unreachable
vCenter from a missing pyVmomi. `vmware-privateai doctor` runs the checks in the
order a failure actually cascades — config file, `.env` and its permissions, SDK,
then the connection itself. Verified against a live vCenter 8.0.3.

Also: `.env` permissions go through `vmware_policy.fsperms` instead of POSIX mode
bits, which are absent on Windows and made the old `chmod 600` remedy inert on
the platform it was warning about.

## v1.0.4 — the test suite runs on a non-UTF-8 machine, and the guardrail tests with it


**The suite now runs on a cp936 machine.** Round 3 of the VCF 9 field testing ran
on Windows Server 2025 with locale cp936. Across the family four repos' suites --
1687 tests -- never executed at all, dying at collection reading our own UTF-8
sources, and 101 more failed the same way. Most of those were the tests that
verify the destructive-operation guardrails: the guardrails were fine, the tests
that check them could not open a file. On the UTF-8 CI every one of them was
green. A security test that cannot run is not a security test.

Every text read and write here names its encoding now, `tests/` included -- the
previous round fixed only the package, which is why this came back. A gate in
`family_smoke` scans both trees by AST, and the whole family's suites were re-run
under an ASCII locale to confirm: 15 of 15 green, from 1 of 15.

**`--help` no longer dies on a console that cannot encode it.** On any console
whose encoding cannot carry the characters in our own help text, `--help` exited
with a `UnicodeEncodeError` traceback -- unavailable exactly on the machines
where it is most needed. Four repos were affected; the handler is now relaxed in
all fifteen so a glyph degrades instead of killing the command.

**Its environment resolver no longer answers for other skills.**
`set_environment_resolver` wrote one process-global slot and twelve servers
registered into it at import time, so the last one won for all of them --
measured taking a `freeze-production-writes` rule from DENY to ALLOW on another
skill's production target. Registration is keyed by skill now (requires
vmware-policy 1.12.0).

**Unknown tool arguments are refused instead of dropped.** The schema declared
`additionalProperties: false` and the runtime accepted them anyway, so a filter
argument whose name a model guessed wrong returned the *unfiltered* result with
nothing to indicate anything had been discarded. Fixed in vmware-policy 1.12.0
and in force here.

Requires vmware-policy 1.12.0.

## v1.0.3 — the environment resolver this skill could always answer

The environment resolver is registered. `environment_for` has been in this
skill's config since it shipped and the wiring was never done, so every target
read as undeclared and no environment-scoped policy rule could match it. The
family gate that should have caught this iterated a hand-written list of repos
that did not include this one.

**The `vmware-policy` floor moves to >=1.11.0.** Policy 1.11.0 stops the engine
failing open: on a host whose locale is not UTF-8, reading `rules.yaml` raised a
decode error that was swallowed, and a `freeze-production-writes` rule came back
ALLOW. No new API is used here, so the floor could have stayed — it is raised
because leaving it low means a user resolving 1.10.0 keeps the permissive engine
and the fix never reaches them. One behaviour travels with it: on a host whose
rules file cannot be read, operations move from all-allowed to all-denied.
`VMWARE_POLICY_DISABLED=1` is checked above the rules, so the escape hatch does
not itself depend on them loading.

Also in this release: the suite no longer appends to the operator's real
`~/.vmware/audit.db`. It held over 30,000 rows dominated by tool names nobody
had invoked, including 1,400 entries for a destructive operation that never
happened — an audit trail carrying test fiction cannot answer the question it is
kept for.

## v1.0.2 — the schema an agent reads now carries the descriptions

Parameter descriptions reach the JSON schema for the first time. An MCP client
sees the schema, not the docstring, and this repo's coverage of `description`
and `additionalProperties` was 0% — while nearly every parameter was already
described in an `Args:` block no client ever receives.

Measured on a real VCF 9.1 estate, the gap produced a silent failure with no
error at any stage: a parameter name guessed wrong is discarded and the tool
returns the full unfiltered result; a value guessed wrong (`power_state=
"running"`) returns 0 rows where there were 11.

vmware-policy 1.10.0's `describe_tool_parameters` copies what is already
written, so the docstring is now load-bearing and the two cannot drift apart. It
removes the `Args:` block from the description once copied — both travel in
every `tools/list` response, so leaving it bills the same sentences twice
against the manifest's token budget. `additionalProperties` is closed: an open
schema is room for a model to invent arguments that are then silently
discarded, which is the other half of the same failure.

**The `vmware-policy` floor moves to >=1.10.0.** Older releases have no
`describe_tool_parameters`, and resolving one gives an ImportError at server
start rather than a missing feature.


# Release Notes — vmware-privateai

<!-- weekly-highlights:2026-12-07:start -->
## This week — 7–13 December 2026

Based on main and published releases at the time of this update.

- Test-only update on main: repeated SIGINT/SIGTERM must run logout once, finish cleanup and preserve the first signal's exit status.
- No runtime feature or new package release this week. This does not add GPU, vGPU, DirectPath or PAIS acceptance evidence.

### 中文

- 主线仅补测试：连续 SIGINT/SIGTERM 必须只登出一次、完成清理，并保留第一个信号的退出状态。
- 本周没有运行时功能变更或新包发布，也没有新增 GPU、vGPU、DirectPath 或 PAIS 验收证据。
<!-- weekly-highlights:2026-12-07:end -->

## v1.0.1 — reclaiming `latest` on ClawHub

**No functional change.** This release exists to fix a distribution defect, and
the version number is the fix.

The first release of this skill went out as 1.0.0 by mistake and was re-versioned
to 0.1.0 the same day, on the reasoning that a beta belongs on a 0.x line. PyPI
and the MCP Registry both resolve `latest` by upload order, so they followed the
0.x line without complaint. **ClawHub resolves it by version order.** 1.0.0
outranks every 0.x, so from the day it was published until today, `clawhub
install @zw008/vmware-privateai` handed the user the withdrawn first build — 10
tools, none of the seven read/pre-flight tools added in 0.2.0, and neither of the
two defects fixed in 0.2.1. Three subsequent releases were invisible on that
channel.

Going to 1.0.1 overtakes 1.0.0 in that ordering without deleting a published
version anyone may already depend on.

**This is not a maturity claim.** The skill is still beta in substance and the
caveats are unchanged: GET-response field names, the exact PAIS REST path, and
the `gpu.*` perf-counter entity type remain defensive and pending validation on
live VCF 9.1 hardware with an NVIDIA driver; MIG has no vSphere API. SKILL.md
now says exactly this where it used to say "v0.1.0 (beta)".

Contents are identical to v0.2.1: 17 tools (16 read, 1 write).

### Lesson recorded

Lowering a version number costs more than it looks. The family handbook already
warned that a downgrade fights the ordering on PyPI and the registry; it did not
know ClawHub picks the maximum. A withdrawn version is only withdrawn on the
channels that agree it is.

## v0.2.1 — two wrong numbers: the server's own version, and the advertised tool count

Both defects were invisible to the test suites and both were user-facing.

- **The MCP server reported the SDK's version as its own.** `FastMCP` accepts no
  `version` argument and leaves the lowlevel server's at `None`; with it `None`
  the SDK answers `initialize` with its OWN version. Every skill in the family
  therefore told its client it was mcp 1.29.1 — a number that exists for no
  package here, and one that would change with an SDK bump and no code change of
  ours. Verified end to end rather than by reading: unset the field and a probe
  server reports the installed SDK's version; set it and it reports ours.
- **server.json advertised a stale tool count.** That number is what MCP Registry
  publishes and what the plugin manifest and marketplace copy, so one stale
  integer was wrong in three public places. Corrected against the registered
  tools: 10 advertised, 17 real. README and SKILL.md were already right.

Also new: this repo is installable as a Claude Code plugin
(`/plugin install vmware-privateai@vmware-skills`). The skill and its MCP server arrive in
one step; nothing is duplicated, the manifest points at the existing `skills/`
tree. family_smoke gained three gates — the server's reported version, the plugin
manifest's agreement with pyproject, and the advertised tool count against the
live registration.

## v0.2.0 (beta) — 2026-08-10

Seven new **read / pre-flight** tools (10 → **17**; still 1 write), driven by the recurring PAIS /
Private AI field questions in the VCF PAIS + private-ai spaces (air-gap model/bundle delivery,
GPU-profile changes, "is my host ready", PAIS monitoring, sizing). No new destructive surface.

### New tools — 5 grounded (verified data / pure computation)

- `pais_sizing_advise` **[READ]** — GPU memory / GPU count / storage estimate for an LLM of a given
  size (pure heuristic, no connection). Honest that inference is compute/HBM-bound so random IOPS is
  the wrong axis for the weights — answers the repeated "IOPS for 27B/70B/123B" question correctly.
- `vgpu_profile_validate` **[READ]** — pre-flight for a vGPU profile change: is the VM powered off,
  does its host offer the target profile (with framebuffer)? Read-only companion to `vgpu_assign`
  (answers the escalated "change GPU profile" case, SR 36933109).
- `gpu_host_readiness` **[READ]** — per-host vGPU/PAIS readiness verdict (GPU present + `sharedDirect`
  mode + profiles offered) with `blocking_reasons`. Honest driver_note: NVIDIA driver / MFT VIB /
  MIG are not in the vSphere API (verify via nvidia-smi / esxcli).
- `pais_monitoring_summary` **[READ]** — fleet GPU rollup for VCF Ops dashboards (util/mem/temp
  avg+max, hot/idle, busiest, per-profile). Scoped honestly: deep per-SM/MIG telemetry needs DCGM.
- `pais_bundle_verify` **[READ]** — parse a LOCAL pais.yml and list the container images + registries
  to mirror for an air-gap, flagging public registries and mutable tags. No network / registry pull.

### New tools — 2 air-gap PAIS control-plane reads (INFERRED endpoints)

- `pais_model_catalog` **[READ]** — models available/approved to DEPLOY (distinct from served
  `/models`). Path `/api/v1/control/models` is INFERRED — a 404 returns a base-URL teaching message.
- `pais_data_source_list` **[READ]** — PAIS RAG data sources (ingest connectors feeding knowledge
  bases). Uses the spec-listed `/api/v1/control/data-sources` (INFERRED_EXACT).

### Notes

- The two INFERRED PAIS paths are shipped defensively, consistent with the existing PAIS reads
  (踩坑 #36): unconfirmed against a live OpenAPI, a 404 is translated to a config/base-URL hint,
  never read as a bug. Final pinning is deferred to a real PAIS deployment.
- Spec index extended (all VERIFIED): `HostSystem.config.graphicsConfig`, `VirtualMachine.runtime.host`.
- 116 regression tests (was 71); ruff clean; bandit 0 Medium+; endpoint gate now scans the new ops modules.

### Code-review hardening (pre-release)

An adversarial review caught and fixed, before shipping:
- `pais_bundle_verify` now extracts Helm-style `image: {repository, tag}` blocks and plural
  `images: [...]` lists (previously only flat `image: "ref"` strings), and an empty result is a
  **loud warning**, not a soft hint — a false "0 images to mirror" was the one dangerous outcome
  for an air-gap tool (踩坑 形态 #1).
- `vgpu_profile_validate` no longer asserts "host does not offer the profile" when the VM's
  `runtime.host` is unknown (returns `host_offers_target: null`), and reads the host name inside the
  guarded RPC so a mid-call host fault surfaces a teaching "unreachable", not an opaque mask (踩坑 #37).
- `pais_sizing_advise` surfaces `size_note` when it auto-parsed the size from a model name, and warns
  on Mixture-of-Experts `NxM` names (e.g. "Mixtral-8x7B" ≠ 7B total).
- `gpu_host_readiness` distinguishes "unreachable" from "no vGPU profiles / driver missing".

## v0.1.0 (beta) — 2026-08-06

First release. Skill #15 of the VMware skill family; the **GPU / AI-infrastructure lens** for VMware
Private AI Foundation with NVIDIA (PAIF-N) on vSphere 9.x / VCF 9.1. Independent 1.x version line (a new
skill starts at its own 0.1.0, not the family 1.8.x).

### MCP tools — 10 (9 read, 1 write)

GPU inventory (read):
- `gpu_host_list` — ESXi hosts that have at least one GPU (filter name / vendor).
- `gpu_host_get` — full per-GPU detail for one host (device, type, memory, consumers).
- `gpu_device_list` — flattened physical GPU devices across hosts (`vm_count 0` = idle).
- `gpu_consumer_list` — VMs consuming a vGPU and the profile each holds.

GPU utilization (read):
- `gpu_utilization` — real-time per-vGPU-VM utilization (gpu %, mem %, mem_used_kb, temp), busiest first.

Profile catalog (read):
- `vgpu_profile_list` — the vGPU profile catalog aggregated across hosts (framebuffer, class, sharing).
- `directpath_profile_list` — vCenter-level DirectPath (dynamic passthrough) profiles, vSphere 9.0+.

Private AI Service (read):
- `pais_model_list` — models served by PAIS (OpenAI-compatible `/models`).
- `pais_knowledge_base_list` — PAIS knowledge bases (RAG vector stores).

vGPU assignment (write):
- `vgpu_assign` — set/replace a VM's vGPU profile via ReconfigVM. Previews by default; requires the VM
  powered off; never powers it off itself; double-confirmed at the CLI; audited.

A matching CLI ships for all ten (`gpu`, `vgpu`, `pais` command groups) plus `version` and `mcp`.

### Governed-ops harness

- Every tool is wrapped by `vmware-policy`'s `@vmware_tool` (MCP) / `@guarded` (CLI write) — pre-checks,
  policy engine, audit to `~/.vmware/audit.db`, teaching-error formatting.
- All vSphere- and PAIS-supplied text passes through `vmware_policy.sanitize()` (≤500-char truncation +
  C0/C1 control-char stripping) before reaching the model.
- REST error translation is centralized in the PAIS client's `_request` (踩坑 #37); vSphere connection
  errors become teaching `ConfigError` / `ConnectionError` messages, not tracebacks.
- Reads paginate at 50 with a `{items, returned, limit, offset, total, truncated, hint}` envelope
  (empty items + `truncated:false` = checked-and-none, never read as "no problem").
- **Anti-phantom-endpoint gate**: every runtime pyVmomi path, perf counter, and PAIS REST path is pinned
  in `tests/eval/spec/privateai_endpoints.py` and asserted by a regression test — no endpoint written
  from model memory (踩坑 #36). MCP server lives under `vmware_privateai.mcp_server` (namespaced, never a
  top-level `mcp_server` — 踩坑 #41); tool signatures use `Optional[X]`, not PEP 604 (踩坑 #33).

### Beta activation caveats (honest, pending first real-hardware run)

This release is functionally complete and import-clean, with regression coverage over its error paths,
but has **not yet been exercised against live 9.x GPU hardware**. Before relying on it in production,
run the read tools once against a real target and confirm:

- **GET-response field names are INFERRED / defensive.** vGPU-profile, GPU-device, and consumer
  projections read every field with `getattr` / `.get()` and degrade an absent field to empty rather than
  crashing. A field that a live build names differently will surface as a blank column, not an error —
  file an issue with the raw `gpu host-get` / `vgpu profile-list` output so the projection can be pinned.
- **PAIS exact paths are INFERRED_EXACT.** The `/api/v1` prefix and the JSON response shape are
  corroborated by the rendered Broadcom developer portal, **not** by a downloaded OpenAPI JSON or a live
  deployment. A 404 usually means a base-URL mismatch (check `pais.endpoint`), not a bug; the response
  parser accepts both a bare array and a `{data|items|models|knowledge_bases|…}` envelope.
- **`gpu.*` perf counters may be host-level on some builds.** The four `gpu.*` counters are verified to
  exist, but whether they report per-VM or per-host on a given ESXi build must be confirmed on real
  hardware — verify the entity type before reading per-VM utilization as authoritative.
- **MIG has no vSphere API.** MIG mode set, GPU driver version, and deep per-SM / per-process / MIG-slice
  telemetry are **not** available through vCenter (use `nvidia-smi` / NVIDIA DCGM on the host). The code
  lists these under `NO_API` and deliberately invents no endpoint for them.

### Security

- Passwords and the PAIS bearer token live only in `~/.vmware-privateai/.env` (chmod 600, `b64:`
  obfuscated at rest). Read-vs-write authorization is delegated to the vCenter RBAC role.
- `bandit -r vmware_privateai/`: target 0 Medium+ issues. See `SECURITY.md`.
