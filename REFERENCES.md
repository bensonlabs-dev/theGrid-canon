# REFERENCES — the cited rulings and decisions

Companion to the canon. The chapters cite two artifact families that live outside this
set: **rulings** (`RC-n` — the operator's standing judgments, ratified verbatim, citable
by stable ID) and **brain decisions** (`<project> D-n` — the governance trail's decision
records). By the canon's own rules a decision citation is provenance, never load-bearing
— the rule is always restated beside it — so decisions appear here as a register, not as
full records. The rulings the canon actually cites are excerpted in full, because they
ARE load-bearing and because the rulings system is worth seeing: a human's default
answers to recurring questions, written once, cited forever, overridable by him alone.

Same redaction policy as the rest of the set (see the repo README).

---

## 1. The rulings system, in brief

From the rulings document's own preamble and lifecycle — the design is the point:

> Every ruling here is Zak's standing default, not a law above him. His explicit
> instruction in the moment overrides any ruling, without argument. An agent that sees
> real danger may say so once, in a sentence — then executes. Re-litigating an override
> is itself a violation.

- New rulings enter only by the operator's ratification — agents propose, never author.
  Agent-derived knowledge goes to a separate SOP document instead.
- A ruling that becomes enforceable **graduates**: encode it (hook, permission rule,
  server-side check), then archive the prose. The active set stays small on purpose.
- IDs are stable and citable; gaps are dropped candidates, never reused.
- Judgment-call rulings never graduate — prose is the correct home for judgment, code
  for everything mechanical.

## 2. Cited rulings (verbatim, redactions per the repo README)

**RC-3 — Live surfaces: explicit same-turn ask, per change.**
A change to a live surface happens only when Zak names that specific change in the
current request, and approval never carries forward — not to the next change, not to an
adjacent discovery on the same box. Found something else broken mid-task? Report it,
don't fix it — it may be broken on purpose. A live surface is anything where the mistake
operates ON the security boundary itself rather than behind it (firewall, DMZ, edge
ingress/DNS — anything whose failure weakens the protections every other service stands
behind), plus production SaaS (availability/stability/data) and infra belonging to
someone else. WAN-reachable apps sitting BEHIND the boundary are not live surfaces — a
mistake there is an open upstairs window; a boundary mistake is the front door open
while you're out of the country. Normal permissions apply behind the boundary.

**RC-6 — Recurring failure gets a code control, not better prose.**
Any failure that recurs despite a documented rule gets a code control — the recurrence
itself is proof prose failed. If something can only be prevented by remembering to be
careful, treat it as unprevented. Applies to everything, not just secrets: manifest
drift, missed steps, repeated misconfigurations. Build around this.

**RC-7 — Private/LAN-only by default. Everything.**
Everything is built private/LAN-only by default — repos, services, artifacts, published
pages. Exposure beyond the LAN happens only on Zak's explicit instruction naming the thing
being exposed ("make it public", "give it a DMZ ingress entry"). Before anything flips
public: full secret + personal-info scan first. Never via instance-wide visibility toggles
that affect more than the named thing.

**RC-11 — Ansible: `--check` first, always.**
Every Ansible run against the homelab gets a `--check` dry-run first — especially via
the legacy runner, where API parameters are never assumed to work as expected. When a
playbook can't meaningfully dry-run (later tasks depend on earlier ones executing), the
fallback is a live run limited to a single least-critical host first, then the fleet.

**RC-12 — Destructive ops require a verified backup + recovery plan.**
No destructive operation against lab state (delete, overwrite, retire, wipe, drop)
proceeds without a backup verified and a stated recovery plan. The verification bar is
tiered: for routine targets, the backup must EXIST with a recent timestamp; for
irreplaceable data (RC-19 tier 1), additionally spot-check it's readable (list contents
/ test-extract a file). Full test-restores are a separate periodic discipline, not a
per-operation gate.

**RC-19 — Backup protection follows replaceability, three tiers.**
(1) IRREPLACEABLE (home dirs, photos, prod app data, databases) — snapshots + backup
coverage; the spot-check verification tier for destructive ops. (2)
REBUILDABLE-WITH-EFFORT (service configs, appdata, compose state) — rides along in
VM/dataset backups, never justifies extra backup infrastructure of its own. (3)
RE-DOWNLOADABLE (media libraries) — no backup at all; losing it costs bandwidth, not
history.

**RC-21 — Best practices must buy something real.**
Best practices earn their place by buying something real — and "real" includes education
(the lab is partly for learning) and security for its own sake, within limits. What's
rejected is gold-plating: enterprise patterns adopted because that's how it's done at
scale, costing months for marginal protection this lab doesn't need. The test isn't "is
this best practice?" — it's "what does this buy us: protection proportionate to actual
risk, something learned, or something useful and fun?" None of those → don't propose it.

**RC-27 — Version control is self-serve: existing repo first, new private repo when
nothing fits.**
If an agent judges that something needs version control and manifest tracking, it has
standing permission to put it under git — no per-item ask. Placement order: a folder in
an existing tracked repo where it logically belongs, a new private repo only when
nothing existing makes sense. New repos stay private (going public remains a separate,
explicit operator decision), created under the agent's own identity. Either way, the
content AND its full git history are checked for secrets and personal information before
the new material first goes remote — a secret committed then removed locally still leaks
via history. A scan hit stops the push — scrub first, or escalate if the fix isn't
obvious.

**RC-28 — Nothing is DOWN until it clears the floor; the phone gets signal, not noise.**
Nothing is treated as down — for paging the operator or for autonomous correction —
until it clears a sustain floor: corroborated by an independent second signal and
sustained (currently 5 min); or single-source uncorroborated and sustained longer
(currently 15 min); or flapping — repeated corroborated drops inside a window (currently
3-in-30-min) — because intermittent small noise is its own signal. The class structure
is the ruling; the numeric thresholds are operational tuning, changeable without
re-ratification. Only the root of a causal chain pages (dependency-collapse); a
mute-tagged monitor never pages; one consolidated push per incident, once per episode,
re-armed on recovery. The chat archive keeps the raw firehose; the phone carries only
this curated rail. The same floors gate autonomous action: a blip can summon neither the
operator nor an agent.

## 3. Cited procedure (SOP)

SOPs are the rulings' agent-derived sibling: harness-independent how-to knowledge,
earned by hitting the wall, not ruled by the operator.

**SOP-6 — The firewall's REST API cannot touch the legacy ruleset.**
Architecture limit, not a permissions gap — but it presents as one. (1) A 403 (not 404)
on the filter API while the Automation ruleset is empty means you're aimed at the WRONG
ruleset — the legacy per-interface rules have never been exposed over REST; no privilege
grant unlocks them. (2) Model churn as ALIAS MEMBERSHIP instead: aliases are fully
API-managed even when referenced by legacy/UI-managed rules — static rule skeleton in
the UI, dynamic membership via API. (3) Whole-config XML backup/restore is the only
other programmatic path — reserve it for planned, tested migrations; never as a shortcut
for a small edit (a malformed upload replaces the entire firewall config). (4) Genuine
API-driven rule management means migrating to the Automation ruleset — its own scoped
project, never a same-day bundle.

## 4. Decision register

Titles from the decision records, lightly trimmed for length; project prefix is
load-bearing (the same number names different decisions in different projects). The
canon restates every rule it takes from these, so the register is context, not required
reading.

**able (the attended workbench's project)**
- **D12** — Credential rotation requires the operator's explicit instruction.
- **D25** — Tier-1 architecture v2: floor-crossing dispatches a fix worker that
  diagnoses and fixes directly. *(Superseded in shape by D36-era rulings; cited for
  lineage.)*
- **D31** — Instruction verbs get deterministic hands: the knowledge layer composes the
  command, a runner types it, no LLM ever holds it.
- **D32** — Host records must name ssh aliases that actually exist — anything acting on
  a machine confirms it reached the right one (the wildcard-DNS fall-through hazard).
- **D35** — Nothing automated touches production without the operator in the loop — and
  the audit that found three unleashed paths proving it.
- **D36** — Presence should be ARCHITECTURAL, not detected — the cut: autonomy moves off
  the workbench; the workbench stays attended.
- **D37** — The executor gets a name and a home: golden home on the newest node, interim
  on the biggest; the split is the migration's only urgent step.
- **D38** — Trigger architecture: triggers live outside the shift floor — git defines,
  the control plane fires, spawn gates enforce a P1–P4 ladder with usage-aware budgets.
- **D39** — The attended posture: three gates — secrets hard-block, destructive always
  prompts, protected hosts prompt once per scoped grant; rulings bind autonomous agents
  in code, attended sessions in context.
- **D40** — The sovereign box: no rails, full credentials, outside the agent system —
  the fallback must sit outside the system it rescues.
- **D41** — The control plane VM: bootstrapped as the legacy rail's last act,
  self-adopting, then births the executor; the old admin host dissolves into it.

**theGrid (the golden-lab project)**
- **D1** — The incident ledger lives in the knowledge layer, keyed to the entity graph;
  the ticketing system is scoped permanently to correspondence.
- **D2** — One born-clean golden monorepo holds all lab declarations; crust histories
  never travel; the atomic commit is the product.
- **D3** — Memory exists for one thing: how to work with the operator — everything else
  routes to its proper store; memory gets a graduation lifecycle.
- **D4** — Policy lives in the artifacts it governs; the aggregate is a printout — pens
  are compose `x-grid` blocks, stack paths, and `.tf` maps.
- **D5** — Wrapper v1 verb catalogue ratified: five verbs — service_restart, escalate,
  observe, task_create, incident open/resolve.
- **D6** — Wrapper transport: a network API on the control plane, multi-consumer by
  design, per-consumer tokens.
- **D7** — The control plane holds THREE separately-scoped credentials, never one:
  broad rail identity (ceremony-gated), narrow wrapper runtime identity, small
  self-deploy sudo.
- **D8** — Workload identity is the secret-delivery standard: per-host scoped machine
  identities for hosts that pull, deploy-time push for the rest; the executor never
  holds one.
- **D26** — Invariant severity is three classes — breach / drift / debt — assigned by
  what a failure means; a check's class changes as the lab matures.
- **D27** — I-14: every protection tier (guest / data / state) has a restore verified
  within the last quarter, recorded in brain; an invariant whose check cannot be
  evaluated counts as failing.
- **D29** — Severity class is derived from brain migration state, never hand-stamped —
  the class table states rules ("Debt while the named migration is open; Drift after"),
  not current status.
- **D30** — Evaluability binds every invariant check: a check that cannot be evaluated
  counts as failing, never as passing or exempt — and no check may pass on silence or
  absence.
- **D31** — I-4's container check derives its host set from the terraform-rendered
  inventory (the same derivation precedent as I-2) — canon never enumerates hosts.
- **D33** — I-15: the break-glass re-secret path (flynn recovering a dead dumont) has a
  drill recorded in brain within the last quarter — the restore principle generalized to
  the lab's last resort.
- **D34** — I-16: the escalation path is proven to deliver — a synthetic floor-to-phone
  interrupt arrives on a cadence, its delivery recorded in brain; the dead-man watches
  the trigger host, not the path.
- **D35** — Gate C's tap is a named-device visibility checkpoint, not discretionary
  authorization ("the reason for the tap isn't to block the access. I will likely never
  not tap yes. It's the pause that allows me to SEE which device is being accessed, and
  stops the agent from accessing it when I haven't asked for it"); grant counting
  rejected — frequency measures nothing when the answer is structurally always yes.
- **D38** — The observe verb's http aspect takes its targets from a git-registered list
  — read-side egress made unrepresentable at design time; the rest of the read-side
  finding (an egress firewall, threat-model prose, an ingestion-trust rule for the DMZ
  ingress LXC's internet-writable log text) declined as disproportionate.
- **D39** — able's sudo breadth is ruled where identity classes live — secrets.md §13.1
  pens it, citing §5.1 for reasoning only.

**grid-knowledge (merged into theGrid)**
- **D1** — The knowledge layer becomes the single WRITABLE source of truth — facts
  routed by observability; files keep only rules.
- **D2** — The target state is layered — git declares, pipelines validate, the knowledge
  layer indexes — written as present-tense invariants with machine checks.

**Others**
- **grid-core D2** — A sibling product effort is ON HOLD until the SaaS ships; no
  autonomous lab work before then (the subscription budget belongs to the product).
- **homelab D24** — One plaintext bootstrap root per host is by design, not a gap.
- **homelab D27** — The rebuild architecture v2 is the canonical target state — blast
  radius over trust boundary over resource fit.
- **brain D21** — Central leak-safe secret access via one HTTP endpoint, never a
  per-host CLI credential or an MCP tool (a tool result is model-visible and lands in
  the searchable transcript).
- **saas D35** — The SaaS's migration to the cloud is two-staged: a compose host
  first, the orchestrated version when revenue justifies it.

**Legacy global decisions** (pre-project numbering; three digits, cited with the rule
restated beside them wherever they appear)
- **D195** — Host access baseline: a locked-password NOPASSWD service account for
  automation; the human admin account NEVER gets NOPASSWD.
- **D196** — Monitoring baseline: metrics exporter + container metrics + log shipper +
  uptime monitor + alerts, on every host.
- **D274** — Guardrails are two-layer: the server-side policy engine judges
  preconditions; the local pre-tool hook trips the wire.
- **D308** — A Windows guest is managed in-guest; no fleet baseline applies to it.
- **D318** — Guardrail policy source-of-truth is deploy-time, not runtime: one shared
  hook artifact rendered from the catalogue, drift monitored daily.
