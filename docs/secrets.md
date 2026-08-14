# Secrets — workload identity, delivery, and discipline

**Horizon: TARGET.** Ratified in theGrid D6 (id 370, 2026-08-11), theGrid D7 (id 371,
2026-08-12), and theGrid D8 (id 372, 2026-08-12) — the workload-identity standard this
document condenses. Grounded in brain D21 (id 282, 2026-07-15) and its scope
clarification, homelab D24 (id 310, 2026-08-01). Implementation status for this chapter
lives in brain (project `thegrid`), never here — see `README.md` §2.3.

This document is the secrets-specific companion to `agent-access.md`: that doc sets the
five-role presence architecture (flynn / able / jarvis / dumont / brain); this one answers
a narrower question inside it — where a credential lives, how it moves, and why jarvis
structurally cannot hold one.

**Normative references:** `agent-access.md` §2 (the five roles this document's delivery
model serves), §3 (the wrapper verb catalogue §8's tokens authenticate against), §4 (the
wrapper transport). `README.md` §0 (terms used throughout, incl. the legacy D-number
convention behind §4's D195 citation).

---

## 1. The principle: discipline, not tooling (brain D21)

**A secret must never enter model context.** Not "never use the wrong tool" — the rule is
about the property, not the implementation. An MCP tool result is model-visible: it lands
in the transcript, brain-watch ingests the transcript, and the value becomes searchable in
the vector DB. A value read inside a shell pipeline — fetched into a variable and consumed
by the same command — never crosses that boundary.

This is why `infisical run -- <cmd>` (§3) satisfies brain D21 identically to the `brain-secret`
wrapper it is replacing: the mechanism changes, the discipline does not (theGrid D8). It is
also why a hypothetical `get_secret` MCP tool is rejected outright, regardless of which
harness proposes it — it would reintroduce the exact leak brain D21 exists to remove.
able's Gate A (able D39) is this same principle enforced structurally, both directions, at
the point of use: secrets can neither flow into a commit/push nor into a tool result that
becomes transcript.

**One plaintext bootstrap root per host is accepted, not a gap** (homelab D24). A service
that starts unattended must hold, or be able to derive, a key — the alternative is hardware
sealing (no TPM is currently passed to any guest that would need one) or a human typing a
passphrase at every boot. brain D21's real win is collapsing dozens of scattered plaintext
secrets down to exactly one root per host, mode 0600, owned by the service account, living
outside any git repo — not eliminating plaintext-at-rest altogether.

## 2. Where secrets live: Infisical

The lab's secret store is Infisical, **self-hosted** at `infisical.example.lab` —
**never** `app.infisical.com`; the self-hosted instance is the only place any lab token is
valid, and pointing a client at the cloud endpoint fails closed (wrong host, not a policy
choice). One workspace holds the lab's secrets, organized by project and environment, with
secrets read by key within that structure. The workspace/project identifier is
infrastructure metadata, not a credential, and needn't be memorized here — every consumer
resolves it from its own local config, never a value typed into a document.

## 3. Delivery: the two native mechanisms (theGrid D8)

The ruling replaces bespoke wrapper scripts with Infisical's own machine-facing tooling:

- **`infisical agent`** — the daemon for **services**. Universal-auth machine identity,
  automatic token renewal, templated secret delivery to files, and post-render exec (reload
  the consuming service on change). This is how a host's long-running services get their
  secrets and stay current when a value rotates.
- **`infisical run -- <cmd>`** — env-injection for **commands**. Covers the case
  `brain-secret` was hand-rolling: the value lands in the child process's environment,
  referenced by name, never printed and never returned as a tool result.

Both mechanisms are native Infisical tooling, not lab-authored scripts — the standard is
"use what the vendor ships," reserving custom wrapper code for the gap the vendor doesn't
cover (§11).

## 4. Who pulls, who is pushed to — and who never gets a key (theGrid D8)

**Gets its own scoped machine identity (pulls at runtime): dumont, able, flynn, brain.**
These are the boxes that reason, script, or broker on the lab's behalf and are always-on or
attended — pulling at the moment of use is the right shape for them.

**Does NOT get an identity (is pushed to at deploy time): the large majority** —
the media host, the docker VMs, frigate, the LXCs. Ansible delivers their secrets when it
converges the host; an unused standing credential on a box that never fetches anything on
its own is strictly worse than none. This is the same shape as the existing 2-account host
baseline (D195 — `ansible` locked-password NOPASSWD, `admin`/humans
password-gated): the credential a box holds should match the job it actually does.

**jarvis NEVER gets one — stated here as a hard rule so nobody "helpfully" adds it later**
(able D36, reaffirmed by theGrid D8). jarvis holds zero host identities and zero service
tokens; its single credential is its wrapper token (§8). An Infisical identity on jarvis
would give the unattended floor a direct line to the vault and undo the containment the
entire five-role architecture rests on — the whole point of "nobody present" is that
nothing present-shaped is reachable from there. This is not a scoping detail to tighten
later; it is the boundary the architecture is built around.

## 5. Scoping: per host, never vault-wide (theGrid D8)

Each pull-class identity reads **its own host's secrets, not the vault**. This is the
security win that matters most in the ruling: today, any host holding a brain token can
fetch *every* secret behind brain's central endpoint — `brain-secret` is effectively an
all-or-nothing key, because every fetch is authenticated as "brain," not as the calling
host. Per-host scoping does two things at once: it caps blast radius (a compromised host
can only read what that host legitimately needs), and it restores real per-identity audit
trails in Infisical — trails that centralizing through one shared identity destroys, since
every fetch today looks identical regardless of which host actually made it.

### 5.1 able is deliberately BROAD — and that is a security decision, not an exception

**able holds its own identity, scoped widely** (Zak, 2026-08-12). Do not "helpfully" narrow
it. The reasoning is the load-bearing part:

> If able cannot assist with a task, exactly two paths remain: Zak does it by hand, or Zak
> does it on flynn — and **flynn wins ~99% of the time, because it is the path of least
> resistance.** That is the opposite of the goal: able should offer **the least resistance
> with the most protection.**

And flynn is *sovereign* — no gates, no policy hook, no audit trail (`agent-access.md`
§2). So every credential narrowing on able that blocks real work does not remove that
work from the lab — it **relocates the work to the least protected box in it.** Friction
on able is not a safety feature; past a point it is an anti-feature, because it routes
activity away from the one execution surface that is instrumented.

This is coherent with §4 rather than an escape from it, because **the lab uses three
different containment models and only one of them is credential-based**:

| Role | Contained by | Holds credentials? |
|---|---|---|
| **jarvis** | holding *nothing* — the closed verb catalogue is its whole world (able D36) | never (§4) |
| **able** | *gates at the point of use* — Gate A/B/C, the policy hook, the audit trail (able D39) | yes, broadly (this section) |
| **flynn** | human judgment; sovereign by design (able D40) | yes, sovereign |

able's protection is **behavioural and audited**, not credential-shaped. Narrowing its key
does not add a gate; it only adds friction — and friction is spent on the wrong side of the
trade. Per-host scoping (§5) therefore governs *service* identities, whose consumers are
processes with fixed, enumerable needs; it is not the instrument for an attended workbench
whose whole purpose is to be able to help with whatever comes up.

**What "widely scoped" does NOT mean:** it is still able's *own* identity, not a shared or
vault-admin one — so its access remains attributable in Infisical's audit log, revocable in
isolation, and distinguishable from dumont's, flynn's, or brain's. Breadth is about *which
secrets*, never about *whose identity*.

**And the counterweight, which is not optional reading** (Zak, 2026-08-12):

> **able's policy hooks are the safety on the gun. But it's still a gun.**

The gates reduce risk; they do not transform a broadly-credentialed box into a safe one.
Nothing in §5.1 licenses carelessness on able, and no agent may reason "the hook would have
stopped me" as grounds for attempting something it shouldn't. A safety can be worn down by
habit (an approval reflex trained by too many prompts), can fail to cover a path nobody
anticipated, and does nothing at all about an action that is *permitted but wrong*. The
breadth in this section is **accepted risk, consciously taken** because the alternative
relocates the same work somewhere with no safety at all — not risk that has been engineered
away. Guardrails reduce but never replace judgment; an agent operating on able is expected
to decline things the gates would have allowed.

The approval-reflex warning above indicts *discretionary* approvals — prompts whose value
lies in the operator sometimes saying no. It does not indict Gate C's cheapness: that
prompt's safety is the naming of the device, not the discrimination (`agent-access.md` §2,
Gate C — theGrid D35 / 400).

## 6. Identity declared, credential delivered (theGrid D8)

**Terraform/git declare who an identity is and what it may read** — client ID, project,
scopes — reviewable, part of the same birth commit as the VM resource, inventory entry,
playbook, and stack (theGrid D2: "the atomic commit is the product"). **The client secret
itself travels out of band**, never through git, in one of three flavors:

1. **Human** — created in the Infisical UI, placed on the host by hand.
2. **Scripted** — API-create, capture in memory, write to the target over SSH at 0600,
   discard. Built when the second or third host needs one, not before — no speculative
   tooling ahead of real demand.
3. **Self-enrollment — rejected for now.** Infisical has native attestation for
   AWS/GCP/Azure/Kubernetes but nothing for a bare Proxmox VM, so it degrades to injecting a
   bootstrap token via cloud-init — which puts a secret back into terraform state, defeating
   the reason §9 exists. Revisit only if fleet scale makes flavor 2 uncomfortable; the exotic
   alternative (OIDC against Authentik) is a real project, not a weekend, and isn't scoped
   here.

## 7. dumont's credential shape: three keys, three doors (theGrid D7)

dumont is the pull-class identity with the largest reach, so it is worth stating precisely
how that reach is bounded: **three separately-scoped credentials, never one shared master
key**, each used by a different process at a different moment:

1. **Ansible controller identity — broad.** The `ansible` account (locked password,
   NOPASSWD sudo) on every managed host — a *transfer* of the reach Semaphore already holds
   today, not an expansion. Not narrowable: config convergence inherently needs root on the
   target. What constrains it is the invocation path, not the credential — a reviewed git
   commit behind the rail's `[apply]` gate, stricter ceremony than a human clicking "run" in
   Semaphore.
2. **Wrapper runtime identity — narrow, per-host.** Used only by the wrapper service
   process at verb-execution time; sudo scoped to exactly the allow-listed action class
   (e.g. `systemctl restart <unit>`), nothing else. Two layers of defense: the wrapper's
   verb gates constrain the *caller*; this narrow credential constrains the *wrapper
   process itself* — so a wrapper bug caps out at restarting services even on total
   software-gate failure.
3. **Rail self-deploy sudo — small.** A scoped sudoers rule for what deploying the wrapper
   itself needs (unit install, daemon-reload, its own `/opt` and `/etc` paths) — not
   blanket root, and not a copy of the ansible identity's key.

None of these three is an Infisical-delivered application secret in the §3 sense — they are
host-level account scoping — but the discipline is the same one this document is about:
never collapse distinct doors into one key merely because one box holds all three.

## 8. Wrapper tokens: a related, distinct credential class (theGrid D6)

The verb wrapper (`agent-access.md` §2, dumont) issues **one token per consumer** (theGrid
D6, amending able D36) — jarvis, able, and flynn each hold their own, never a shared
token. This is not an Infisical secret and doesn't
flow through §3's mechanisms, but the same handling rules apply: a wrapper token is exactly
the kind of value Gate A exists to keep out of model context, and jarvis's copy is
**structurally its only credential** — the containment §4 describes depends on that
remaining true. Per-consumer issuance also makes audit attribution cryptographic (which
token called) rather than claimed, and caps compromise of one consumer's token to that
consumer's own gated surface.

## 9. Terraform state stays secret-free (theGrid D8)

**Terraform state MUST remain secret-free.** VM definitions carry only public keys; the
Proxmox token is a provider variable and MUST NOT land in state; no identity's secret
MAY be written into state under any delivery flavor. Keeping state secret-free is free —
it resolves the "state rides into PBS nightly, unencrypted" exposure without any
migration. This is also *why* flavor 3 in §6 is rejected: injecting a bootstrap token via
cloud-init would put a secret back into state, undoing the property this section
requires.

HashiCorp Terraform (the tool dumont runs) has no native local-state encryption — its
answer is an encrypting remote backend. **OpenTofu 1.7+ does support client-side state
encryption**, keyed by a passphrase from the environment that an agent could render to
tmpfs at runtime. This is filed as its own scoped task (brain #835), **not** a current
plan — it is a rail-critical migration (state is the source of truth for every VM) that
deserves its own window with a state backup taken first. Treat it as a live option under
evaluation, not a step underway.

## 10. Push-path safety, for the hosts that keep push (theGrid D8)

The majority of hosts (§4) never hold an Infisical identity; their secrets arrive via
ansible at deploy time, sourced from `lookup('env', ...)` values the rail injects — never
committed to git. Four rules govern that path, illustrated by `jarvis_bootstrap.yml`
(`ansible/playbooks/jarvis_bootstrap.yml`) as the worked example:

- **`no_log: true` on every secret-bearing task.** The critical control — Gitea Actions
  logs persist on disk, so an un-flagged task doesn't leak once, it leaks permanently into
  every retained run log.
- **Delivered via `environment:`, never argv.** A secret passed as a command-line argument
  is visible in the process table to anyone on the box; the `environment:` keyword avoids
  that exposure entirely.
- **0600 and correct ownership at rest**, matching the bootstrap-root standard in §1.
- **Sourced from `lookup('env', ...)`**, injected by the rail at run time — the value never
  exists as a literal in any file the repo tracks.

**CI SHOULD lint new playbooks for `no_log` on every secret-bearing task** (theGrid D8) —
it is cheap and catches the one mistake that turns an otherwise correct design into a
permanent leak.

## 11. brain-secret: deprecated, not deleted (theGrid D8, brain D21)

`brain-secret` — the central `GET /secrets/{key}` HTTP endpoint on brain plus its shell
wrapper — is the mechanism brain D21 originally specified, and it remains **deprecated, not
deleted**. Migration off it is strangler-fig: each existing caller migrates to
`infisical run` as it is individually touched, not in a big-bang cutover. Hosts that never
receive a pull-class identity under §4 keep using it indefinitely.

**One piece of it is permanent regardless of the migration: `GET /secrets/fingerprints`
must survive.** This is the hashes-only endpoint the pre-push leak scanner (`GRID.md` I-8,
gitleaks + brain fingerprint cross-check) uses to recognize a real lab credential without
ever holding the plaintext itself. Nothing in the native Infisical tooling replaces it, so
retiring the rest of `brain-secret` must not take this endpoint with it.

## 12. Rotation

Rotation is always an **explicit, Zak-authorized act** — never triggered automatically by
suspected exposure, a local scrub, or a rotation "seeming prudent" (able D12). That rule is
constant across every delivery mechanism below; what differs is the mechanics once Zak
authorizes it:

- **Under `infisical agent` (pull, services):** rotate the value in Infisical. The agent's
  automatic token renewal and post-render exec mean the new value reaches the service and
  reloads it without a manual deploy — this is the operational payoff of the pull model.
- **Under `infisical run` (pull, commands):** the next invocation picks up the new value
  automatically, since each run fetches live; a long-running process that cached the old
  value in memory still needs a restart.
- **Under ansible push:** rotating the Infisical value alone changes nothing on the target
  until the next converge — the playbook has to be re-run to deliver it. This lag is the
  operational cost of the push model versus pull's auto-renewal, and is worth weighing when
  deciding whether a given host is a push-path host or a future pull-class candidate.
- **Rotating an identity's own client secret** (as opposed to the values it reads) follows
  the same out-of-band delivery flavor it was born with (§6) — human or scripted — never
  git, either time.
- **Under the wrapper token (§8):** the wrapper stores only hashes and hot-reads on every
  request, so rotation is mint-and-swap, not a config push. dumont mints a new token for
  the consumer being rotated, writes the new hash to the store, and hands the plaintext to
  that consumer — jarvis, able, or flynn — out of band (the same handling discipline §8
  already requires: never through git, never through a tool result). The next request from
  that consumer authenticates against the new hash immediately; no wrapper restart is
  needed, because the hash store is read live rather than loaded once at startup. The old
  token simply stops matching once its hash is replaced — there is no separate revoke step
  beyond overwriting the hash it was checked against.

## 13. Access identities on a host

**Programmatic, agent, and human access are three distinct identity classes. Each holds its
own identity on every host, never shared, all declared through the rail** (Zak,
2026-08-12).

The test every account must pass: *reading one auth or sudo log line, do you know which
class acted and what it was permitted to do?* A shared account destroys that answer
permanently, and it cannot be reconstructed after the fact.

### 13.1 The classes, and why their capabilities differ

| Account | Class | Sudo | Login path |
|---|---|---|---|
| `clu` | human — Zak | **password-required, never NOPASSWD** | key, interactive |
| `ansible` | programmatic, broad | NOPASSWD | **locked password — no interactive path at all** |
| `able` | agent, attended | broad — ruled below (theGrid D39 / 404) | key, its own identity |
| the wrapper's runtime account | programmatic, narrow | scoped to the verbs it executes | key, service-only |

The differences are deliberate, not inherited:

- **Automation runs unattended, so it cannot answer a prompt** — hence NOPASSWD. What makes
  that safe is the locked password: there is no interactive login path to the account at
  all, so the privilege is reachable only by the rail that holds its key.
- **Humans log in interactively, so their sudo MUST require a password.** The human key
  lives on workstations; if it is exfiltrated, escalation must still be missing something.
  A `sudoers.d` file for the human account is a defect, always.
- **Agents act as themselves.** able holds its own account so its actions attribute to an
  agent and never to a person. **Its sudo is broad by this ruling** (theGrid D39 / 404):
  gates govern it, not credential scope, and narrowing the identity would relocate the
  same work to flynn, the box with no gates at all. §5.1 carries that reasoning and is
  cited for the *reasoning*, never as the ruling — §5.1 rules on able's Infisical secret
  scope ("Breadth is about *which secrets*, never about *whose identity*"); the sudo
  breadth is ruled here.
- **The wrapper is narrow because it is unattended and unwatched.** If it acted through the
  automation account it would hold full root everywhere and the verb gates would be
  software-only (theGrid D7).

### 13.2 Who does NOT get an account

- **jarvis — nothing, anywhere.** Its only credential is its wrapper token (§4).
- **flynn — not an identity.** It is where the human sits; the human's key lives there and
  logs in as the human. An agent identity on flynn would make the fallback depend on the
  system it exists to rescue (`agent-access.md` §2).
- **dumont — no account of its own.** It already acts through two identities: the
  automation account for playbook runs, and the wrapper's account for verb execution. A
  third would be a name with no distinct job.

### 13.3 One human identity, everywhere

Zak is **`clu`** on every host — workstation, server, hypervisor, Windows guest alike. One
name, one key set, one revocation story. Multiple human aliases mean an auth log answers
"which of Zak's names" instead of "was this Zak," and each alias is a separate thing to
rotate and remember.

### 13.4 Root

**Root SSH is closed on everything we build.** A guest's break-glass path is its
hypervisor's console, not a network credential — so a root key on a guest buys nothing that
the console does not already provide, while creating a full-privilege path that no playbook
declares and no log attributes to a person.

**Root remains on platform-managed hosts** — the hypervisors and HAOS — because those
platforms *are* root: their APIs, web UIs and native tooling run as it, and removing it
would mean fighting the product. There it is a documented platform constraint: key-only,
never a routine path, never a convenience.

### 13.5 One agent account per host

An agent holds **one** account on a host it reaches, with sudo scoped to the class of work
it does there. The earlier pattern of a read-only identity paired with an expirable write
identity is retired: it gated only SSH, required a separate arming step, and duplicated
what Gate C already does across every transport (`agent-access.md` §2).

Removing a *shell* from a host is not the same as removing *risk*. Where an agent's reach
is needed — a hypervisor's storage, cluster or journal state that no API exposes — the
account stays and the gates govern its use. Withdrawing capability only relocates the work
to a machine with no gates at all (§5.1).

### 13.6 Declared, never hand-made

Every account in §13.1 is created and maintained by the rail. A hand-made account exists on
exactly one host, is documented nowhere, and survives a rebuild only by luck — which is
precisely how an identity landscape becomes a mixed bag nobody can reason about.

Like names and numbers (`rebuild-architecture.md` §7.4), this binds **at birth**: existing
accounts migrate as each host is reborn, not in a flag-day sweep.

---

## 14. Implementation status

Implementation status for this chapter lives in brain (project `thegrid`), never here —
see `README.md` §2.3.

---

## Open questions

- **Where the pull-class rollout is sequenced** — theGrid D8 names dumont, able, flynn, and
  brain as the pull class but does not order them, and no cycle task in this document's
  source decisions assigns that sequence.
- **Whether dumont's eventual hosting of Infisical itself (able D41) changes dumont's own
  pull-class identity** — once Infisical runs on dumont, does dumont still "pull" from
  itself the way able/flynn/brain pull from the external service, or does that relationship
  become something else? Not addressed in theGrid D6/D7/D8.
