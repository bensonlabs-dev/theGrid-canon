# Knowledge — how the lab knows things

**Horizon: TARGET.** Ratified in grid-knowledge D1 (id 334, 2026-08-07) and D2 (id 353,
2026-08-09), theGrid D1 (id 364, 2026-08-10, the incident ledger), theGrid D2 (id 365,
2026-08-11, the golden monorepo — the declared half), and theGrid D3 (id 366, 2026-08-11,
memory). The Chronicler ruling lives in brain note 106 §VERB 8 (the verb-catalogue review
trail; the decisions it produced are the citable record — theGrid D5, id 368 — but the
ruling's own reasoning and Zak's canon line are only in the note). Implementation status
for this chapter lives in brain (project `thegrid`), never here — see `README.md` §2.3.

**Normative references:** `agent-access.md` (§§1–2, who is present and what presence
gates) · `secrets.md` (how a credential moves) · `build-and-deploy.md` §1, §5 (the golden
monorepo and D4 pens/printouts this document's §1–§2 build on) · `GRID.md` I-6, I-8, I-11,
I-12, I-13 (the machine-checkable expression of the claims made here) · `README.md` §0
(terms used throughout).

**This document answers a narrower question than its siblings.** `agent-access.md` sets
*who* is present (flynn / able / jarvis / dumont / brain) and what that presence gates.
`secrets.md` answers *how a credential moves* inside that architecture. `build-and-deploy.md`
answers *how a change gets from a commit to a running host*. This document answers *how a
fact gets from something true in the world into something the lab can act on* — the other
half of "how information is transmitted." `GRID.md`'s Layer 2 ("brain indexes — observed,
never asserted") and Layer 4 ("the record cannot rot") invariants — I-6, I-8, I-11, I-12,
I-13 — are the machine-checkable expression of the claims made here; this document explains
the *why* and the taxonomy those checks enforce, and does not restate their check text.

---

## 1. The Golden Rule: three classes of knowledge

**Every agent-facing fact is observed, declared, or narrative — nothing else, no fourth
class** (the Golden Rule — from Zak's requirement, 2026-08-09, that every fact be true
"because it reads FROM reality, or because reality is declared BY it," with narrative as
the deliberately non-authoritative third class; grounded in grid-knowledge D1 id 334 and
D2 id 353). This directory's own reading contract states the
sharpest form of it: **the present is never authored; the future is never observed**
(`README.md` §2.1). A hand-written document claiming to describe the present is
illegitimate wherever it lives; a plan that merely happens without ever having been
authored and ratified is not a plan, it is drift that got lucky.

**Observed — generated, never authored.** Present-state truth: brain polls the entity
graph on a timer, conformance runs report changed=0 or enumerate the delta, live probes
answer "is it true right now." This is `GRID.md`'s Layer 2 and Layer 3 territory (brain
mirrors the cluster — I-6; the config layer conforms — I-3; unattended work fires from the
shift floor — I-10). Nothing in this class is hand-typed as a fact-claim: grid-knowledge D1
(id 334) draws the line at the write mechanism, not the content — "observable state → brain
reconciles against reality on a timer" for anything a poller can reach, and "non-observable
structural facts → synchronous in-session brain writes at the moment of change" for
anything it can't (a decision record, a task, a note — captured through a disciplined verb
at the moment a fact changes, never narrated later from memory). Both halves are "observed"
in the Golden Rule's sense: neither is free prose, both are keyed to an entity or a
timestamp, both are structured enough that a machine can query them.

**Declared — authored, ratified, lives in git.** The pens. theGrid D2 (id 365) is the
mechanism: `Homelab/theGrid` is the golden monorepo, and "one commit births a service" —
terraform resource, inventory presence, playbook entry, compose stack, together, reviewed
as one diff. theGrid D4 (id 367, condensed in `build-and-deploy.md` §5) is the discipline
inside that mechanism: every policy fact is penned in the artifact closest to the thing it
governs, and any aggregate view is a rendered printout, never a second hand-maintained copy.
This directory itself is the other declared surface — target canon, authored and ratified,
governing the future rather than infrastructure directly. `README.md` §2.4 names the
relationship precisely: **"a brain decision is the record of a ruling; this directory is
the instrument of it."** A decision and its corresponding canon doc are two tiers of the
same declared fact, not two different classes — the decision is where a ruling gets made,
the canon doc is where it becomes binding on future work.

**Narrative — stories, never authoritative, never load-bearing.** The journal (§5). Prose
exists in the lab and always will — it is how a human reads what happened — but it is never
the record an agent queries to learn what is true, and it never substitutes for the store
that owns a fact. Zak's canon ruling on stories vs. data is quoted in full in §5, which
owns it; the short form: an agent never reads a story for information.

**The corollary, stated as enforcement rather than aspiration:** a fact that lives only in
prose effectively does not exist. `GRID.md` I-11 states the sharpest instance of it —
`resolve_incident` refuses to close an incident without a cause and a resolution, so "a
prose-only close is structurally impossible, not discouraged." The verb-review trail names
the general principle the same way: filing rules are "the one prose layer... where 'if it's
prose it doesn't exist' becomes enforcement" (brain note 106, theGrid D1 id 364). Every
section below is a worked instance of the same move: take a fact that used to only be
narrated, give it a structured home and a verb that refuses to accept it half-formed.

---

## 2. Where each kind of fact lives — the routing rule

Given a fact, exactly one store owns it. The rule is content-driven, not convenience-driven
— a fact does not get to live wherever an agent happens to be typing when it learns it.

| The fact is… | Lives in… | Written by… | Grounding |
|---|---|---|---|
| Present state of a host/service (IP, status, kernel, URL) | entity rows (hosts/services) | reconciler poll, or a synchronous PATCH the moment a fact is confirmed changed | grid-knowledge D1 (334) items 1–2; `homelab/CLAUDE.md`'s own brain-is-SoT section; `GRID.md` I-6 |
| An operational gotcha or reference tied to one entity | that entity's `notes_md` | in-session write when discovered | theGrid D3 (366) item 1 |
| A user/world fact (schedule, hardware, installed tooling) | brain people/host/service rows | in-session write | theGrid D3 (366) item 2 |
| Why we chose X | a **decision** | `record_decision`, ratified by Zak | theGrid D1 filing rules (364); `README.md` §2.4 |
| Something that should be done | a **task** (or reminder) | `add_task` — an incident may spawn one, never the reverse | theGrid D1 filing rules (364); theGrid D3 (366) item 3 (project residue) |
| Something is **wrong** | the **incident ledger** (§3) | `incident_open` / `incident_resolve`, refusal-gated | theGrid D1 (364) |
| Calibration on how to work with Zak | **memory** (§4), global, capped | `add_memory`, at correction time | theGrid D3 (366) |
| The day's narrative, a one-off worth noting in a human voice | the **journal**: margin (penned) + derived view + Chronicler (§5) | a human/attended margin line, or the Chronicler's job-scoped write | brain note 106 §VERB 8 |
| Policy/config that governs a host or service directly | **git** — the pen closest to the thing it governs | a reviewed commit through the rail | theGrid D2 (365), D4 (367) — see `build-and-deploy.md` §1, §5 |

**The corollary again, applied practically:** if an agent has just learned something and
the honest answer to "which row does this belong on" is "none, I'll just mention it in this
message" — that is the signal the fact is about to be lost, not evidence that no store fits.
Every content type above has exactly one home; "I'll note it in prose for now" is never one
of them.

---

## 3. The incident ledger (theGrid D1, id 364)

**The problem it solves, in Zak's own framing:** there was no easy way to say "plex went
down 3× last month and it was all drive mount issues, we should fix THAT" or "this was
solved before, follow that" — the information existed, but was "buried in whimsy details in
brain. structure lacking." An outage's history, narrated only in prose across scattered
sessions, is exactly the class of fact §1's corollary says effectively does not exist: it
cannot be aggregated, cannot be queried by entity or time, and cannot be recalled by
similarity — which is precisely why the journal is demoted to margin-plus-derived-view
rather than a place a fact can go to hide (§5).

**Schema — three tables plus a closed catalogue:**

- **`incidents`** — **one row per fingerprint, forever.** The case file: entity link
  (host/service, required), a one-line symptom, a content-derived fingerprint (never an
  upstream UUID), state, an optional `ticket_ref`.
- **`occurrences`** — one row per firing, with timestamp and source (Zammad, the health
  collector, dispatch, or a manual open). "Went down 3× last month" counts occurrences, not
  incidents — one ticket firing weekly is the pattern it looks like, not three separate
  cases.
- **`attempts`** — one row per claimed fix: when, by whom, cause (foreign-keyed to the
  catalogue below), a resolution write-up, and an outcome of `held` or `failed`. Cause and
  resolution live on the *attempt*, not the incident, because root cause is often
  discovered late — the record shows the honest trajectory (early attempts blaming
  config-drift, the one that actually held naming hardware) instead of one field
  overwritten to look more obvious in hindsight than it was.
- **`cause_catalogue`** — closed catalogue, open instances, the same ratified shape as
  D38's trigger-job pattern (`agent-access.md` §5). Adding a cause is a deliberate,
  described act, never free text typed at resolve time.

**Reopen-in-place, never a second ticket.** A recurrence after a resolve does two things to
the *same* row: `occurrences++`, and the prior attempt auto-flips to `outcome=failed`, with
state returning to `open`. Regression is a **derived** fact — computed from that flip, never
a state anyone declares — so one issue with several failed fix attempts reads as ordered
attempts on one case file: "a compendium of what DIDN'T work as much as a guide to what
did." One id, one read.

**Failed attempts are first-class records, not deleted noise.** An attempt with
`outcome=failed` stays in the ledger permanently — it is data about what has already been
ruled out, which is exactly the "or follow what was solved before" half of the original
problem statement.

**Refusal is the enforcement mechanism.** `resolve_incident` refuses to write without both
a cause (from the closed catalogue) and a resolution write-up; `open_incident` on a known
fingerprint increments rather than duplicating. The Zammad resolve scripts grew a required
`--cause` flag and now write the incident row in the same invocation they close the ticket
— a human-facing close and a structured close happen together or not at all (theGrid D1,
`GRID.md` I-11).

**How the wrapper verbs interact with the ledger** — stated here only at the boundary,
because the full verb catalogue belongs to `agent-access.md`, not this document: theGrid D5
(id 368) ratified `incident_open` / `incident_resolve` as two of the wrapper's five v1
verbs, and D38's dispatch pattern (`agent-access.md` §5) opens the incident *before*
spawning a worker, so an autonomous fix without a ledger row is structurally impossible, not
merely discouraged. **Never-automate targets are valid diagnose-and-open targets even
though they are never valid mutation targets** — Zak's extension, recorded in brain note
106 VERB 9: "almost ALL never-automate targets are labeled as such because they are mission
critical," so the wall constrains mutation, not observation.

**Filing rules — where a fact goes, by kind.** The filing rules are stated in §2 above,
not restated here; `GRID.md` §6 carries the checkable invariant that enforces them
(theGrid D1 names this material "destined for `GRID.md`" as a table alongside the
numbered invariants).

**Zammad's scope, for completeness:** correspondence only — email ingress, replies to
paying strangers, SLA clocks on humans who are waiting. It never grows into the incident
ledger; a mail-born ticket that is also a lab incident gets both a Zammad thread and an
incident row, cross-referenced by `ticket_ref` (theGrid D1, id 364).

---

## 4. Memory (theGrid D3, id 366)

**Memory exists for exactly one thing: how to work with Zak.** Everything else that used to
live in a "memory" file routes to its proper home per §2's table — that is the entire
ruling, stated by Zak at ratification: "memory exists for how to work with Zak. anything
beyond that is just data rotting that should be elsewhere."

**Why this isn't a fourth store.** An audit of 110 imported memory files found four content
classes wearing one costume, and three of them already have a home:

1. **References** (entity gotchas, API quirks) → the entity's own `notes_md`. A service
   gotcha stored as a "memory" is the parallel-store disease relocated, not solved.
2. **User/world facts** (schedules, hardware, installed tools) → host/person rows.
3. **Project residue** (revisit-afters, pending items) → tasks/reminders, per theGrid D1's
   own filing rule that "should be done" facts are tasks.
4. **Feedback — the only class that is actually memory.** Calibration learned at
   correction-time, too small and too raw for a durable rule commit but too costly to lose
   if a session repeats the same correction. This class alone is `scope=global`, injected
   into every session everywhere, capped, and runs a **graduation lifecycle**: cheap capture
   at correction time → periodic review → graduates into `CLAUDE.md`/RULINGS when it proves
   stable, or dies when superseded. The historical record already demonstrates the
   lifecycle working — several memories have already become RCs.

**What memory uniquely provides, and only this:** a write path cheap enough that a lesson
gets captured *at the moment of correction* — if recording it required picking the right
entity and doing ceremony, in practice it wouldn't happen, the same "cheap and mandatory"
requirement §3's ledger states for incidents — and a staging tier for Zak-calibration ahead
of ratification into something durable. Once a piece of feedback graduates, it stops being
memory and becomes a declared rule; memory is the antechamber, not a wing of the building.

---

## 5. The journal and the Chronicler (brain note 106 §VERB 8)

**The old shape — `journal_append` as a general verb — is retired.** The reasoning that
retired it: agents don't need to narrate, because structured records (entity rows,
decisions, tasks, the incident ledger) already capture floor work; and every one of those
rows is timestamped, so a day-view is *derivable* rather than hand-written. Hand-typed
summary lines — reconcile notes, digests, save-sweeps — were, in Zak's framing, "humans
doing a database's job."

**The new shape has three parts, none of them a place a fact can hide:**

1. **Margin** — the only *penned* content left in the journal: human or attended
   narrative one-offs ("storm knocked the power out"). Hand-entered, and deliberately
   small.
2. **Derived day-view** — code computes facts and counts from the day's timestamped rows.
   This is `GRID.md`'s own D4 invariant applied to the journal itself: a printout, never a
   second hand-maintained copy of what the structured stores already contain.
3. **The Chronicler** — one registered agent whose entire job is turning those derived
   facts into daily prose. It is explicitly narrated, not authoritative: "numbers by code,
   words by model" — the derived view supplies the facts and counts, the Chronicler
   phrases them and cites row ids (task #, decision D-n, incident #) so every sentence
   traces back to a record. The prose is a printout with flair, never load-bearing, and
   regenerating it is expected to change the wording without changing any fact.

**Zak's canon ruling on why this is legitimate agent work at all**, quoted in full because
it is the load-bearing sentence of this whole document: *"the floor doesnt journal. the
chronicler does. his lone job is telling the STORY of the homelab. A story is not data. A
story is not facts. An agent never reads a story for INFORMATION, they read it for
reference or to inform the reader (me)."* Narration passes the same razor applied
throughout theGrid's design ("routine work is code, not agents" — `agent-access.md` §5):
turning forty rows into a readable paragraph about the day is judgment, not a flowchart —
nobody can write tomorrow's story as code today. That is what makes it the rare daily job
that legitimately belongs to a model, immediately after a design pass that struck LLMs out
of most other jobs code should own.

**The write path is job-scoped, not general.** `journal_append` does not return to the
general wrapper catalogue; the Chronicler's own job definition carries the one grant to
write the day's entry, and nothing else may use it. The floor at large stays unable to
journal; exactly one registered narrator can.

**Ships DISARMED, arms only on Zak's explicit declaration.** The Chronicler is an
LLM-on-a-timer — a class the lab already ships disarmed by standing precedent
(residue-extract: "timer ships DISABLED pending Zak's explicit arming"). Designing and
building it costs nothing; running it daily on a schedule is a separate, deliberate act Zak
takes later, not something the build itself decides.

---

## 6. Practical guidance for an agent

**Finding out what is true right now.** Query brain (entity rows, decisions, tasks, the
incident ledger, notes); if brain doesn't have it or might be stale, run a live probe. Never
treat this directory, or any hand-written doc, as present-state truth — `README.md` §2.1
is unconditional on this point, which is why no chapter in this directory carries its own
present-tense status content at all; every chapter points here instead (`README.md` §2.3).

**Recording something new.** Route by §2's table: identify which of the nine rows the fact
matches, and write it there through that store's actual verb — `PATCH` an entity,
`record_decision`, `add_task`, `open_incident`, `add_memory` (global feedback only),
a journal margin line — not into a chat message, not into a scratch note, not into "I'll
mention it in my summary." If nothing in the table fits cleanly, that is itself worth
surfacing rather than defaulting to prose — an ungrounded fact is `GRID.md`'s own "fail-safe
for crust" pattern (a service with no pen yet is *ungrounded*, and the render tooling says
so explicitly rather than guessing) applied to knowledge instead of infrastructure.

**The drift contract.** If brain says X and a live probe or a runtime action says Y, update
brain immediately — never just report the discrepancy and move on. This is the same
discipline grid-knowledge D1 (id 334) builds into the architecture structurally rather than
leaving to habit: "non-observable structural facts → synchronous in-session brain writes at
the moment of change; policy hook detects 'mutated lab, never wrote brain' before exit." A
session that changes the lab's state without writing that change to brain has, by this
architecture's own definition, left a fact that now lives only in the transcript — exactly
the failure mode §1's corollary and theGrid D1's refusal-gated verbs both exist to make impossible
everywhere they've been built.

---

## 7. Implementation status

Implementation status for this chapter lives in brain (project `thegrid`), never here —
see `README.md` §2.3.

---

## Open questions

- **Whether "observed" cleanly covers brain's decision/task/note rows, or whether that is
  this document's own synthesis rather than a directly-ratified classification.** No single
  decision states "decisions and tasks are observed facts, not a third thing" in those
  words; this document infers it from grid-knowledge D1 (334)'s two write-mechanism classes
  (poll-reconciled vs. synchronous-structured) both sitting on brain's side of the
  observed/declared split, and from grid-knowledge D2 (353)'s framing of brain as an
  "index... over declared intent plus observed consumption." If that inference is wrong,
  the Golden Rule may need a fourth bucket, or "observed" needs its own ratified definition
  broader than "brain polls it."
- **The review cadence for memory's capped global feedback set is not fixed.** theGrid D3
  (366) names a "candidate: rides the September usage review, then quarterly" but marks it
  explicitly as a stress-test joint still open, not a ratified cadence.
