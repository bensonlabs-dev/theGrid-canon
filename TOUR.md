# TOUR — where to spend your first five minutes

This file is a map, not canon — every claim below is stated authoritatively in the
document it points to, and where this file and canon disagree, canon wins by the set's
own rules (`docs/README.md` §2).

---

## If you have five minutes

1. **`docs/README.md` §2 — the seven rules.** The reading contract the whole set obeys:
   the present is never authored, ratification isn't finished until it lands in canon,
   the documents are pure law with no history, deviation is a safety net and not a door.
   This is the governance idea the rest merely applies.
2. **`PROVENANCE.md`** — the part you haven't seen elsewhere: a verified,
   adversarially-audited record of which ideas the human originated, which were
   co-developed, and which belong to the AI agents — weaknesses documented beside
   strengths, because the operator asked for verification instead of credit.
3. **The two diagrams below.**

## The core idea in one picture

Every prior control asked *"is a human directing this right now?"* from inside a process
that cannot know. The ruling that replaced them: **presence becomes true by
construction** — separate environments per presence class, so a box's permissions derive
from *which box is executing*, never from runtime inference (`docs/agent-access.md` §1).

```mermaid
flowchart TB
    subgraph spectrum["The five-role presence spectrum — who is present decides what is possible"]
        direction LR
        flynn["<b>flynn</b><br/>SOVEREIGN<br/>the human's own hands<br/>no rails, full credentials"]
        able["<b>able</b><br/>ATTENDED<br/>human present, driving<br/>broad reach behind 3 gates:<br/>secrets / destructive / protected hosts"]
        jarvis["<b>jarvis</b><br/>UNATTENDED<br/>nobody present<br/>ZERO credentials —<br/>a closed catalogue of 5 verbs"]
        dumont["<b>dumont</b><br/>DETERMINISTIC<br/>nobody reasons here<br/>holds the keys, runs the rail,<br/>fires the triggers"]
        brain["<b>brain</b><br/>KNOWLEDGE<br/>nobody acts here<br/>observed state / history / intent"]
    end
    lab[("the lab")]
    jarvis -->|"named-capability requests —<br/>its wrapper token is its ONLY credential"| dumont
    dumont -->|"typed commands,<br/>gated per-target"| lab
    dumont -->|"launches shift work<br/>(one-way, narrow)"| jarvis
    able -->|"broad reach,<br/>through the gates"| lab
    flynn -.->|"break-glass only —<br/>outside the system it rescues"| lab
    brain -.-|"observes, indexes,<br/>never executes"| lab
```

Each role is contained by a *different mechanism* — holding nothing (jarvis), gates at
the point of use (able), human judgment (flynn), reviewed code (dumont), read-only
construction (brain) — because gates only work when they match what they intercept
(`docs/rebuild-architecture.md` §9.1).

## How anything gets built

One repository holds every declaration; one reviewed commit births a service; nothing
real happens without a plan first and an explicit ceremony second
(`docs/build-and-deploy.md` §2–§3).

```mermaid
flowchart LR
    push["git push<br/>(reviewed, atomic commit)"] --> always["terraform plan<br/>+ ansible --check<br/><b>ALWAYS, every push</b>"]
    always -->|"head commit message<br/>starts with [apply]"| real["terraform apply<br/>→ ansible real run"]
    always -->|"no marker"| stop["stops here —<br/>a plan is free,<br/>a change is a ceremony"]
    real --> printouts["render the printouts<br/>(policy, inventory —<br/>derived, never hand-written)"]
    real --> tell["write back to the<br/>knowledge layer —<br/>the rail builds reality<br/>AND says so"]
```

## If you have twenty minutes, add these

- **`docs/secrets.md` §5.1** — why the attended agent's credentials are deliberately
  *broad*: friction doesn't remove work, it relocates it to the least instrumented
  machine. Ends with the operator's own counterweight: "the policy hooks are the safety
  on the gun. But it's still a gun."
- **`docs/rebuild-architecture.md` §8** — the failure-domain matrix: what each node's
  loss costs, which pairs are deliberately kept apart, and — rarer — the accepted
  couplings *named instead of buried*.
- **`docs/GRID.md` §1–§2** — the lab's definition of done as machine-checkable
  invariants ("if you can't write the check, it isn't an invariant, it's a vibe"), each
  classed by what its failure means: breach pages a human, drift files a task, debt just
  counts.
- **`REFERENCES.md` §1** — the rulings system: the operator's standing judgments,
  ratified verbatim, citable by stable ID, overridable by him alone — and rulings that
  become enforceable *graduate into code and retire from prose*.

## If you have an hour — the full set, in reading order

| Order | Document | What it owns |
|---|---|---|
| 1 | `docs/README.md` | the terms and the seven rules everything else obeys |
| 2 | `docs/agent-access.md` | who is present, and what presence gates |
| 3 | `docs/rebuild-architecture.md` | where everything lives, and why |
| 4 | `docs/build-and-deploy.md` | how a commit becomes running infrastructure |
| 5 | `docs/secrets.md` | how a credential moves, and who never holds one |
| 6 | `docs/knowledge.md` | how a fact becomes something the lab can act on |
| 7 | `docs/GRID.md` | the end state, as checkable invariants |
| 8 | `docs/protected-hosts.yml` | the gating spec (schema + redacted examples) |
| — | `REFERENCES.md` | side-lookup for every `RC-n` / `D-n` citation |
| last | `PROVENANCE.md` | who actually wrote all of the above, verified |
