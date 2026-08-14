# theGrid — canon of an agent-operated homelab

This is the **target-state canon of a real, running, agent-operated homelab** — the rule
set a human operator and his AI agents hold to for how the lab is built, governed, and
known. Eight operational documents (in `docs/`, starting with its reading contract),
their reference companion (`REFERENCES.md`), and one unusual ninth document
(`PROVENANCE.md`).

**Short on time? Start with [`TOUR.md`](TOUR.md)** — a guided five-minute path through
the set, with diagrams.

**What you're looking at.** Not documentation of what exists — by its own first rule,
nothing here describes the present. These are ratified conventions governing the future
state ("the Golden lab") that every incremental migration step aims at: a reading
contract with seven governing rules (`docs/README.md`), the physical and logical architecture
(`docs/rebuild-architecture.md`), the definition of done as machine-checkable invariants
(`docs/GRID.md`), how the lab knows things (`docs/knowledge.md`), a five-role presence
architecture for humans and AI agents with real containment boundaries
(`docs/agent-access.md`), the GitOps pipeline (`docs/build-and-deploy.md`), workload identity and
secret delivery (`docs/secrets.md`), and the protected-host gating spec
(`docs/protected-hosts.yml`).

**The ninth document is the reason this set is public.** `PROVENANCE.md` is a verified
authorship record: a two-pass adversarial audit of the transcripts in which these
documents were written, establishing — with verbatim, timestamped quotes — which ideas
the human originated, which were genuinely co-developed, which were agent-proposed and
human-ratified, and which are the agents' alone. It exists because the operator asked
for verification instead of credit, and it deliberately documents his weaknesses beside
his strengths. If you are trying to understand what human-AI collaboration on
infrastructure actually looks like from the inside — including who deserves credit for
what — start there.

**Redactions.** This is a scrubbed copy of the live canon. Real addresses, domains, and
per-host identifiers are replaced with documentation placeholders: `example.lab` for
domains, RFC 5737 addresses, `node-1`–`node-5` for the physical nodes (consistent with
the VMID scheme's thousands blocks), genericized names for legacy guests and the
commercial product, legacy VMIDs removed. The five agent-role names (flynn / able /
jarvis / dumont / brain) are the architecture's vocabulary, not host identifiers, and are
kept. `docs/protected-hosts.yml`'s live entries are replaced by three
genericized examples that preserve the schema and reasoning. Internal reference numbers
(brain decisions `D-n`, tasks `#n`, rulings `RC-n`) are kept — they are how the
governance system cites itself, and the documents explain the notation. The documents
they point into — the legacy repo's `docs/RULINGS.md` and `docs/SOPS.md` — do not ship
in this public edition; `REFERENCES.md` is their resolver: every ruling the canon cites,
excerpted in full, plus a one-line register of every cited decision. One reference class does not resolve here: the canon cites its
reference implementation (CI workflows, playbooks) in the golden monorepo, which remains
private — the citations describe working code, but every rule is stated fully enough to
stand without reading it.

Names are from Tron. That's a rule too (`docs/rebuild-architecture.md` §7.7).
