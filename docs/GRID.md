# GRID.md — the end state, as checkable invariants

**Date:** 2026-08-11
**Horizon:** TARGET — ratified by Zak 2026-08-12. The invariants below BIND: they are
the lab's definition of done, and an invariant may change only by superseding ruling
(agents propose, Zak ratifies — grid-knowledge D2 / id 353)
**Home:** `Homelab/theGrid` `docs/` — the golden repo, per theGrid D2 (id 365)
**Task:** brain #707 · **Spec:** grid-knowledge D2 (353) · **Dictation:** brain note 99 (`grid-endstate-spec-2026-08-09`)

This file is the lab's definition of done, written in a form that cannot rot. Every line
is a **present-tense invariant with a machine check**: true or false at any moment, never
"in progress". Three consequences, all load-bearing:

- **Conformance is a number** — the count of invariants whose check passes. It moves; it
  does not require interpretation.
- **The gap IS the backlog** — computed by running the checks, never hand-maintained. A
  FALSE reading is not a failure report; it is the work, enumerated.
- **If you can't write the check, it isn't an invariant, it's a vibe.** Everything below
  carries a pasteable check. Anything that couldn't, got cut or moved to Exceptions.

**Lifecycle** (mirrors RULINGS.md): agents propose invariants; Zak ratifies; ratified
invariants change only by superseding ruling. Checks run through the conformance
machinery — `fleet-conformance` (#709) is check I-3's engine and the pattern for the
rest: scheduled, no-LLM, one deduped journal line — the quiet heartbeat whose presence
is the pass (I-3).
**Exceptions live inside the spec** with reasons and review conditions — omitting them
parks conformance permanently below 100% and the number stops meaning anything.

This directory describes the FUTURE (see `README.md`). Each invariant below states a rule
and a pasteable machine check; whether the check currently passes is tracked in brain,
never stamped here (`README.md` §2.3).

**Normative references:** `rebuild-architecture.md` §10 (I-2's inventory-derivation rule),
§12 (I-6's brain-mirrors-cluster rule) · `agent-access.md` §§1–2 (I-9/I-10's presence
split) · `knowledge.md` §3 (I-11's ledger refusal semantics), §4 (I-12's memory-drift
rule) · `README.md` §0 (terms used throughout).

---

## 1. Severity — what a false check means

A failing check is not self-describing: the invariants differ enormously in what
their failure implies, and treating them alike trains exactly the wrong reflex. Paging on a
column-length violation teaches an operator to ignore pages; staying silent on a leaked
secret loses the one that mattered in a list. Every invariant therefore carries a class,
assigned by **what the failure means**, never by how alarming it feels.

| Class | Meaning | Response |
|---|---|---|
| **Breach** | Something is wrong *now*, with consequences reaching outside the lab or widening with time | Pages Zak; opens an incident in the ledger (`knowledge.md` §3) via `escalate` (`agent-access.md` §3). The clock matters. |
| **Drift** | Reality has diverged from what is declared; nothing is on fire | Files a task. Fixed on the next pass. Standing for a week is acceptable. |
| **Debt** | A rule the lab has not reached yet — an unfinished migration, not a failure | Counts against conformance and nothing else. No task, no alert. |

**A check's class is derived, never hand-stamped** (theGrid D29 / 394, refining D26 / 390).
Class changes as the lab matures — but which class an invariant holds *right now* is
enactment status, and status lives in brain (`README.md` rule 3). Canon therefore states
the **class rule**: for a transitional invariant, the named migration whose open state in
brain holds it at Debt, and the class it takes when that migration closes. The current
class is computed from brain at read time. I-9 ("able runs zero unattended units") is Debt
while the timer migration is open in brain — able is *expected* to fail it — and reads as
Drift from the moment that migration closes, because from then on a unit appearing on able
means something regressed. No reclassification edit exists to forget: changing a class
*rule* is an amendment like any other (§6); the class flipping when its migration closes
is a computation, not an amendment.

| Invariant | Class rule |
|---|---|
| I-1 guests declared in terraform | Debt while the terraform conversion is open in brain; Drift after |
| I-2 inventory rendered, never authored | Drift — a hand-edit is a regression against the rendered file |
| I-3 config layer conforms (`--check` changed=0) | Drift — divergence between manifest and box, by definition |
| I-4 containers belong to declared stacks | Debt while the stack migration is open in brain; Drift after |
| I-5 network policy declared, not hand-applied | Debt while the OPNsense ruleset migration is open in brain; Drift after |
| I-6 brain mirrors the cluster | Drift — disagreement is stale data, not danger |
| I-7 every guest in the backup job | **Drift, highest stakes** — an unprotected guest accrues unrecoverable exposure daily; the drift that gets fixed first |
| I-8 no secret in a golden history | **Breach** — consequences leave the lab; a credential is exposed and the history cannot be cleaned |
| I-9 able runs zero unattended units | Debt while the timer migration is open in brain; Drift after |
| I-10 unattended work fires from the floor | Debt while the floor build-out is open in brain; Drift after |
| I-11 every fix writes a ledger row | Drift — the record thins; nothing breaks |
| I-12 memory stores agree | Drift — divergence between two views of the same facts |
| I-13 phase fields capped | Drift — a schema constraint; consequence is cosmetic |
| I-14 restore verified per tier this quarter | Drift — a stale verification is not an outage, but it is the drift discovered at the worst possible moment |
| I-15 re-secret drill recorded this quarter | Debt while the Infisical-to-dumont migration is open in brain; Drift after |
| I-16 escalation path proven to deliver | Debt while the floor build-out is open in brain; Drift after |

**A check that cannot be evaluated counts as failing — never as passing, never as
exempt** (theGrid D30 / 395, generalizing D27 / 391). The clause binds every invariant,
not just I-14, where it was first stated. No check may pass on silence or absence: a
check that greens on its own outage fails silently in the permissive direction — the
property able D36 rejected presence-detection mechanisms for (`agent-access.md` §1).
Wherever a check's naive reading would be satisfied vacuously — an empty enumeration, a
quiet journal, an unreachable host contributing nothing — the check demands positive
evidence, so failure-to-evaluate stays distinguishable from pass.

That exactly one invariant is breach-class is the point rather than an oversight: an
emergency that fires constantly is not an emergency. If a second check ever justifies the
class, it earns it by the definition above, not by seeming important.

---

## 2. The invariants

### Layer 1 — Git declares

**I-1 — Every Proxmox guest exists because a terraform file declares it.**
The only things that exist do so because a file declared it so somewhere else (note 99).
The golden set lives in `Homelab/theGrid` `terraform/` (theGrid D2 / 365); the legacy
homelab state (docker-host-a) counts as declared only for the strangler window.

```
# declared set (golden repo)
git clone --quiet git@git.example.lab:Homelab/theGrid.git /tmp/grid-check && \
  grep -rhoE 'vm_id\s*=\s*[0-9]+' /tmp/grid-check/terraform | grep -oE '[0-9]+' | sort -n
# real set (single cluster — any node answers for all; templates 9xxx out of scope)
ssh node-1 "sudo pvesh get /cluster/resources --type vm --output-format json" \
  | jq -r '.[] | select(.template != 1) | .vmid' | sort -n | grep . \
  || echo "FAIL: real set empty or unreadable"
# PASS: real ⊆ declared ∪ ratified exceptions, over a NON-EMPTY real set.
# A failed pvesh or an empty enumeration is a FAIL (§1) — the empty set satisfies
# every subset condition vacuously, which is exactly the pass this check must not grant.
```

Exceptions (scoped): HAOS, TrueNAS, the gaming VM, the SaaS prod + dev pair —
see the Exceptions table. Conversion from any hand-built or legacy-declared guest to a
theGrid-declared one arrives strangler-fig via theGrid cycles, never big-bang.

**I-2 — The Ansible inventory is rendered from terraform, never authored.**
`rebuild-architecture.md` §10: "inventories are derived, never authored." Terraform renders `hosts.yml`
itself via `local_file` + `templatefile()` over the guest resources (#797 — ratified
PERMANENT file-shape, never graduating to dynamic inventory), so plan shows inventory
diffs and apply self-heals hand-edits.

```
# theGrid's rendered inventory — terraform/inventory.tf's local_file, on dumont.
# The path is itself derived (terraform -chdir=terraform output -raw ansible_inventory_path);
# the header, not the path, is the invariant.
head -3 /var/lib/thegrid/rendered/hosts.yml
# PASS: the file opens with the terraform-generated header ("GENERATED BY TERRAFORM — DO NOT EDIT")
```

Interim, until the strangler-fig conversion finishes: the crust hand-authored inventory
still covers unconverted hosts. It FAILS this check by design, and it stops existing
rather than starts passing.

**I-3 — The config layer conforms: fleet-wide `--check` reports changed=0.**
Every box's identity manifest, run in check mode nightly, changes nothing — declaration
and reality agree (#709; RC-11 made check-first the rule, this makes it the report).
Every run emits exactly one deduped summary line — the pass is the quiet heartbeat,
never silence (§1): a journal empty for 26h means the run did not happen, and a run that
never happened is not a green run.

```
journalctl --user -u fleet-conformance --since -26h --no-pager \
  | grep 'fleet-conformance:'      # the heartbeat, e.g. "fleet-conformance: 14 hosts, changed=0"
fleet-conformance --print-only     # on-demand run
# PASS: a heartbeat line within 26h AND changed=0 for every fleet member.
# No heartbeat in the window is a FAIL, whatever the reason the run went missing.
```

**I-4 — Every running container belongs to a compose stack declared in theGrid.**
One folder per stack in the monorepo (`build-and-deploy.md` §1, §7, theGrid D2 / 365); `docker compose up`
against git is the whole deployment story. `homelab-stacks` feeds content in as services
convert, then freezes with the crust era. The host set is the `docker-hosts` group of the
terraform-rendered inventory (the I-2 artifact) — derived, never enumerated in canon
(theGrid D31 / 396; canon states the principle, not the enumeration, per `README.md`
§1, and the derivation precedent is I-2). A new container host is covered the moment
terraform declares it, and no hostname is written here to outlive its retirement
(`agent-access.md` §7).

```
# host set: the docker-hosts group of the rendered inventory — path derived, never re-typed
INV=$(terraform -chdir=terraform output -raw ansible_inventory_path)
HOSTS=$(ansible-inventory -i "$INV" --list | jq -r '."docker-hosts".hosts[]?')
[ -n "$HOSTS" ] || echo "FAIL: docker-hosts group empty or inventory unreadable"
for h in $HOSTS; do
  { ssh $h 'docker ps --format "{{.Label \"com.docker.compose.project\"}}"' \
      || echo "FAIL: $h unreachable"; } | sort -u
done
# PASS: no empty line (every container is compose-managed) AND every project name
#       matches a stacks/<name>/docker-compose.yml in theGrid AND every host answered,
#       over a NON-EMPTY derived host set (§1 — an empty group passes nothing vacuously).
# An unreachable host is a FAIL (§1), never an empty contribution — a host that cannot
# be enumerated is a host whose containers this check knows nothing about.
```

**I-5 — Network policy is declared, not hand-applied.**
OPNsense rules, aliases, and DNS overrides exist because a file in git says so, applied
through the rail with Zak in the loop (RC-3 — OPNsense remains a live surface).

```
# (future rail — #798's cycle ratifies the provider pair)
cd theGrid/network && terraform plan -detailed-exitcode   # PASS: exit 0 (zero diff)
```

Exception (scoped, load-bearing): **the legacy per-interface ruleset has never been
exposed over REST — no privilege grant unlocks it, because this is an architecture limit
in OPNsense itself, not a permissions gap (SOP-6): the REST API was simply never built
out for the legacy per-interface rules, only for aliases (`/api/firewall/alias/*`) and
the newer Automation ruleset. Alias membership is the only declarable surface today.**
Review when the Automation-ruleset migration — its own scoped cycle per #798 — completes.

### Layer 2 — Brain indexes (observed, never asserted)

**I-6 — Brain mirrors the cluster: every guest has a row, every row matches reality.**
Rows are written by the rail at creation (`register.sh` in theGrid; `brain_register.yml`
tasklist, #708 — the rail builds reality and tells brain in the same run) and held true
by the M1 reconciler (#785): a no-LLM pass that patches drift and flags what it will
never auto-fix.

```
brain-reconcile --dry-run
# PASS: no output — zero drift PATCHes, zero FLAG lines (unregistered / missing / odd-state)
```

**I-7 — Every guest is a member of the enabled PBS backup job.**
Backups hold execution weight for agents (note 99; RC-12 gates destructive ops on them;
RC-19 tiers backup protection into three classes by replaceability — (1) IRREPLACEABLE
(home dirs, photos, prod app data, databases) gets snapshots + PBS coverage, the
spot-check tier for destructive ops; (2) REBUILDABLE-WITH-EFFORT (service configs,
appdata, compose state) rides along in VM/dataset backups and never justifies dedicated
backup infrastructure of its own; (3) RE-DOWNLOADABLE (media libraries) gets no backup at
all — losing it costs bandwidth, not history) — which only means something if membership
is total or the exclusion is ratified.

```
ssh node-1 "sudo pvesh get /cluster/backup --output-format json" \
  | jq -r '.[] | select(.enabled==1) | .vmid' | tr ',' '\n' | sort -n > /tmp/backed
ssh node-1 "sudo pvesh get /cluster/resources --type vm --output-format json" \
  | jq -r '.[] | select(.template != 1) | .vmid' | sort -n | comm -23 - /tmp/backed
# PASS: empty — every non-template guest appears in the enabled job's vmid list
```

Candidate exceptions require Zak's ruling before this invariant may exclude them by
name — **this file records ratified exceptions, it does not propose them into
existence.** jarvis's statelessness (able D37) and the gaming VM's replaceable-by-reinstall
posture (RC-19 tiering) are the arguments on offer, not a ratified carve-out.

**I-8 — Golden-repo histories are born clean and stay clean: no secret ever enters one.**
Content migrates as scanned current-tree copies; **history never travels** (theGrid D2 /
365, #799 — legacy histories carry the LOCAL_ADMIN_PASSWORD residue decision, scoped to
private-LAN Gitea, and are never mirrored). Enforcement is code, not vigilance: the
manifest-managed global pre-push hook (gitleaks + brain fingerprint cross-check) scans
the full history of new material before it first goes remote — a secret committed then
removed locally still leaks via history — and a scan hit blocks the push outright; the
fix is to scrub the content, or escalate if the cause isn't obvious, never to override
the scan (RC-27).

```
git config --global core.hooksPath        # expect ~/.config/git/hooks
git clone --quiet git@git.example.lab:Homelab/theGrid.git /tmp/grid-scan && \
  gitleaks git --config ~/.config/git/hooks/gitleaks.toml --no-banner /tmp/grid-scan
# PASS: hook path set AND "no leaks found" over the FULL history of every golden repo
```

### Layer 3 — Pipelines execute (the presence split, able D36–D41)

**I-9 — able runs zero unattended units.**
able is the attended workbench; presence is true by construction, not by flag-checking.
No timers, no dispatcher, no shift spawner. This is theGrid Cycle 2.7's closing gate,
verbatim (#743).

```
systemctl --user list-timers --all --no-pager | tail -n +2 | grep -c .        # PASS: 0
systemctl --user list-unit-files 'able-*' --state=enabled --no-pager          # PASS: none
```

**I-10 — Unattended work fires from the shift floor: dumont triggers, jarvis executes.**
The D38 wrapper model: jarvis holds zero host identities — its one credential is its
wrapper token; dumont holds the reach and the schedule (able D41). Complement of I-9: the
work doesn't vanish from able, it moves.

```
# alias 'dumont' must first exist in ~/.ssh/config — able D32: never ssh an undefined name
# (split-horizon lands it on docker-host-a)
# declared set: the git-declared job catalogue (agent-access.md §5 — standing schedules
# live in control-plane/jobs/ in theGrid); live set: dumont's own timers
git clone --quiet git@git.example.lab:Homelab/theGrid.git /tmp/grid-jobs && \
  ls /tmp/grid-jobs/control-plane/jobs/
ssh dumont "systemctl list-timers --no-pager"
ssh dumont "systemctl is-active thegrid-wrapper"
# PASS: every job declared in control-plane/jobs/ has a matching live timer on dumont,
#       AND the wrapper unit is active
```

### Layer 4 — The record cannot rot

**I-11 — Every fix writes a ledger row: incident closure happens only through the verbs.**
`resolve_incident` refuses without cause + resolution; the zammad resolve scripts
require `--cause` and write the row in the same invocation; dispatch opens the incident
before spawning the worker (theGrid D1 / 364). A prose-only close is structurally
impossible, not discouraged. The invariant governs the write path going forward, not
history predating the ledger's existence.

```
# resolved incidents with no attempt row = closes that bypassed the verbs
ssh brain "sudo -u postgres psql -d brain -tAc \"select count(*) from incidents i
  where i.state='resolved' and not exists
  (select 1 from incident_attempts a where a.incident_id=i.id)\""          # PASS: 0
# secondary cross-audit — MANUAL, not part of the machine check: compare lab-group
# Zammad tickets closed after 2026-08-11 against incident rows carrying their
# ticket_ref; a closed lab ticket with no incident row is a prose close.
ssh brain "sudo -u postgres psql -d brain -tAc \
  \"select count(*) from incidents where ticket_ref is not null\""
```

**I-12 — Brain's memory store and the local parallel-write files agree.**
M3 (#787): memories live in brain; local dirs parallel-write until brain recall is
proven, then retire. Zero drift is the retirement evidence.

```
brain-memory-drift
# PASS: LOCAL-ONLY 0 / BRAIN-ONLY 0 / DESC-DRIFT 0
```

**I-13 — Phase fields are structurally capped at 160 characters.**
A `current_phase` that can hold an essay becomes a second summary that rots (M2, #786).
The DB refuses; no discipline required.

```
ssh brain "sudo -u postgres psql -d brain -tAc \"select pg_get_constraintdef(oid)
  from pg_constraint where conname='projects_current_phase_cap'\""
# PASS: CHECK ((char_length(current_phase) <= 160))
```

**I-14 — Every protection tier has a restore verified within the last quarter.**
A backup that has never been restored is a hypothesis. I-7 checks that a guest is *in* the
job; it cannot tell whether what the job produced can come back — and the two fail
independently (a job that runs green nightly and produces unrestorable output is the
textbook case). Three tiers, because they fail in different ways and a success in one proves
nothing about the others:

- **guest** — a whole VM restored from the backup server to a scratch VMID, booted, and
  destroyed.
- **data** — a file or dataset recovered from the NAS's own protection.
- **state** — the knowledge layer's database restored to a scratch instance and queried.
  Its loss is unrecoverable in a way the others are not: it *is* the record of what the lab
  is, so a restore that produces a database which starts but answers wrongly is a failure.

Verification is recorded in brain when performed, so the check reads a fact rather than a
memory. Quarterly is the cadence: frequent enough to catch a silently broken job before a
year of backups is worthless, rare enough that it actually gets done.

```
# PASS: every tier's most recent successful restore is < 90 days old.
# Restores are recorded in brain; this reads the record, it does not perform one.
TOKEN=$(brain-secret BRAIN_API_TOKEN); curl -s -H "Authorization: Bearer $TOKEN" \
  "http://brain.example.lab:8800/restores/latest" | jq -r '.[] | "\(.tier) \(.verified_at)"'
```

**Class: drift** (§1) — a stale verification is not an outage, but it is the drift whose
consequence is discovered at the worst possible moment. An absent restore-record endpoint
means the check cannot be evaluated, and an unevaluable check fails — §1's evaluability
clause (theGrid D30 / 395) applied here, where it was first ruled (theGrid D27 / 391).
Whether the recording machinery currently exists is a fact for brain, never for this
file (§3).

**I-15 — The break-glass re-secret path has a drill recorded in brain within the last
quarter.**
flynn is the re-secret path for a dead dumont (able D41; `agent-access.md` §2), and dumont
holds the crown jewels once Infisical moves — fleet-wide keys, eventually Infisical
itself. A recovery path never walked is the same hypothesis as a backup never restored:
this is I-14's rule applied to the lab's last resort, on I-14's cadence and recording
convention (theGrid D33 / 398). The drill — flynn re-secreting dumont, end to end — is
recorded in brain when performed; a drill that failed is recorded too and does not
satisfy the invariant: the path stays due until a drill actually comes back. The check
never performs the drill it checks for — a re-secret is a sovereign, attended act on
flynn, and stays one.

```
# PASS: the most recent successful flynn→dumont re-secret drill is < 90 days old.
# Drills are recorded in brain (I-14's recording convention); this reads the record.
TOKEN=$(brain-secret BRAIN_API_TOKEN); curl -s -H "Authorization: Bearer $TOKEN" \
  "http://brain.example.lab:8800/drills/latest" \
  | jq -r '.[] | select(.kind=="re-secret") | "\(.outcome) \(.performed_at)"'
# An absent or unreadable drill record is a FAIL (§1) — never a pass, never an exemption.
```

**I-16 — The escalation path is proven to deliver.**
`escalate` is deliberately the *only* path from floor work to a human interrupt
(`agent-access.md` §3), which makes its silent failure the worst silence in the lab: a
broken path looks exactly like a quiet night, and the existing dead-man watches the
trigger host, not the path. A synthetic escalation therefore exercises the whole path —
floor → escalate → HA → phone — on a cadence, and its delivery is recorded in brain; the
check reads that record (theGrid D34 / 399). The cadence is a policy fact in the pen
(`build-and-deploy.md` §5), never a number here.

```
# PASS: the most recent synthetic escalation is DELIVERED, within the penned cadence.
TOKEN=$(brain-secret BRAIN_API_TOKEN); curl -s -H "Authorization: Bearer $TOKEN" \
  "http://brain.example.lab:8800/escalations/synthetic/latest" \
  | jq -r '"\(.outcome) \(.delivered_at)"'
# No record within the window, an outcome that is not DELIVERED, or an unreadable
# record: each is a FAIL (§1) — a path that cannot prove delivery has not delivered.
```

---

## 3. Where conformance status lives

Which invariants currently pass, and the count/tally of that, is tracked in brain
(project `thegrid`) and the `fleet-conformance` job output — never here. See
`README.md` §2.3.

---

## 4. Exceptions — standing, ratified, reviewable

An exception is not a failure; it is a boundary with a reason and a review condition.
Anything listed here is excluded from its invariant's PASS set *by name*.

| Exception | Scope | Reason | Review when |
|---|---|---|---|
| OPNsense legacy per-interface ruleset | I-5 | Never exposed over REST; no privilege grant unlocks it (SOP-6). Aliases are the only declarable surface | The Automation-ruleset migration completes (#798's ratified cycle) |
| HAOS | I-1, I-3 | Supervisor-managed OS; no arbitrary users, config is UI/`.storage` managed. Documented-manual SSH-key exception, re-applied by hand on rebuild | HA ever exposes declarative config worth adopting; re-check at Cycle 7.7 (HA → node-3) |
| TrueNAS | I-1, I-3 | Appliance — users/datasets/shares via WebUI/midclt, not useradd/apt (D195 carve-out) | An API-wrapped declaration path is built and judged worth its upkeep (RC-21) |
| the gaming VM (Windows) | I-1, I-3 | Windows guest — no Debian-style baseline applies at all; managed in-guest (D308) | Never, short of the guest's retirement |
| Omada controller | I-5 | Switch/AP config lives in the controller, not files | Cycle 8.2 moves it to VLAN 50; declaration is out of scope beyond that |
| the SaaS prod + dev pair | I-3, I-4 | **NEVER automated** — live paying-customer prod and its parity mirror (standing rule) | Never, while the business runs |

Candidate exceptions awaiting Zak's ruling (surfaced by I-7's check, proposed above,
**not yet ratified**): jarvis and the gaming VM PBS membership.

---

## 5. Out of scope — deliberately, or they poison the number

Per grid-knowledge D2 (353):

- **Stateful data** — Postgres contents, media libraries, uploads, photos. Data never
  declares; this is the boundary where backups take over, and **RC-19 owns it** (tiered
  by replaceability). An invariant about data would double-count I-7.
- **Cosmetic consistency** — slug conventions, naming, casing. Real, occasionally
  annoying, and worth zero conformance weight.

---

## 6. The filing rules (theGrid D1 / 364 — the one prose layer, carried here by #707)

Where a fact goes is not a judgment call:

| It is… | It goes to… |
|---|---|
| Something **wrong** | an **incident** (the verbs, I-11 — never prose) |
| Something that **should be done** | a **task** — an incident may spawn one, **never the reverse** |
| **Why we chose** | a **decision** |
| **Talking to a human** | **Zammad**, with `ticket_ref` stamped on the incident |
| The day's story | the **journal** — it narrates, it never substitutes |

---

## 7. Amendment protocol

- Propose: any agent, as a draft edit to this file plus a one-line rationale.
- Ratify: Zak, recorded as a brain decision the way RULINGS.md entries are.
- A ratified invariant's check is the invariant. Sharpening a check is an amendment;
  weakening one to make it pass is the disease this file exists to cure.
- Whether a ratified invariant's check currently passes is tracked in brain, never
  hand-stamped into this file (§2).
