# docs/ — the reading contract

## 0. Terms

Words and compounds used across this directory without being defined where they're used.
Defined once, here, per rule 6 below ("one authority per fact") — every other document
cites this section instead of re-explaining a term. Definitions are descriptive (what a
term means in this lab), not new rulings.

- **crust** — Legacy, hand-built or undeclared infrastructure and state that predates
  theGrid's declared rail (`build-and-deploy.md` §1, §9) — the opposite of "golden" below.
  Nothing about crust is machine-checkable or reproducible from git, which is exactly the
  property this migration retires it for. Crust repos (`homelab`, `homelab-stacks`) and
  crust-era hosts are archived or replaced as their declared equivalents come online, never
  migrated in place.

- **strangler-fig** (migration pattern) — Replacing a legacy system incrementally, one
  function at a time, with each new declared piece taking over one job while the legacy
  system keeps running underneath it — never a big-bang rewrite or cutover window. Named
  for the vine that grows around a host tree and gradually replaces it. Used throughout
  this directory for the crust-to-golden migration (e.g. `rebuild-architecture.md` §16,
  `build-and-deploy.md` §10).

- **golden** — Describes the ratified, git-declared target-state version of something, as
  opposed to its crust equivalent. Compounds in use: **golden monorepo / golden repo** —
  `Homelab/theGrid`, the single repository holding all lab declarations
  (`build-and-deploy.md` §1); **golden rail** — the build-and-deploy pipeline itself, git
  push → terraform → ansible → stacks (`build-and-deploy.md` §2); **golden home** — a
  service or host's permanent target placement, as distinct from a stated interim one
  (e.g. jarvis's golden home is node-4, its interim home is node-3 —
  `rebuild-architecture.md` §6); **Golden lab** — the fully-realized target-state lab this
  directory as a whole describes (see "End of Line" below).

- **End of Line** — The fully-realized target state this directory describes in total; the
  destination every strangler-fig step is aimed at. Synonymous with "the Golden lab."

- **the shift floor / "the floor"** — jarvis's mode of operation: unattended (nobody
  present), triggered rather than self-initiating, stateless, holding zero standing host
  identities — bounded entirely by dumont's closed verb catalogue
  (`agent-access.md` §2–§3).

- **pens and printouts** (theGrid D4) — The rule that every policy fact is authored
  ("penned") in exactly one artifact closest to the thing it governs — a compose file's
  `x-grid` block, a host's own `.tf` file, `data-hosts.tf` — and every aggregate or
  rendered view of that fact is a "printout": machine-generated, never hand-maintained,
  never a second source of truth. Authority: `build-and-deploy.md` §5.

- **Horizon** (document header field) — States the temporal status of a chapter's claims.
  Every chapter in this directory that carries the field is currently stamped
  `Horizon: TARGET` — intent, not present-state (§2.1) — no other value is defined or in
  use in this directory today.

- **theGrid** — Three distinct senses, disambiguated here because the same string names
  all three:
  1. **The git repo** — `Homelab/theGrid`, the golden monorepo (`build-and-deploy.md` §1).
  2. **The brain project** — the lowercase `thegrid` project that tracks cycle tasks,
     sprints, and implementation status for this whole effort (§2.2 below). The earlier
     `grid-knowledge` project merged into it 2026-08-10; `grid-knowledge`'s own decisions
     stay separately citable under their original prefix.
  3. **The decision-series prefix** — "theGrid D5" etc. names a decision ratified under
     the `thegrid` brain project's own D-numbering, distinct from other projects' D-numbers
     cited alongside it (`able D41`, `homelab D24`, `grid-knowledge D1`) — see
     "SOP-/RC-/D- numbering" below.

- **grid-core** — brain project `grid-core`: a separate, currently paused product effort
  (a portable, containerized homelab core) — not part of theGrid despite the similar name,
  and not to be confused with the merged `grid-knowledge` project above. Paused behind
  the SaaS (its own D2) and additionally gated on a scope re-review against able D36–D41
  before resuming. Cited as `grid-core D2` etc.

- **the SaaS** — a commercial product the operator runs, with paying customers. Its
  product and codebase names are genericized in this public copy; its own brain
  project's decisions are cited as `saas D35` etc.

- **rail** — The CI/CD pipeline that turns a reviewed git commit into running
  infrastructure: Gitea Actions on dumont's runner, running terraform (existence) then
  ansible (configuration) against declared state (`build-and-deploy.md` §2). "The legacy
  rail" is the outgoing Semaphore-based pipeline being retired host by host
  (`build-and-deploy.md` §10).

- **M0/M1/M2/M3** (Grid Knowledge milestones) — Work-packages under the Grid Knowledge
  initiative (brain project `grid-knowledge`, scope locked 2026-08-07, later merged into
  `thegrid` — see "theGrid" above). **M0** is the scope lock itself. **M1** is the reality
  reconciler (`GRID.md` I-6): a scheduled, no-LLM pass that syncs brain's host/service rows
  against live Proxmox/docker/HA state. **M2** is the write-nudge — an advisory reminder
  when a session mutated lab state but never wrote brain — bundled with the `current_phase`
  length cap (`GRID.md` I-13). **M3** is the memory store (`knowledge.md` §4): brain's
  schema for memories, importing and parallel-writing local memory files until brain
  recall is proven.

- **SOP-/RC-/D- numbering** — Three separate, non-overlapping identifier families:
  - **RC-n** ("ruling candidate") — a standing judgment in the legacy `Homelab/homelab`
    repo's `docs/RULINGS.md`, Zak's default answer to a recurring question. Cited as `RC-19`.
  - **SOP-n** — a harness-independent how-to procedure in the legacy `Homelab/homelab`
    repo's `docs/SOPS.md`, derived by agents rather than ruled by Zak. Cited as `SOP-6`.
  - **D-n** — a brain decision record, always scoped to one brain project and cited with
    that project's name — `able D41`, `theGrid D5`, `homelab D24`, `grid-knowledge D2`. The
    same number (`D5`) names a different decision in each project, so the project name is
    load-bearing and is never dropped.
  - **Legacy D-numbers** — a handful of older decisions predate per-project numbering and
    are cited by their global record id with no project prefix: they are recognisable by
    being three digits (`D195`, `D196`, `D274`, `D308`, `D318`) where per-project numbers
    are one or two. They MUST NOT be "corrected" to a project-prefixed form: several have
    no owning project at all, and two would collide with an unrelated decision under the
    current scheme. Where such a citation appears, the rule it supports is stated in full
    beside it, so nothing depends on resolving the number.

---

## 1. What this directory is

**Everything in this directory describes the FUTURE.** Nothing here describes the present
lab. If you are an agent and you need current state: query brain, run a live probe. A fact
found only in this directory is an *intention*, and acting on it as state is an error.

**This directory is the contract Zak and every agent hold to for building the lab — the
stated goal and the roadmap to it, with the path laid out not in steps but in structured
rules** (Zak, 2026-08-12). It is not commentary. It is the RULE SET that governs the Golden
lab — the End of Line every strangler-fig step is pointed at. These documents are the
standard all future work and every agent must adhere to. Where a brain decision and this
directory disagree, that is a defect to be reported, not a choice to be made.

**Canon states CONVENTION — not templates, not vocabulary lists, not enumerations** (Zak,
2026-08-12). A convention tells a reader how to decide the next case, including cases
nobody has met yet; a list tells them only about the cases someone already thought of, and
goes stale the moment reality produces a new one. So where a rule could be written either
as an enumeration or as the principle that generates it, canon MUST state the principle.
`build-and-deploy.md` §7.1 is the worked example: the `x-grid` vocabulary is defined by the
rule "a key exists when code reads it," not by a list of permitted keys — which is why the
list needs no maintenance and cannot drift from what the code actually consumes.

## 2. The rules

Seven rules, no exceptions. Cited elsewhere in this directory as "README rule N" or
`README.md §2.N` — both forms name the same numbered item below; treat them as
interchangeable.

1. **The present is never authored; the future is never observed.** Present-state truth is
   generated (brain polls, conformance runs, live probes). This directory holds authored,
   ratified intent — the other half. Any hand-written document claiming to describe the
   present is illegitimate wherever it lives.

2. **Self-initiated work here becomes real ONLY through theGrid's cycle tasks** (brain
   project `thegrid`, cycles = sprints); work the operator asks for is authorized by the
   ask itself and governed in shape by this canon (`agent-access.md` §5's who-initiated
   rule). Finding this directory is not an instruction to start building it.
   No agent self-initiates a target-state move — not helpfully, not opportunistically,
   not "while I'm in there."

3. **Enactment status lives in brain, never here.** A target chunk is real when its build
   task is complete and its decision carries an ENACTED stamp. Until then it does not
   exist, no matter how ratified. Decisions marked `Horizon: TARGET` are intent, not
   description. **Implementation/enactment status MUST NOT appear in this directory in any
   form** (Zak, 2026-08-12) — no status tables, no "as of" sections, no per-item
   ENACTED/NOT BUILT/PARTIAL markers, no measured pass/fail stamps. Canon states the
   contract and the rules; brain tracks whether reality has caught up to them.

4. **A ratification is not finished until it lands HERE** (Zak, 2026-08-12). Any
   conversation that decides how things should or will work in the Golden lab is not
   "a decision" — it is a change to the rules that govern every future build. The
   sequence is: discuss → plan → ratify → **immediately amend or rewrite the affected
   document(s) in this directory**, clearly, in the same working session. A brain
   decision is the *record* of a ruling; this directory is the *instrument* of it. Eight
   decisions accumulated in brain before this rule was written down, and canon drifted
   into describing a lab that no longer existed — that is the failure this rule prevents.
   An agent that ratifies something and stops at the decision record has not finished the
   work.

5. **These documents are PURE — they state current law, never its history** (Zak,
   2026-08-12). When a ruling changes, the affected section is **rewritten** to say the
   new thing cleanly. Superseded text is not preserved inline, not struck through, not
   quoted "for legibility." A reader must never have to work out which paragraph is still
   in force. Change history has two proper homes: **git** (the diff shows exactly what
   changed and when) and **brain decisions** (which record the reasoning and supersession).
   Canon carries neither.

6. **Cross-reference by citation, RFC-style** (Zak, 2026-08-12). No document is read in
   isolation, so ambiguity in one is resolved by pointing at another — never by restating
   it. Conventions:
   - **Sections are numbered and stable.** Cite as `document §N` or `document §N.M` —
     e.g. `secrets.md §5.1`. Renumbering an existing section is a breaking change: grep the
     directory for inbound citations first and update them in the same commit.
   - **One authority per fact.** The document that OWNS a domain states it; every other
     document cites it. Duplicated prose is how two documents come to disagree.
   - **Each document opens with its normative references** — the chapters it depends on.
   - **Normative keywords carry their RFC 2119 force**: MUST / MUST NOT (absolute),
     SHOULD (strong default, deviation must be justified in writing), MAY (genuinely
     optional). Use them deliberately; prose that sounds like a rule but uses none is a
     defect.

7. **Deviation is a safety net, not a door** (Zak, 2026-08-12). Working outside these rules
   MUST be near-nonexistent: if a rule blocks good work, the rule is wrong and the correct
   response is to **amend it** (§2.4's sequence: discuss → ratify → rewrite the affected
   section the same session). Deviation means acting against a rule while leaving it
   standing — reserved for the case where a rule is right in general and wrong in one
   instance. It is never the shortcut for "amendment is more work."

   When it is genuinely needed, all of the following MUST hold:

   - **Zak states it explicitly.** No agent deviates on its own judgement, however sound
     the reasoning looks from inside the task. Silence, momentum, and "this is obviously
     what he'd want" are not authorisation.
   - **The implications are on the table before the decision.** The agent's job is not to
     grant permission — it is to make sure the call is not made uninformed: state plainly
     what the rule protects, what breaks without it, and what this specific exception
     costs. Then get an explicit acknowledgement, not an implied one.
   - **A disinterested second agent reviews it, prompted to REFUTE.** Impartiality comes
     from independence and an adversarial stance, not from model tier: the reviewer MUST
     NOT be the agent that wants the deviation, MUST work from its own context, and MUST
     be instructed to argue against the exception rather than to bless it.
   - **If no agreement is reached, Zak does it by hand.** Agents withdraw; the work is not
     blocked, but it proceeds without assistance. Sovereignty stays with Zak, and the
     friction lands exactly on the path that should be hard.
   - **Every granted exception is recorded in brain** — never here (§2.3). A deviation
     nobody wrote down is precisely how drift begins, which is the disease this whole
     directory exists to cure.
   - **A second request for the same exception is evidence, not a precedent.** Asking twice
     means the rule is wrong: the second request MUST trigger an amendment discussion, not
     a second grant.

## 3. Contents

- `rebuild-architecture.md` — the canonical target layout (hosts, VLANs, VMs, services)
  and the migration plan (§16). Ratified 2026-08-10, homelab D27 / able D41.
- `GRID.md` — the target-state invariants, each with a pasteable machine check
  (grid-knowledge D2). Written 2026-08-11; the invariants are the falsifiable test of
  whether the lab has actually become what this directory describes — whether a given
  check currently passes is tracked in brain, per rule 3, never here.
- `knowledge.md` — how the lab knows things: the Golden Rule's three classes (observed /
  declared / narrative), which store owns which fact, the incident ledger, memory's one
  job, and the journal + Chronicler. Ratified 2026-08-10/11, theGrid D1 / D3 /
  grid-knowledge D2.
- `agent-access.md` — the five-role presence architecture (flynn / able / jarvis / dumont /
  brain), gates, triggers, and rules of engagement. Ratified 2026-08-10, able D36–D41 / theGrid D2.
- `build-and-deploy.md` — the golden-rail pipeline: git push → terraform → ansible →
  stacks, the `[apply]` gate, RC-11 check-mode discipline, D4 pens/printouts, and
  Semaphore's strangler-fig retirement. Ratified 2026-08-11/12, theGrid D2/D4/D5-D7 /
  able D41.
- `secrets.md` — workload identity and secret delivery: Infisical, the pull/push split,
  per-host scoping, identity-declared vs credential-delivered, and why jarvis never holds
  a key. Ratified 2026-08-11/12, theGrid D6–D8 / brain D21 / homelab D24.

### 3.1 Artifacts (not declaring documents)

One file here is **not** one of the chapters above and is **not** bound by §2.1's
future-only rule. It is a config artifact — the same class of thing as a `.tf` file or a
`compose.yml`, which happen to live here rather than in the golden repo:

- `protected-hosts.yml` — protected-host content: identities, gate levels, TTLs. Post-D4
  it is the SPEC of a rendered printout (`build-and-deploy.md` §5); the live data is
  machine-rendered from the `.tf` pens. Because a gate can only match what a caller
  actually types, its identifiers MUST reflect present addressing — an artifact that
  described only the future would gate nothing. Ratified 2026-08-11, task #744.
