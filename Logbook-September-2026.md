> **Week of Aug 31st** — The M1 return is rebuilt Lean-first. The checkpoint machine is stated, audited and proved (T1-T16), a registry machine is added as an instance of the MPFS cage, and both get executable browser simulators checked against traces emitted by the Lean. The week closes with a second slice (close by the next keys, tombstones, reopen) and a third (active, parked with the hash, convicted) proved with mutation campaigns.

## Wednesday 2nd

### Checkpoint machine proved, simulator and registry begin (PV)

The checkpoint machine is written in Lean with theorems T1-T16, re-cut once after a statement audit, then proved with no `sorry`; a guard-mutation campaign turns red for the right reason on all eight mutants ([#313][313]). A browser simulator transcribes the step function with the same theorems as executable properties, plays fifteen story scenarios, and is gated by a trace driver that emits Lean's verdict on every step ([#315][315]). In parallel the registry is modelled as an instance of the MPFS cage, with theorems R1-R12, its own trace driver, an 11/11 mutation campaign and a simulator page ([#317][317]).

## Thursday 3rd

### Second slice, registry rulings and a playable simulator (PV)

The second slice adds close by the next keys, the closed tombstone, reopen, and signed intents; it is proved at 58 theorems. The registry gains status leaves, checkpoints that come and go, reap and revive, and theorems R1-R14, with the operator's rulings recorded verbatim in the design note. Both simulators become tree-shaped plays with a fixed HUD, lamps naming their theorem, and a punchline recap, and the entry docs and architecture pages are rewritten around the M1 return, with the enforcement-economy pages deleted.

## Friday 4th

### Third slice and a wave of Lean tooling (PV)

The third slice (active, parked with the hash, convicted, with the reap and the revival) is stated, audited, re-cut and proved at 74 theorems, with a 40/40 mutation campaign and the simulator following ([#360][360]). Audit findings are fixed so the campaign runner emits its own control and each checker row has a fabricated violation. Four more tickets open and are worked in parallel: exact transition inversions for the registry and the checkpoint step ([#369][369], [#370][370]), retiring the superseded lifecycle machine ([#372][372]), a frozen-tree audit report ([#371][371]), a semantic-atom ledger with a Cage/Samaritan mutation campaign at 79/79 atoms ([#373][373]), and a scenario DSL for the simulator ([#378][378]).

> **Week of Sep 7th** — The parallel Lean-quality tickets land together. The user guide is rewritten from the stories with a simulation on every page, the identity architecture is taught through playable scenarios, and the mutation gate becomes executable with portable receipts. The week ends with the credential-verification design and 71 ACDC, revocation-mirror and delegation statements, proved by Thursday.

## Monday 7th

### Audit and inversion tickets merge (PV)

The registry and checkpoint inversions, the lifecycle retirement, the frozen-tree audit findings, the semantic-atom campaign (with its cold-acceptance repair) and the scenario DSL all merge. The user guide is rewritten from the stories with the simulation on every page ([#380][380]), the semantic-atom gate is made executable with portable mutation evidence ([#386][386]), and simulator session-tree logic is factored into headless backends ([#379][379]).

## Tuesday 8th

### Identity architecture with playable scenarios (PV)

The architecture pages now teach identity through scenarios the reader can play ([#389][389]).

## Thursday 10th

### Credential verification design and ACDC statements (PV)

The design for verifying a credential against the checkpoint is recorded: historical rotations are replayed at registration, and delegation and the TEL are independent ([#399][399]). Unproven Lean statements for ACDC admission, the revocation mirror and delegation are written, repaired after audit, then all 71 are proved (M1-M13, C1-C20, D1-D18 and others) ([#401][401], [#403][403]). Lean model profiles are specified and an HTML API reference is generated from them ([#402][402]).

## Friday 11th

### Lean becomes the behavioral authority (PV)

The constitution is amended so Lean is the behavioral authority, with model-first rulings applied retroactively ([#436][436]); Lean-governed work loads the code-the-design skill ([#440][440]). A watcher conformance review and the Lean invariants plan are recorded ([#407][407]), the registry's upstream is pointed at singular, the KERI specification is linked from every story page, and three corrections from onboarding readers are folded in. Several design and cleanup PRs are opened for the checkpoint, bonds and registry record, the frozen Lean inventory, retiring the enforcement economy, and the preprod checkpoint inventory.

> **Week of Sep 14th** — Quiet outside one theme: the registry lifecycle is repaired in Lean, with custody proofs for close and revival, followed by an executed mutation campaign.

## Monday 14th

### Registry lifecycle repair (PV)

Ruling 12 is carried into the registry machine and its six claims proved, and the driver drops the grace window the registry no longer has. The obligation record lists what is proved, stated, and owed with owners, and a mutation campaign of five mutants all turns red at its target.

## Tuesday 15th

### Registry close and revival merged (PV)

The registry close and revival with custody proofs lands after repairing custody stories and corpus generation ([#441][441]). A series of attempts to bind to Singular's Lean as a pinned dependency is re-cut twice and reopened as a final cut.

> **Week of Sep 21st** — Demo planning: dated Cardano KERI demo plays are written down.

## Wednesday 23rd

### Demo plays (PV)

Dated demo plays are drafted, binding identity rehearsals to Lean sources, recording the keripy and ckeri preprod baseline, rehearsing checkpoint close and story fixtures, and giving every later card a preprod recording path.

## Thursday 24th

### Demo series merged (PV)

The dated demo series for 2026-2027, with major demo releases and indexer readbacks planned, is merged ([#448][448]).

[313]: https://github.com/lambdasistemi/cardano-keri/pull/313
[315]: https://github.com/lambdasistemi/cardano-keri/pull/315
[317]: https://github.com/lambdasistemi/cardano-keri/pull/317
[360]: https://github.com/lambdasistemi/cardano-keri/pull/360
[369]: https://github.com/lambdasistemi/cardano-keri/pull/369
[370]: https://github.com/lambdasistemi/cardano-keri/pull/370
[371]: https://github.com/lambdasistemi/cardano-keri/pull/371
[372]: https://github.com/lambdasistemi/cardano-keri/pull/372
[373]: https://github.com/lambdasistemi/cardano-keri/pull/373
[378]: https://github.com/lambdasistemi/cardano-keri/pull/378
[379]: https://github.com/lambdasistemi/cardano-keri/pull/379
[380]: https://github.com/lambdasistemi/cardano-keri/pull/380
[386]: https://github.com/lambdasistemi/cardano-keri/pull/386
[389]: https://github.com/lambdasistemi/cardano-keri/pull/389
[399]: https://github.com/lambdasistemi/cardano-keri/pull/399
[401]: https://github.com/lambdasistemi/cardano-keri/pull/401
[402]: https://github.com/lambdasistemi/cardano-keri/pull/402
[403]: https://github.com/lambdasistemi/cardano-keri/pull/403
[407]: https://github.com/lambdasistemi/cardano-keri/pull/407
[436]: https://github.com/lambdasistemi/cardano-keri/pull/436
[440]: https://github.com/lambdasistemi/cardano-keri/pull/440
[441]: https://github.com/lambdasistemi/cardano-keri/pull/441
[448]: https://github.com/lambdasistemi/cardano-keri/pull/448
