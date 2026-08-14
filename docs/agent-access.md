# Agent Access — the five-role presence architecture

**Horizon: TARGET.** Ratified in able D36–D41 (2026-08-10), theGrid D2 (2026-08-11), and
theGrid D5–D7 (id 368/370/371, 2026-08-11/12 — the verb catalogue, the wrapper transport,
and dumont's credential split, folded in as §3/§4 below).
Implementation status for this chapter lives in brain (project `thegrid`), never here —
see `README.md` §2.3.

**Normative references:** `rebuild-architecture.md` §10 (the ops-interface shape dumont
executes) · `secrets.md` §7 (dumont's three credentials, mechanics) · `secrets.md` §8
(wrapper token mechanics) · `build-and-deploy.md` §2 (the rail dumont runs) ·
`README.md` §0 (terms used throughout).

**This document supersedes the unratified ChatGPT "Jarvis Agent Access & Operations
Model" draft.** That draft was pasted scoping input, never ratified, and is void. Where
it and this document disagree, this document — and the decisions it condenses — wins.

---

## 1. The organizing idea: presence is architectural

Every prior control tried to answer one question — *is a human directing this right
now?* — from inside a process that cannot know. Ancestry and cgroup checks, carried
markers, TTY detection, the session-scoped arm: each reconstructed presence at runtime,
and each either failed silently in the permissive direction or taxed every session to
stay honest (the full rejection record is able D36, preserved via able #716).

The ruling (able D36): **presence becomes true by construction.** Separate environments per
presence class, so a box's permissions derive from exactly one question — *who is
present* — answered by which box is executing, never by inference:

```
flynn   = Zak himself         — no rails, full credentials, sovereign, unrecorded  (able D40)
able    = Zak present         — three gates as the floor under his hands           (able D39)
jarvis  = nobody present      — wrapper-only, zero host identities            (able D36/D37)
dumont  = nobody reasons here — deterministic hands + the triggers            (able D41/D38)
brain   = nobody acts here    — knowledge only: observed / past / intent
```

The cut that produced this spectrum: **autonomy moved off able, not the workbench off
able** (able D36) — the new executor starts allow-listed from zero, so nothing can be
forgotten on it, and if scoping lands half-built the box holding too much is the
*attended* one. The split rule is not "dangerous vs safe" (severity arguments never
converge) but: *does this capability require a human present at the moment of use?*

## 2. The five roles

### flynn — sovereign (able D40)

Zak's direct will, **outside the agent system entirely**. brain-watch is retired from
flynn; no ingestion, no policy hooks, no agent daemons. Keys can be pasted freely; full
Infisical access; it can dispatch agents on jarvis, schedule timers, change any
configuration. No rails of any kind.

Primarily unused — reached for only when Zak must act *outside* the system: break-glass
when node-3/node-4/brain are down (a fallback earns its role by being outside the system it
rescues), or convenience acts like minting keys into the system. Compromise blast radius
is explicitly accepted; flynn's security remains physical + OS hygiene, as it always was.
flynn is also the re-secret path for a dead dumont once Infisical moves (able D41).

The one discipline replacing the tailer — habit, not rail: after outside-the-system
work, one explicit write-back to brain from the next able session. The sovereign box is
also the unrecorded box; an emergency fix nobody remembers making is next month's drift
mystery.

**Reaching for flynn because able is not *permitted* is a defect signal, not a workflow**
(Zak, 2026-08-12). Two situations look identical in the moment and mean opposite things:

- **Legitimate** — able is *unavailable*: down, being rebuilt, mid-modification, or is
  itself the subject of the work; or the systems flynn exists to rescue are down; or the
  act is inherently outside the system, like minting a key inward.
- **A defect** — able is *available but blocked*. The correct response is to widen able
  (`secrets.md` §5.1), never to normalise the detour. Each occurrence MUST be recorded as
  evidence, exactly as a repeated deviation request is evidence a rule is wrong
  (`README.md` §2 rule 7).

The reasoning is the one that governs able's breadth: friction does not remove work, it
relocates it — and it relocates it *here*, to the box with no hook, no gates and no
transcript. A lab that quietly routes its most sensitive work to its least instrumented
machine has inverted its own safety model while every document still claims otherwise.

### able — attended workbench (able D39)

Zak present, driving. The policy hook becomes **exactly three gates**; everything else
logs instead of blocks:

- **Gate A — secrets: hard block, both directions, no override, never prompts.**
  Into repos (commit/push scanning) and into model context (tool output → transcript →
  vector DB). This gate guards against *accidents*, and an accident cannot be approved.
- **Gate B — destructive: always prompts, in-terminal, everywhere.** Destroy-class
  actions on any host, via any transport, take one approval prompt in the session.
  Presence makes the tap meaningful; prompting replaces hard-blocking on the attended
  side.
- **Gate C — protected hosts: prompt once per grant — scoped to the session
  AND a TTL, whichever ends first — TRANSPORT-AGNOSTIC.** A protected-host entry is an *identity* — ssh aliases, IPs,
  hostnames, API endpoints, gateway provider names — and the gate matches any path that
  resolves to it: ssh, curl in Bash, MCP `gateway_request`, scripts. ("Bounded ssh
  access to OPNsense and free-rein API is a no go.") The grant dies with the session
  OR at its TTL, whichever comes first (Zak's amendment, 2026-08-11: sessions
  here live for days across compactions, so session-scope alone silently
  becomes once-ever; the clock restores "approval never carries to tomorrow").
  Default TTL 8h; per-entry `ttl_hours` override in protected-hosts.yml, tuned
  by blast radius (OPNsense shorter, nodes longer). No leak to other panes;
  an expired grant is one more tap, not a ceremony. After the grant, non-destructive
  actions on that host flow freely; destructive ones still trip Gate B. Gate B inherits
  the same transport-agnosticism — `delete_guest` via MCP is as destructive as `rm` via
  ssh.

**What the Gate C tap is for** (theGrid D35 / 400): the prompt is a **consent-visibility
checkpoint, not discretionary authorization**. Its two jobs: the operator *sees the named
protected device* before anything touches it, and an agent reaching for a protected host
the operator never asked about fires a prompt that is itself the alarm — the tap's value
is the pause and the name, never the discrimination ("I will likely never not tap yes").
Cheap re-approval — one more tap, not a ceremony — is therefore correct design rather
than a worn safety: blocking a request the operator initiated was never the goal, and
`secrets.md` §5.1's approval-reflex warning indicts discretionary approvals, not this
prompt. The honest residual: a habituated operator can tap through without reading the
device name. The mitigation is the design itself — the prompt is per-device and names
it, so in a session where no protected host was asked about, an unexpected name is the
salient event, not one more yes.

One declared config — `protected-hosts.yml`, in git per the able D38 pattern — enforced at
**both** existing points: the able PreToolUse hook, which is D274's **layer 1** (the
local tripwire — it sees Bash and MCP calls alike, pattern-matches destructive commands,
and defers judgment rather than deciding), and the brain gateway's server-side policy
gate, D274's **layer 2** (brain-api's policy engine, `POST /policy/check`, which actually
judges preconditions — e.g. "does a verified backup exist" — and returns allow/deny).
The dumont wrapper enforces per-target identically for jarvis. Candidate membership
(Zak strikes/extends): the DMZ ingress LXC, OPNsense, the SaaS prod+dev, TrueNAS, PBS,
the Proxmox nodes, HA.

The harness's own auto-mode classifier cannot be disabled and is routed around, not
fought: credential-touching operations that trip it get wrapper verbs on dumont (the
able D31/D33 deterministic-hands pattern) — the control plane is able's escape hatch, not
only jarvis's hands.

### jarvis — shift floor (able D36, D37)

Nobody present. Bounded, triggered, stateless cattle, allow-listed from zero.
**Zero host identities: its one credential is its wrapper token.** No `able`-style
account fleet, no brain-secret catalogue reach, never a copy of able's sprawl. Every
lab-touching act is a named-capability request to dumont's wrapper, gated per-target
there.

**Zero access to its own triggers and gates** — enforced by filesystem fact, not policy:
trigger definitions live in a repo path jarvis cannot write, installed on a box (dumont)
jarvis cannot log into.

Placement (able D37): golden home **node-4** (with the 32 GB upgrade), so the diagnose-and-act
pair — observability + executor — survives an node-3 loss together, which is exactly when
an unattended fixer matters. Interim home **node-3** (VLAN 40), because the split is
urgent security work and the terraform rail already targeted node-3; relocation is a
manifest re-apply, not a migration.

Once jarvis exists, **able runs zero unattended work** — no dispatcher, no shift
spawner, no scheduled units. That is able D36's checkable constraint and Cycle 2's closing
gate; until it holds, nothing has actually changed.

### dumont — control plane (able D41, D38)

Nobody reasons here: **deterministic hands plus the trigger host**. The Tower Guardian —
everything passing between agents and the lab crosses its I/O tower, and it decides what
gets through. It holds the crown jewels — the terraform Proxmox token, Ansible's
fleet-wide keys, and eventually Infisical itself (Zak's ruling; flynn is the re-secret
path if dumont dies) — precisely so that no reasoning process ever does. **Agents hold
named capabilities, never credentials** (`rebuild-architecture.md` §10): the wrapper exposes a closed
catalogue of verbs (§3 below — `service_restart`, `escalate`, `observe`, `task_create`,
`incident_open`/`incident_resolve`), types the commands itself, and enforces per-target
policy from the same declared config as able's Gate C.

That reach is never a single shared key: dumont holds **three separately-scoped
credentials** — a broad ansible-controller identity (rail-ceremony-gated: safe by
*invocation path*, not narrowness, since config convergence inherently needs root on the
target), a narrow wrapper-runtime identity used only at verb-execution time (defense in
depth behind the §3/§4 gates), and a small rail self-deploy sudo for converging dumont's
own host — never collapsed into one master key merely because dumont holds all three
(theGrid D7, id 371). Credential mechanics — what each key can do, how it's minted, how
it's rotated — live in `secrets.md` §7; this document's concern is the role dumont
plays, not its keys' shape.

v1 is deliberately minimal — what it holds is penned in `rebuild-architecture.md` §6,
authoritative for guest contents (its §7.5), never restated here.
docker-host-a sheds tenants into it and retires; it is never upgraded in place, because
promoting it would drag its sprawl into the crown-jewel box (the same
allow-list-from-zero start jarvis got).

Bootstrap is the self-hosting-compiler pattern (able D41): the legacy rail's last sanctioned
act was creating dumont; dumont adopted its own terraform state; everything after —
jarvis first, as the rail's end-to-end acceptance test — is born through the new front
door. The launch transport (dumont → jarvis) is one-way and narrow — the inverse of the
wrapper: the control plane starts work on jarvis; jarvis requests actions from the
wrapper; neither can do the other's job.

### brain — knowledge (the SOT bucket)

Nobody acts here. Brain reads from reality and documents the past and the intent —
observed state, history, decisions, policy. **It never executes.** Its gateway remains a
read/query surface whose mutating providers sit behind the same server-side policy gate
that enforces Gate C; the executor role it briefly grew during the tier-1 era migrates
to dumont's wrapper (see the able D25/D31/D33 supersession notes).

## 3. The verb catalogue (theGrid D5)

dumont's wrapper (§2) exposes a **closed catalogue of exactly five verbs** — closed
catalogue, no worker-initiated widening — ratified 2026-08-11 after Zak's verb-by-verb
review (theGrid D5, id 368; the full review trail is brain note 106, which condensed an
original 18-verb draft to nine, then to five — cited here for provenance, not repeated):

- **`service_restart(host, unit)`** — restarts a service; its allow-list is a rendered
  projection of the D4 pens (`build-and-deploy.md` §5), with guards ported verbatim from
  `able-remediation-runner` (composed command, never-automate refusal, cooldowns, caps).
  Refuses outright without an incident/attempt context to act under (theGrid D1).
- **`escalate(incident_id, severity, summary)`** — the single human-interrupt path; see
  the three-layer contract below.
- **`observe(target, aspect, params?)`** — one comprehensive read-only verb (merging the
  earlier host_probe/http_probe/gw_read split). `aspect` is drawn from a git-registered
  registry (kuma, prometheus, unit/journal, docker, loki, http, proxmox reads) with **no
  `all` default** — every call names its aspect, is audit-logged, and mutation is
  unrepresentable by construction. The http aspect's **targets** are likewise drawn from
  a git-registered allowlist, governed by the same registry mechanism as the aspects
  themselves (theGrid D38 / 403): an arbitrary-URL http call is unrepresentable, so a
  read through one aspect cannot be encoded into an http call against a URL nobody
  registered — the read-side egress channel is closed by construction, not by policy.
- **`task_create(title, body, project?, priority?)`** — create-only; completion is
  dispatch's own code-derived bookkeeping, never a worker action. Zak's governing line:
  **"in-the-loop = visibility after, never approval before."** Every call carries
  wrapper-stamped provenance (`origin: jarvis/<job>/<run>`) and is rate-capped with
  dedupe.
- **`incident_open(target, symptom, evidence?)` / `incident_resolve(incident_id, cause,
  resolution, outcome)`** — the D1 ledger verbs. Content-derived fingerprint dedupe
  reopens a repeat in place rather than duplicating it; causes are drawn from a closed
  catalogue; failed attempts are first-class records. **Never-automate targets are
  open-able and are valid diagnose-dispatch targets** — the wall constrains mutation,
  not observation; a diagnose → open → classify-high → escalate path is an intended
  workflow precisely because most never-automate hosts are never-automate *because*
  they're mission-critical.

### What was cut, and why

The verbs that didn't survive review: `ha_notify`, `question_ask`, `schedule_job`,
`journal_append`, plus the never-revived `note_upsert` / `host_patch` / `snapshot_post` /
`usage_heartbeat` / `alerts_scan` / `plan_post` / `ha_read_state` / `deadman_ping` /
`svc_call` family. The principle behind every cut is the one §5's P3 priority class
already states for scheduled work: **routine, predictable action is CODE, not an
agent verb** — if tomorrow's run can be written as a flowchart today, it doesn't
need a model in the loop, so it runs dumont-native and calls the target API directly
rather than occupying a slot in the closed catalogue. Concretely: `ha_notify` is now
dumont-native notification code, so agents produce silence on success and his wife is never
floor-reachable; `schedule_job` is dumont-native scheduling, never worker-callable (§5's
One-shots row, corrected below); `journal_append` is retired from the floor entirely in
favor of a margin table, a code-derived day-view, and a separately-scoped, disarmed
Chronicler job (#820) — an agent's only sanctioned relationship to the journal becomes
telling its story, never writing its facts (`knowledge.md` §5, which owns Zak's canon
ruling on stories vs. data).

### escalate's three-layer contract

`escalate` is deliberately the **only** path from floor work to a human interrupt, and it
is gated three separate ways:

1. **Attempts-gated.** Refused without a ledger incident (`incident_open`, above) that
   already documents what was tried. An escalation with no attempt history cannot fire.
2. **Severity-routed transport.** Escalate is not a page. dumont policy routes by
   severity: service-impacting and time-sensitive → an actionable HA push whose tap
   stages a diagnose-only workspace on able, pre-loaded from the incident ledger;
   everything else parks as a brain task for async attended review. Dedupe is one page
   per open incident — a repeat only re-pages on a severity increase.
3. **Repeats become access proposals.** The shift-manager (#816, ships disarmed) rolls
   accumulated escalations into evidence-backed proposals to widen the catalogue or a
   grant — access grows from a paper trail of real necessity, never from a worker's own
   request in the moment.

## 4. The wrapper transport (theGrid D6)

The D5 catalogue is exposed as a **network API service on dumont**, not a spawn-channel
or ssh-tunnel (theGrid D6, id 370, closing a transport seam flagged mid-build at #740).
Zak's reasoning for the network shape: the verbs are "functional value for the whole lab,
not just floor containment" — able and flynn benefit from the same pre-gated,
ledger-wired tools jarvis is confined to, not only jarvis.

**Per-consumer bearer tokens, not one shared token** (theGrid D6, amending able D36). jarvis, able,
and flynn each hold their own. The
consumer a request is attributed to is **resolved from the token, never the request
body**: audit attribution is cryptographic (which token authenticated), not claimed by
whatever the caller says it is. Token minting, delivery, and rotation mechanics are
covered in `secrets.md` §8, not repeated here.

**Fail-closed surface map.** The wrapper's firewall is designed to allow exactly
`{jarvis, able, flynn} → dumont:<port>` and no other source — a request from anywhere
else is refused at the network layer before it ever reaches the verb gates.

**Scope clarification — jarvis's only door, able/flynn's optional one (theGrid D6, 21:59
ruling).** The wrapper is **jarvis's ONLY surface**: zero host identities, its single
credential is its wrapper token, and every lab-touching act it performs is a named
capability request through this transport (§2, jarvis). For able and flynn it is
**optional** — their broader reach (ssh, the brain gateway, direct APIs) does not route
through the wrapper and continues to answer to able's own gates instead (Gate A/B/C,
`protected-hosts.yml`). Where the wrapper's pre-gated verbs fit a task, able or flynn may
reach for them as a convenience; where they don't, able's wider toolbox is still there,
ungated by the wrapper. In Zak's words: "the stuff able SHOULD be able to access that
jarvis can't just doesn't use the verbed tools" — it is a cage for the floor, a toolbox
for the attended boxes.

**Accepted risk, eyes open (theGrid D6).** A jarvis-readable token is a token a prompt-injected
worker could read. The containment is the closed catalogue itself — the worst case of a
stolen jarvis token is an *allowed, policy-gated, audited* verb call, never an
unconstrained credential — and per-consumer issuance caps any one compromise to that
consumer's own gated surface.

## 5. The trigger architecture (able D38)

Four separable pieces, placed:

| Piece | What | Where it lives |
|---|---|---|
| Standing schedules | recurring jobs | **declared in git** (`control-plane/jobs/`, systemd timer/service units), installed on dumont by the deploy rail; runtime firing depends on systemd only — never on git, gitea, or brain being up |
| One-shots | "run X at 8pm" | **runtime data, never git** — dumont-native code creates a transient timer (not a wrapper verb: theGrid D5, id 368 cut `schedule_job` from the catalogue — booking stays attended-session-or-dumont-code only, never worker-callable, §3); it fires, launches the job on jarvis, evaporates; audit-logged. Transient timers don't survive a dumont reboot — accepted; absence shows in the audit log/dead-man |
| Event dispatch | alert → fix worker | **deterministic code on dumont, never an LLM** — enforces RC-28's sustain floors as code: nothing counts as down until it's corroborated by an independent second signal and sustained (~5 min), or Kuma-only and sustained longer (~15 min), or flapping (repeated corroborated drops, ~3-in-30-min) |
| Launch transport | dumont → jarvis | one-way, narrow; SSH forced-command to start, may graduate to a small API |

**Closed catalogue, open instances.** The job catalogue itself stays closed the same way:
jarvis may not add job types, edit standing schedules, or touch gate config. What changed
under D5 is *how* a worker gets a job scheduled — since `schedule_job` exited the verb
catalogue (§3), jarvis has no direct call to book an instance; retries and deferred work
go through `task_create` (§3) instead, and dispatch — attended, dumont-native code, or a
future P4 worker — decides when that ledger entry becomes a scheduled run. A scheduled
instance is still **re-gated at fire time** — scheduling is never pre-authorization.

**Spawn gates** (enforced at spawn only — running workers always finish): RC-28's same
sustain floors (an incident must clear corroborated-and-sustained, uncorroborated-but-longer,
or flapping before it is real enough to spawn a worker for — see the dispatch row above),
dedup, capacity queueing, plus a **usage-aware budget** — weekly subscription ≥80% is a
hard stop on new spawns; a nearly-full 5-hour window backs off to reset (numbers are
tuning; the class structure is the ruling). **Attended sessions always outrank shift
workers** — jarvis yields the subscription to Zak, never the reverse.

**The priority ladder:**

- **P1** — incident response: reserved slice *above* the budget cap, last resources standing
- **P2** — work Zak explicitly requested at a scheduled time
- **P3** — routine agentic work — deliberately near-empty, because **routine work is
  CODE, not agents**: an agent doing something predictable on a schedule is a script
  that hasn't been written yet
- **P4** — autonomous shift workers on open tasks: **stays DISABLED** until sustained
  P1–P3 usage metrics justify enabling it, and then only heavily bounded

**Capability preflight — never spawn work the floor cannot finish** (Zak's
amendment, 2026-08-11). Three layers: (1) *definition time* — every job in the
closed catalogue declares `requires: [verbs...]`, and CI validates against the
wrapper's verb catalogue in the same repo: a job needing a verb that doesn't
exist cannot merge; (2) *runtime* — a worker that hits a wall returns
`blocked: capability, missing=<verb>` and terminates immediately, filing the
gap — never flails; (3) *spawn gate* — capability-blocked history suppresses
future instances of that job until an attended session extends the catalogue
(a deliberate act) or reshapes the job. The spawn-then-fail loop can execute
at most once per job. P4, if ever enabled, inherits the rule: open tasks must
be capability-tagged, or workers run diagnose-only. The suppression list and
block records have a designated consumer: the **shift-manager** — a weekly
LLM pass over code-aggregated worker outcomes (blocks, suppressions, failure
rates, budget burn) that proposes catalogue/job improvements as tasks, never
self-applies, ships disarmed until the floor carries real traffic (Zak,
2026-08-11).

**Trigger-change approval — who-initiated decides, no new machinery.** Zak asks in an
attended session → the agent just makes the change (presence is the approval). An agent
proposing a change unprompted → propose, don't do. jarvis → no path at all.

**Accepted failure mode:** dumont down = no autonomous work fires. Correct by design —
absence is caught by observability (dead-man pushes), and flynn is the designed fallback
hands.

## 6. Rules of engagement

- **RCs bind autonomous agents in code, attended sessions in context** (able D39 — a scoping
  clarification, not an amendment: the RULINGS preamble always said Zak's explicit
  instruction overrides any ruling). At the wrapper: full force, in code. On able:
  pre-loaded judgment defaults, with Zak's direction as the authorization and Gates
  A/B/C as the safety floor.
- **Adjacent discovery survives by its own logic:** what an agent finds mid-task is by
  definition not Zak-driven, so standing rules apply — report, don't fix — not because
  RC-3 leashes Zak's session, but because he never asked for it.
- **able never self-initiates a protected-surface change** (RC-3 preserved — the DMZ
  rule generalized): reads are free; writes require Zak asking explicitly in the
  moment, and approval never carries forward to the next change.
- **The layering** (theGrid D2): **git declares** — one born-clean monorepo,
  `Homelab/theGrid`, holds all lab declarations, and the atomic commit is the product;
  **pipelines validate** — dumont's runner plans, gates, applies; **brain indexes** —
  observed state, history, intent, never authored present-state. Declarations vs code
  is the boundary: theGrid holds declarations; application software stays in its own
  repos.

## 7. What this model retires

- The runtime presence-detection family — ancestry, markers, TTY, the session arm (able D36).
- able's tier-1 autonomous machinery as *able's*: floor-crossing dispatch,
  `able-remediation-runner`, the shift spawner — the shapes survive (deterministic
  floors, deterministic hands, approval-executes) but relocate to dumont/jarvis
  (supersession notes on able D25, D31, D33).
- brain-watch on flynn (able D40) — flynn exits the agent system.
- docker-host-a, by dissolution into dumont and the `rebuild-architecture.md` §16 moves
  (able D41).
- The ChatGPT "Jarvis Agent Access & Operations Model" draft, per the header.

## 8. Implementation status

Implementation status for this chapter lives in brain (project `thegrid`), never here —
see `README.md` §2.3.

