## Saturday 1st

### The indexer follower runs on preprod (PV)

- Merged [feat(indexer): run and query the follower on preprod #191][191] —
  `nix run ./offchain#ckeri-follower` indexes live against the M1 preprod
  node, watchable in the background, with an interactive shell over the same
  local RocksDB store; restores the vertical slice left open by #178 (#171).

### The day-0 release pipeline ships, and gets hammered straight (PV)

- Merged [chore: add the day-0 release pipeline #197][197] — establishes the
  day-0 release path: Cabal owns the version, and a person without a clone
  can download a tagged Linux `ckeri` artifact from the releases page (#196).
- Merged [feat(release): compute the PVP bump from conventional commits, seed the first version #201][201],
  [fix(release): configure git identity for the planner's commit #202][202],
  [fix(release): provide jq for the release-metadata step #200][200] — the
  first real shepherded cut exposes and fixes three planner defects in
  sequence: no PVP bump was ever computed, the planner's commit step had no
  git identity, and the publish step's `jq` call hit exit 127.
- Merged [fix(release): give DEB/RPM the real Cabal version, not fpm's 1.0 default #207][207],
  [fix(release): reach the next-version check when the current tag already exists #208][208],
  [fix(release): fix changelog insertion silently no-op'ing on unexpanded $$ #210][210]
  — three more real defects surface while shepherding v0.1.0 through v0.1.1:
  bundled DEB/RPM assets reported package version `1.0`, the "tag already
  exists" branch made every release after the first unreachable, and the
  changelog insert silently no-op'ed on an unexpanded `$$` in a temp filename.
- Merged [chore(196): stamp post-merge tasks A-1 and A-2 #199][199],
  [chore(196): stamp post-merge tasks A-3 and A-4, correct A-2 #206][206],
  [chore(196): record the real v0.1.1 acceptance and the full defect trail #212][212],
  [chore(196): record the real RPM install evidence, close out the ticket #214][214]
  — closes #196 with the genuine v0.1.1 acceptance record and the full
  defect trail found while shepherding it.

## Sunday 2nd

### The hosted query endpoint goes live; release CI gets a real token (PV)

- Merged [feat: host the transactional KERI query endpoint #198][198] — hosts
  the #175/#188 in-process follower behind a public read-only HTTPS API, so
  a person with only `curl` can inspect a checkpoint, a witness-board
  record, and watchability, each answer carrying `as_of_slot` and
  `tip_lag_slots` (closes #176).
- Merged [fix(release): use the App token for gh so release PRs get real CI #204][204]
  — the planner's release PRs were stuck at `action_required` because `gh pr
  create` ran with the default token, which GitHub gates behind manual
  approval; switches to the App-minted token for every future release PR.

> **Week of Aug 3rd** — Production query backends and a hosted board
> catalog land, while a first attempt to execute the exact compiled Plutus
> programs in the pinned Lean UPLC evaluator hits a hard limit —
> `Blake2b_256` is unsupported, a measurement result rather than a partial
> pass. The operator's 0.2.0 preprod postmortem becomes six story specs,
> and the advance path goes permissionless: a stranger holding only the
> public KEL can now submit a valid rotation. `cardano-cli` leaves the
> transaction path entirely in favor of in-process node communication, and
> the week closes by introducing one provider-neutral chain-query algebra
> behind a locked, CI-enforced offchain flake.

## Monday 3rd

### Production query backends, the hosted board catalog, and Blaster's first hard limit (PV)

- Merged [feat: add production query backends #216][216] — one fail-closed
  typed query backend seam for local, hosted-endpoint, and Koios sources;
  retires the temporary `ckeri-follower` executable (#177).
- Merged [feat(query): expose hosted board catalog #224][224] — `GET /board`
  returns the complete authenticated hosted board catalog with
  `as_of_slot`/`tip_lag_slots`, part of #177.
- Merged [feat: measure exact-UPLC preparation and production tractability #215][215]
  — a first attempt to execute the exact compiled production Plutus programs
  in the pinned Lean UPLC evaluator: the observer withdraw path reaches
  `Blake2b_256`, a builtin the pinned evaluator does not implement. Recorded
  as a terminal FAIL bound to an exact program, pin, and step count — a
  measurement result, not a partial pass.
- Merged [chore: gitignore root dist-newstyle/ created by dev-shell #187][187]
  — the dev-shell's root `dist-newstyle/` was untracked and growing past
  1.2G, risking an accidental `git add -A` stage (#179).

### The 0.2.0 preprod postmortem becomes six specs; witnessed-history verification opens (PV)

- Merged [docs(specs): land the operator's 0.2.0 experiment findings as story specs #233][233]
  — lands six story specs from the operator's `ckeri 0.2.0` funded-lifecycle
  preprod experiment, one per filed finding (#226, #227, #228, #232, and
  two more); record-first, no behavior change.
- Opened [feat(ckeri): verify witnessed key history against Cardano #225][225]
  — `ckeri verify <AID>`: independently samples witnessed KERI histories and
  compares them against authenticated Cardano observations, the read-side
  foundation shared by the future relayer and hunter (closes #220).

## Tuesday 4th

### Permissionless advance, and cleanup from the 0.2.0 postmortem specs (PV)

- Merged [onchain: permissionless advance — authenticate rotation from the KEL #222][222]
  — controller signatures now verify directly against the KERI `rot`
  event's own bytes instead of a reconstructed Cardano-domain preimage; a
  stranger holding only the public KEL can submit a valid advance (closes #219).
- Merged [fix(cli): name missing query manifest inputs #242][242] — release
  users running read-query commands outside a source checkout now get a
  concise diagnostic naming the missing `--manifest`/`--board-manifest`
  input and its resolved path (closes #228).
- Merged [fix: stop caching a stale, pre-a09058f E2E validator blueprint #243][243]
  — the E2E Nix fixed-output blueprint derivation was substituting a cached
  path by declared hash regardless of source changes, silently masking
  every `onchain/` change from E2E coverage since the hash was last bumped
  (closes #235).
- Merged [docs: add the Why Cardano page, and correct how the backer anchors #244][244]
  — a front-door page answering "isn't this already done by a backer?", and
  a factual correction found while checking that claim against the backer's
  source.

## Wednesday 5th

### Blaster baseline and dependency bump (PV)

- Merged [feat(234): bump Lean-blaster and PlutusCoreBlaster, add trust-base identity check #252][252]
  — bumps both Lean blaster dependencies, repairs the three resulting build
  breakages, and adds a permanent check that every trust-base row backed by
  a `flake.lock` node documents its identity (closes #234).
- Opened [feat: establish post-Conway E baseline and stranger evidence-bundle skeleton #251][251]
  — freezes the first P0 execution identity (commit + toolchain + variant,
  `PlutusV3` / post-Conway / `defaultFunSemanticsVariantE`) for the compiled
  Aiken validators, with the machinery to make that claim falsifiable.

## Friday 7th

### cardano-cli leaves the transaction path (PV)

- Merged [feat: remove cardano-cli from transaction path #221][221] —
  replaces shelling out to the `cardano-cli` binary with direct in-process
  node communication for all five operations: deploy, register, advance,
  close, and the discovery-endpoint board; failures become typed values
  instead of parsed strings (closes #181).

## Sunday 9th

### One chain-query algebra, and a locked offchain flake (PV)

- Merged [feat: add one chain-query algebra #258][258] — one
  provider-neutral six-operation chain-query algebra with an opaque
  interpreter boundary, one whole-program local interpreter transaction,
  and honest Koios `LegacySequential` consistency rather than a false
  atomicity claim (closes #257).
- Merged [ci: enforce the committed offchain flake lock #260][260] — treats
  the committed `offchain/flake.lock` as immutable CI input, guarding every
  direct Nix invocation with `--no-write-lock-file` (closes #259).

> **Week of Aug 10th** — Koios is fully retired from the write path, and
> every write-phase chain read is routed through the new ChainQuery
> algebra, making its local interpreter the sole source of truth for
> transaction construction. A real funds-safety defect is closed — phase-2
> collateral loss is now bounded to 5 ADA instead of the whole selected
> UTxO, following the operator's ~4,993 tADA incident — alongside
> recovering and verifying the already-deployed board validator and
> deriving the public-surface guard straight from GHC. The week ends
> landing checkpoint-validator migration support, authenticated
> enforcement bounty payees, and live entitlement e2e coverage, while a
> relayer automation contract and a Blaster build-order fix are opened for
> the next one.

## Monday 10th

### Koios leaves the write path (PV)

- Merged [M1: remove Koios from the write path — local tier only #261][261]
  — every transaction-producing `ckeri` path now reads through the local
  follower/indexer, with settlement observed from the follower's own
  tracking; read-only provider commands stay separate (closes #240).

## Tuesday 11th

### Write-path reads move onto the ChainQuery algebra; the public-surface guard derives from GHC (PV)

- Merged [Route every write-path read through the ChainQuery algebra #264][264]
  — routes every transaction build-phase chain read through #257's local
  interpreter, making it the sole acquisition authority for write
  composition (closes #262).
- Merged [Derive the public-surface guard from GHC export information #267][267]
  — derives the #262 public-surface guard from GHC's resolved export
  information for every Cabal-exposed library module, instead of a
  hand-maintained set (closes #266).

### Recovering the deployed board validator, and bounding phase-2 collateral loss (PV)

- Merged [Recover and verify the deployed endpoint-board validator #268][268]
  — a clean historical Nix rebuild at the original source commit reproduces
  the manifest blueprint hash and the exact deployed program; no
  redeployment or live-chain action required (closes #263).
- Merged [fix: bound phase-2 collateral loss #269][269] — bounds every
  `ckeri` Plutus transaction's worst-case phase-2 collateral loss to 5 ADA,
  down from the entire selected collateral UTxO — roughly 4,993 tADA in the
  operator's 2026-08-03 incident (closes #232).

### Docs and process housekeeping (PV)

- Merged [docs: KERI projection constitution + architecture doc corrections #273][273]
  — adds Core Principle VI: Cardano projects the KERI KEL and never
  originates identity state; corrects architecture pages so conviction is
  consistently a burn-only terminal edge with no checkpoint successor
  (closes #272).
- Merged [chore: add a PR description template #276][276] — adds
  `.github/pull_request_template.md` prompting for what changed, why, how
  to verify, and limits (#275).

## Thursday 13th

### Board OOBI registration gets one-use owner authorization (PV)

- Merged [onchain: bind board OOBI registration to one-use owner authorization #277][277]
  — binds the exact endpoint record and Cardano owner into a stable
  authorization payload, consumed via a transaction-input nonce so an
  authorization is one-use, requiring the owner's payment-key witness
  (#253).

## Friday 14th

### Validator migration, bounty authentication, and live entitlement e2e coverage (PV)

- Merged [feat: support checkpoint validator version migration #270][270] —
  defines the validator-migration mandate and lands the S254-1 checkpoint
  family: stable versioned migration wire types with cross-runtime parity,
  lossless controller indices (#254).
- Merged [onchain: authenticate enforcement bounty payees #278][278] — adds
  the family-independent bounty commitment component: versioned wire types,
  canonical CBOR vectors, authentic opening, mature reveal/refund, and
  permissionless expired sweep with a finite `commitment_lifetime` (#271).
- Merged [test(e2e): wire live entitlement commitments #282][282] —
  restores the live #137/#138/#151 checkpoint stories and wires every
  Freeze/Convict reveal to an authentic #271 bounty commitment opened,
  observed, and matured on the devnet.

### Relayer contract frozen; Blaster elaboration order fixed (PV)

- Opened [feat(relayer): automate witnessed checkpoint advances #288][288] —
  draft: the frozen, decision-complete contract for `ckeri relayer run`, an
  unattended daemon that discovers witnessed KEL endpoints and drives
  permissionless checkpoint advances; behavior implementation pending
  (specs/162-relayer/).
- Opened [fix(blaster): derive Lean bridge elaboration order from module imports #290][290]
  — replaces the lexical `sort`-order module elaboration, which only
  coincidentally matched dependency order, with a real topological
  derivation after new modules broke that coincidence (closes #289).

> **Week of Aug 17th** — A delegated-AID feasibility evaluation is recorded
> for the future M7 milestone, and the projection-fidelity design record
> lands. A measured control settles the M12 family's witness-carriage
> question in favor of reference inputs over inline — but a formal audit
> then returns three blocking findings against that PR, and it is reverted
> pre-release before anything ships. The accepted S0 size-failfast content
> relands cleanly on top, and the week closes with MPF key derivation from
> verified KERI events opened against a frozen gate.

## Monday 17th

### Delegated-AID feasibility evaluation recorded (PV)

- Opened [docs(134): record the delegated-AID feasibility evaluation #298][298]
  — records the feasibility evaluation for milestone M7 (delegated AIDs,
  the GLEIF issuer chain): acceptance predicates, architecture comparison,
  threat model, and costs against live mainnet parameters. Spec-only, no
  code or gate touched.

## Wednesday 19th

### Projection-fidelity design record lands (PV)

- Merged [docs: land the projection-fidelity design record #301][301] —
  lands the byte-exact record-cursor projection-fidelity design record
  (#300).

## Thursday 20th

### S2 witness carriage settled by measurement: reference wins (PV)

- Merged [feat(m11): determine S2 witness mode with a measured inline control #302][302]
  — measures whether the M12 family's central transaction should carry
  scripts as reference inputs or inline witnesses, keeping the inline
  branch built and executed rather than argued away. Result: REFERENCE
  carriage, with the two routinely-conflated limits measured separately.

## Friday 21st

### PR 302 reverted after audit-2 findings (PV)

- Merged [revert: back out PR 302 pending audit-2 findings #303][303] — a
  formal audit over `8c546e16..228a0cdd` returns three blocking findings;
  the precommitted consequence is a pre-release revert of the merge, with
  nothing released or deployed so the revert window stays intact.

## Saturday 22nd

### S0 size-failfast content relands (PV)

- Merged [reland(m11): restore accepted S0 size-failfast content #304][304]
  — relands the accepted S0 size-failfast content onto current `main`,
  preserving exact git blob and mode identity for all 31 accepted S0 paths;
  sole modification is a 13-line S0-only deployment classifier.

## Sunday 23rd

### Deriving MPF keys from verified KERI events (PV)

- Opened [feat(m11): derive MPF keys from verified events #305][305] —
  derives the M1.2 record MPF key from verified KERI event identity
  `(i, s, p, d)`, reducing the redeemer to the sibling proof; frozen gate
  `r1-event-key-v2`.

> **Week of Aug 24th** — The week opens quiet on the repo before
> projection-fidelity requirements are formally stated as four
> separately-gated future slices, still docs+spec only with no
> implementation yet. A dependency bump to `merkle-patricia-forestry`
> v2.1.0 is opened to carry forward two upstream regression-proof fixes,
> and both PRs remain open as the week continues.

## Thursday 27th

### Projection-fidelity requirements specified (PV)

- Opened [docs+spec: state projection-fidelity requirements #306][306] —
  states four separately-gated future slices for projection fidelity under
  `specs/300-projection-fidelity/`; docs+spec only, no implementation
  (#300).

## Friday 28th

### MPF proof verification bumped to v2.1.0 (PV)

The Merkle Patricia Forestry dependency moves from v2.0.0 to v2.1.0 across the Aiken manifest and lock and the hermetic Nix source and cache metadata. The bump carries two upstream `excluding()` fixes, and the permanent regression proofs for both stay in place. The change is specified first and implemented the same day ([#308][308]).

## Saturday 29th

### Current-key compromise and conviction terminality (PV)

The docs now state what happens when the current signing key is compromised, and correct how terminal a conviction is. Duplicity is reported as a fact observed by a watcher, not as a recovered verdict ([#309][309]).

> **Week of Aug 31st** — The delegated-AID feasibility record and the MPF v2.1.0 bump merge, and the release pipeline is repaired so changelogs are generated and the planner no longer skips silently.

## Monday 31st

### Merges and release repair (PV)

The delegated-AID feasibility evaluation ([#298][298]) and the MPF v2.1.0 bump ([#308][308]) are merged. The release workflow is fixed: changelog generation works again and the planner no longer skips a release without saying so ([#310][310]).

[187]: https://github.com/lambdasistemi/cardano-keri/pull/187
[191]: https://github.com/lambdasistemi/cardano-keri/pull/191
[197]: https://github.com/lambdasistemi/cardano-keri/pull/197
[198]: https://github.com/lambdasistemi/cardano-keri/pull/198
[199]: https://github.com/lambdasistemi/cardano-keri/pull/199
[200]: https://github.com/lambdasistemi/cardano-keri/pull/200
[201]: https://github.com/lambdasistemi/cardano-keri/pull/201
[202]: https://github.com/lambdasistemi/cardano-keri/pull/202
[204]: https://github.com/lambdasistemi/cardano-keri/pull/204
[206]: https://github.com/lambdasistemi/cardano-keri/pull/206
[207]: https://github.com/lambdasistemi/cardano-keri/pull/207
[208]: https://github.com/lambdasistemi/cardano-keri/pull/208
[210]: https://github.com/lambdasistemi/cardano-keri/pull/210
[212]: https://github.com/lambdasistemi/cardano-keri/pull/212
[214]: https://github.com/lambdasistemi/cardano-keri/pull/214
[215]: https://github.com/lambdasistemi/cardano-keri/pull/215
[216]: https://github.com/lambdasistemi/cardano-keri/pull/216
[221]: https://github.com/lambdasistemi/cardano-keri/pull/221
[222]: https://github.com/lambdasistemi/cardano-keri/pull/222
[224]: https://github.com/lambdasistemi/cardano-keri/pull/224
[225]: https://github.com/lambdasistemi/cardano-keri/pull/225
[233]: https://github.com/lambdasistemi/cardano-keri/pull/233
[242]: https://github.com/lambdasistemi/cardano-keri/pull/242
[243]: https://github.com/lambdasistemi/cardano-keri/pull/243
[244]: https://github.com/lambdasistemi/cardano-keri/pull/244
[251]: https://github.com/lambdasistemi/cardano-keri/pull/251
[252]: https://github.com/lambdasistemi/cardano-keri/pull/252
[258]: https://github.com/lambdasistemi/cardano-keri/pull/258
[260]: https://github.com/lambdasistemi/cardano-keri/pull/260
[261]: https://github.com/lambdasistemi/cardano-keri/pull/261
[264]: https://github.com/lambdasistemi/cardano-keri/pull/264
[267]: https://github.com/lambdasistemi/cardano-keri/pull/267
[268]: https://github.com/lambdasistemi/cardano-keri/pull/268
[269]: https://github.com/lambdasistemi/cardano-keri/pull/269
[270]: https://github.com/lambdasistemi/cardano-keri/pull/270
[273]: https://github.com/lambdasistemi/cardano-keri/pull/273
[276]: https://github.com/lambdasistemi/cardano-keri/pull/276
[277]: https://github.com/lambdasistemi/cardano-keri/pull/277
[278]: https://github.com/lambdasistemi/cardano-keri/pull/278
[282]: https://github.com/lambdasistemi/cardano-keri/pull/282
[288]: https://github.com/lambdasistemi/cardano-keri/pull/288
[290]: https://github.com/lambdasistemi/cardano-keri/pull/290
[298]: https://github.com/lambdasistemi/cardano-keri/pull/298
[301]: https://github.com/lambdasistemi/cardano-keri/pull/301
[302]: https://github.com/lambdasistemi/cardano-keri/pull/302
[303]: https://github.com/lambdasistemi/cardano-keri/pull/303
[304]: https://github.com/lambdasistemi/cardano-keri/pull/304
[305]: https://github.com/lambdasistemi/cardano-keri/pull/305
[306]: https://github.com/lambdasistemi/cardano-keri/pull/306
[308]: https://github.com/lambdasistemi/cardano-keri/pull/308
[309]: https://github.com/lambdasistemi/cardano-keri/pull/309
[310]: https://github.com/lambdasistemi/cardano-keri/pull/310
