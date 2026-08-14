# Build & Deploy — the golden-rail pipeline

**Horizon: TARGET.** Grounded in theGrid D2 (id 365), D4 (id 367), D5/D6/D7 (id 368/370/371),
and able D41 (id 363), ratified 2026-08-10/11/12. Implementation status for any specific
piece (which VMs exist, which playbooks have run for real, which secrets are minted)
lives in brain, never here — see `README.md` §2.3. This document describes the mechanism,
not a claim that every example cited below has already executed against production.

**What grounds this document:** the decisions above, plus the working pipeline in
`Homelab/theGrid` — `.gitea/workflows/terraform.yml`, `.gitea/workflows/ansible.yml`,
`ansible/inventory-from-state.sh`, `ansible/playbooks/*.yml`, `tools/render-policy.sh`,
`stacks/README.md`. That code is cited throughout as the reference implementation of the
rulings it embodies, not as a separate source of authority. Where a convention appears
only in code comments and not in a numbered decision, this document says so rather than
inventing a citation.

**Normative references:** `agent-access.md` covers *who* dumont/jarvis/able are and their
credential/gate model. This document covers *how a change gets from a git commit to a
running host* — the pipeline agent-access.md's dumont role executes. `rebuild-architecture.md`
§6/§16 covers *where* things live and the migration order. `secrets.md` §7 (dumont's
credential mechanics, cited in §2 below) and §6 (client-secret delivery flavors, cited
in §5). `README.md` §0 (terms used throughout, incl. "pens and printouts" cited in §5).

---

## 1. The repo model

**`Homelab/theGrid` is the golden monorepo** (theGrid D2): one repository inside the
existing Homelab org holds all lab *declarations*. Not a new org, not per-concern
repos — "one commit births a service" (terraform resource + inventory presence +
playbook entry + compose stack, together) is the design goal, and splitting those
across repos reintroduces the exact version-skew disease theGrid exists to kill.

**The atomic commit is the product.** A PR is legible on its own: it carries every
artifact a change touches, in one diff, reviewed and merged as one unit.

**Directory contract:**

| Path | Holds |
|---|---|
| `terraform/` | guest/infra definitions (bpg/proxmox provider, pure-API) |
| `ansible/` | baseline + config playbooks, the inventory generator |
| `stacks/<host>/<service>/` | one folder per compose stack (§7) |
| `docs/` | rail + repo documentation |
| `wrapper/` | the D5 verb wrapper's source |
| `tools/` | the D4 render pipeline |

**Boundary rule: declarations vs. code, never terraform vs. ansible.** Application
*software* — brain, the SaaS, agents' own work-product — stays in its own repo.
**Carve-out (Zak ruling 2026-08-11):** `wrapper/`
and `tools/` live inside theGrid anyway, because they are the rail's own machinery —
they deploy with the declarations they enforce and version atomically with the policy
they read (`tools/render-policy.sh` reading `stacks/*/*/compose.yml` `x-grid` blocks
is meaningless shipped from a different repo than those blocks). External applications
that merely get *deployed* by the rail (Portainer, a future stack) do not get pulled
in by this carve-out — only code whose sole job is making theGrid's own declarations
executable does.

**Born-clean.** Content migrates out of the legacy `Homelab/homelab` repo as
current-tree copies, scanned for secrets at import — **history never travels**. The
standing acceptance of `LOCAL_ADMIN_PASSWORD` residue in legacy git history was scoped
to private-LAN Gitea; carrying that history into a repo with a GitHub push-mirror
would silently change that risk calculus. Crust repos (`homelab`, `homelab-stacks`)
are never mirrored, and freeze as the crust-era archive once the strangler-fig
migration that feeds them into theGrid completes.

**Adoption vs. birth, a distinction that shows up in the terraform step (§2):** a guest
that already existed before the rail (dumont itself, able) is *imported* into state
once; a guest born after the rail exists (jarvis) is *created* by an ordinary apply and
never appears in the import step. `terraform.yml`'s import step is explicitly a
one-time-per-adoption affair, not a standing mechanism for creating guests outside git.

### 1.1 Public by construction (theGrid D28)

**Declarations are publishable by construction; the private layer is minimal and named**
(ratified by Zak, 2026-08-13). The split follows the line D4 already draws. Artifacts
that carry *policy and mechanism* — playbooks, workflows, stack definitions, the
wrapper, the tools — MUST be written so publication would require no scrubbing: no
address, identity, or secret may appear in them, which the secrets discipline
(`secrets.md` §9–§10) already requires of them anyway. Artifacts that carry *addresses
and identities* — the data-host pens, guest network identities, the rendered inventory,
terraform state — are private by nature: a gate can only match what a caller actually
types, so this layer can never be abstracted, and it is the repo's ONLY private layer.

This binds **at rebirth**, like names and numbers (`rebuild-architecture.md` §7.4):
crust is never retrofitted for publishability — a scrubbed mirror of live
implementation is a second hand-maintained copy that drifts (§5's disease) — but every
service reborn through the rail is born publishable, so the migration is the
publication program at no extra cost.

**Publication is staged, never direct.** The publishable set accumulates first in a
**private** publication repo — the same born-clean pattern as theGrid itself: fresh
history, current-tree copies. It MAY go public only when both hold: the rail has reborn
enough of the lab that the artifact is representative rather than aspirational — the
threshold is named in the publication decision, not here — and the assembled repo has
passed a dedicated whole-repo leak review at publication time.
Publishability-by-construction reduces that review; it never replaces it. Going public
remains a separate, explicit Zak decision (RC-7 — new repos are private, going public
is its own ruling).

The conformance record (`GRID.md` §3) MAY be published — check results are numbers and
leak no coordinates, and a conformance number moving over months is proof-of-reality no
published code provides.

---

## 2. The rail, end to end

```
git push (main, path-filtered)
  → Gitea Actions workflow
    → dumont's own runner (act_runner, host mode — no Docker, no node on the
      runner itself, which is why checkout is a shell git fetch, not actions/checkout)
      → terraform: init → import-if-absent (adoption only) → plan (ALWAYS)
        → apply ([apply]-gated) → brain write-back → render D4 printouts
      → ansible: preflight → terraform init (read-only, for `terraform show -json`)
        → generate inventory (printout, §6) → TOFU known_hosts
        → per-playbook `--check` (ALWAYS, where meaningful) → per-playbook
          real run ([apply]-gated)
```

Two separate workflows, triggered independently by path filters
(`terraform/**` vs `ansible/**`), both running on the same `dumont`-labeled runner.
A commit touching only `stacks/**` does not (yet) have its own triggering workflow in
the reference implementation — stack deploys currently ride inside a
service-specific ansible playbook (e.g. `portainer_deploy.yml`) invoked by the
`ansible/**` path filter picking up that playbook's own changes, or by a change to
the workflow file itself. This is a real gap, not a ratified design; see Open
Questions.

**Identities, deliberately plural (theGrid D7, id 371 — "dumont holds THREE separately-scoped
credentials, never one"):**

- **Proxmox API token** — a Gitea Actions repo secret (`PROXMOX_PRXMX_API_TOKEN`),
  injected as `TF_VAR_prxmx_api_token`. Lives only on dumont/Gitea (able D41: "dumont holds
  the crown jewels"). This is terraform's identity, scoped to the Proxmox API only.
- **The rail's ansible controller identity** — a dedicated ed25519 keypair generated
  *on* dumont as the `act_runner` job user (`~act_runner/.ssh/id_ed25519`), authorized
  against target hosts' `ansible` account. **Host-resident, not a repo secret** — there
  is nothing to inject; plain `ssh`/`ansible-playbook` picks it up from its default
  location because the job runs in host mode as `act_runner`. This identity is broad
  (ansible's `become` needs arbitrary shell) and is made safe by *ceremony* — git +
  review + the `[apply]` marker (§3) — not by narrowness. theGrid D7 item 1.
- **The wrapper's own runtime identity** — narrower, defense-in-depth behind the D6
  verb gates, distinct from the ansible controller identity above (theGrid D7 item 2; wrapper
  build detail lives in `agent-access.md`, not here).
- **A small rail self-deploy sudo** — for dumont converging its own host (installing
  its own docker engine, its own wrapper copy) via the same broad ansible identity,
  made safe the same way (theGrid D7 item 3 explicitly denies trying to scope this one down
  further: ansible's `become` needs arbitrary shell, which a scoped-command rule can't
  accommodate).
- **Brain write-back** — a separate `BRAIN_API_TOKEN` secret, used only by
  `terraform/register.sh` to upsert host rows after a successful apply (brain task
  #708: "the rail builds reality AND tells brain").

Host keys are **not** disabled (`ANSIBLE_HOST_KEY_CHECKING=False` is refused by
policy); `ansible.yml` trust-on-first-use-pins any state-derived host's key into
`act_runner`'s `known_hosts`, append-only, never overwriting an existing pinned entry.

---

## 3. The `[apply]` gate

Every push touching `terraform/**` or `ansible/**` **always plans** (terraform) and
**always dry-runs** (`ansible-playbook --check`, where the playbook can meaningfully
model it — see §4). A real `terraform apply` or a real `ansible-playbook` run
additionally requires the head commit message to **start with** `[apply]`.

**The gate is `startsWith`, not `contains()`.** The `[apply]` marker MUST be the leading
token of the head commit message. A commit body that merely *mentions* `[apply]`
(documenting the gate, referencing a past apply) MUST NOT itself trigger a real apply —
`contains()` semantics would apply off marker text appearing anywhere in the message,
which is the wrong mechanism regardless of whether a given occurrence happens to be
outcome-safe. `startsWith` on `github.event.head_commit.message` is the rule, applied
identically in both `terraform.yml` and `ansible.yml`.

**Known limit, documented rather than silently accepted:** Gitea Actions' path filters
mean an *empty* commit never triggers the workflow at all, regardless of its message —
so `[apply]` can't be pushed as a bare empty commit to retroactively execute a prior
plan. The marker has to ride on a commit that itself touches `terraform/**` /
`ansible/**` (or the workflow file), or the pusher touches a stamp file for that
purpose. Plan is always re-run inside the apply job's own workspace before applying,
so what actually applies is always the plan of current `HEAD` — never a stale
artifact carried from an earlier run.

---

## 4. RC-11 discipline, and its documented exceptions

**RC-11 (homelab RULINGS.md): every Ansible run gets a `--check` dry-run first.** When
a playbook can't meaningfully dry-run because later tasks depend on earlier ones
having actually executed, RULINGS.md's own stated fallback is a live run limited to a
single least-critical host first, then the fleet. The golden rail's playbooks are
mostly single-host by construction (each targets exactly one control-plane box), so
that fallback doesn't map cleanly onto them — the reference implementation instead
converged on a narrower, code-level pattern not spelled out verbatim in RC-11's text.
This is worth codifying explicitly (see Open Questions), because it is now the house
convention in practice:

**The rule the rail actually follows: guard the *dependent tasks*, not the whole
playbook.** A play that builds its own prerequisite mid-run (creates a user, then
`chown`s to it; adds an apt repo, then installs from it; creates a directory, then
`chdir`s into it) cannot be modeled by check mode for those specific tasks — check
mode never actually performs the earlier mutating step, so the dependent task fails
every time, in every run, forever. That is a structural limitation of check mode, not
a bug to route around by skipping the whole play.

**Two documented classes of exception, both required to explain themselves in the
workflow/playbook comments, never silently:**

1. **Narrow guard (`when: not ansible_check_mode`) on the specific dependent tasks —
   the default, and the preferred fix.** Real examples:
   - `dumont_docker.yml`: adding Docker's apt repo and installing from it in
     the same play. Everything before the repo add (prereqs, keyring, repo line) still
     gets genuine check-mode validation; only the four tasks that need the repo to be
     *really* present skip, each commented individually.
   - `portainer_deploy.yml`: syncing the stack directory and then `docker
     compose up -d` with `chdir` into it. The sync, the docker-presence probe, and the
     directory creation all validate dry; only the final `compose up` step — which
     needs the directory to physically exist — carries the guard.
   - `dumont_infisical.yml`: hits the pattern *twice*, at different granularity — a
     `dumont_docker.yml`-style apt-repo class, and a second class (creating the
     `infisical-agent` user/group, then resolving ownership to it) that guards a wider
     slice of tasks (config dir, secret-ownership alignment, the config template, the
     systemd arm/disarm/restart state) while still leaving prereqs, the apt repo
     itself, user/group creation, and the systemd unit template genuinely checkable.
2. **Whole-playbook exemption — reserved for a play that is entirely create-then-use,
   and only ever paired with compensating safety properties spelled out in the same
   comment block.** The one real example is `wrapper_deploy.yml`: it
   creates the `grid-wrapper` user and immediately depends on that user existing
   (`chown` to it) for nearly every subsequent task, so a narrow guard would swallow
   almost the entire play — at that point a `--check` step buys nothing and the
   workflow drops it entirely rather than pretend. What makes running it unchecked
   acceptable is documented explicitly, not asserted: the playbook is idempotent
   (package/user/dir/template/systemd modules throughout), it forces the wrapper
   service into the **disarmed** state (`enabled: false`, `state: stopped`) on
   *every* run unconditionally (§8), and it touches only paths it exclusively owns
   (`/opt/grid-wrapper`, `/etc/grid-wrapper`, its own unit file) — no shared
   config, no other service. The `[apply]` gate (§3) is still the ceremony that
   authorizes running it at all.

`dumont_docker.yml`'s own header is explicit that it *considered* and *rejected* the
whole-playbook exemption in favor of the narrow one, precisely because most of its
tasks genuinely can be validated dry — that comment is the canonical worked example of
"narrow first, whole-play only as a last resort."

---

## 5. D4 — pens and printouts

**The ruling (theGrid D4, id 367): every policy fact is penned in the artifact closest
to the thing it governs; every aggregate view is a machine-rendered printout.** Four
pens, no fifth allowed to claim ownership of a host/service name:

1. **Service verdicts** (`restartable`, `gate`, …) — an `x-grid:` block inside the
   service's own `stacks/<host>/<service>/compose.yml`. Compose-spec-legal, ignored by
   Docker at runtime, rides in the same diff as the stack it governs.
2. **Service placement** — the repo path itself. An unplaced service is impossible by
   construction (§7).
3. **Host shape + host verdicts** — a small map in the host's own `.tf` file,
   surfaced via `terraform output -json grid_policy` (native, no hand-parsed HCL).
4. **Data-only hosts** — hosts terraform will never manage (OPNsense, TrueNAS,
   hypervisor nodes) get a single `locals` map in `terraform/data-hosts.tf`: name,
   class, identifiers, gate verdict. Its content is a transcription of
   `protected-hosts.yml` (this directory — see `README.md`'s contents list), which is
   itself now a **spec for the rendered printout**, not a file anyone hand-maintains
   going forward.

**`policy.yaml` is not a pen — it's the aggregate printout**, rendered by
`tools/render-policy.sh` walking `terraform output -json` (both `grid_policy` and
`data_hosts`) plus every `stacks/*/*/compose.yml`'s `x-grid` block. Nobody edits any
file under `rendered/` by hand; regenerate by changing a pen and re-rendering.

**Where rendering happens:** a post-apply step inside `terraform.yml` itself — "render
D4 policy printouts (D6 rider)" — not a separate, independently-triggered workflow
(ruled explicitly, 2026-08-11: a second workflow reading the same state file racing
the apply workflow was rejected). It runs only on an `[apply]`-gated push, guarded to
no-op cleanly (`if [[ -x tools/render-policy.sh ]]`) rather than fail if the render
tooling isn't present yet — the render step's own absence is not allowed to break
guest provisioning.

**The invariant:** every fact has exactly one pen; anything derivable from a pen must
be a printout. **Fail-safe for crust:** a service with no `stacks/<host>/<service>/`
folder yet has no pen at all — it is *ungrounded*, and `render-policy.sh --check
<name>` reports that explicitly so that anything built on top of the render (the
wrapper's verbs) refuses rather than guesses. There is no shadow allow-list for
services still on the crust side of the migration.

---

## 6. Inventories are derived, never authored

**`ansible/inventory-from-state.sh` reads `terraform show -json` against the same
state file the terraform rail owns, and emits every `proxmox_virtual_environment_vm`
resource with a static IPv4 as an ansible host.** Hand-editing a `hosts.yml` file is
over: to add or remove an ansible target, change `terraform/*.tf` and let the rail
re-derive the inventory on the next run. The generated file's own header says so in
plain text: "DO NOT HAND-EDIT."

A guest with no static IPv4 in state (DHCP-only) is skipped with a warning, not
guessed at. `ansible_user: ansible` is emitted as a fixed convention (the house
cloud-init account, D195 2-account baseline) rather than penned per host, since it
isn't a fact that varies host to host.

`--limit jarvis` / `--limit dumont` in the workflow does **not** hand-pen a host list
of its own — it reuses the literal hostname the target playbook's own `hosts:` field
already declares, made explicit at the CLI as defense in depth, not a second source of
truth.

**A sharp edge worth carrying forward as a lesson, not just a fact:** never pipe
captured JSON into `python3 - <<'PY' … PY`. A heredoc redirects stdin to the script
text itself; a second, piped stdin source is silently discarded, so the script sees
empty input even though the pipe appeared to work. Both `inventory-from-state.sh` and
`tools/render-policy.sh` hit this early and both fixed it the same
way — write the captured data to a real temp file, pass the *path* via an environment
variable, never multiplex two things onto one stdin. The same failure class as the
sudo-password/heredoc gotcha in able's own global instructions.

---

## 7. Service placement

**`stacks/<host>/<service>/compose.yml`. Placement is the path, not a field.** `<host>`
matches the `name` of that host's terraform VM resource (and therefore the rendered
inventory's hostname); `<service>` is one folder per compose stack — if a stack
bundles several containers today, they stay together in one `compose.yml` (that's one
stack), and a folder only splits when the services inside it are independently
placeable.

**Moving a service is `git mv`.** `git mv stacks/<old-host>/<service>
stacks/<new-host>/<service>`, push, the rail deploys onto the new host from the new
path. `x-grid` carries the service's verdicts along automatically because it lives
*inside* the file that moved — there is no separate host-assignment list to keep in
sync. **In v1, teardown of the old copy is a manual step** — automatic
removal-detection for the vacated host is called out explicitly in `stacks/README.md`
as a future cycle task, not a design blocker for the current migration.

### 7.1 The `x-grid` vocabulary grows by consumer, never by anticipation

**A key MAY be added to `x-grid` when, and only when, code reads it.** There is no
pre-declared vocabulary to fill in. Today exactly one key is ratified — `restartable`,
which feeds `rendered/restart-allowlist.yml` (§5) — and that is not a gap to be closed
but the rule working: nothing else reads a verdict yet, so nothing else is declared.

The test for any proposed key is one question: **which code reads it, and what does it
do differently?** A verdict nothing consumes is decoration — it invites drift (a field
that can be wrong without anything noticing) and it teaches readers that some of the
file is inert. Proposals that cannot name a consumer MUST be declined.

Adding a key is therefore a two-part change in one commit: the consumer, and the
declaration it reads. The CI grounding check (§5) covers the reverse direction — a
consumer expecting a key no stack declares fails loudly rather than silently defaulting.

**One exception, narrow and testable:** a key MAY be ratified ahead of its consumer when
**its absence is the safe default and no stack declares it yet**. Both halves are required.
The first means a missing declaration produces the closed, harmless outcome rather than an
undefined one; the second means there is nothing yet for a consumer to be out of sync with.
A key ratified this way is *inert* — it states intent that nothing acts on — and a declared
value MUST NOT be honoured until its consumer exists, so intent can never be mistaken for
effect. `ingress` (§9.1.1) is the case this exception was written for.

### 7.2 A docker target is named by its path, not by a second declaration

The wrapper resolves a docker-hosted target from the **stack path alone**:
`stacks/<host>/<service>/` means endpoint `<host>`, container `<service>`. No endpoint
or container key is declared in `x-grid`, because the path already states both — and per
§5's one-pen rule, stating it twice is how the two copies come to disagree.

The convention is **enforced, not assumed**: the CI grounding check MUST fail when a
compose file's actual container name diverges from its directory name. A stack that
wants a different container name is not a special case to accommodate; it is a naming
error to correct, because the divergence would silently break every verb that addresses
that service.

---

## 8. Deploy conventions worth codifying

Read off the live playbooks, not invented for this document:

- **Idempotence, always.** Ansible modules (package/user/file/template/systemd) are
  idempotent by construction; the one place a raw command is used for a mutating
  action (`docker compose up -d`), the playbook leans on compose's own reconciliation
  — it only recreates containers whose config actually changed — rather than
  hand-rolling an "already running?" state machine on top.
- **Never silently stop a running service.** `portainer_deploy.yml` re-syncs config
  and runs `docker compose up -d` — deliberately *not* `docker compose down` first and
  not `--force-recreate` — specifically so a service already in use reconciles in
  place instead of blipping. The same discipline shows up in `wrapper_deploy.yml`'s
  systemd handling (below).
- **Ships disarmed on first install, but respects an operator's arm.** `wrapper_deploy.yml`
  forces `enabled: false` / `state: stopped` on the wrapper unit **unconditionally, on
  every run** — re-running the playbook must never be the thing that (re)arms
  production automation, even if an operator had previously armed it by hand. Arming
  (minting per-consumer tokens, adding the firewall rule, `systemctl enable --now`) is
  a deliberate three-step operator-only ceremony, documented in the playbook's header,
  never scripted into the play itself (theGrid D6's own rider: "first arming is an explicit
  act by Zak, not something this build or any automation does on its own").
- **Loud-fail preflights, not cryptic ones.** `ansible.yml`'s own first step asserts
  dumont's rail SSH identity exists before doing anything else, with an
  `::error::`-annotated multi-line explanation of exactly what's missing and which
  brain task documents how to re-provision it. `dumont_infisical.yml` does the same
  for its dependency on `wrapper_deploy.yml` having already created the
  `grid-wrapper` consumer group — "Fail loudly (not cryptically) if the consumer group
  is missing," with the exact re-run command in the failure message.
- **Report the deploy shape before acting.** Both `wrapper_deploy.yml` and
  `portainer_deploy.yml` check and print whether this is a first install or a
  re-sync of something already running, before doing anything — visibility habit, not
  a functional requirement.
- **Manifest-managed everything** — see §9.

---

## 8.1 Images are pinned; updates arrive as proposals

**A service image MUST be pinned to an explicit version.** `latest`, `stable`, `lts` and
their kin are channels, not versions, and they are forbidden.

The reason is not that new versions are dangerous — it is that a floating tag makes the
declaration **incomplete**. Two hosts deploying the identical commit can end up running
different software, and the same host redeploying that commit next month gets something
else again. A repo whose defining claim is that the atomic commit is the product (§1) cannot
have its artifacts decided elsewhere.

The failure mode is quiet and badly timed: a container restarts after a reboot, unattended,
and silently pulls a newer image. Nothing in git changed, so there is no commit to correlate
the breakage against, and the thing that broke is the thing nobody chose.

### 8.1.1 The cost, and how it is paid

Pinning trades silent drift for visible maintenance. Unpaid, that maintenance becomes rot —
services sitting on old versions, security fixes included. The trade is only correct because
a bump becomes **a reviewable commit instead of an accident**.

**Updates are proposed as commits, never delivered as alerts.** An update-checking job
opens a bump as a change against the stack — a proposal that sits in the repo until it is
merged or closed, and whose merge *is* the deployment, because the rail already deploys on
merge (§2). The mechanism that tells you about the update and the mechanism that applies it
are the same thing, so nothing has to be translated from a reminder into work.

**A signal that can be dismissed without changing state is a notification, not a reminder.**
A push notification is swiped away and the world is unchanged; an open proposal is still
open tomorrow. Anything whose whole purpose is to be acted on later belongs where the work
happens, not on a lock screen.

**But persistence is not visibility, and durable-yet-unseen is its own failure.** A proposal
nobody visits is a message in a bottle: it does not get dismissed, it gets forgotten, which
looks identical after a month. So the proposal is the *artifact*, and a pointer to it MUST
appear in a surface the operator already passes through — the session-start context, the
task queue — never a place they would have to remember to go and check.

The pointer MUST be **derived from whether the proposal is still open**, so it disappears
when the work is done and cannot be cleared any other way. A reminder that can be closed
while the thing it describes remains undone is the notification problem wearing different
clothes.

---

## 8.2 Time: hosts run UTC, containers localise

**Every host runs UTC. Containers localise via `TZ` where they render time to a human.**

Hosts run UTC for two reasons. Logs from a dozen machines have to be correlatable without
anyone doing arithmetic, and local time contains daylight saving — so twice a year a
schedule expressed in it either fires twice or not at all. A clock that moves underneath a
job is a scheduling hazard, not a convenience.

Containers localise because that is where time is *shown*: a library's "added today", a
notification's timestamp, a schedule in a web UI. Rendering is a display concern and belongs
where the display is.

### 8.2.1 Schedules are UTC; local time is a rendering

**Anything unattended — a timer, a backup window, a maintenance job — is configured in
UTC**, so its firing time is stable year-round.

**A schedule that must respect a human's evening is a converted display of a UTC schedule,
never a job configured in local time.** This is the rule that prevents a specific, already
experienced failure: a job meaning one hour drifts into someone's evening because the clock
underneath it moved, and nothing in the configuration changed to explain it. Convert at the
point a human reads or writes the time; store and fire in UTC.

---

## 9. The guest baseline

**Every guest born through the rail arrives with all of the following.** They are stated as
capabilities rather than a package list, so replacing any tool does not require amending
this section:

- **Its identity accounts** — the classes in `secrets.md` §13, no more and no fewer.
- **SSH hardened** — key authentication only, no root login (`secrets.md` §13.4).
- **Metrics and logs reaching the observability tier**, so the guest is visible to the
  monitoring that `build-and-deploy.md` §9.1.2 requires of anything it hosts.
- **Automatic security patching**, so a guest nobody has touched in six months is not
  running six-month-old vulnerabilities.
- **Membership in the backup job**, unless deliberately excluded with a stated reason
  (`rebuild-architecture.md` §3.1).

A guest missing part of this **looks fine**: it runs, it serves, and it is simply invisible —
absent from monitoring, absent from conformance, absent from backups. That is the failure
class nobody notices until the moment they need the thing that was missing, which is why the
baseline is a property of *being a guest here* rather than a step someone remembers.

The baseline needs no separate enforcement clause: a service is shipped only when it is
observable (§9.1), and a service cannot be observable on a guest that ships neither metrics
nor logs. Skipping the baseline makes shipping impossible rather than merely inadvisable.

---

## 9.1 Definition of shipped: reachable and observable

**A service is not shipped when it runs. It is shipped when it is reachable by its declared
path and observable when it fails** (Zak, 2026-08-12). Deploying a container that nobody can
reach and nothing is watching produces the appearance of delivery and none of the substance:
an unreachable service is not in use, and an unwatched one fails silently until a human
happens to notice. Both are how services rot in place.

This section states **capabilities, never products.** The lab has an *ingress tier*, a
*monitoring tier* and a *log tier*; which software fills each is a placement fact stated in
`rebuild-architecture.md` §6 and §12, and it changes without this rule changing. Canon that
named today's tools would describe the present (`README.md` §2.1) and would enumerate where
it should conventionalise (§7.1).

### 9.1.1 Ingress posture MUST be declared, and exposure is opt-in

A service's posture is one of three, declared as an `ingress` key in its `x-grid` block
(§7.1) — **except `none`, which is declared by saying nothing**:

- **none** — reachable only on its host. **Derived by exclusion: a service with no `ingress`
  key is none**, and MUST NOT be routed. Absence is the declaration, so the closed outcome
  is what a forgotten, malformed or half-written stack produces.
- **internal** — `ingress: internal`. Routed by the internal ingress tier, reachable from
  lab networks per `rebuild-architecture.md` §4's VLAN model.
- **public** — `ingress: public`. Routed by the DMZ ingress tier, reachable from the
  internet.

Declaring a posture is a statement of intent, not an act of exposure: **until the route
generator exists, a declared posture opens nothing** (§7.1's inert-key exception). A service
becomes reachable when something routes it, never because a file says it should be.

A service MUST be reachable *only* by its declared path. Reaching it another way — a host
port someone remembers, an IP and port pair passed around — is not a shortcut but an
undeclared second door, and it will outlive whoever opened it.

Publishing to **public** carries the DMZ's standing constraint: that change is Zak's to
authorise in the moment, and never self-initiated (`agent-access.md` §6).

### 9.1.2 Observability is not optional

Every shipped service MUST have:

- **a liveness signal** registered with the monitoring tier — something that goes red
  without a human looking. A service whose failure is discovered by a person noticing is
  not monitored.
- **its logs reaching the log tier**, so a failure can be diagnosed after the fact rather
  than reproduced.
- **its metrics scraped where it emits them.** A service that exposes no metrics is
  acceptable; one that exposes them into the void is a gap.

The bar is deliberately behavioural: *if this service dies at 3am, does something other than
a human notice, and can the cause be reconstructed in the morning?* If the answer to either
half is no, it is not shipped.

**A container's own healthcheck and an external monitor are different instruments, and
neither substitutes for the other.** A stack SHOULD declare a `healthcheck:` where its image
does not ship one; a service MUST have an external monitor regardless.

- The **healthcheck** is the container reporting on itself. It is what makes a process that
  is running but deadlocked get restarted instead of sitting there accepting connections and
  failing them, and it is what lets one service in a stack wait for another to be genuinely
  ready rather than merely started.
- The **external monitor** is the lab asking from outside. It is the only thing that catches
  a dead host, a broken route, a full disk, or a container that is perfectly healthy on a
  machine nothing can reach.

The `SHOULD` is deliberate: many images ship a good healthcheck already, and layering a
worse hand-written one over it is noise rather than rigor.

### 9.1.3 Declared with the service, derived where possible

Ingress posture and monitoring intent belong **in the service's own artifact**, so they
travel with it exactly as its verdicts do (§5's pen rule, §7's placement-by-path). A service
that moves hosts carries its posture along; nothing is maintained in a parallel list keyed
by service name.

Registration SHOULD be **derived** from that declaration rather than hand-entered — the same
printout discipline as inventories (§6) and policy (§5). Where a generator does not yet
exist, the registration is a manual step that MUST still happen: the requirement does not
wait for its automation, and a service is not shipped because the tooling to register it
conveniently is missing.

---

## 9.2 Retiring a service

Birth is declarative; death is not, and an undeclared death leaves debris that outlives
everyone's memory of the service — a backup job still trying to protect a guest that no
longer exists, a monitor that will never go green again, a DNS name pointing nowhere.

### 9.2.1 Deregister before destroying

**Every registration is removed while the service still exists**, in this order:

1. **Route** — remove the ingress registration, so nothing advertises a service that is
   about to stop answering.
2. **Monitor** — remove the liveness check, so its inevitable failure is not mistaken for an
   incident.
3. **Backup job** — remove the guest from the job that protects it, *after* the final backup
   below is taken.
4. Only then **stop and destroy** the guest.

The order is not aesthetic. Once the guest is gone, the thing that would have reminded
anyone of its registrations is gone with it, and what remains is a set of orphaned entries
nobody can attribute. Reversing these steps is how a destroyed guest stays in a backup job
for months.

### 9.2.2 A final backup, retained

**A retired guest gets one final backup before destruction, retained 90 days.** State is
the part that cannot be reconstructed, and "we deleted it and then needed one file" is a
common, unrecoverable regret. Ninety days outlasts the interval in which anyone realises
something was still wanted, and storage is cheap against that.

### 9.2.3 The VMID and IP rest before reuse

**A retired guest's VMID and address are not reassigned for 90 days** — the same window as
its final backup. Monitoring history, logs and backups are all keyed to those identifiers
(`rebuild-architecture.md` §7), so an immediately reused number silently merges two
services' pasts: a graph spanning both, a backup set that appears to belong to the new
service, a log search returning the old one's failures. The number returns to the pool only
once the data referring to it has aged out.

### 9.2.4 Bulk data is never removed by a pipeline

**No automation deletes NFS or bulk content. Ever.** Removal of a retired service's library,
photos, documents or other bulk data is done by hand — Zak's, or an agent acting under his
explicit direction in the moment.

This data is the irreplaceable class: it predates the service, frequently outlives it, is
often shared with people who never used the service at all, and a pipeline has no way to
know whether it is still wanted. Deleting a guest is reversible from a backup; deleting a
library is not. The guest goes; the data stays until a human decides otherwise, and it is
entirely legitimate for that decision to be "never."

### 9.2.5 What remains

- **The stack** is removed from the repo in the retiring commit. History keeps it — removal
  is a commit, never a rewrite (§1).
- **The brain row** is marked retired with the date, and points at a successor where one
  exists. The row is never deleted: it is how a future reader learns the service existed,
  why it went, and what replaced it.

---

## 9.3 The manifest rule, and what "cattle" means here

Every host born through the rail carries its own bootstrap playbook as its identity
manifest — `jarvis_bootstrap.yml` for jarvis, `dumont_bootstrap.yml` for dumont's own
baseline, `wrapper_deploy.yml` for the wrapper's footprint on dumont. Each says the
same thing about itself, in nearly the same words: *if this host's state can't be
rebuilt from this file, the crust problem this box exists to avoid has been
relocated, not solved.* This is the same rule able's own global instructions state for
able itself (`ansible/playbooks/able_bootstrap.yml` in the legacy repo), extended by
theGrid to every rail-born host: anything installed gets appended to that host's
manifest in the same commit, committed, pushed — install-then-append, never batched
for later.

**"Cattle" in practice:** a rail-managed host holds no state that matters outside two
places — the manifest that built it (in git) and its PBS backup (for disaster
recovery, not for "remembering what's installed"). Rebuilding means re-running the
manifest against a fresh guest, not restoring a golden image and hoping nothing has
drifted since.

---

## 10. Semaphore's retirement

Semaphore is not gone; it is being **starved host by host**, and it already lost the
role most likely to keep it alive indefinitely.

**Guest creation happens through the terraform rail, never Semaphore (able D41 1a).** No
VM/LXC MAY be created by a Semaphore template — that path belongs to the terraform
rail (§2) exclusively.

**Still serving: playbook execution against every host not yet converted.**
`jarvis_bootstrap.yml`'s own header states the exit condition explicitly for the one
host that has already crossed over: "Durable edits go HERE from now on, driven by
`.gitea/workflows/ansible.yml` on dumont's runner — not by hand-running Semaphore's
`jarvis_bootstrap` template, which this rail supersedes." A host leaves Semaphore the
moment two things are both true: **its playbooks live in theGrid's `ansible/`**, and
**dumont holds the SSH identity to reach it** (§2's rail controller identity, not a
Semaphore-vault key). Until both are true for a given host, Semaphore keeps running
its playbooks exactly as before — this is a strangler-fig conversion, not a cutover.

**Semaphore itself has a target home, and it isn't retirement (yet).** `rebuild-architecture.md`'s
node-3 host map and able D41's docker-host-a tenant-disposition table both place the
"Semaphore role" on dumont alongside terraform/ansible/Portainer/the wrapper/the
trigger host — docker-host-a sheds its tenants into dumont and then retires entirely;
Semaphore is one of the tenants that moves with it, not one that gets deleted at that
step. Full Semaphore retirement is an end-state, reached only once every host it still
serves has converted — no target decision sets a date for that, and none should be
inferred from this document.

---

## Open questions

- **RC-11's text doesn't yet name the narrow-guard pattern (§4).** The rail's own
  convention — `when: not ansible_check_mode` on dependent tasks, whole-playbook
  exemption reserved and separately justified — is now the house default in practice,
  documented consistently across four playbooks, but RC-11 itself still only states
  the "single host first" fallback. Worth an explicit amendment blessing the pattern,
  rather than leaving it as an unratified convention that individual playbook authors
  happen to agree on.
- **No workflow currently triggers on `stacks/**` alone.** Stack deploys ride inside a
  service-specific playbook picked up by the `ansible/**` path filter. Whether that's
  the intended shape long-term, or a gap to close once more than one or two stacks
  exist in `stacks/`, isn't settled by any decision read for this document.
- **The full `x-grid` verdict vocabulary is explicitly unratified.** `stacks/README.md`
  states only `restartable` is fixed; `gate` is given as an example, not a spec. This
  document intentionally does not invent the rest.
- **Automatic teardown-on-move is an acknowledged gap, not yet scheduled.** `git mv`ing
  a stack to a new host leaves the old host's copy running until a human tears it down
  by hand; `stacks/README.md` calls this out as "a future cycle task," with no cycle
  assigned.
- **Graceful degradation when a rail secret is absent.** The playbooks MUST degrade
  gracefully rather than fail hard: a missing password (the Gitea Actions equivalent of
  `LOCAL_ADMIN_PASSWORD`, brain task #824) means `admin` keeps no password and a
  warning prints; a missing `DUMONT_INFISICAL_CLIENT_ID` (brain task #834) keeps the
  Infisical agent disarmed rather than erroring.
- **The wrapper's firewall allow-rule has no chosen tool yet.** `wrapper_deploy.yml`'s
  header names this a real gap the operator closes at arming time (nftables is
  suggested as "the Debian 13 house default elsewhere in the lab," not a ratified
  choice for dumont specifically).
- **GitHub push-mirroring depends on a Zak-minted PAT** (brain #799) — theGrid's own
  README states the repo proceeds without it and mirroring follows once the PAT is
  minted. This document makes no claim about whether the mirror exists.
