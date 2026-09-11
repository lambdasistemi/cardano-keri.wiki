# M1 — Identity core: witnessed checkpoints on Cardano

Last reconciled: **2026-09-11T17:02:01Z**. Team: **RUNNING**. [Milestone](https://github.com/lambdasistemi/cardano-keri/milestone/1).

A KERI identity is maintained on Cardano so that other people can rely on it: registered once, kept current by paid hunters rather than by hand, poisoned when its keys are suspect, closed and reopened by its owner, and ended permanently when duplicity is proved.

**Read the state of this milestone carefully, because the ticket counts mislead.** Sixty-six issues are closed and seventy-nine open, which looks like halfway. It is not. Version 1 shipped and runs on preprod — a stranger registered a real KERI identity, a rotation landed on the checkpoint, close reclaimed the escrow, conviction worked, and the follower and query endpoint went live between July and early September. Then the milestone was reopened on a new plan that deletes the enforcement economy currently deployed and re-cuts the design around bonds, poison and a unique registry.

So the honest position is: **version 1 shipped and runs; version 2 is designed, proved and playable; version 2 has not started being built.** Every clause of the milestone’s own definition of done describes the system that exists after the cutover, and not one of those clauses has a delivered ticket behind it yet. The eighty-seven theorems and the two simulations are real assets, and they sit upstream of the first line of on-chain version-2 behaviour.

Work in flight is all upstream of that first clause: repairing the gates that certify the design, writing the record, deleting the superseded machine, and measuring what is deployed on preprod before anything is moved off it.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title M1 — Identity core witnessed checkpoints on Cardano - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section The design record and its proofs
    S-01 The settled design written down once [in-progress] :active, S-01, 2025-01-01, 1d
    S-02 The Lean model closed out and audited [in-progress] :active, S-02, 2025-01-02, 1d
    S-03 The design is reviewed by playing it, not by reading proofs [in-progress] :active, S-03, 2025-01-02, 1d
    S-04 The tree is slimmed and the size ceiling re-measured [in-progress] :active, S-04, 2025-01-02, 1d
    S-30 The watcher and incentive design is modelled in Lean before it is coded [in-progress] :active, S-30, 2025-01-03, 1d
    section Owning an identity on Cardano
    S-05 Register an identity once [planned] :S-05, 2025-01-04, 1d
    S-06 Rotate keys and choose what happens to the bond [planned] :S-06, 2025-01-05, 1d
    S-07 Declare an epoch untrustworthy [planned] :S-07, 2025-01-06, 1d
    S-08 Close an identity, and reopen it later [planned] :S-08, 2025-01-06, 1d
    section Keeping identities current without the owner
    S-09 Rotations land without the owner relaying them [planned] :S-09, 2025-01-04, 1d
    S-10 A short pool does not strand an identity [planned] :S-10, 2025-01-05, 1d
    S-11 Proved duplicity ends an identity permanently [planned] :S-11, 2025-01-05, 1d
    S-31 A sponsor keeps an identity current that its issuer never funds [planned] :S-31, 2025-01-06, 1d
    section One incarnation per identity
    S-12 One incarnation per identity [planned] :S-12, 2025-01-05, 1d
    S-13 The upstream registry primitives exist [planned] :S-13, 2025-01-01, 1d
    section Relying on someone else's identity
    S-14 Verification cost is known before the economy is priced [planned] :S-14, 2025-01-03, 1d
    S-15 A contract gates an action on someone's identity [planned] :S-15, 2025-01-05, 1d
    S-16 What we accept is what KERI accepts [planned] :S-16, 2025-01-03, 1d
    S-29 A delegated identity cannot be laundered into an independent one [planned] :S-29, 2025-01-03, 1d
    S-32 A credential issued under older keys still verifies [planned] :S-32, 2025-01-04, 1d
    S-33 Build against a written interface instead of reading validators [in-progress] :active, S-33, 2025-01-02, 1d
    section Running it day to day
    S-17 Every role has a command [planned] :S-17, 2025-01-07, 1d
    S-18 A daemon does the hunter's watching [planned] :S-18, 2025-01-08, 1d
    S-19 Identity state can be queried [planned] :S-19, 2025-01-08, 1d
    S-20 Failures tell the user what to do [planned] :S-20, 2025-01-08, 1d
    section Delivery assurance
    S-21 A gate that counts problems must fail on an empty run [planned] :S-21, 2025-01-01, 1d
    S-22 The stories are the acceptance suite [blocked] :crit, S-22, 2025-01-08, 1d
    S-23 Release quality is proved from outside [planned] :S-23, 2025-01-09, 1d
    section Reaching a stranger
    S-24 A stranger can complete the whole lifecycle from the docs [in-progress] :active, S-24, 2025-01-03, 1d
    S-25 Deployed to preprod and released as 0.5.0 [planned] :S-25, 2025-01-04, 1d
    section Team operations
    S-26 Supervision is event-driven and bounded [standing] :milestone, S-26, 2025-01-01, 0d
    S-27 Cross-boundary contracts have named enforcement or none [standing] :milestone, S-27, 2025-01-01, 0d
    S-28 Internal process does not leak into public artifacts [planned] :S-28, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## The design record and its proofs

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-01 The settled design written down once](#s-01) | outcome | Ticketed — [#318 the written record](https://github.com/lambdasistemi/cardano-keri/issues/318), [#332 design note 003](https://github.com/lambdasistemi/cardano-keri/issues/332), [#333 clarity record into Lean](https://github.com/lambdasistemi/cardano-keri/issues/333), [#418 the story record corrected](https://github.com/lambdasistemi/cardano-keri/issues/418), [#408 the registry still has the removed pause](https://github.com/lambdasistemi/cardano-keri/issues/408) | in-progress | M1 desk |
| [S-02 The Lean model closed out and audited](#s-02) | enabler | Ticketed — [#367 the close-out](https://github.com/lambdasistemi/cardano-keri/issues/367), [#365 semantic atoms, reopened](https://github.com/lambdasistemi/cardano-keri/issues/365), [#383 make the gate executable](https://github.com/lambdasistemi/cardano-keri/issues/383) | in-progress | epic #367 owner |
| [S-03 The design is reviewed by playing it, not by reading proofs](#s-03) | product | Ticketed — [#326 stories as acceptance](https://github.com/lambdasistemi/cardano-keri/issues/326), [#375 scenario DSL](https://github.com/lambdasistemi/cardano-keri/issues/375), [#374 headless backend](https://github.com/lambdasistemi/cardano-keri/issues/374), [#377 promote N1-N11](https://github.com/lambdasistemi/cardano-keri/issues/377), [#361 registry story endings](https://github.com/lambdasistemi/cardano-keri/issues/361) | in-progress | epic #326 owner |
| [S-04 The tree is slimmed and the size ceiling re-measured](#s-04) | enabler | Ticketed — [#319 slim the tree](https://github.com/lambdasistemi/cardano-keri/issues/319), [#334 delete enforcement economy](https://github.com/lambdasistemi/cardano-keri/issues/334), [#335 delete M1.2 skeleton](https://github.com/lambdasistemi/cardano-keri/issues/335), [#336 size table](https://github.com/lambdasistemi/cardano-keri/issues/336) | in-progress | M1 desk |
| [S-30 The watcher and incentive design is modelled in Lean before it is coded](#s-30) | enabler | Ticketed — [#409 the Lean invariants epic](https://github.com/lambdasistemi/cardano-keri/issues/409), [#410 coverage and baseline traces](https://github.com/lambdasistemi/cardano-keri/issues/410), [#411 ordinary KEL evidence and watcher](https://github.com/lambdasistemi/cardano-keri/issues/411), [#412 challenge alternatives](https://github.com/lambdasistemi/cardano-keri/issues/412), [#413 sponsor ownership and loss](https://github.com/lambdasistemi/cardano-keri/issues/413), [#414 prepaid recovery and shared operation](https://github.com/lambdasistemi/cardano-keri/issues/414), [#415 identity-core composition and review](https://github.com/lambdasistemi/cardano-keri/issues/415) | in-progress | M1 desk |

### S-01

**As an engineer joining this milestone, I want one written record of what the checkpoint is, what poison and bonds do, and how the registry works, so that I can build against the design instead of reverse-engineering it from validators.**

**Tracking:** Ticketed. The written-record epic and its three children. The Lean model has landed; the prose note has not. Writing it immediately exposed a divergence: a lifecycle ruling applied a week ago to one model was never applied to the other, and had no ticket at all until 11 September. The record now has to name every such gap with its issue number rather than describe a design the code does not implement. [#318 the written record](https://github.com/lambdasistemi/cardano-keri/issues/318), [#332 design note 003](https://github.com/lambdasistemi/cardano-keri/issues/332), [#333 clarity record into Lean](https://github.com/lambdasistemi/cardano-keri/issues/333), [#418 the story record corrected](https://github.com/lambdasistemi/cardano-keri/issues/418), [#408 the registry still has the removed pause](https://github.com/lambdasistemi/cardano-keri/issues/408).

**Now — in-progress:** The checkpoint machine and the registry machine are merged and proved in Lean, and the accepted design decisions D-036 to D-041 are reflected in them: three registry states with one UTxO, no withdraw, leaving is the reap by the next keys. The human-readable design note that these proofs are supposed to accompany is still unwritten.

**Acceptance:** A reader who has not seen the Lean can state what a checkpoint is, what poison does and does not do, who may close and reopen, and what conviction costs — from the note alone.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Finish the design note; correct three wrong sentences in the story record, one of which is scored by a gate and waits for the gate repair.

**Evidence:** [checkpoint machine and third slice on main](https://github.com/lambdasistemi/cardano-keri/pull/360), [registry model](https://github.com/lambdasistemi/cardano-keri/pull/317)

### S-02

**As a validator author, I want every transition of the model inverted, its atoms enumerated and its mutants killed, so that the Aiken I write can be checked against a model that is known to be complete rather than merely green.**

**Tracking:** Ticketed. Five children. Four merged; the semantic-atom child is reopened because its acceptance was never demonstrated — the gate that was supposed to certify it never executed. [#367 the close-out](https://github.com/lambdasistemi/cardano-keri/issues/367), [#365 semantic atoms, reopened](https://github.com/lambdasistemi/cardano-keri/issues/365), [#383 make the gate executable](https://github.com/lambdasistemi/cardano-keri/issues/383).

**Now — in-progress:** Four of the five pieces are merged: the checkpoint inversions, the registry inversions, the retirement of the superseded lifecycle machine, and the hash-bound audit report over the whole close-out. That report is the valuable artifact and it does not flatter the work — its terminal verdict is FINDINGS. It records that the released tree has clean compiled proofs, and that one blocking gap remains: the frozen gate for the semantic-atom campaign exited before its runner, axiom and build checks ever ran, so the evidence it was meant to bind was never bound. Fresh proof checks do not retroactively make that gate run. The report also declines to give a fidelity verdict at all: model proofs and green CI do not establish that the on-chain code transcribes the model correctly.

**Acceptance:** One public inversion per constructor at full gate coverage, a semantic-atom ledger with non-vacuity witnesses, and a hash-bound audit report over the close-out — with its blocking finding resolved rather than recorded.

**Dependencies:** [S-01: The settled design written down once](#s-01)

**Next:** One child remains open. The gate is being made executable and re-frozen as a new gate, because a gate edited after falsification is a different gate; it is then re-falsified end to end and re-audited independently. The epic closes on that audit, not on the count of merged pull requests.

**Evidence:** [checkpoint inversions](https://github.com/lambdasistemi/cardano-keri/pull/370), [registry inversions](https://github.com/lambdasistemi/cardano-keri/pull/369), [lifecycle retirement](https://github.com/lambdasistemi/cardano-keri/pull/372), [semantic-atom campaign](https://github.com/lambdasistemi/cardano-keri/pull/373), [the audit report and its findings](https://github.com/lambdasistemi/cardano-keri/pull/371)

### S-03

**As the product owner, I want to click through the lifecycle and see refusals as they would really happen, so that I can judge the design without reading Lean.**

**Tracking:** Ticketed. Two published simulations exist. The DSL work makes them authorable and the headless backends make them drivable without a browser; #377 promotes free-played stories into the suite. The headless-backend child landed on 11 September after four days waiting on a merge decision that had no owner. [#326 stories as acceptance](https://github.com/lambdasistemi/cardano-keri/issues/326), [#375 scenario DSL](https://github.com/lambdasistemi/cardano-keri/issues/375), [#374 headless backend](https://github.com/lambdasistemi/cardano-keri/issues/374), [#377 promote N1-N11](https://github.com/lambdasistemi/cardano-keri/issues/377), [#361 registry story endings](https://github.com/lambdasistemi/cardano-keri/issues/361).

**Now — in-progress:** Both simulations are live and follow the merged Lean, the scenario DSL has landed so story authors write readable text rather than raw JSON, and on 11 September the session tree was factored into headless backends — the simulations can now be driven without a browser, which is what lets the stories become an automated suite later. What is not settled is whether what landed satisfies the simulator contract as it now stands: the story-ending rule and the denominator rule were added to that contract after this work was authored and audited. That is a follow-up against main, not a reason to revisit the merge.

**Acceptance:** A story author writes a scenario in the DSL, plays it, exports free play back to DSL, and the round trip keeps the gates green for a reason that is not vacuous — judged against the current contract, including the denominator rule.

**Dependencies:** [S-01: The settled design written down once](#s-01)

**Next:** This epic is last in the milestone order and depends on commands nobody has written yet, so its owner has been asked to propose which remaining child is genuinely unblocked — or to say plainly that none is, which is an acceptable answer.

**Evidence:** [checkpoint simulation](https://lambdasistemi.github.io/cardano-keri/simulator/), [registry simulation](https://lambdasistemi.github.io/cardano-keri/simulator/registry/), [scenario DSL landed](https://github.com/lambdasistemi/cardano-keri/pull/378), [headless backends merged](https://github.com/lambdasistemi/cardano-keri/pull/379)

### S-04

**As a validator author, I want the abandoned enforcement economy and the M1.2 skeleton deleted and the surviving scripts measured, so that I find out whether the design now fits a Cardano transaction before building on it.**

**Tracking:** Ticketed. The slimming epic. #336 is the single ticket that discharges the measurement behind the August NO-GO. [#319 slim the tree](https://github.com/lambdasistemi/cardano-keri/issues/319), [#334 delete enforcement economy](https://github.com/lambdasistemi/cardano-keri/issues/334), [#335 delete M1.2 skeleton](https://github.com/lambdasistemi/cardano-keri/issues/335), [#336 size table](https://github.com/lambdasistemi/cardano-keri/issues/336).

**Now — in-progress:** The previous design of this milestone was ruled not shippable because its central validator compiled to 25,934 bytes — 158% of the 16,384-byte transaction limit — with three more validators at 80 to 92 percent before parameters were even applied. Nothing since has re-measured that. Until the size table exists, every downstream on-chain story rests on an unproven assumption that the slimmed design fits. Nine epics wait behind this one. It had been held by a scope fence requiring four design answers, none of which its three children actually touch — and two of which this work itself answers.

**Acceptance:** A size table for every surviving script after deletion, reported after parameter application, with the explicit caveat that script bytes under the limit still do not prove a transaction fits.

**Dependencies:** [S-01: The settled design written down once](#s-01)

**Next:** Seated on 11 September, in parallel rather than behind the record. Delete the enforcement economy and the old skeleton, lifting the conviction predicate out first, then publish the size table.

**Evidence:** No completion evidence claimed.

### S-30

**As the operator, I want every discussed guarantee, refusal and attack about watchers, conviction, timing and sponsorship as an executable Lean scenario with a named invariant, so that the cool-down, the rival grading and the sponsor economics are ruled on counterexamples, not on prose.**

**Tracking:** Ticketed. Filed on 11 September as an epic with one child per Milestone 1 slice. The other three slices in the plan belong to Milestone 2 and Milestone 7 and stay there. The inventory half of the first child is released and running; classifying each item as adopted, proposed or assumed waits for the written design note, because that note is what makes "adopted" mean one thing. [#409 the Lean invariants epic](https://github.com/lambdasistemi/cardano-keri/issues/409), [#410 coverage and baseline traces](https://github.com/lambdasistemi/cardano-keri/issues/410), [#411 ordinary KEL evidence and watcher](https://github.com/lambdasistemi/cardano-keri/issues/411), [#412 challenge alternatives](https://github.com/lambdasistemi/cardano-keri/issues/412), [#413 sponsor ownership and loss](https://github.com/lambdasistemi/cardano-keri/issues/413), [#414 prepaid recovery and shared operation](https://github.com/lambdasistemi/cardano-keri/issues/414), [#415 identity-core composition and review](https://github.com/lambdasistemi/cardano-keri/issues/415).

**Now — in-progress:** The plan covers 41 invariant rows over evidence and recovery, challenge time and lifecycle, sponsorship and rewards, and the ten proposed conviction stories as scenarios; proof work is deferred. Milestone 2 keeps TEL and credentials; delegation stays in Milestone 7. A separate ticket now carries the ordinary key-history work so the six modelling children cannot silently claim it as done.

**Acceptance:** Every discussed item maps to a declaration with a disposition; every guarantee has a reachable trace and an effective mutant; the ten conviction stories run; the build gate covers both Lean libraries.

**Dependencies:** [S-02: The Lean model closed out and audited](#s-02)

**Next:** Finish the inventory of what the tree contains today; the classification half unlocks when the design note is accepted.

**Evidence:** [Lean invariants plan on main](https://github.com/lambdasistemi/cardano-keri/blob/main/docs/design/lean-invariants-plan.md), [PR #407](https://github.com/lambdasistemi/cardano-keri/pull/407)

## Owning an identity on Cardano

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-05 Register an identity once](#s-05) | outcome | Ticketed — [#322 the owner's edges](https://github.com/lambdasistemi/cardano-keri/issues/322), [#339 datum V2 and registration](https://github.com/lambdasistemi/cardano-keri/issues/339), [#348 registration as registry request](https://github.com/lambdasistemi/cardano-keri/issues/348), [#226 first-run wall](https://github.com/lambdasistemi/cardano-keri/issues/226) | planned | M1 desk |
| [S-06 Rotate keys and choose what happens to the bond](#s-06) | outcome | Ticketed — [#340 rotate with bond options](https://github.com/lambdasistemi/cardano-keri/issues/340) | planned | M1 desk |
| [S-07 Declare an epoch untrustworthy](#s-07) | outcome | Ticketed — [#341 poison](https://github.com/lambdasistemi/cardano-keri/issues/341) | planned | M1 desk |
| [S-08 Close an identity, and reopen it later](#s-08) | outcome | Ticketed — [#342 close as a rotation](https://github.com/lambdasistemi/cardano-keri/issues/342), [#349 reopen a closed identity](https://github.com/lambdasistemi/cardano-keri/issues/349), [#227 release-only user cannot close](https://github.com/lambdasistemi/cardano-keri/issues/227), [#229 close routes the remainder](https://github.com/lambdasistemi/cardano-keri/issues/229) | planned | M1 desk |

### S-05

**As an identity holder, I want to register my KERI identity on Cardano and put up its bond, so that others can find and rely on a single authoritative checkpoint for me.**

**Tracking:** Ticketed. The owner's-edges epic leads; registration is also a registry request, so it is delivered jointly with S-11. #226 is a known first-run defect in the shipped CLI. [#322 the owner's edges](https://github.com/lambdasistemi/cardano-keri/issues/322), [#339 datum V2 and registration](https://github.com/lambdasistemi/cardano-keri/issues/339), [#348 registration as registry request](https://github.com/lambdasistemi/cardano-keri/issues/348), [#226 first-run wall](https://github.com/lambdasistemi/cardano-keri/issues/226).

**Now — planned:** Designed and proved in Lean, unbuilt on chain. The datum gains three value components and registration becomes a registry request minted at application. Separately, the currently shipped register command silently requires two plain UTxOs and says so nowhere, which is the first thing a new user hits.

**Acceptance:** A holder registers on preprod with a bond and gets exactly one live checkpoint; a second attempt for the same identity is refused.

**Dependencies:** [S-04: The tree is slimmed and the size ceiling re-measured](#s-04); [S-29: A delegated identity cannot be laundered into an independent one](#s-29)

**Next:** Waits on the size table (S-04) and on the delegation-boundary repair (S-29), so that datum V2 is written against an event decoder an attacker cannot steer.

**Evidence:** No completion evidence claimed.

### S-06

**As an identity holder, I want to rotate my keys and say, in a signed intent, what should happen to my bond, so that routine key hygiene does not cost me control of my money.**

**Tracking:** Ticketed. Every non-keep bond option is signed by the new keys (decision D-038). [#340 rotate with bond options](https://github.com/lambdasistemi/cardano-keri/issues/340).

**Now — planned:** Proved in Lean and playable in the simulation; unbuilt on chain. The signed intent names the payee and the refund address, and the new keys must sign anything that is not a plain keep.

**Acceptance:** A rotation lands with each bond option, and an option signed only by the old keys is refused.

**Dependencies:** [S-05: Register an identity once](#s-05)

**Next:** Follows registration, in the owner's-edges epic.

**Evidence:** No completion evidence claimed.

### S-07

**As an identity holder who suspects key compromise, I want to poison the current epoch immediately, so that relying parties stop trusting my current keys before an attacker can use them, and a clean rotation clears it.**

**Tracking:** Ticketed. Poison is epoch-local and cleared by rotation; it is never terminal. Only conviction is terminal. [#341 poison](https://github.com/lambdasistemi/cardano-keri/issues/341).

**Now — planned:** Proved in Lean, unbuilt. The current quorum declares its own epoch untrustworthy; the declaration clears on rotation. A poisoned checkpoint cannot be paused.

**Acceptance:** Poison is visible to a consumer within one block, and a subsequent witnessed rotation clears it.

**Dependencies:** [S-06: Rotate keys and choose what happens to the bond](#s-06)

**Next:** Follows rotation, in the owner's-edges epic.

**Evidence:** No completion evidence claimed.

### S-08

**As an identity holder, I want to close my Cardano presence and recover my bond, and to reopen with a later witnessed rotation, so that leaving is not a trap and a mistake is not permanent.**

**Tracking:** Ticketed. Close answers to the NEXT keys (decision D-036), which is what stops a current-key thief from burning the identity. #227 and #229 are defects in the shipped close path. [#342 close as a rotation](https://github.com/lambdasistemi/cardano-keri/issues/342), [#349 reopen a closed identity](https://github.com/lambdasistemi/cardano-keri/issues/349), [#227 release-only user cannot close](https://github.com/lambdasistemi/cardano-keri/issues/227), [#229 close routes the remainder](https://github.com/lambdasistemi/cardano-keri/issues/229).

**Now — planned:** Proved in Lean, unbuilt on chain. Two defects in the currently shipped close are open and independent of the redesign: the signing helper ships only in the source tree so a release-only user cannot close at all, and close routes the entire fee-UTxO remainder to the change address.

**Acceptance:** Close by the next keys pays the committed refund address and records the tombstone; a later witnessed rotation reopens the identity; a close signed by current keys alone is refused.

**Dependencies:** [S-06: Rotate keys and choose what happens to the bond](#s-06)

**Next:** Follows rotation, in the owner's-edges epic. The two shipped defects can be fixed independently if the operator wants them before the redesign.

**Evidence:** No completion evidence claimed.

## Keeping identities current without the owner

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-09 Rotations land without the owner relaying them](#s-09) | outcome | Ticketed — [#323 the hunter economy](https://github.com/lambdasistemi/cardano-keri/issues/323), [#344 paid advance](https://github.com/lambdasistemi/cardano-keri/issues/344), [#162 relayer story](https://github.com/lambdasistemi/cardano-keri/issues/162) | planned | M1 desk |
| [S-10 A short pool does not strand an identity](#s-10) | product | Ticketed — [#345 freeze when the pool is short](https://github.com/lambdasistemi/cardano-keri/issues/345), [#346 top-up](https://github.com/lambdasistemi/cardano-keri/issues/346) | planned | M1 desk |
| [S-11 Proved duplicity ends an identity permanently](#s-11) | outcome | Ticketed — [#347 convict on a duplicity proof](https://github.com/lambdasistemi/cardano-keri/issues/347) | planned | M1 desk |
| [S-31 A sponsor keeps an identity current that its issuer never funds](#s-31) | outcome | Ticketed — [#404 shared sponsorship without issuer participation](https://github.com/lambdasistemi/cardano-keri/issues/404), [#405 sponsor-funded locked unfreeze reserve](https://github.com/lambdasistemi/cardano-keri/issues/405), [#406 protect sponsor funds from rewards and closure](https://github.com/lambdasistemi/cardano-keri/issues/406) | planned | M1 desk |

### S-09

**As an identity holder, I want my rotations to reach the chain without me running infrastructure, so that my on-chain checkpoint stays current even when I am not watching.**

**Tracking:** Ticketed. The hunter-economy epic leads. #162 is the original user story this economy exists to answer. [#323 the hunter economy](https://github.com/lambdasistemi/cardano-keri/issues/323), [#344 paid advance](https://github.com/lambdasistemi/cardano-keri/issues/344), [#162 relayer story](https://github.com/lambdasistemi/cardano-keri/issues/162).

**Now — planned:** Anyone may advance a checkpoint and be paid from its pool; when the pool is short the advance is unpaid. This is the mechanism that replaces the owner running a relayer. Nothing is built.

**Acceptance:** A third party advances a stranger's checkpoint, is paid from the pool, and the same advance succeeds unpaid when the pool is empty.

**Dependencies:** [S-14: Verification cost is known before the economy is priced](#s-14)

**Next:** Blocked on the verification-cost measurement (S-14): a hunter economy priced above what verification actually costs does not work.

**Evidence:** No completion evidence claimed.

### S-10

**As a hunter, I want to freeze a checkpoint and take the freeze bond when its pool cannot pay, so that identities cannot quietly go stale by running out of money.**

**Tracking:** Ticketed. Freeze survived the design churn in this narrow form; the general freeze was removed by decision D-031. [#345 freeze when the pool is short](https://github.com/lambdasistemi/cardano-keri/issues/345), [#346 top-up](https://github.com/lambdasistemi/cardano-keri/issues/346).

**Now — planned:** Unbuilt. Anyone may top the pool up, and a hunter may freeze and take the freeze bond only when the pool is short.

**Acceptance:** A freeze is refused while the pool can pay and accepted when it cannot; a top-up from any party restores normal advancing.

**Dependencies:** [S-09: Rotations land without the owner relaying them](#s-09)

**Next:** Follows paid advance, in the hunter-economy epic.

**Evidence:** No completion evidence claimed.

### S-11

**As a relying party, I want an identity that has demonstrably signed two conflicting histories to be ended and its bond seized, so that the bond is a real deterrent rather than a deposit.**

**Tracking:** Ticketed. Conviction is FINAL: KERI 1.1 gives no reconciliation for two non-delegated rotations at one sequence, and an honest validator MUST NOT trust on evidence of duplicity until reconciled. The cool-down, the rival grading and the payout target are not yet ticketed; they enter through the plan epic of S-30. [#347 convict on a duplicity proof](https://github.com/lambdasistemi/cardano-keri/issues/347).

**Now — planned:** Proved in Lean and playable, unbuilt. A duplicity proof seizes the bond in full and ends the identity; unlike poison, nothing clears it. Known escape, found 11 September: the conviction grades only the tip, and a thief who lands a rotation and rotates again in the same block leaves the loser no window at all. Stated direction: refuse a second rotation or reap for a cool-down after every landing, grade the rival against the prior-next key list and its own witness set, keep the prior witness set and prior-next digests one step in the datum; the payout target on conviction is an open ruling. The alternative of retaining challenge targets while the tip moves is kept in the model for comparison only; the operator considers it wrong.

**Acceptance:** A valid duplicity proof convicts and seizes; an invalid one is refused; a convicted identity can never be reopened; a thief who rotates twice cannot escape a rival presented inside the cool-down.

**Dependencies:** [S-09: Rotations land without the owner relaying them](#s-09); [S-30: The watcher and incentive design is modelled in Lean before it is coded](#s-30)

**Next:** The Lean invariants plan (S-30) models the escape, the cool-down and the rival grading before the predicate changes; #347 then implements the ruled shape.

**Evidence:** [watcher conformance review and Lean invariants plan, PR #407](https://github.com/lambdasistemi/cardano-keri/pull/407), [KERI duplicity rules against the incentive machine, and the ten proposed stories](https://gist.github.com/paolino/23b7afb8a3eebecbf5d39d8e2c0dbbbb)

### S-31

**As a relying party that depends on a GLEIF or QVI identity, I want to fund that identity's pool, freeze bond and a locked unfreeze reserve myself, and to keep that money from the issuer and from reward farming, so that an issuer with no interest in Cardano can still be projected, and my money cannot be drained by anyone's rotations.**

**Tracking:** Ticketed. Moved from Milestone 2 on 11 September by the operator's ruling that all non-delegated KEL work, sponsorship and prepaid recovery included, belongs here. TEL funding (#398) stays in Milestone 2 and depends on this contract. [#404 shared sponsorship without issuer participation](https://github.com/lambdasistemi/cardano-keri/issues/404), [#405 sponsor-funded locked unfreeze reserve](https://github.com/lambdasistemi/cardano-keri/issues/405), [#406 protect sponsor funds from rewards and closure](https://github.com/lambdasistemi/cardano-keri/issues/406).

**Now — planned:** Three design tickets, no model yet. The Lean invariants plan owns the executable model of ownership, cumulative exposure, fee and collusion traces, and the freeze, recover and unpaid-progress races over a finite reserve.

**Acceptance:** A passive issuer's identity is advanced, frozen and recovered from sponsor funds with no fresh issuer payment; every payout has its own authorization; a sponsor's loss is bounded by an authorized budget under issuer, hunter and relayer collusion.

**Dependencies:** [S-10: A short pool does not strand an identity](#s-10); [S-30: The watcher and incentive design is modelled in Lean before it is coded](#s-30)

**Next:** Modelled in the sponsorship slices of S-30, then designed in #404 to #406.

**Evidence:** No completion evidence claimed.

## One incarnation per identity

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-12 One incarnation per identity](#s-12) | outcome | Ticketed — [#408 the registry still has the removed pause](https://github.com/lambdasistemi/cardano-keri/issues/408), [#324 registry integration](https://github.com/lambdasistemi/cardano-keri/issues/324), [#350 close and convict leaf updates](https://github.com/lambdasistemi/cardano-keri/issues/350), [#358 the reap's authorization](https://github.com/lambdasistemi/cardano-keri/issues/358) | planned | M1 desk |
| [S-13 The upstream registry primitives exist](#s-13) | enabler | Ticketed — [#381 the consolidated epic](https://github.com/lambdasistemi/cardano-keri/issues/381), [#329 upstream: permissionless batching](https://github.com/lambdasistemi/cardano-keri/issues/329), [#330 upstream: gating plugin](https://github.com/lambdasistemi/cardano-keri/issues/330) | planned | operator (upstream lane) |

### S-12

**As a relying party, I want certainty that an identity has exactly one live checkpoint, so that I cannot be shown a second, more convenient version of the same identity.**

**Tracking:** Ticketed. The registry-integration epic, plus the reap authorization. The registry is MPFS made permissionless; the machine models the leaf map only. The reap-authorization repair turned out to be blocked on work that existed in no issue: the ruling that removed the paused state was applied to the checkpoint model and never to the registry model, and the parent issue had closed over the gap. [#408 the registry still has the removed pause](https://github.com/lambdasistemi/cardano-keri/issues/408), [#324 registry integration](https://github.com/lambdasistemi/cardano-keri/issues/324), [#350 close and convict leaf updates](https://github.com/lambdasistemi/cardano-keri/issues/350), [#358 the reap's authorization](https://github.com/lambdasistemi/cardano-keri/issues/358).

**Now — planned:** The registry model and its simulation are merged; the integration is not built. Registration mints at application, and close and conviction write the leaf.

**Acceptance:** A second registration of a live identity is refused on chain, and the leaf reflects close and conviction.

**Dependencies:** [S-05: Register an identity once](#s-05); [S-13: The upstream registry primitives exist](#s-13)

**Next:** Blocked on the upstream MPFS work (S-13) and on registration (S-05).

**Evidence:** [registry model and simulator](https://github.com/lambdasistemi/cardano-keri/pull/317)

### S-13

**As this milestone, I want MPFS to support permissionless batching and a gating plugin, so that the registry can be built on an upstream primitive instead of a private fork.**

**Tracking:** Ticketed. One epic here indexes every upstream requirement, grouped by what each buys; the work itself is upstream in cardano-mpfs-onchain, which this project has already contributed to. Fully specified there, not started. [#381 the consolidated epic](https://github.com/lambdasistemi/cardano-keri/issues/381), [#329 upstream: permissionless batching](https://github.com/lambdasistemi/cardano-keri/issues/329), [#330 upstream: gating plugin](https://github.com/lambdasistemi/cardano-keri/issues/330).

**Now — planned:** This is no longer blocked on a design question. The choice between a keri-specific cage and a general permissionless mode upstream was settled by filing the work upstream: two epics with detailed problem statements citing exact validator lines, plus five child tickets. The authorization gap is precise — ownership validation requires the owner signature in both branches, and for a registry the stake-script withdrawal must replace that signature rather than sit beside it, because an owner bypass voids every invariant the plugin enforces, mint-once included. The second epic covers a liveness hole: requests that pass their window can be cleaned up only by an owner-signed action, so an absent oracle strands them with no economic pressure against it. Specified, unstarted, no lane, untouched since 2026-09-04.

**Acceptance:** The upstream primitives are merged and this milestone builds against what shipped, not against the design of it.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** This is the only dependency in the milestone whose clock this project does not control: it needs cross-organisation review after it is written. It also does not compete for the lanes everything else is queued behind, since those wait on the plan sign-off and this does not. That makes it the strongest candidate to start in parallel rather than in sequence.

**Evidence:** No completion evidence claimed.

## Relying on someone else's identity

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-14 Verification cost is known before the economy is priced](#s-14) | enabler | Ticketed — [#321 measure verification cost](https://github.com/lambdasistemi/cardano-keri/issues/321), [#338 measure advance cost](https://github.com/lambdasistemi/cardano-keri/issues/338) | planned | M1 desk |
| [S-15 A contract gates an action on someone's identity](#s-15) | outcome | Ticketed — [#343 consumer predicate in Aiken](https://github.com/lambdasistemi/cardano-keri/issues/343) | planned | M1 desk |
| [S-16 What we accept is what KERI accepts](#s-16) | outcome | Ticketed — [#320 read events safely](https://github.com/lambdasistemi/cardano-keri/issues/320), [#337 parity oracle](https://github.com/lambdasistemi/cardano-keri/issues/337), [#220 hear a rotation](https://github.com/lambdasistemi/cardano-keri/issues/220) | planned | M1 desk |
| [S-29 A delegated identity cannot be laundered into an independent one](#s-29) | outcome | Ticketed — [#291 the defect](https://github.com/lambdasistemi/cardano-keri/issues/291), [#320 read events safely](https://github.com/lambdasistemi/cardano-keri/issues/320) | planned | M1 desk |
| [S-32 A credential issued under older keys still verifies](#s-32) | outcome | Ticketed — [#416 the checkpoint remembers every past key state](https://github.com/lambdasistemi/cardano-keri/issues/416) | planned | M1 desk |
| [S-33 Build against a written interface instead of reading validators](#s-33) | outcome | Ticketed — [#400 the offered interface, with ckeri as its first consumer](https://github.com/lambdasistemi/cardano-keri/issues/400) | in-progress | M1 desk |

### S-14

**As the milestone, I want advance verification cost measured by witness count and signer count, so that the hunter economy is priced against measured reality rather than hope.**

**Tracking:** Ticketed. The cost-measurement epic. Earlier measurements exist but were taken on the pre-slim tree and carry explicit caveats. [#321 measure verification cost](https://github.com/lambdasistemi/cardano-keri/issues/321), [#338 measure advance cost](https://github.com/lambdasistemi/cardano-keri/issues/338).

**Now — planned:** The prior spike found that memory binds before CPU, that registration breaches memory at 24 keys with a practical ceiling near seven, and that proof depth is not the cost driver. Those numbers guide but do not settle: the witness frontier was never reached, and depth beyond five was extrapolated rather than generated. A realistic large-scale advance remains a known cost problem.

**Acceptance:** Cost measured across witness and signer counts on the slimmed tree, with the frontier actually reached rather than bounded from below.

**Dependencies:** [S-04: The tree is slimmed and the size ceiling re-measured](#s-04)

**Next:** Seat after the size table; both are measurements of the same slimmed tree.

**Evidence:** No completion evidence claimed.

### S-15

**As a Cardano contract author, I want to read a checkpoint as a reference input and enforce my own rule against its current key state, so that I can use a KERI identity to authorise something in my own transaction.**

**Tracking:** Ticketed. This is the half of the outcome test that a burn-down hides: maintaining an identity is not using one. The milestone does not close without it. [#343 consumer predicate in Aiken](https://github.com/lambdasistemi/cardano-keri/issues/343).

**Now — planned:** Unbuilt. The predicate resolves the checkpoint as a reference input, revalidates policy, asset, script version, identity, datum and role address, and fails closed. The Lean now carries a boolean mirror of the consumable-state predicate, tied to the proposition by a proved equivalence on main, so the Aiken transcription has an executable twin to be checked against; the transcription itself is unwritten.

**Acceptance:** A downstream transaction on preprod is gated by a real checkpoint and refuses when the identity is poisoned, closed or convicted.

**Dependencies:** [S-05: Register an identity once](#s-05)

**Next:** Build the Aiken predicate against the Lean boolean mirror, with the refused cells of the Lean corpus as the negative tests.

**Evidence:** No completion evidence claimed.

### S-16

**As a KERI user outside Cardano, I want this system to accept exactly the events real KERI tooling produces, so that my existing identity works here without being wrapped or forked.**

**Tracking:** Ticketed. The parity oracle, in the safe-event-reading epic. The delegation-boundary defect that shares this epic is tracked separately as S-29 because it is a security defect, not a parity gap. [#320 read events safely](https://github.com/lambdasistemi/cardano-keri/issues/320), [#337 parity oracle](https://github.com/lambdasistemi/cardano-keri/issues/337), [#220 hear a rotation](https://github.com/lambdasistemi/cardano-keri/issues/220).

**Now — planned:** The parity oracle, with a mutant that flips the witness set, is designed and unbuilt. It answers a different question from S-29: parity asks whether we accept what KERI accepts, and S-29 asks whether an attacker can make us misread an event we do accept. The 11 September watcher conformance review pins the KERI 1.1 rules the checkpoint must match and records the corrections owed to the design prose: first-seen is the chain's own obligation for rotations, location is the sequence number, and the quorum-intersection bound replaces the claim that only colluding witnesses can receipt two versions.

**Acceptance:** The oracle accepts exactly what real KERI tooling accepts, and the witness-set mutant is rejected.

**Dependencies:** [S-04: The tree is slimmed and the size ceiling re-measured](#s-04)

**Next:** Push the proved repair off one disk, then build the oracle after the slim.

**Evidence:** [watcher conformance review](https://github.com/lambdasistemi/cardano-keri/blob/main/docs/design/watcher-conformance.md)

### S-29

**As an organisation that delegates identities to its members, I want our approval to be genuinely required before a delegated identity is registered or its keys are rotated on chain, so that stealing one of our members' identities still takes compromising us as well, which is the entire point of delegation.**

**Tracking:** Ticketed. Filed as a defect and folded into the safe-event-reading epic, to be done on the slimmed tree. The repair exists and is proved; it is sequenced behind the slim, not stalled on its own merits. [#291 the defect](https://github.com/lambdasistemi/cardano-keri/issues/291), [#320 read events safely](https://github.com/lambdasistemi/cardano-keri/issues/320).

**Now — planned:** The checkpoint decides what kind of KERI event it is reading from a byte position the submitter chooses, and nothing checks that those bytes are the event's real type field. KERI identifiers are base64url, so an attacker grinds keys until the letters they need appear inside their own data — measured at 1,216 tries and 9 milliseconds. A delegated inception then registers as an ordinary independent identity, and a delegated rotation advances with no parent approval anywhere in the picture. Two chained executable witnesses exist, built with pinned keripy and independently re-verified. The affected code is live as reference scripts on preprod. The repair is written and proved — bytes-only total-parse decoders on both the Haskell and Aiken sides that accept no caller offset — and is blocked only on the tree it must be rebased onto. The repair is published as a branch so it can no longer be lost. Waiting is affordable because the valuable part — 1,364 lines across five new files, with no deletions — cannot conflict as the tree moves; all of the conflict surface sits in the integration files that datum V2 rewrites anyway. The exposure is bounded to preprod, a test network, so no funds are at risk; it must nonetheless be closed before the preprod cutover and before any mainnet exposure.

**Acceptance:** The event type is read from a position the submitter cannot choose, the field set and order are bound to that event type, and both recorded witnesses are rejected.

**Dependencies:** [S-04: The tree is slimmed and the size ceiling re-measured](#s-04)

**Next:** Scheduled by the desk immediately after the slim (S-04) and strictly before datum V2 (S-05). The window is measured, not preferred: 6 files of the repair touch enforcement-economy code the slim deletes outright, so waiting for the slim makes the rebase smaller; and 16 files of it are integration surface that datum V2 rewrites, so landing afterwards would mean building datum V2 on a known-vulnerable decoder and retrofitting it. Integrating once is only possible between the two.

**Evidence:** [the proved repair branch](https://github.com/lambdasistemi/cardano-keri/tree/feat/291-inv-bind)

### S-32

**As someone relying on a credential, I want a credential that was issued before the identity rotated to still check out on-chain, so that rotating keys does not silently invalidate everything already issued.**

**Tracking:** Ticketed. Carved out of a larger issue on 11 September so each milestone owns its own part: the ordinary key-history work belongs here, credential consumers stay in Milestone 2, and delegated supersession goes to Milestone 7. Every requirement in the original was preserved across the cut. [#416 the checkpoint remembers every past key state](https://github.com/lambdasistemi/cardano-keri/issues/416).

**Now — planned:** The checkpoint must retain past key states, not only the current one, or a credential issued under a superseded key becomes unverifiable the moment its issuer rotates.

**Acceptance:** A credential issued under a key state that has since been rotated away from still verifies against the checkpoint.

**Dependencies:** [S-30: The watcher and incentive design is modelled in Lean before it is coded](#s-30)

**Next:** Sequences behind the Lean model of ordinary key evidence.

**Evidence:** No completion evidence claimed.

### S-33

**As someone integrating with this system, I want a published catalogue of every operation — what I supply, what I get back, and when it is refused, so that I can write an integration without reverse-engineering on-chain code or guessing at message shapes.**

**Tracking:** Ticketed. The catalogue is published and its every source file hash-matches the commit it was generated from. The issue stays open for the concrete gaps its own lane documented rather than closed over: what a software development kit would actually expose, and how it is deployed. [#400 the offered interface, with ckeri as its first consumer](https://github.com/lambdasistemi/cardano-keri/issues/400).

**Now — in-progress:** Thirty-two operations are described in KERI’s own vocabulary across the controller, watcher, relying-party, infrastructure, delegation and credential roles, with a machine-checkable model and a conformance suite behind them. What is not settled is whether operations hand back signed results or unsigned ones, whose job it is to fetch key-event and credential history, and whether the freeze operation survives the current design churn.

**Acceptance:** An integrator can implement against the published catalogue without reading a validator, and the three open interface questions are answered.

**Dependencies:** [S-01: The settled design written down once](#s-01)

**Next:** Three questions are with the operator; the software development kit and deployment gaps remain open on the issue.

**Evidence:** [the published catalogue](https://lambdasistemi.github.io/cardano-keri/offered-api/), [delivered by PR #402](https://github.com/lambdasistemi/cardano-keri/pull/402)

## Running it day to day

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-17 Every role has a command](#s-17) | outcome | Ticketed — [#325 off-chain commands](https://github.com/lambdasistemi/cardano-keri/issues/325), [#351 owner commands](https://github.com/lambdasistemi/cardano-keri/issues/351), [#183 tx-build abstraction](https://github.com/lambdasistemi/cardano-keri/issues/183) | planned | M1 desk |
| [S-18 A daemon does the hunter's watching](#s-18) | product | Ticketed — [#352 hunter daemon](https://github.com/lambdasistemi/cardano-keri/issues/352) | planned | M1 desk |
| [S-19 Identity state can be queried](#s-19) | product | Ticketed — [#353 follower, indexer, query](https://github.com/lambdasistemi/cardano-keri/issues/353) | planned | M1 desk |
| [S-20 Failures tell the user what to do](#s-20) | product | Ticketed — [#231 raw exception traces](https://github.com/lambdasistemi/cardano-keri/issues/231), [#237 list aborts on duplicates](https://github.com/lambdasistemi/cardano-keri/issues/237), [#238 payer omits UTxO values](https://github.com/lambdasistemi/cardano-keri/issues/238), [#239 checkpoint errors on a closed identity](https://github.com/lambdasistemi/cardano-keri/issues/239) | planned | M1 desk |

### S-17

**As an identity holder or hunter, I want one CLI that does registration, advancing, poisoning, closing, reopening and topping up, so that I do not have to build transactions by hand to use the system.**

**Tracking:** Ticketed. The off-chain epic leads and is the unseated dependency behind the devnet half of the acceptance suite. [#325 off-chain commands](https://github.com/lambdasistemi/cardano-keri/issues/325), [#351 owner commands](https://github.com/lambdasistemi/cardano-keri/issues/351), [#183 tx-build abstraction](https://github.com/lambdasistemi/cardano-keri/issues/183).

**Now — planned:** Unbuilt against the new design. That epic is not seated, and its absence already constrains another epic: the devnet replay cannot be green before the commands it replays exist.

**Acceptance:** Each role completes its whole job through the CLI on preprod, with reproducible transcripts.

**Dependencies:** [S-08: Close an identity, and reopen it later](#s-08); [S-12: One incarnation per identity](#s-12)

**Next:** Seat this epic after the owner's on-chain edges exist.

**Evidence:** No completion evidence claimed.

### S-18

**As a hunter, I want a daemon that watches the KEL and advances, freezes or convicts on its own, so that participating in the economy does not require me to sit and poll.**

**Tracking:** Ticketed. The hunter economy has no participants without this. [#352 hunter daemon](https://github.com/lambdasistemi/cardano-keri/issues/352).

**Now — planned:** Unbuilt. Watches the KEL and acts: advance when paid, freeze when the pool is short, convict on proof.

**Acceptance:** A daemon run against preprod advances real identities and convicts on a planted duplicity proof.

**Dependencies:** [S-11: Proved duplicity ends an identity permanently](#s-11); [S-17: Every role has a command](#s-17)

**Next:** Follows the owner commands and conviction.

**Evidence:** No completion evidence claimed.

### S-19

**As a relying application, I want a follower, indexer and query endpoint over the new datum and registry leaf, so that I can ask about an identity without scanning the chain myself.**

**Tracking:** Ticketed. Ticketed under the off-chain epic. [#353 follower, indexer, query](https://github.com/lambdasistemi/cardano-keri/issues/353).

**Now — planned:** Unbuilt against datum V2 and the registry leaf.

**Acceptance:** A query returns the current state of an identity including poison, closure and conviction.

**Dependencies:** [S-17: Every role has a command](#s-17)

**Next:** Follows the CLI.

**Evidence:** No completion evidence claimed.

### S-20

**As a first-time user, I want errors that name the actionable problem, so that I am not stuck reading a runtime stack trace to find out I need a second UTxO.**

**Tracking:** Ticketed. Four independent defects in the shipped CLI, all reproducible today and none dependent on the redesign. [#231 raw exception traces](https://github.com/lambdasistemi/cardano-keri/issues/231), [#237 list aborts on duplicates](https://github.com/lambdasistemi/cardano-keri/issues/237), [#238 payer omits UTxO values](https://github.com/lambdasistemi/cardano-keri/issues/238), [#239 checkpoint errors on a closed identity](https://github.com/lambdasistemi/cardano-keri/issues/239).

**Now — planned:** Errors surface as raw exception traces with the actionable line buried; listing aborts entirely when one identity has duplicate live checkpoints; the payer command omits UTxO values and its slot answers the wrong question; and the checkpoint command errors on a closed identity where status answers gracefully.

**Acceptance:** Each of the four reproduces before the fix and is answered with an actionable message after it.

**Dependencies:** [S-17: Every role has a command](#s-17)

**Next:** Candidates for a standalone lane whenever capacity allows; none of them needs the redesign.

**Evidence:** No completion evidence claimed.

## Delivery assurance

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-21 A gate that counts problems must fail on an empty run](#s-21) | operation | Ticketed — [#362 assert the denominator](https://github.com/lambdasistemi/cardano-keri/issues/362), [#387 two tools truncate qualified names](https://github.com/lambdasistemi/cardano-keri/issues/387), [#424 the simulator gates are wired into nothing](https://github.com/lambdasistemi/cardano-keri/issues/424) | planned | M1 desk |
| [S-22 The stories are the acceptance suite](#s-22) | outcome | Ticketed — [#354 replay story trees on a devnet](https://github.com/lambdasistemi/cardano-keri/issues/354), [#376 devnet runner reads the DSL](https://github.com/lambdasistemi/cardano-keri/issues/376), [#135 one devnet boot](https://github.com/lambdasistemi/cardano-keri/issues/135), [#382 the devnet smoke races the clock](https://github.com/lambdasistemi/cardano-keri/issues/382) | blocked | epic #326 owner |
| [S-23 Release quality is proved from outside](#s-23) | operation | Ticketed — [#184 remediation map](https://github.com/lambdasistemi/cardano-keri/issues/184), [#185 prove release quality from a fresh checkout](https://github.com/lambdasistemi/cardano-keri/issues/185) | planned | M1 desk |

### S-21

**As anyone accepting work in this milestone, I want gates that go red when they test nothing, so that a green result means something was actually checked.**

**Tracking:** Ticketed. Found by audit across all five gates and folded into the shared simulation skill as the denominator rule. Two concrete instances now carry their own tickets: the gate that reads one theorem name thirteen times instead of thirteen different ones, and the discovery that none of the three simulator gates is invoked by continuous integration at all. [#362 assert the denominator](https://github.com/lambdasistemi/cardano-keri/issues/362), [#387 two tools truncate qualified names](https://github.com/lambdasistemi/cardano-keri/issues/387), [#424 the simulator gates are wired into nothing](https://github.com/lambdasistemi/cardano-keri/issues/424).

**Now — planned:** The mutation runner prints a total of zero out of zero and exits successfully, and the scenario gate's vacuity pass reports zero rows and exits successfully. This is not hypothetical: the Lean close-out's own frozen gate exited 127 on an uncommented line before running any of its checks, and the work it was certifying was merged before anyone noticed. A check that reports nothing is indistinguishable from a check that passed. Four instances in seven days: a digest that hashed absolute paths so identical bytes failed in a new directory; a gate that read one name thirteen times instead of thirteen different ones; a pull request showing twenty-one green checks on a branch containing only documentation; and a classifier matching an error by substring, so the error named "not that error" matched it too. The starkest case is not a gate that measures the wrong thing — it is a gate that measures correctly and is never called. A gate nobody runs cannot fail, which makes it indistinguishable from one that passes. That also means every "the mainline is red" statement about these instruments describes a hand-run result, not an automated signal.

**Acceptance:** Each of the five gates goes red on an empty extent, and each guard is itself falsified.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** This is the milestone’s signature defect and its contract is still unenforced. It cannot start until the qualified-name gate repair lands, because both touch the same files. The merge of the headless backends also moved the ground under the gate repair still in review: that gate drives the simulator build and page the refactor rewrote, so its green must be retaken on the new base before it can land.

**Evidence:** No completion evidence claimed.

### S-22

**As the product owner, I want the same story trees that describe the design replayed as real transactions, so that acceptance tests what a user does, not what a developer remembered to assert.**

**Tracking:** Ticketed. The devnet half of the acceptance-suite epic. #376 depends on the DSL grammar; #135 is the single devnet boot they all share. [#354 replay story trees on a devnet](https://github.com/lambdasistemi/cardano-keri/issues/354), [#376 devnet runner reads the DSL](https://github.com/lambdasistemi/cardano-keri/issues/376), [#135 one devnet boot](https://github.com/lambdasistemi/cardano-keri/issues/135), [#382 the devnet smoke races the clock](https://github.com/lambdasistemi/cardano-keri/issues/382).

**Now — blocked:** Blocked on the off-chain commands it would replay: there is no devnet green to be had before those commands exist. One grammar must serve both the simulator and the devnet runner — a change to it has to break the runner's build rather than diverge silently, and today nothing enforces that. Separately, the devnet smoke this suite will run on is itself unreliable: it builds transactions whose validity interval expires before submission on a loaded machine, so it fails on branches that cannot have caused it and its red reads the same whether the cause is a regression or a slow runner.

**Acceptance:** Every trunk and fork of the fifteen stories replays green on one devnet boot, and every refusal name is reached by a refused transaction.

**Dependencies:** [S-03: The design is reviewed by playing it, not by reading proofs](#s-03); [S-17: Every role has a command](#s-17)

**Next:** Hold the replay until the off-chain commands are seated. The devnet smoke's timing race is being fixed now, independently, because an acceptance suite standing on an unreliable harness cannot be trusted when it matters.

**Evidence:** No completion evidence claimed.

### S-23

**As the operator, I want release quality established from a fresh checkout rather than from a developer's machine, so that what ships is what was tested.**

**Tracking:** Ticketed. Both were written against the previous design and need re-cutting against plan v2 before they are dispatched. [#184 remediation map](https://github.com/lambdasistemi/cardano-keri/issues/184), [#185 prove release quality from a fresh checkout](https://github.com/lambdasistemi/cardano-keri/issues/185).

**Now — planned:** Not started, and the tickets predate the redesign. Their intent survives; their content does not.

**Acceptance:** A fresh clone reproduces the release evidence with no developer-machine state.

**Dependencies:** [S-22: The stories are the acceptance suite](#s-22)

**Next:** Re-cut against plan v2 before dispatch.

**Evidence:** No completion evidence claimed.

## Reaching a stranger

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-24 A stranger can complete the whole lifecycle from the docs](#s-24) | outcome | Ticketed — [#327 docs from the stories](https://github.com/lambdasistemi/cardano-keri/issues/327), [#355 user guide from the stories](https://github.com/lambdasistemi/cardano-keri/issues/355), [#166 the stranger run](https://github.com/lambdasistemi/cardano-keri/issues/166) | in-progress | M1 desk |
| [S-25 Deployed to preprod and released as 0.5.0](#s-25) | outcome | Ticketed — [#328 preprod cutover and release](https://github.com/lambdasistemi/cardano-keri/issues/328), [#356 deploy and migrate](https://github.com/lambdasistemi/cardano-keri/issues/356), [#357 release 0.5.0](https://github.com/lambdasistemi/cardano-keri/issues/357), [#279 inventory preprod v0](https://github.com/lambdasistemi/cardano-keri/issues/279), [#422 the release pipeline is blocked by a stale release PR](https://github.com/lambdasistemi/cardano-keri/issues/422) | planned | M1 desk |

### S-24

**As someone who has cloned nothing, I want to install the released tool and run the full identity lifecycle using the published docs alone, so that the system is usable by people who did not build it.**

**Tracking:** Ticketed. The documentation epic, plus the original stranger-run story. The docs are written from the stories, with the simulations on the pages. [#327 docs from the stories](https://github.com/lambdasistemi/cardano-keri/issues/327), [#355 user guide from the stories](https://github.com/lambdasistemi/cardano-keri/issues/355), [#166 the stranger run](https://github.com/lambdasistemi/cardano-keri/issues/166).

**Now — in-progress:** A partial rewrite of the user guide exists on a branch and has been sitting unowned since before the pause; its seat was never dispatched. The docs site already carries both simulations and four pages distinguishing what ships from the accepted design.

**Acceptance:** A stranger completes register, rotate, poison, close and reopen on preprod from the published docs, with reproducible transcripts.

**Dependencies:** [S-03: The design is reviewed by playing it, not by reading proofs](#s-03)

**Next:** Dispatch the docs seat; the partial rewrite is rotting on its branch and is the second priority behind the Lean close-out.

**Evidence:** [docs site](https://lambdasistemi.github.io/cardano-keri/)

### S-25

**As an identity holder, I want an installable release running against a deployed preprod family and registry, so that I can actually use this rather than read about it.**

**Tracking:** Ticketed. The cutover-and-release epic. #279 must be answered first — an ARMED or FROZEN v0 checkpoint blocks the cutover entirely. The release pipeline itself has been failing since 7 September: an eleven-day-old release pull request blocks the planner from opening any new one, so no release can currently be cut at all. Awaiting a decision on whether that pull request is merged or closed. [#328 preprod cutover and release](https://github.com/lambdasistemi/cardano-keri/issues/328), [#356 deploy and migrate](https://github.com/lambdasistemi/cardano-keri/issues/356), [#357 release 0.5.0](https://github.com/lambdasistemi/cardano-keri/issues/357), [#279 inventory preprod v0](https://github.com/lambdasistemi/cardano-keri/issues/279), [#422 the release pipeline is blocked by a stale release PR](https://github.com/lambdasistemi/cardano-keri/issues/422).

**Now — planned:** Not started. Publication is explicitly inside this milestone, not excluded from it: the outcome test cannot be satisfied without a published release.

**Acceptance:** Release 0.5.0 installs and completes the lifecycle against deployed preprod scripts, with the manifests reissued.

**Dependencies:** [S-24: A stranger can complete the whole lifecycle from the docs](#s-24)

**Next:** Last in the dependency order; the preprod v0 inventory can be answered at any time.

**Evidence:** No completion evidence claimed.

## Team operations

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-26 Supervision is event-driven and bounded](#s-26) | operation | Standing obligation | standing | M1 desk |
| [S-27 Cross-boundary contracts have named enforcement or none](#s-27) | operation | Standing obligation | standing | M1 desk |
| [S-28 Internal process does not leak into public artifacts](#s-28) | operation | Ticketed — [#275 scrub process leaks](https://github.com/lambdasistemi/cardano-keri/issues/275) | planned | M1 desk |

### S-26

**As the operator, I want supervisors that wait on events rather than poll, so that the factory's cost goes into work rather than into watching.**

**Tracking:** Standing obligation. Continuing obligation from the 2026-09-06 contract change; enforced by a mechanically checkable journal line at every supervising seat.

**Now — standing:** Every supervising seat under this milestone journals a checkable reload line and holds to one long wait per turn. Nine seats were verified by the desk reading each journal rather than accepting a claim; both epics filed rosters, and one honestly recorded a pane whose role it could not yet attest. Polling supervisors were measured at 38% of the entire factory's spend, so this is a cost control, not a style preference. Merge decisions for this milestone moved to the milestone desk on 11 September. The evidence standard did not move with the authority: no merge onto an unaudited commit, none where the reviewed commit is not the one being merged, and none where the green checks covered nothing.

**Acceptance:** Every supervising seat's journal carries the exact reload line, verified by the desk rather than asserted by the seat.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Close the one unattested pane role at the #365 lane's resume.

**Evidence:** No completion evidence claimed.

### S-27

**As the operator, I want every interface between components recorded with the check that enforces it, so that a seam cannot drift while both sides stay green.**

**Tracking:** Standing obligation. Ten contracts registered; six are enforced by nothing today. Four have commissioned tickets; two have no owner inside this milestone.

**Now — standing:** The script size ceiling, the gate denominators, the keripy parity oracle and the verification-cost bound each have a commissioned ticket. The MPFS registry interface and the preprod deployment manifest have no owner inside this milestone — the first because it is cross-organisation, the second because its epic is unopened.

**Acceptance:** No entry sits at enforced-none without either a commissioned check or a recorded waiver.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Chase the two unowned entries when their epics are seated.

**Evidence:** No completion evidence claimed.

### S-28

**As anyone reading this repository, I want pull requests and issues free of internal orchestration vocabulary, so that the public record describes the software, not the machinery that produced it.**

**Tracking:** Ticketed. Open and unowned; this wiki page is written under the same constraint. [#275 scrub process leaks](https://github.com/lambdasistemi/cardano-keri/issues/275).

**Now — planned:** A sweep of pull request descriptions across the repository for internal-process vocabulary has been open for some time and has never been dispatched.

**Acceptance:** No public artifact carries internal role, pane or runtime vocabulary.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Batch with another documentation lane rather than seating it alone.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `2daa83dd2f29577f0ae378f4543119b1a981e55c1d34d49916ea75803ed3d9c7`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
