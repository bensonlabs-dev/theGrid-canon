# Homelab Target Architecture

**Date:** 2026-08-09
**Horizon: TARGET.** Ratified by Zak 2026-08-10.
**Review:** adversarial passes by Fable and ChatGPT.

The optimal VLAN / VM / host / service distribution for the lab. A target, not a migration
instruction. It answers one question: *if the lab were laid out well, what would it look like?*

**Weighting, in order:** blast radius → trust boundary → resource fit. Where they disagree,
the earlier one wins.

**Normative references:** `agent-access.md` §2 (the five presence roles; this document
places them onto hosts in its own §6) · `build-and-deploy.md` §2 (the rail that provisions
everything §6 maps) · `secrets.md` §3–§5 (credential delivery, cited in §11) · `README.md`
§0 (terms used throughout).

---

## 1. Hard constraints

**Hard — cannot move without a hardware redesign:**

| Constraint | Reason | Consequence |
|---|---|---|
| TrueNAS stays on node-1 | Chassis, drives, HBA passthrough | node-1 is a fixed, maximal failure domain |
| The gaming VM stays on node-5 | RTX 2070 Super passthrough | node-5's identity is fixed |
| node-5 stays near-empty | Interactive gaming latency | ~2.5 GB RAM / ~15 threads is the real reserve; only a negligible tenant qualifies |

**Soft — movable at the cost of physically relocating a drive:**

| Constraint | Reason | Consequence |
|---|---|---|
| Frigate on node-3 | 2 TB surveillance drive lives in that machine | Movable; see §5 for why it shouldn't be |

Two node identities are therefore fixed before any reasoning starts, and `node-3` is
conditionally spoken for. Only `node-2` and `node-4` are freely assignable — which is the main
reason this design has so little room to manoeuvre.

## 2. Hardware baseline

Assumed and required: a 4 TB replacement disk for the tank's mirror member; ~500 GB SSD for
`node-4`; ~500 GB SSD for `node-2`; **`node-4` to 32 GB RAM (2×16)** so node-4 can carry Jarvis
alongside media and observability; Tailscale on OPNsense with the legacy VPN LXC retired.
(Verify node-4's DIMM configuration before purchase.)

| Node | CPU | C/T | RAM | AVX2 | iGPU | Shape |
|---|---|---|---|---|---|---|
| node-1 | Xeon E-2224G | 4C/4T | 62.6 GB | **yes** | **UHD P630, `renderD128` live** | Memory bank, ~1 free core |
| node-3 | Xeon E5-2690 | 8C/16T | 31.3 GB | **no** | **none** | Raw cores only; oldest ISA |
| node-2 | Core i5-4460 | 4C/4T | 15.6 GB | yes | HD 4600 (+ GTX 750 Ti) | Small, balanced |
| node-4 | Core i5-10505 | 6C/12T | 16 → 32 (target, §16) | yes | UHD 630 | Balanced, newest ISA |
| node-5 | Ryzen 7 3700X | 8C/16T | 31.3 GB | yes | none (RTX → the gaming VM) | Cores free, memory full |

**Three properties drive most of this document:**

1. **RAM and CPU are anti-correlated across nodes.** node-1 has memory and no cores; node-5
   has cores and no memory. node-3 and node-4 are the only balanced machines.
2. **There are three usable iGPUs, not one** — node-1 (P630) and node-4 (UHD 630) are the same
   Gen9.5 Quick Sync generation; node-2's HD 4600 is older and H.264-era. `/dev/dri` is
   shareable across guests on a host, so iGPU access is a throughput question, not an
   exclusive allocation.
3. **`node-3` is the only node with neither an iGPU nor AVX2.** It is excellent for
   parallel/memory work and the worst node in the cluster for anything vectorised or
   transcode-adjacent. This single fact relocates Frigate.

---

## 2.1 Guest type: VM by default

**Every guest is a VM.** An LXC is an exception requiring a stated reason, recorded with
the guest's declaration.

The lab ran mostly LXCs for historical reasons — community helper scripts produced them,
and habit did the rest — not from a criterion. Standardising costs roughly 250–400 MB of
RAM and a couple of GB of disk per guest for its own kernel and OS; across a target fleet
that is a few GB against a cluster of ~130 GB. Three things buy that back:

- **One guest type is one of everything else.** One bootstrap path, one backup story, one
  set of gotchas, one answer when something behaves oddly. Two types mean every playbook,
  runbook and debugging session opens with "which kind is this?" — exactly the tax this
  rebuild exists to stop paying.
- **Containers-in-containers is a permanent tail of friction.** Docker inside an LXC needs
  nesting and drags along overlayfs-on-ZFS quirks, fuse mounts needing explicit config, and
  apparmor edge cases. Docker in a VM simply runs. Where services are delivered as compose
  stacks (`build-and-deploy.md` §7), the container host should not itself be a container.
- **Isolation is a real difference, not a theoretical one.** An LXC shares the host kernel,
  so a kernel vulnerability is a host compromise; a VM escape requires a hypervisor exploit,
  a rarer and harder class. This is decisive for anything internet-facing and merely
  prudent elsewhere.

**Hardware forces the choice in one direction only.** PCI passthrough — a GPU, an HBA — and
any guest needing its own kernel or a non-Linux OS can only be a VM. Nothing forces an LXC.

**The exception clause.** An LXC MAY be chosen where density genuinely decides the outcome —
a workload whose overhead is a material fraction of its host's budget — or where a workload
cannot function in a VM. The reason is stated with the declaration, so a reader learns why
this guest differs without having to reconstruct it. An exception nobody wrote down is
indistinguishable from an accident, and the fleet this rule replaces was built from exactly
those.

Binds at birth (§7.4): existing LXCs keep their form until their service is reborn.

---

## 2.2 Sizing a new guest

A service nobody has run before starts at **2 cores / 4 GB / 32 GB** and is adjusted from
measurement. Sizing is not negotiated per service in advance; it is a starting point plus a
discipline.

**Start small on RAM, because the errors are not symmetric.** Undersizing announces itself —
the service is slow, or it dies — and the fix is a config change and a restart.
Oversizing is silent and permanent: nobody revisits a guest that is not complaining, so the
excess is taken from every other guest on that node forever. In a cluster where §2's budget
leaves little slack, that is the expensive mistake.

**Cores are shared; RAM is committed.** A hypervisor timeshares cores, so allocating more
than a guest uses costs little. Allocated RAM is unavailable to everything else whether the
guest uses it or not. Treat the two asymmetrically: be relaxed about cores, deliberate about
memory.

**Disk is sized for the data path, not trimmed.** Growing a disk is routine; shrinking one is
genuinely painful. Disks are **thin-provisioned**, so a declared size is a ceiling rather
than a reservation — a 32 GB disk consuming 8 GB occupies 8 GB. Generous sizing is therefore
close to free, **while the node's thin pool has headroom**. It is not free when the pool is
oversubscribed: allocation succeeds, writes fail later, and the failure lands on whichever
guest happens to write next rather than the one that was overprovisioned. A node's pool
headroom is a real constraint to check before sizing generously, not an accounting detail.

**Bulk content does not live on a guest disk** (§3.1), so a media-class service is not sized
for its library — only for its state.

---

## 3. The storage-dependency test

Before placing anything: **does this service survive a TrueNAS outage?**

- **No →** it is already inside node-1's failure domain. Placing it on node-1 costs no
  additional blast radius and reclaims the node's idle memory.
- **Yes →** placing it on node-1 surrenders a property it currently has. Place it elsewhere.

**Three limits, and they matter:**

- **It waives the blast-radius objection only.** Resource fit still gets a vote. A node with
  one free core does not become the right home for CPU-sustained work merely because the
  failure-domain argument is neutral.
- **Dependency is not binary.** Hard-down (node-1 dies) and degraded (pool fails, TrueNAS VM
  crashes, host stays up) are different. Immich elsewhere still accepts queued uploads and
  serves cached thumbnails during a degraded-tank event; paperless still serves its local DB
  and search. Co-locating converts *degraded* into *dead* for that class. Accept it only
  where degraded-mode value is genuinely low.
- **Blast duration scales with tenant count.** Every disk-replacement cycle on node-1 now
  takes its whole tenant list down and restart-storms them against a NAS that imports its
  pool last. This is a structural concern, not hypothetical — it re-fires with every
  disk swap the mirror needs.

**Corollary — spend isolation only where survival is useful.** Nobody needs Bookstack or
Homarr up while the NAS is down; isolating them buys a property no one would use. Isolation
is spent on: git, identity, control, observability, home automation, public ingress, backups.

---

## 3.1 Where a service's data lives

Data location is not a per-service preference. **It decides what backs the data up**, and
getting it wrong produces the opposite of the intended result silently. Three classes, and
one non-class:

| Class | Lives | Protected by |
|---|---|---|
| **Service state** — config, database, anything needed to reconstruct the service | inside the guest | the guest's own backup |
| **Bulk content** — media libraries, photos, documents | on the NAS over NFS | the NAS's own protection |
| **Dedicated physical storage** — a drive installed for one purpose | the drive in that host's chassis | that drive's own arrangement, which is often deliberately nothing |
| *(derived/cache — transcodes, thumbnails, indexes)* | inside the guest | **nothing, by design** — it MUST be reconstructible |

**State is local. Bulk is NFS.** This is the lab's long-standing practice and it holds for
every media-class service — the split runs cleanly through them: an application's database
and config sit with the application, its library sits on the NAS.

**Databases MUST NOT live on NFS.** Network file locking and database durability
assumptions do not survive each other; the failure is silent corruption, not an error.

**Nothing lives anywhere else.** A stray host path outside these classes is how data ends up
in no backup at all — the state is neither in the guest (so the guest backup misses it) nor
on the NAS (so the NAS's protection misses it), and nobody discovers which until a restore.

### The invariant

**A service's data location MUST agree with the storage-dependency test (§3) that placed
it.** If a service was placed on the grounds that it survives a NAS outage, and its state
then lives on NFS, the placement was a fiction and the test result is void. Placement and
data location are one decision, not two.

### Dedicated physical storage inverts placement

The first two classes follow from placement. The third reverses it: **a drive installed in
one chassis pins its service to that host**, which is why those appear in §1's hard
constraints rather than being derived here. Moving such a service means physically moving a
drive, and the storage-dependency test does not apply — there is no choice to test.

Services in this class often have **no backup by design**, and that is a legitimate
position rather than an omission — surveillance footage is voluminous and low-value per
byte, and a backup server's own datastore cannot meaningfully back itself up. What is
required is that the absence be deliberate and stated, never discovered.

### This is already declared

A stack's compose file states its mounts. That volume list **is** the declaration of where
its data lives — no separate key is added to say it again, per `build-and-deploy.md` §7.1.
Any future check that data location agrees with placement reads the compose file, because
that is where the fact already lives.

---

## 3.2 Startup order

**Every guest declares a startup tier in its terraform definition.** Proxmox honours it
natively, so the order survives a reboot nobody supervised — which is the only kind that
matters, because a power event does not wait for an operator to sequence it by hand.

| Tier | What starts | Why here |
|---|---|---|
| 1 | Storage and network foundation | Everything that mounts or resolves depends on it |
| 2 | State and identity — the knowledge layer, authentication | Services authenticate and record against these before they are useful |
| 3 | Control plane | It acts *on* the fleet, so it starts after what it acts on |
| 4 | Applications | The tenants, in any order among themselves |
| 5 | Agents and executors | Last: an agent that starts before the lab is up spends its first minutes diagnosing a lab that is merely still booting |

An undeclared tier is a defect, not a default. A guest with no declared order starts
whenever the hypervisor happens to reach it, which is stable until the day it isn't.

### 3.2.1 What a tier cannot do

**Tiers order guests within a node. They do not order across nodes** — each hypervisor
starts its own guests independently and has no view of another's progress. A dependency
that crosses nodes (a container host on one node mounting storage served from another) is
therefore not solved by a tier and MUST NOT be assumed to be.

Two things close that gap, and both are required:

- **Services tolerate an absent dependency at boot.** A mount that is not yet available, an
  API that is not yet answering — the service retries rather than starting degraded. This is
  the only mechanism that works when node boot order is genuinely concurrent.
- **A full-cluster restart is a sequenced human act.** Bringing the whole lab up follows the
  tier order *across* nodes — storage node first, and so on — because no automation
  enforces it. This is a procedure, not a rail.

The failure this prevents is specific and quiet: a guest that boots before its storage is
served does not fail loudly. It starts, finds an empty mountpoint, and writes to local disk
(§3.1) — filling a boot volume with data that belonged on the NAS, discovered days later.

---

## 3.3 Log retention

**Logs are kept 90 days, queryable, on the observability guest's own disk.**

Ninety days answers the question short retention cannot: *has this been happening all
along?* Debugging last night's failure needs days; recognising a slow-onset pattern — a disk
degrading, a service that has been restarting quietly for weeks — needs months. Retention
costs **disk**, not memory (§9), and at this fleet's volume that is a few GB, so the longer
window is close to free.

**Logs are not archived off the log tier.** Moving old data to bulk storage looks like
thrift and produces something nobody can use: chunks that are no longer queryable and would
have to be re-ingested to read, which nobody does mid-incident. Either data is searchable or
it is not; a compressed copy of the truth that cannot answer a question is not retention.

### 3.3.1 Labels are a fixed set; detail lives in the line

Log volume is cheap; **label variety is not**. Every distinct combination of labels creates
a stream the log tier tracks in memory, so labelling by anything that varies per event —
a request id, a user, a path — turns a bounded index into an unbounded one and pressures
memory regardless of how long data is kept.

Label with a small, fixed set: **host, service, level**. Everything else belongs in the log
text, where it remains searchable and costs nothing to index. This is the variable that
actually threatens the observability guest's memory (§9); retention is not.

---

## 4. VLAN model

| VLAN | Meaning | Contents |
|---|---|---|
| Untagged LAN | Trusted human endpoints | Workstations, laptops, phones, the gaming VM. No server infrastructure by default. |
| 10 DMZ | Public ingress only | dmz-traefik. Nothing else. |
| 12 Untrusted | Vestigial — retiring, no target tenants | None. Not a placement option for any target service. |
| 20 Services | User-facing apps, reachable via public ingress | media, public-apps, platform, Immich, staging, Piperbird |
| 30 IoT | Lower-trust embedded devices | Cameras, smart-home hardware. Controllers stay on trusted networks and initiate inward. |
| 40 LocalOnly | Private household apps + agent knowledge | brain/able, private-apps, HA, Scrypted, Frigate |
| 50 Administration | Privileged control planes | Proxmox/TrueNAS/PBS management, Omada, internal Traefik, dumont, observability |

Reachable from the internet through Traefik **does not** mean DMZ membership — application
containers stay in 20; the DMZ holds the proxy and nothing else. Management interfaces move
to 50 even where the data path does not; TrueNAS data traffic need not follow its management
interface.

---

## 5. Accelerator placement

There is no scarcity to arbitrate. Quick Sync exists on both node-1 and node-4, at the same
generation, and a single UHD 630 handles several concurrent 1080p transcodes alongside camera
decode.

- **Media transcoding → node-4's UHD 630.** This is what retires node-2's GTX 750 Ti and the NVIDIA
  DKMS/kernel-pinning maintenance with it.
- **Immich thumbnailing → node-1's P630.** Low duty cycle, and it defuses the only real
  resource objection to Immich living on a one-core node.
- **Frigate needs no accelerator, so it stays where its drive is.** Object detection is not in
  real use — Frigate is functioning as an NVR, which is an I/O workload, not a vector one. Its
  `device: CPU` OpenVINO pin is a leftover from its time on node-5 and costs nothing today
  beyond wasted cycles on a node with no iGPU and no AVX2. The detector could be disabled
  outright to reclaim them.

Frigate's placement is therefore settled by *absence of reason to move it*, not by capability.
Relocating it means physically moving a 2 TB drive for no performance gain. Revisit only if
detection becomes a real requirement — in which case the choice is a Coral TPU in node-3 versus
moving the drive to a node with an iGPU — or if node-3 needs relief, where Frigate is the one
tenant with a clean exit.

---

## 6. Host mapping

### node-1 — storage, storage-bound workloads, and the P630

```
node-1  (4C / 62.6 GB / UHD P630)
├─ TrueNAS            [Admin]        pinned — 3C / 24 GB
├─ immich             [Services]     library on tank; P630 for thumbnails
├─ paperless          [LocalOnly]    documents on tank
├─ public-apps        [Services]     bookstack, tandoor, privatebin, piperbird
└─ private-apps       [LocalOnly]    finances, homarr
```

`staging` (the SaaS dev mirror) keeps its own VM — never-automate parity
with prod outranks consolidation. `rackpeek` is slated for retirement, and `obsidian-sync` +
`vault-ingest` fall with vault-lxc's full retirement (#726) — leaving private-apps as
finances + homarr.

The largest memory pool and the fewest cores. Everything here is either already
storage-dependent or low-stakes enough that isolation would buy nothing. Nothing is placed
here for its CPU; Immich is placed here for its *GPU*.

**Do not add:** anything that must survive a storage outage, anything CPU-sustained without
an accelerator, the log tier, primary agent execution.

### node-3 — agent, knowledge, control, household

```
node-3  (8C / 16T / 31.3 GB)
├─ brain-able         [LocalOnly]    brain-api, postgres, qdrant, able, encom, workers
├─ dumont             [Admin]        control plane (able D41): gitea runner, terraform, ansible,
│                                    semaphore, portainer, the wrapper, the trigger host
├─ jarvis (interim)   [LocalOnly]    shift floor until node-4's upgrade — see §6 node-4
├─ frigate            [LocalOnly]    NVR — 2 TB surveillance drive is in this chassis
├─ home-assistant     [LocalOnly]    moved off node-1
└─ scrypted           [LocalOnly]    follows HA — same trust posture
```

Eight real cores and the most headroom in the cluster. No iGPU and no AVX2, so nothing
*vectorised* belongs here — which is fine, because nothing placed here is: Frigate is doing
NVR I/O, not detection.

Roughly 27 of 31.3 GB committed, making this the second-tightest budget after node-2. Frigate is
the tenant with a clean exit if relief is ever needed — it costs one drive relocation.

**Interim tenant: jarvis** (4C / 6 GB, VLAN 40, node-3-ssd) until node-4's SSD + RAM upgrade
lands. Built here first because the terraform rail already targets node-3 and the split is
urgent security work (able D35/D36); relocating later is a manifest re-apply, not a migration.
While jarvis is resident, node-3 runs at the edge of its budget — that is accepted as
temporary, and it is the reason the node-4 upgrade is the very next hardware step.

**dumont stays with the agent, deliberately.** Splitting them buys recovery *speed*,
not recovery *possibility* — the irreducible recovery root is the repo on node-2, PBS on node-2,
the Proxmox API on each node, and a human at a workstation, all of which survive an node-3 loss
regardless. Meanwhile every alternative host puts the crown-jewel credentials (Terraform's
Proxmox token, Ansible's fleet-wide SSH keys) on a hypervisor that also carries either public
ingress or the torrent stack. A speed gain does not outrank that trust boundary.

### node-2 — recovery, identity, observability

```
node-2  (4C / 15.6 GB, new SSD)
├─ platform           [Services]     gitea, authentik, zammad
├─ internal-traefik   [Admin]        LAN service ingress
└─ PBS                [Admin]        datastore = 2× 3 TB HDD mirror, separate from the LVM
```

The recovery kit: the repo you rebuild from, the identity everything authenticates against,
and the backups. Away from the agent (node-3) so an agent failure leaves all three intact.

**Observability deliberately does not live here.** Concentrating git + identity + backups +
monitoring on one node meant a node-2 loss took away both the means of recovery and the ability
to see what happened. Monitoring moves to node-4 (below) so that each node's loss leaves the
other half of the diagnosis-and-repair pair standing.

**The backup separation requirement is already satisfied in hardware.** PBS writes to a
dedicated 3 TB mirror, not to the guest LVM — so a node-2 SSD failure cannot take Gitea and
Gitea's backups together, and the pair is redundant on its own. The new SSD purchase is sized
for guests only; PBS imposes no capacity requirement on it.

Roughly 4 GB platform + 1 GB internal Traefik + 4 GB PBS + ~1 GB host on 15.6 GB — comfortable
now that observability has moved, with real headroom for Authentik and Zammad to grow. PBS
verify/GC is the periodic job most likely to saturate this node's four threads, so headroom
here is sized with that in mind.

If relief is ever needed, **PBS is the expensive piece to move, not the cheap one** — its
datastore is two physical 3.5" drives. Relocate platform first.

### node-4 — media, observability, and the executor

```
node-4  (6C / 12T / 32 GB, new SSD, UHD 630)
├─ media              [Services]     plex, jellyfin, seerr, tautulli, *arr, qbittorrent,
│                                    gluetun, zurg, rd-blackhole, audiobookshelf,
│                                    audiobookrequest, kavita
├─ debrid-mount       [Services]     follows media — it is the mount feeding the stack
├─ observability      [Admin]        prometheus, grafana, loki, kuma, scrutiny, blackbox, pve-exporter
└─ jarvis             [LocalOnly]    autonomous executor (able D36) — golden home; interim on node-3
```

The iGPU makes it the media node. Observability joins it because the two are the design's
most survivable pair: losing node-4 costs streaming and visibility, and nothing that is required
to recover anything. Roughly 8 GB media + 6 GB observability + 6 GB jarvis on 32 GB — Loki
retention and cardinality is the variable to watch.

**Jarvis** (able D36) is the unattended-work executor: all scheduled timers and autonomous
remediation move to it, able becomes the attended workbench, and presence becomes true by
construction. It lands here so the diagnose-and-act pair (observability + executor) survives
together — specifically, it survives an **node-3** loss, which is exactly when an unattended
fixer is worth having. It is cattle with allow-list-from-zero and no durable state, so the
least-proven hardware in the cluster is an acceptable host: a node-4 failure costs a
manifest re-apply, nothing more.

Nothing privileged and nothing internet-facing shares this hypervisor with the torrent stack —
Jarvis holds only its own narrow per-job credentials, never able's reach.

### node-5 — gaming, and the public edge

```
node-5  (8C / 16T / 31.3 GB, RTX 2070S)
├─ gaming-vm          [LAN]          24 GB — 28.8 of 31.3 committed with overhead
└─ dmz-traefik        [DMZ]          public ingress — 1 core, 512 MB
```

**Public ingress belongs on the most isolated node in the cluster.** dmz-traefik is the single
point of failure for all 15 externally reachable services, and every other candidate host
would couple it to something: to media (its outage compounds theirs), to the crown-jewel
credentials on node-3 (a trust-boundary violation), or to the recovery kit on node-2. node-5
carries only a Windows gaming VM. Ingress failure here is genuinely independent of everything
it fronts, which is the property worth buying for a component that many services sit behind.

The obvious objection — that gaming reboots would blip every public hostname — does not hold:
restarting *the gaming VM* does not restart *node-5* — the host and its gaming guest are independent
restart domains. It does not reboot more often than any other node.

The cost is 512 MB against a ~2.5 GB reserve and one thread of sixteen. The reserve remains
real for compute and nearly nonexistent for memory; any *further* tenant means reducing
the gaming VM's allocation.

---

## 7. Identity — names and numbers

A VMID is not an arbitrary serial. It encodes three facts — **node, class, address** — and
MUST be read as `NCYY`.

### 7.1 Node — the thousands digit

| Node | Block |
|---|---|
| node-1 | 1000–1999 |
| node-2 | 2000–2999 |
| node-3 | 3000–3999 |
| node-4 | 4000–4999 |
| node-5 | 5000–5999 |

A guest's VMID MUST fall inside its node's block. VMIDs are not portable: a guest that
moves nodes is **reborn** with a new VMID in the destination block. A guest holding another
node's number is a defect, not a variation. A node joining later takes the next free block,
recorded here at that time.

### 7.2 Class — the hundreds digit

The class digit means the same thing on every node.

| Digit | Class |
|---|---|
| x0yy | node-local infrastructure; reserved |
| x1yy | agent + knowledge plane |
| x2yy | platform / identity |
| x3yy | media |
| x4yy | apps |
| x5yy | ingress / network |
| x6yy | observability |
| x7yy | storage |
| x8yy | household |
| x9yy | scratch / ephemeral / test — reclaimable without ceremony |

### 7.3 Address — the final two digits

**The last two digits MUST equal the final octet of the guest's IP.** `3162` is
"node-3 · agent plane · host `.62` on the agent-plane subnet": placement, purpose and
address from four digits, with nothing to look up.

Two consequences follow, and both are rules:

- **Guest addresses MUST live in `.01`–`.99`** on their subnet — two digits cannot express
  `.100` or above. `.00` is the network address and is never assigned. This reserves
  `.100`–`.254` for gateways, hardware, reservations, and anything not born through the rail.
- **Uniqueness is self-enforcing.** Two guests cannot share an IP, therefore cannot share a
  VMID suffix on the same subnet. No allocation registry exists or is needed: the address
  *is* the allocation.

### 7.4 Binding and conformance

This rule binds **at birth**. Nothing is renumbered to satisfy it — VMIDs cannot be edited
in place, and every service is reborn through the rail during the migration
(`build-and-deploy.md` §1). A guest keeps a non-conforming number until its service is
reborn; that is the mechanism, not an exception to it.

The scheme is wholly machine-checkable — for any guest, `vmid // 1000` MUST map to its
node, `(vmid // 100) % 10` to its class, and `vmid % 100` MUST equal its IP's final octet.
`GRID.md` §1 is where such invariants live.

### 7.5 Names are labels, not descriptions

A name identifies a thing; it does not enumerate what the thing contains. **§6 is
authoritative for what a guest holds, and a reader MUST NOT infer contents from a name.**
`media` means "the guest §6 defines as media" — not "everything mediaish in the lab", which
is why photos living in their own `immich` guest is a placement fact and not a naming
violation.

The alternative — names self-describing enough never to overclaim — ends at
`media-video-audio-books` and degrades with every tenant added. Names stay short; §6 stays
authoritative.

Form: **lowercase, hyphen-separated, no type prefix.** `frigate`, never `lxc-frigate` or
`Frigate`. A type prefix bakes an implementation detail into a forever-name and is already
falsified in practice — several LXCs carry no prefix, and a guest converting LXC→VM would
otherwise need renaming for a reason unrelated to what it is. Type is metadata; identity is
not.

**One name, everywhere.** Guest name = brain slug = stack directory = container name = DNS
label. §7.2 already requires the stack directory to equal the container name; this extends
the same discipline outward, so a service is one greppable string across the whole lab.

Like a VMID (§7.4), a name **binds at birth**. Nothing is renamed to satisfy this rule; a
rename is a rebirth.

### 7.6 Where a name comes from

| The guest is… | Its name is… | Examples |
|---|---|---|
| a single third-party service | that service's own name | `immich`, `paperless`, `frigate`, `gitea` |
| several services sharing a tenancy | the tenancy-group name §6 assigns | `media`, `public-apps`, `private-apps`, `observability` |
| **something we built ourselves** | **§7.7 — the Tron convention** | `brain`, `dumont`, `jarvis`, `encom` |

### 7.7 What we build is named from Tron

**Anything authored in this lab — a host, a service, a tool — takes its name from the Tron
universe** (Zak, 2026-08-12). Adopted software arrives with a name of its own; software we
write does not, and without a stated source every original name becomes an ad-hoc decision
made differently each time.

The convention is already the practice, not a new imposition: `flynn`, `dumont`, `jarvis`,
`encom`, `brain` — and the physical nodes' own names, genericized in this public copy —
every machine and tool of our own making draws from it.

Choose a name whose *character* fits the thing's role where the lore offers one — the
convention is a source of names, not a costume, and a name that fights what the thing does
is a worse name than a plain one. Nothing is renamed to comply (§7.5); this binds what is
built next.

---

## 8. Failure-domain matrix

| Node lost | Lost | Surviving |
|---|---|---|
| node-1 | storage, photos, documents, public-apps, private-apps, **and media playback** (libraries are NFS from tank) | agent, control, git, identity, monitoring, home automation, cameras |
| node-3 | agent + knowledge, control plane, home automation, cameras | storage, git, identity, monitoring, media, ingress |
| node-2 | git, identity (SSO lab-wide), backups | storage, agent, control, monitoring, media, ingress, home automation |
| node-4 | media, monitoring, autonomous executor | storage, agent, control, git, identity, ingress, home automation, cameras |
| node-5 | gaming, **public ingress** | the entire internal lab |

Deliberately kept apart:

- **git ↔ agent** (node-2 / node-3) — the recovery source survives the agent
- **observability ↔ agent** (node-4 / node-3) — monitoring survives to explain an agent failure
- **observability ↔ git and backups** (node-4 / node-2) — losing the means of recovery and the
  ability to see what happened are now separate events
- **crown-jewel credentials ↔ public edge** (node-3 / node-5) — the trust boundary
- **public edge ↔ everything it fronts** (node-5 / all) — ingress failure is independent
- **backups ↔ the storage they protect** (node-2 / node-1)

Accepted couplings, named rather than buried:

- **agent ↔ control ↔ household ↔ cameras** (all node-3) — the heaviest remaining concentration,
  and the one to revisit first if a sixth node ever appears. Acceptable because git, identity,
  backups, monitoring and storage all survive it: node-3 is rebuildable from artifacts that
  outlive it.
- **git ↔ identity ↔ backups** (all node-2) — the recovery kit on the oldest CPU in the cluster.
  Partially mitigated in hardware: PBS's datastore is a dedicated 3 TB mirror off the guest
  LVM, so a guest-disk failure loses the repo but not its backups, and the backup media is
  redundant on its own. A whole-node loss takes both until node-2 is rebuilt, but the drives
  survive and can be attached elsewhere.
- **Authentik is a lab-wide SPOF.** node-2 down means login is broken for every SSO-protected
  service, including ones that are themselves healthy. Accepted deliberately; it is the
  strongest reason node-2 must keep headroom.
- **media ↔ observability ↔ executor** (all node-4) — the most survivable grouping in the
  design. Losing all three costs streaming, visibility and unattended remediation — and
  nothing required to recover anything. The executor is stateless cattle; it returns with a
  manifest re-apply.
- **agent ↔ executor split across nodes** (node-3 / node-4) — an node-3 loss leaves the unattended
  fixer and monitoring alive; a node-4 loss leaves the attended workbench alive. The agent
  plane never dies whole.

**Hardware provenance as a placement input:** the two heaviest concentrations land on the
oldest CPU (node-2, 2014 — the recovery kit) and the newest-assembled machine (node-4 — new SSD,
new RAM, no uptime history). Neither is ideal. node-2's concentration is the one to watch.

---

## 9. Open items requiring a decision or a measurement

1. **PBS datastore capacity accounting.** The separation requirement is satisfied — a
   dedicated 2× 3 TB mirror, off the guest LVM. Worth reconciling whether the datastore is
   using the full usable mirror or only a partition of it; if only a partition, there is
   headroom available for longer retention at no cost.
2. **Frigate's detector is running for nothing.** Detection is not in use, but OpenVINO is
   still pinned to `device: CPU` on the cluster's only node without AVX2. Disabling it
   reclaims cycles on the second-tightest node with no loss of function.
3. **Immich resource behaviour** under a real library before its allocation is fixed.
4. **Loki retention and cardinality** — two separate costs, routinely conflated.
   *Cardinality* (the number of distinct label combinations) drives **memory** and is the
   variable most likely to pressure observability's share of node-4's 32 GB; it is a function
   of label hygiene, not of how long data is kept. *Retention* drives **disk** and is close
   to free in memory terms. A retention policy therefore answers "how far back can we
   look"; it does not answer "will observability fit".
5. **Whether debrid-mount still needs its own guest** once media is on node-4.
6. **Whether debrid-mount's storage path survives the media move to node-4** — the fuse mount's
   behaviour across the relocation is untested and decides whether it keeps a guest at all.

---

## 9.1 Gates match what they intercept

Each actor class carries the one gate that can see what it does. These are not layers of
the same control and MUST NOT be duplicated onto each other:

| Actor | Nature | Gate | What it intercepts |
|---|---|---|---|
| able | an LLM holding broad reach | the policy hook — Gate A/B/C (`agent-access.md` §2) | **intent**, before a tool call executes |
| jarvis | an LLM holding no credentials | the wrapper's closed verb catalogue (`agent-access.md` §3–§4) | **capability** — it can only ask for the ratified verbs |
| dumont | deterministic code, no LLM | git review + the `[apply]` ceremony (`build-and-deploy.md` §3) | **change** — the code cannot be altered unreviewed |

A policy hook is a harness feature: it intercepts an LLM's tool calls. dumont runs no LLM,
so a hook there would sit in front of nothing — its equivalent control is the wrapper it
already hosts, which gates at the point of execution because it is the thing holding the
credentials. Adding a second hook-shaped control to dumont would guard nothing while
presenting as protection, which is worse than absent.

---

## 10. Control and deployment

> **See `build-and-deploy.md` for the operational detail** (added 2026-08-12): the rail end
> to end, the `[apply]` gate, check-mode discipline and its documented exceptions, theGrid D4 pens vs
> printouts, stack placement, and Semaphore's host-by-host retirement. This section states
> the *shape*; that chapter states the *rules*. Where they differ, the chapter is
> authoritative — report the conflict, don't reconcile it (`README.md`: "Where a brain
> decision and this directory disagree, that is a defect to be reported, not a choice to
> be made").

```
Human/Agent intent → Git → Gitea → infra runner
                                    ├─ Terraform → Proxmox   (existence, CPU, RAM, disks, VLAN)
                                    └─ Ansible → guests      (packages, users, SSH, Docker, hardening)
                                                    ↓
                                            Compose repo → deployment
```

Terraform owns infrastructure and **generates** the Ansible inventory — inventories are
derived, never authored. Ansible owns host configuration. Compose in git owns service desired
state, one folder per stack in a monorepo. Terraform state must live somewhere persistent and
shared once CI rather than a workstation executes it.

**Runtime operations are not GitOps.** Restarting Plex, rebooting a guest, pulling logs,
remounting storage:

```
agent → wrapper (dumont) → Proxmox API / Docker API / SSH
```

The wrapper exposes a closed verb catalogue; `agent-access.md` §3 is authoritative for
which verbs exist and §4 for how they are reached. Direct SSH is an escalation path, not
the default interface. Agents hold named capabilities, never credentials.

---

## 11. Secrets

**Infisical is the store.** Credentials are held and delivered by **workload identity**:
each host in the pull class holds its own machine identity and fetches with Infisical's
native tooling; hosts in the push class receive secrets from ansible at deploy time and hold
no standing credential; jarvis holds none, ever.

`secrets.md` is authoritative for this domain — see `secrets.md` §3 (delivery mechanisms),
§4 (who pulls, who is pushed to, who never), and §5 (scoping). This section MUST NOT restate
those rules; it exists only to place secrets within the architecture.

Building a brain-native secret store remains **rejected** (RC-21): the lab adopts the
vendor's machine-facing tooling rather than reimplementing a store it would then own.

---

## 12. Monitoring and agent data flow

```
infrastructure/services → prometheus / loki / probes → APIs → able → brain
```

Brain holds what should exist, relationships, history, policy. Prometheus and Loki hold what
is happening now. Able combines them, consuming monitoring through APIs rather than shared
databases or filesystems. Monitoring stays physically separate from brain/able so an agent
failure remains diagnosable.

---

## 13. Portability

The portable unit is the **stack**, not a container.

```
management-stack/  ├─ able ├─ brain-api ├─ brain-ui (encom) ├─ postgres ├─ qdrant ├─ workers
```

> Anything the agent generates must remain understandable and operable without the agent.

Terraform stays Terraform. Ansible stays Ansible. Compose stays Compose. Git stays Git.

---

## 14. Remote access

```
Tailscale → OPNsense → firewall policy → destination VLAN
```

Tailscale runs on OPNsense directly; the legacy VPN LXC is retired. Remote traffic enters at the
same device that enforces VLAN policy.

---

## 15. Summary

```
node-1   = storage, everything already dependent on it, and Immich on the P630
node-3    = agent (attended), knowledge, control plane, household, cameras
node-2     = git, identity, backups          (the recovery kit)
node-4     = media (Quick Sync) + observability + jarvis (autonomous executor)
node-5  = gaming VM + public ingress        (the most isolated node holds the edge)
```

```
LAN = trusted human endpoints · 10 = public ingress only · 20 = user-facing services
30 = IoT · 40 = private apps + agent knowledge · 50 = management, control, monitoring
```

> Collapse by shared trust, lifecycle, and resource profile. Split where privilege, hardware,
> recovery, or failure isolation gives a concrete benefit — and only where the surviving
> property is one somebody would actually use.

---

## 16. Migration plan

**Execution of this plan is the lowest-priority work in the lab** — with one exception: the
Jarvis split, which is security work wearing a migration's clothes and goes first. Everything
else waits its turn behind the SaaS and normal operations. Steps are ordered so that each
one makes the later ones cheaper; none of them block on a step after their own.

1. **The dumont + jarvis arc** — the one urgent item (able D35 found three unleashed paths to
   prod; able D36/D41 are the fix). Split into three sub-steps, per able D41's bootstrap resolution
   (the self-hosting compiler pattern — the old rail's last act is building its successor):
   - **1a — Bootstrap dumont**: the legacy rail (Semaphore on docker-host-a) terraform-creates
     the control-plane VM — clean Debian, VLAN 50, on node-3. Baseline; install gitea runner +
     terraform + ansible; **self-adoption** (dumont imports its own terraform state and
     manages its own definition thereafter). The legacy creation path retires — Semaphore
     never births another guest.
   - **1b — Jarvis born through the new door**: a git commit to dumont's repo creates
     jarvis (interim: node-3, 4C / 6 GB, VLAN 40, node-3-ssd). **Jarvis's birth is the
     end-to-end acceptance test of the GitOps rail.**
   - **1c — The handover**: wrapper v1 + trigger host on dumont (able D38), timer-by-timer
     migration with parallel-run verification, then **verify able runs zero unattended
     units**. Done means checkable-done.
   Under the wrapper model jarvis holds zero host identities — its one credential is its
   wrapper token; dumont holds the reach (able D38/D39).
2. **tank disk** (#476) — replace the tank's 4 TB member. Data integrity overrides this
   plan's own priority ordering; this step does not wait on the others.
3. **node-4 hardware** — ~500 GB SSD + 32 GB RAM (2×16; verify DIMM config first) in one
   physical session. Unblocks steps 8–10.
4. **node-2 SSD** — retire the DRAM-less SanDisk SSD Plus, the known latent node-killer.
5. **Tailscale → OPNsense** — retire the legacy VPN LXC. OPNsense work is Zak's hands by standing
   rule; able prepares and verifies.
6. **Declarative conversion** — playbooks write back to brain (#708), nightly fleet `--check`
   as the conformance report (#709), `docs/GRID.md` invariants (#707). Gated behind the
   the SaaS launch per the standing hold: no autonomous work on lab infrastructure
   outside the SaaS itself until the SaaS is fully done — live to real users with
   Stripe active, still in its invite-only phase — because subscription usage
   prioritization puts the LLM budget on the SaaS until it ships (Zak, 2026-08-09,
   grid-core D2). After this step, "move a stack" means "declare it elsewhere and apply"
   — which is why it precedes every workload move.
7. **VLAN cleanup** — the eight LAN-resident services and all management interfaces to their
   canon zones (§4).
8. **Media → node-4** + debrid-mount follows; retire the GTX 750 Ti and the NVIDIA driver
   maintenance with it. Gated on step 3; may run **ahead of step 6** as a classic PBS
   backup/restore migration — node-2's DRAM-less SSD is a live node-killer and that risk
   outranks ordering purity; the stack is adopted into git when step 6 lands.
9. **Remaining canon moves** — observability → node-4, **jarvis → node-4** (manifest re-apply, not
   a migration), HA + Scrypted → node-3, Zammad → node-2/platform, Immich → node-1/P630,
   dmz-traefik → node-5, internal Traefik → node-2. Cheap by now if step 6 is done.
10. **Cameras → VLAN 30** — last, per canon's own rule: do not block higher-value work on it.

Standing rules that govern every step: `--check` first (RC-11); verified backup before
anything destructive (RC-12); OPNsense and DMZ changes are Zak-in-the-loop only (RC-3);
one step at a time, each leaving the lab in a working state — this is a strangler-fig
migration, not a rebuild window.
