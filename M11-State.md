# M11 — M1.2, the decomposed record+cursor family

Outcome: the decomposed record+cursor family, delivered as usable packaged executables
on the provisional `ckeri` line.

Updated: 2026-08-19

Status: **architectural experiment** until its gates pass. The experiment claims policy is
in force for every external word. Founded 2026-08-18 on M1's terminal evidence.

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

## Where the milestone is

Released scope is **S0 + S1 only**. S2 and S3 are withheld by the machine release, and S3
additionally requires a second written release naming every write it performs. Order only —
no dates are estimated, so nothing here is drawn with a width.

```mermaid
flowchart TD
  M1["✅ M1 terminal — both verdicts in"] --> RULE["✅ ruling: monolithic checkpoint NO-GO<br/>25,934 B = 158.3% of tx limit"]
  RULE --> F["✅ M11 founded 2026-08-18<br/>8/8 inheritances verified by the desk"]
  F --> S0["🟡 S0 ACTIVE — per-script SIZE fail-fast<br/>skeletons measured vs 16,133 B ceiling<br/>any member >80% is redesigned"]
  F --> S1["🟡 S1 ACTIVE — HARNESS QUALITY first<br/>semantic vector comparison, pinned tools<br/>every gate proven able to fail"]
  S1 --> AUTH["S1 authorizes subject work"]
  S0 --> S2["⏳ S2 — family behaviour<br/>INV-BIND five-gate pattern<br/>WITHHELD by release"]
  AUTH --> S2
  S2 --> S3["⛔ S3 — G2 preprod drill<br/>needs a SECOND written machine release"]
  S3 --> AUDIT["⏳ outcome audit — obtain the artifact as a stranger would"]
  ART["⛔ milestone artifact: ckeri line<br/>publication withheld by current release"] --> AUDIT
```

## S0 verdict — the gate fired on its first use

Corrected set (submission 2, `02c486e`), with the real INV-BIND/SAID cost included. S0
superseded its own earlier, cheaper numbers once its audit found that cost omitted.

| member | bytes | % of 16,133 B ceiling | row |
|---|---:|---:|---|
| append | 3,567 | 22.10% | ✅ PASS |
| cursor | 3,475 | 21.53% | ✅ PASS |
| lineage | 2,078 | 12.88% | ✅ PASS |
| maintenance escrow | 831 | 5.15% | ✅ PASS |
| **staging / proof-token** | **13,144** | **81.47%** | ⛔ **REDESIGN** |
| consumer predicates | 699 | 4.33% | ✅ PASS |
| reference cursor consumer | 1,389 | 8.60% | ✅ PASS |

Including the omitted cost moved staging/proof-token from 9.97% to **81.47%**, across the
threshold, with `action=stop-before-deep-build`. That is the fail-fast gate doing exactly what
it was built for — catching an over-budget member at skeleton stage, before deep work, which
is the one thing M1 could not do.

For scale: the monolith ruled NO-GO measured 25,934 B — **160.8%** of this ceiling. Six of the
seven decomposed members now sit between 4% and 22%. The family is viable and it is **not
uniformly cheap**; the expensive member is the one whose policy is itself a parser script.

Redesign of that member is ruled **in scope for S0** and is under way, bounded to reshaping the
skeleton and re-measuring — S2 deep behaviour stays withheld. S0 adopted the sibling shape
rather than inventing one: two-transaction **premint + burn**, on the precedent that already
solved this class one milestone earlier, and it inherited that path`s measured 1024-byte
premint SAID bound deliberately. Still open from the audit: 2
blocking, 9 tier-2, and anti-stub reachability.

⛔ **Co-residency, carried not closed.** TxB structurally needs append + cursor + staging together = **25,617 B** (one pair-token burn authenticates both append and cursor). M1's fatal monolith was 25,934 B — but that was ONE script against a per-script limit, and this is a SUM of three each under it. S0 superseded its own CO-RESIDENCY-FAIL on desk challenge: the skeletons have no witness construction, so no governing limit is established. Read-only evidence shows the repository's established pattern is REFERENCE scripts, not inline, so the likely branch is **cost** (`maxRefScriptSizePerTx` + fee tiers), not a body-limit death. Scheduled as S2's first question.

⛔ Caveat on every row, in both directions: *size-only; transaction-fit unproven.* Script bytes
under 16,384 never prove a transaction fits, and these are skeletons.

## The two live gates

| gate | state | what it must produce |
|---|---|---|
| **S0** size fail-fast | ✅ ACCEPTED and archived | per-script compiled bytes, % and headroom for every family member — append, cursor, lineage, maintenance escrow, staging/proof-token, consumer predicate library, reference cursor consumer — measured SEPARATELY. Any member above 80% at skeleton stage is redesigned before deep work. Bare verdict reported the moment it exists. |
| **S1** harness quality | ✅ ACCEPTED with named residual A3-F1, archived | pinned formatter/tool versions, SEMANTIC comparison of generated vectors instead of byte-exact formatting, and a demonstrated can-fail control for every gate. Fixes the regenerate-and-diff class, does not blind-patch the known 84 blank lines. |

## PARKED FOR SUCCESSION — owner transfer, not a milestone pause

**Parked:** 2026-08-18T18:42Z UTC. **Authority:** operator ruling
`RULING-OPERATOR-m12-owner-succession-2026-08-18.md`, sha256 `08f50ecd…e72a5`, relayed as NOTE-018.

The incumbent milestone owner (pane `%6695`) is parking so the appointed successor (pane `%6656`)
can take the desk. **This is a transfer of supervision, not a stop of work.** No lane is halted, no
process killed, no worktree torn down: `children-retained=true`.

| lane | pane(s) | state | what unblocks it |
|---|---|---|---|
| **Surface B** `b-decoder` | `%6715` owner, `%6720` Grok repair owner | static-ready candidate `f31c467b` / tree `54f17e58`; **parked on Q-002 → project Q-007**; frozen gate `7037228…` unchanged; builds **0/1**; no auditor, nothing pushed | the **Q-007** ruling on extending the proof fence by exactly `registration_tests.ak` |
| **S2** `s2-witness` | `%6716` owner, `%6718` commit owner | provisional `9049f379` / tree `879368df`; parked on the **mechanized** accepted-landed-Surface-B boundary (gate `s2w-v2`, contract RED `exit 42: surface-B-oracle-unavailable`); submission uncharged; builds **0/3** | Surface B landing, then incorporation and gate rerun on that ancestry |

## Open decisions the successor inherits — no answers invented here

- **`Q-007`** — extend the A-006 proof fence by one file so the single authorized build is not spent
  on a known wrong-reason failure. **Blocking Surface B.**
- **`Q-003`** — commission or decline the control-observability consolidation. Seven instances of
  the class; four of them in the desk's own tooling.
- **`Q-005`** — whether the enforcing sibling-preservation guard belongs in the shared sweep script.
- **Surface C** — exact-payload acceptance for the 15-row backlog mutation manifest. Nothing applied.

## Standing qualifications that travel with the milestone

⛔ All S0 figures are **size-only; transaction-fit unproven.** ⛔ TxB co-residency is 25,617 B, or
26,448 B with the escrow premium — **evidence, not a NO-GO**, with the governing limit undetermined.
⛔ **`EVIDENCE-CORRECTION-001`**: two of M1's three headline G0 decoder claims are qualified for the
malformed protected-array class; activation stands because S0/S1 rested on independent evidence and
Surface B landed nothing. ⛔ A3-F1 leaves the harness blind to the toolchain seam. ⛔ No offchain
TxB builder, manifest or transaction test exists yet.

## Activated — and what activation did not do

`M12-S2-ACTIVATED` was recorded 2026-08-18. **Surface A** (S2 behaviour/budget work) and
**Surface B** (landing the accepted decoder repair on `main`) are live; two lanes are dispatched.

| lane | surface | state |
|---|---|---|
| `b-decoder` | B — decoder to `main` | 🟡 dispatched, mandate frozen on gate `7037228` |
| `s2-witness` | A slice 1 — witness mode | 🟡 dispatched |

⛔ **Activation discharged no residual.** All S0 figures remain size-only; the 25,617 B and
26,448 B co-residency sums are **evidence, not a NO-GO**; the pair-token coupling is a **skeleton
artifact, not a released invariant**; #291 is unmerged with prose as its only control; A3-F1 leaves
the harness blind to the toolchain seam; mutation coverage is not general; and **no offchain TxB
builder, manifest or transaction test exists yet** — building one is why the S2 slice exists.

⛔ **Activation authorizes no build.** A host-wide interlock binds every realization: acquire the
programme token, then the host token; release host, then programme. Another programme builds on
this machine.

⛔ **No S2 final candidate** may be declared until Surface B's SHA lands on `main`, is incorporated,
and S2's gates are rerun on that ancestry. No pre-B number travels as current.

❓ **Surface C** (issue mutations) stays prepared-inactive pending exact-payload acceptance, and
**`Q-003`** — commissioning the control-observability consolidation, four instances of the class,
one of them this desk's own instrument — remains unresolved.

## M1 backlog triage — complete, nothing applied

Operator priority: the M1 product line resumes under M1.2. All **15 of 15** open milestone-1
issues were triaged against the record+cursor family the same day the directive arrived.

| disposition | count | issues |
|---|---:|---|
| ✅ ADOPT | 7 | #162 #166 #171 #226 #227 #275 #291 |
| 🟡 REWRITE | 8 | #156 #163 #183 #184 #185 #186 #274 #279 |
| ⏳ CLOSE | 0 | — |

Two mandate clauses decided most rulings: **no on-chain flow whose profitability depends on
another party's misbehavior**, and **grading is never gating and never economic**. Together they
retire M1's hunter economy — bond, ARMED, claim, FROZEN, thaw — while the duplicity **detection**
obligation survives into the cursor's `duplicity-detected` state and the mandated
AUTHORIZING-before / REFUSED-after consumer demonstration. #274's projection law — *Cardano
projects the KEL; the chain never originates identity state* — is preserved word for word as
M1.2's foundation.

⛔ **Nothing is applied.** No issue has been edited, re-homed, commented on, or closed. Two
barriers stand: the machine's manifest-bound bookkeeping extension, and the project owner's
acceptance of the exact 15-row manifest.

❓ **One question escalated rather than guessed:** #279's destination — does the preprod cutover
still target checkpoint-v1, retarget to the record+cursor family, or is it abandoned?

## Both released gates are accepted — and what that does not mean

S0 and S1 are each **accepted at milestone level** after the desk independently verified their
exact final trees rather than relaying the lanes' own reports. The activation package is submitted;
**surfaces A (S2) and B (decoder to `main`) remain inactive** until the project owner verifies it
and records `M12-S2-ACTIVATED`.

Acceptance here means *accepted with residuals*, and the residuals are inherited by whatever comes
next rather than discharged by the acceptance:

- ⛔ **transaction fit is unproven.** Every size row carries *size-only*. TxB structurally needs
  25,617 B (158.78%), or **26,448 B (163.93%)** once the escrow premium is claimed — and the
  governing limit is still **undetermined** because no witness construction exists. S0 does record
  the pair-token coupling as a **skeleton artifact, not a released invariant**, so those sums may
  dissolve in S2 rather than being structural.
- ⛔ **#291 is unmerged**, and prose is the only control on that dependency.
- ⛔ **A3-F1**: the harness does not observe the `AIKEN_EXPECTED_VERSION` seam. S0's binary-content
  pin protects the *measurements*; it does not establish that harness runs detect a drifted
  toolchain.
- ⛔ **no offchain TxB builder, manifest or transaction test exists at all.**
- ❓ **The unfalsified-control class is unresolved** — four instances, one of them the desk's own
  monitoring check. Commissioning is asked in `Q-003` and not yet ruled.

## The milestone's dominant defect class — found twice, in two lanes, on one day

Both lanes independently produced the same failure, and neither could see it from inside its own
fence. Named by S1: **nominal controls existed but did not falsify the critical branch, boundary
or observation surface they claimed to protect.**

| lane | the control | what it could not see |
|---|---|---|
| S0 | 17-case skeleton suite | replacing `blake3.verify` with a constant keeps it GREEN while the program loses **87.2%** of its bytes |
| S1 | shipped seam control | it runs only `--census`, which **returns before either seam is read**, so the production path is never observed |

Both remedies share one shape — *make the control consume the surface it certifies, then prove it
goes RED when that surface breaks*. Both are now required, with the failing mutation named rather
than left to judgement. A third occurrence would be met with a commissioned consolidation rather
than a third bespoke fix.

⛔ This is why neither gate is accepted yet. A green board here would be the manufactured
confidence this milestone exists to refuse.

## Blockers, each with what would unblock it

| # | blocker | what unblocks it |
|---|---|---|
| 1 | ⛔ The outcome names "usable packaged executables", but the current release withholds release and every authenticated product mutation — so the milestone cannot yet satisfy its own outcome sentence. | a later machine release restoring publication for the `ckeri` line |
| 2 | ⛔ S2 family behaviour is withheld. | S0's evidence, then a release covering deep work |
| 3 | ⛔ S3 / G2 preprod is withheld. | a SECOND written machine release naming every write the drill performs |
| 4 | ✅ RESOLVED — both lanes are dispatched and each posted its own post-cursor START. | closed same day; S0 pane %6696, S1 pane %6697, separate worktrees off base ae99e35 |
| 5 | ✅ RESOLVED same day — the description now carries the bare M11-State URL, so the public face has a route to this page. | closed by AMENDMENT 02: the machine owner granted exactly one append, recorded the scoping gap as its own, and the publisher gate that RED'd now passes |

## Why S1 comes before subject work

M1 spent **four cold slots on four distinct harness failures and got no verdict about its
subject from any of them.** Two of those four shared one root cause: the gate regenerates
vectors and diffs them byte-for-byte against committed files, so any drift between the
generating environment and the committed bytes fails on cosmetics. S1 is that lesson spent
rather than merely recorded, and its governing rule is that **no scaffolding defect may
consume a second slot for the same cause.**

## Supervision

The desk's lane-terminal beat is armed and was demonstrated able to fire before it was
trusted: three legs (terminal event, wedge, failed dispatch), with a silent control proving
it discriminates a wedged lane from a finished one rather than alarming on age alone.

## Inherited, not re-derived

✅ the proven decoder repair (16/16 adversarial RED→GREEN in both languages, against a gate
frozen before any build and never re-versioned) · ✅ the G1 budget map with every caveat
intact (memory binds before CPU; proof depth is not the cost driver; the witness frontier
was never reached) · ✅ the frozen-gate methodology · ✅ the scaffolding lesson S1 exists to
prevent recurring.

M1 is custodial-terminal and is not reopened. Its evidence corpus is at wiki
M1-Reshape-2026-08-17 and M1-Terminal-Evidence-2026-08-18.

- 2026-08-18T18:52Z **owner succession executed** (operator ruling): desk now pane `%6656` (Claude Fable, operator-resident); lanes untouched; Surface B resumed under A-007 (fence extension applied, submission-2 audit 2/2 in flight)

- 2026-08-18T20:30Z Surface B: candidate REJECTED on terminal audit findings (proof file unparseable; gate RED-control inert — caught before main). A-010 re-cut granted: 2 submissions / 5 clusters / parse-gate-first; fresh seat pending. S2 still parked on B. ⛔ blocker: none external — re-cut is the path.

- 2026-08-18T21:52Z Surface B: A-010 re-cut ended pre-realization on a replacement-gate defect (environment-dependent manifest — caught before any cluster). A-011 two-phase successor live: Phase G gate qualification running (%6729); Phase P product campaign gated behind desk GATE-STANDARD-PASS. Zero realizations spent across three seat terminations. S2 unchanged (parked on B).

- 2026-08-18T23:02Z Surface B: Phase G PASSED (three-environment gate verification, desk-reproduced negative); Phase P open — repair re-derivation running under the frozen hermetic gate. Counters 0/2 submissions, 0/5 clusters.

- 2026-08-19T00:12Z Surface B: successor-2 live (gate v4 authoring under Phase G-prime; the paid qualify-path dry-run closes the verdict-vs-realizing seam). Candidate e8c06afd admitted, checked out only post-freeze. Lineage spend so far: 2 clusters across all campaigns, 0 submissions, main untouched.

- 2026-08-19T01:40Z Surface B: gate v4 FROZEN after full three-environment qualification incl. the paid realizing dry-run (the v3 seam closed); Phase P live at admitted candidate e8c06afd. Counters 0/2 submissions, 1/6 clusters.

- 2026-08-19T03:55Z Surface B: successor-2 TERMINAL — candidate parses (fence worked) but the F1 proof test crashes on a valid-icp case; classification (test defect vs TRUE production finding) escalated as Q-014. ⛔ blocker: project ruling. S2 unchanged. Main untouched; 0 submissions; 4/6 clusters spent.

- 2026-08-19T05:35Z Surface B: F1 crash CLASSIFIED — real but narrow production defect (error-constructor parity masking; fail-closed intact). Successor-3 endgame live: one-file repair under v6 gate, clusters 5-8 mapped (dry-run → qualify → fresh Opus audit → post-audit receipt). Main untouched; 0 submissions ever.

- 2026-08-19T06:35Z Surface B: the decoder repair is DEMONSTRABLY GREEN (F1 fixed, census accepted=0); successor-3 terminal on one ASCII-vs-hex gate assertion. Q-015 (narrow successor-4) with project. Distance to audited completion: fix one grep, requalify, audit, receipt.

- 2026-08-19T06:10Z Surface B: the ONE authorized v8 full-ladder rehearsal (cluster 8/11) is TERMINAL-FAIL — 18/26 legs green, 8 FAIL (six on a v8 hermetic-env defect, live-rejection on a reference-program budget breach, release decision). Under A-017 Option 3 is automatic: successor-5 terminal, S2-without-B disposition requested from the project owner. The decoder repair stays proven-but-unlanded; candidate exact and preserved. Counters 0/2 submissions, 8/11 clusters.
- 2026-08-19 Design: DESIGN-NOTE-001 (record/cursor model, projection fidelity, keripy parity+abstention oracle) accepted as evidence; three registry contracts added enforced=NONE (leaf sufficiency already violated by the S0 skeleton).

- 2026-08-19T08:53Z A-018: Surface B ARCHIVED-RED (evidence chain preserved); S2 recut WITHOUT B ruled — fresh gate s2w-no-b-v1 on main 77e392dd + S0 head 137edef0, fresh Opus→Codex→Opus topology, old lane terminalizing. Operator goal "complete S2" is programme priority. Issue #300 (projection-fidelity design record) created + verified; docs lane authorized for the single-file landing. Four design requirements enter ordered S2 scope after the witness slice.

- 2026-08-19T12:41Z Witness slice: audit PASS + accepted; determination measured (REFERENCE; all envelopes FIT; INLINE exceeds). Landing paused: PR-302 CI red on a narrow packaging defect (relative-path file reads in the nix sandbox); Codex repair running now, repair audit parked to the Aug 21 reset (Claude pause line), merge after. Docs record landed (#301). Four requirement slices staged pending Q-018 rulings.
