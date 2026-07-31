> **Week of Jul 6th** — The project goes public: cardano-aid is renamed to
> cardano-keri across the Haskell namespace, the Aiken package, and the
> value-write signing domain, the repository is opened with meeting material
> kept out of the tree, and the docs site starts deploying to GitHub Pages.
> The week then turns technical — the identity specs (detached-signature
> authorization envelope, key-state UTxO, permissionless pre-rotation) are
> frozen and the org-standard CI shape is restored so tests actually run.
> The central question, whether BLAKE3 genesis verification can fit a Plutus
> transaction, is chased from a flat "does not fit" verdict through four
> optimization rounds to a lane-packed implementation where the whole
> single-chunk domain fits the mainnet budget.

## Tuesday 7th

### Public release and docs deploy (PV)

- Merged [docs: GitHub Pages deploy + README refresh #55][55] — docs deploy
  to GitHub Pages on main with PR previews; README refreshed for the public
  repo (closes [#53][i53], [#54][i54]).
- Merged [docs: speckit constitution + gitignore #60][60] — `speckit init`
  with a filled constitution under `.specify/`, result symlinks gitignored
  (closes [#59][i59]).
- Merged [docs: add milestones slide deck #64][64] — technical milestones
  deck added as a static docs asset and linked from the roadmap.

### Identity spec groundwork (PV)

- Merged [docs(spec): detached-signature authorization envelope #61][61] —
  Option A spec: normative CBOR envelope layout, sign-the-digest procedure,
  an 11-check threshold-aware Aiken verification contract, and the strict
  `key_seq` freshness rule (part of #34, spec for #39).
- Merged [docs(spec): identity key-state UTxO + permissionless pre-rotation #62][62]
  — freezes the list-shaped, threshold-capable `KeyState` (per-key digests +
  weights + threshold), its `trie_key` derivation, and versioning story
  (spec for #24, epic #21).

## Wednesday 8th

### Primers and model vetting (PV)

- Merged [docs: add ACDC primer #65][65] — primer on the credential layer
  above KERI: SAIDs, edge-chaining, the four-hop vLEI chain, TEL revocation,
  and how M1/M2 verify a chain on-chain.
- Merged [docs(vetting): re-vet the canonical permissionless model #67][67] —
  independent re-vet of the current permissionless model, filing finding
  issues and marking the #24 blockers (closes [#15][i15]).

### CI hardening (PV)

- Merged [ci: org-standard CI shape #66][66] — CI was a false green that
  built artifacts but never ran their tests; now runs unit tests, adds a
  dev-shell cabal gate and cachix, with a justfile mirroring CI across both
  planes (closes [#56][i56], [#57][i57]).

## Thursday 9th

### Identity model design (PV)

- Merged [design(68): frozen KeyState/trie_key shape #82][82] — vLEI-grounded
  design discussion freezing the list-shaped, threshold-capable KeyState that
  hardens into `trie_key` at inception, plus the Blake3-wall decision
  (design-only, for #68).
- Merged [docs: KERI-sovereign identity model #87][87] — captures the identity
  model (on-chain checkpoint + witnessed anchoring seal) as a drillable
  decision record, amended after adversarial validation against keripy source.
- Merged [docs: correspondence policy — fraud-proof policing #94][94] —
  resolves open thread 4: seal↔native correspondence is required and policed
  via objective on-chain divergence fraud proofs; freeze on proof, slash knob
  deferred.

### Architecture and economics docs (PV)

- Merged [docs(architecture): System Architecture page with diagrams #86][86] —
  a diagram-rich architecture page (Mermaid) presenting the system designed in
  the recent sessions.
- Merged [docs: economics & watcher layer #85][85] — adds §11: correctness
  stays on-chain and watcher-agnostic while service becomes an off-chain
  market, removing the mandatory-signature / liveness-coupling walls.

### BLAKE3-in-Plutus spike (PV)

- Merged [chore: blake3-in-Plutus genesis-verification spike #89][89] — spike
  for #88: a correct single-chunk BLAKE3 in Aiken / Plutus V3; verdict DOES
  NOT FIT — even the refined version exceeds mainnet exec units at every
  representative inception size.
- Merged [refactor(spike-88): optimize in-script blake3 #96][96] — flattens
  UPLC (4,697 → 2,669 bytes), all nine official vectors still pass; verdict
  flips to FITS at representative inception sizes.

## Friday 10th

### BLAKE3 optimization rounds (PV)

- Merged [spike(plutus): checkpointed multi-tx blake3 #98][98] — checkpointed
  multi-transaction BLAKE3 verification of one 1024-byte chunk (#97), reopened
  to close two acceptance gaps.
- Merged [refactor: reduce Aiken BLAKE3 execution cost #101][101] — a CPS
  implementation beats the previous repo version and the Aiken-author
  reference figures at all four measured sizes.
- Merged [refactor: lane-packed BLAKE3 #102][102] — third round: state rows
  carried as lane-packed integers (four u32 lanes at a 5-byte stride); every
  input 0–1024 bytes now fits the mainnet per-tx budget.
- Merged [chore(spike): bump Aiken to 1.1.23 #103][103] — bumps the spike
  toolchain and pins the official release binaries by published SHA-256.

## Saturday 11th

### Cage security fix and genesis decision (PV)

- Merged [fix(onchain): restore cage token and AID-ownership invariants #100][100]
  — restores the `mpfCage` validator's security boundary (one confined cage
  thread, owner-authorized burn, input-authenticated modify) with a withDevnet
  e2e smoke; security prerequisite for #24/#25/#26/#44 (closes #99).
- Merged [docs(identity): genesis/registration decision — hybrid #95][95] —
  records the hybrid decision: cryptographic byte binding
  `blake3(icp) == cesr_aid` on-chain for single-chunk inceptions, attested /
  challengeable projection beyond one chunk; supersedes the "BLAKE3 cannot fit"
  premise (re-aims #91).

> **Week of Jul 13th** — With BLAKE3 proven to fit, the focus shifts to
> freezing the checkpoint's on-chain shape and starting to build it. Midweek
> settles the checkpoint contention model (a sovereign per-AID UTxO over an
> MPFS trie) and freezes the weighted CheckpointDatumV1 wire contract with
> byte-for-byte Haskell/Aiken parity. The week then turns the ratified
> convict/freeze divergence-enforcement policy into real spend paths proven
> against the keripy reference, corrects the witness-rotation model to KERI's
> actual incoming-set rule, and lands the first registration-path validator.

## Wednesday 15th

### Checkpoint contention model (PV)

- Merged [design(onchain): checkpoint contention model #104][104] — resolves
  #92 (open thread 8): the decision record and validator-shape sketch
  selecting the sovereign per-AID UTxO checkpoint over an MPFS trie; unblocks
  the #24 re-cut.

## Thursday 16th

### Freeze CheckpointDatumV1 (PV)

- Merged [design(identity): freeze weighted CheckpointDatumV1 and CBOR boundary #105][105]
  — freezes the schema-support layer #24 will consume: the e-native checkpoint
  (standard Blake3 AIDs register as-is), KERI-faithful pre-rotation with an
  explicit next pair and dual-threshold advance, and byte + verdict parity
  across Haskell and Aiken (resolves #68, absorbs #77/#79/#81).

## Friday 17th

### Divergence-enforcement docs (PV)

- Merged [docs(106): convict/freeze divergence enforcement #107][107] —
  documents the ratified enforcement policy across the identity model, trust
  docs, roadmap, and deck: the three-mode table (fork → convict/burn, behind →
  freeze, ahead → preventively mitigated).

## Saturday 18th

### Divergence-enforcement spend paths (PV)

- Merged [feat(identity): convict/freeze divergence-enforcement spend paths #111][111]
  — the validator-free schema-support layer for on-chain enforcement of
  KERI↔Cardano divergence, proven against the keripy reference and mirrored
  byte-for-byte and verdict-for-verdict across Haskell and Aiken; convict
  evidence now requires witness receipts (anti-fork) (resolves #106).

### Presentation and witness-rotation correction (PV)

- Merged [docs: publish Identity on Cardano presentation and article #112][112]
  — publishes the 13-slide "Identity on Cardano" presentation and the deeper
  "Self-Certifying Identities on Cardano" article, cross-linked in the docs
  tree.
- Merged [docs: correct witness-rotation model #113][113] — drops the two-seal
  handoff for KERI's actual rule: a witness change carries only the br/ba/bt
  delta, validated against the incoming set at the new threshold.

## Sunday 19th

### Registration path (PV)

- Merged [feat(onchain): registration path — icp admission and checkpoint genesis #119][119]
  — first child of epic #24: the registration transaction layer over the
  frozen #68 schema, with a parameter-free single-tx hash-proof mint binding
  `blake3(said_blank) == cesr_aid` (part of #114).

> **Week of Jul 20th** — The enforcement lifecycle comes together and is then
> torn back to its ratified form. Monday wires freeze, conviction, and
> fixed-bond enforcement onto the advance path; the rest of the week reverses
> conviction from permanent identity retirement to penalty-plus-record and
> redesigns registration and freeze as permissionless bonded state machines.
> In parallel the whole M1 lifecycle is proved in Lean — first 17 theorems,
> then 21 under the new "burn axiom" — before a compliance audit gives the
> pipeline a GO.

## Monday 20th

### Advance path and enforcement wiring (PV)

- Merged [feat(onchain): advance path — dual-threshold rotation #120][120] —
  teaches the checkpoint to follow KERI key rotations safely: incoming-set
  witness validation under a dual threshold, so the mirror advances only on a
  provably genuine rotation (closes #115).
- Merged [feat(onchain): wire freeze, conviction, and fixed-bond enforcement #121][121]
  — binds Freeze and Convict evidence to the complete signed KERI event with
  EE0–EE9 offset checks and routes conviction deposits and freeze bonds.
- Merged [docs: unwind conviction terminality #122][122] — reverses the
  tombstone / mint-once terminality invariant: Cardano mirrors KERI and does
  not permanently kill an identity; conviction is penalty + record, with
  Pawel's review folded in.

## Tuesday 21st

### Bonded freeze and the Lean model (PV)

- Merged [feat(onchain): add the bonded freeze state machine #125][125] —
  reopens #116 under the operator-ratified permissionless freeze-bond design
  (armed freeze, bond claim, deadlines, deposit routing).
- Merged [lean: M1 lifecycle model + 17 theorems #126][126] — a standalone
  Lean 4 formalization of the M1 checkpoint lifecycle as a transition system,
  with all 17 ratified-invariant theorems proved, zero `sorry`, axioms clean
  (#124).
- Closed [feat(onchain): add checkpoint close and safe consumer resolution #123][123]
  — planning checkpoint (spec / plan / tasks + PR-life gate); superseded by the
  ratified V1 design: close landed via the close-small story #147 and consumer
  resolution is covered by the checkpoint/observer architecture in #153
  (closes #117).

## Wednesday 22nd

### Burn axiom, audit, and permissionless registration (PV)

- Merged [burn axiom: convict burns, reap reclaims #128][128] — the burn axiom
  across model and docs: everything not spendable is burnt; deletes the
  tombstone, convict burns to absent releasing the escrow, adds the REAPING
  state; 21 Lean theorems proved, zero `sorry` (#127).
- Merged [audit(129): compliance matrix + the five ruled fixes #130][130] — a
  47-row compliance audit of the merged validator against the design of
  record: 33 compliant, 9 planned, 5 unplanned found / ruled / fixed
  on-branch; GO for the pipeline.
- Merged [feat(onchain): make registration permissionless and bonded #131][131]
  — reopens #114 under the operator-ratified permissionless-registration
  design, authenticating inception events from the KEL (closes #114).
- Closed [feat(onchain): make advance a permissionless projection #132][132] —
  the pre-carve branch for a public advance projection; retitled and
  superseded, landing piecewise instead as the vertical story PRs #146
  (register), #147 (close), #148 (rotate), #150 (freeze), and #155 (convict),
  with full history preserved on `backup/t115-rework-full-20260727`.

> **Week of Jul 27th** — The superseded pre-carve branch (#132) finally lands
> as five vertical small-identity stories — register, close, rotate, freeze,
> convict — closing out the epic #24 ladder end to end on a stock protocol-11
> devnet, with the freeze delay-bond and a full architecture-docs sweep
> following close behind. Attention then turns to preprod: a public KERI
> witness pool goes live, M1 V1 reference scripts deploy, and the `ckeri` CLI
> gains register, advance, and close commands, each proven against real
> preprod transactions, alongside a new on-chain endpoint board. The week
> closes by building the indexer follower library — indexed checkpoint state
> with exact rollback — clearing the way to run the indexer itself, and a
> first release pipeline, against preprod.

## Monday 27th

### Small-identity stories: register, close, rotate, freeze (PV)

- Merged [story: register a small identity end-to-end #146][146] — a 2-key
  KERI identity registers through the production validators and settles on a
  PV11 devnet; extracts the wire encoders and hardens the register path
  (reference-script delivery, two-pass budget binding) (closes #136).
- Merged [story: close a small identity end-to-end #147][147] — controllers
  sign Close, the checkpoint token burns, and escrow refunds to the
  controller; settled live on the PV11 devnet (closes #143).
- Merged [story: rotate a small identity end-to-end (#142) #148][148] — a
  genuine keripy-witnessed rotation settles the Advance transition through the
  deployed observer reference script, both applied scripts under the
  16,133-byte limit (closes #142).
- Merged [story: freeze a small identity end-to-end (#137) #150][150] — a
  hunter can freeze a small identity on a conflicting later rotation while the
  honest side can answer and keep the bond; replayed old evidence cannot
  reopen a resolved challenge (closes #137).

## Tuesday 28th

### Freeze bonds, convict, and the preprod push (PV)

- Merged [feat(onchain): settle unanswered freeze bonds #154][154] —
  completes the delay-bond half of the freeze lifecycle: `ClaimFreeze` pays
  the recorded hunter after the deadline, and ordinary Advance thaws FROZEN
  and re-posts the bond (closes #138).
- Merged [docs: story ladder, two-bond model, and observer architecture #153][153]
  — rewrites the architecture and design docs (story ladder, lifecycle and
  bonds, observer architecture, identity ops, trust model) to match the
  delivered validators.
- Merged [story: convict a small identity (divergence bond) #155][155] —
  opens the Convict mint/spend/observer path, atomically burning the
  convicted AID with no successor and enforcing the ratified per-source
  payout rows (closes #151).
- Merged [feat(preprod): run a public KERI witness pool #167][167] — stands
  up a public witness pool for preprod registrations (closes #157).
- Merged [feat: deploy M1 V1 reference scripts to preprod #169][169] —
  publishes the M1 V1 reference scripts to preprod (closes #158).

## Wednesday 29th

### The ckeri CLI and the on-chain endpoint board go live on preprod (PV)

- Merged [feat(ckeri): register KLI identities on preprod #172][172] — the
  `ckeri` CLI consumes genuine KLI inception exports and registers/inspects
  V1 checkpoints on preprod; with no global AID unicity, repeat registration
  is refused by default with an explicit override (closes #159).
- Merged [feat(ckeri): advance a KLI rotation on preprod #173][173] — `ckeri`
  parses witnessed KLI rotations and builds/signs the Advance transaction,
  proven against a full preprod journey (closes #160).
- Merged [feat(ckeri): close a checkpoint on preprod #174][174] — `ckeri
  close` prepares and submits a controller-authorized Close package; `ckeri
  status` proves and names the terminal close transaction (closes #161).
- Merged [feat: add the on-chain endpoint board #182][182] — one
  authenticated marker UTxO per witness with owner-authorized update/retire
  and deterministic verified discovery, plus `ckeri board
  deploy|post|list|update|retire` (closes #165).

## Friday 31st

### The indexer follower library, live on preprod, and the release pipeline (PV)

- Merged [feat(indexer): the follower library — indexed checkpoint state with exact rollback #178][178]
  — a library-only in-process follower over a Cardano node socket, built
  across Wednesday to Friday: checkpoint codecs and read primitives,
  deployment-identity configuration, exact rollback and Byron-epoch guards,
  and resume-from-persisted-point guards; ships as a library only, the
  runnable process is tracked separately in #188 (closes #175).
- Opened [feat(indexer): run and query the follower on preprod #191][191] —
  the standalone follower executable and interactive query shell against the
  M1 preprod node, restoring the vertical slice left open by #178 (#171).
- Opened [chore: add the day-0 release pipeline #197][197] — plans a
  Cabal-owned release path so a person without a clone can download a tagged
  Linux `ckeri` artifact (#196).
- Opened [chore: gitignore root dist-newstyle/ created by dev-shell #187][187]
  — the dev-shell's root `dist-newstyle/` was untracked and growing past
  1.2G, risking an accidental `git add -A` stage (#179).

[i15]: https://github.com/lambdasistemi/cardano-keri/issues/15
[i53]: https://github.com/lambdasistemi/cardano-keri/issues/53
[i54]: https://github.com/lambdasistemi/cardano-keri/issues/54
[55]: https://github.com/lambdasistemi/cardano-keri/pull/55
[i56]: https://github.com/lambdasistemi/cardano-keri/issues/56
[i57]: https://github.com/lambdasistemi/cardano-keri/issues/57
[i59]: https://github.com/lambdasistemi/cardano-keri/issues/59
[60]: https://github.com/lambdasistemi/cardano-keri/pull/60
[61]: https://github.com/lambdasistemi/cardano-keri/pull/61
[62]: https://github.com/lambdasistemi/cardano-keri/pull/62
[64]: https://github.com/lambdasistemi/cardano-keri/pull/64
[65]: https://github.com/lambdasistemi/cardano-keri/pull/65
[66]: https://github.com/lambdasistemi/cardano-keri/pull/66
[67]: https://github.com/lambdasistemi/cardano-keri/pull/67
[82]: https://github.com/lambdasistemi/cardano-keri/pull/82
[85]: https://github.com/lambdasistemi/cardano-keri/pull/85
[86]: https://github.com/lambdasistemi/cardano-keri/pull/86
[87]: https://github.com/lambdasistemi/cardano-keri/pull/87
[89]: https://github.com/lambdasistemi/cardano-keri/pull/89
[94]: https://github.com/lambdasistemi/cardano-keri/pull/94
[95]: https://github.com/lambdasistemi/cardano-keri/pull/95
[96]: https://github.com/lambdasistemi/cardano-keri/pull/96
[98]: https://github.com/lambdasistemi/cardano-keri/pull/98
[100]: https://github.com/lambdasistemi/cardano-keri/pull/100
[101]: https://github.com/lambdasistemi/cardano-keri/pull/101
[102]: https://github.com/lambdasistemi/cardano-keri/pull/102
[103]: https://github.com/lambdasistemi/cardano-keri/pull/103
[104]: https://github.com/lambdasistemi/cardano-keri/pull/104
[105]: https://github.com/lambdasistemi/cardano-keri/pull/105
[107]: https://github.com/lambdasistemi/cardano-keri/pull/107
[111]: https://github.com/lambdasistemi/cardano-keri/pull/111
[112]: https://github.com/lambdasistemi/cardano-keri/pull/112
[113]: https://github.com/lambdasistemi/cardano-keri/pull/113
[119]: https://github.com/lambdasistemi/cardano-keri/pull/119
[120]: https://github.com/lambdasistemi/cardano-keri/pull/120
[121]: https://github.com/lambdasistemi/cardano-keri/pull/121
[122]: https://github.com/lambdasistemi/cardano-keri/pull/122
[123]: https://github.com/lambdasistemi/cardano-keri/pull/123
[125]: https://github.com/lambdasistemi/cardano-keri/pull/125
[126]: https://github.com/lambdasistemi/cardano-keri/pull/126
[128]: https://github.com/lambdasistemi/cardano-keri/pull/128
[130]: https://github.com/lambdasistemi/cardano-keri/pull/130
[131]: https://github.com/lambdasistemi/cardano-keri/pull/131
[132]: https://github.com/lambdasistemi/cardano-keri/pull/132
[146]: https://github.com/lambdasistemi/cardano-keri/pull/146
[147]: https://github.com/lambdasistemi/cardano-keri/pull/147
[148]: https://github.com/lambdasistemi/cardano-keri/pull/148
[150]: https://github.com/lambdasistemi/cardano-keri/pull/150
[153]: https://github.com/lambdasistemi/cardano-keri/pull/153
[154]: https://github.com/lambdasistemi/cardano-keri/pull/154
[155]: https://github.com/lambdasistemi/cardano-keri/pull/155
[167]: https://github.com/lambdasistemi/cardano-keri/pull/167
[169]: https://github.com/lambdasistemi/cardano-keri/pull/169
[172]: https://github.com/lambdasistemi/cardano-keri/pull/172
[173]: https://github.com/lambdasistemi/cardano-keri/pull/173
[174]: https://github.com/lambdasistemi/cardano-keri/pull/174
[178]: https://github.com/lambdasistemi/cardano-keri/pull/178
[182]: https://github.com/lambdasistemi/cardano-keri/pull/182
[187]: https://github.com/lambdasistemi/cardano-keri/pull/187
[191]: https://github.com/lambdasistemi/cardano-keri/pull/191
[197]: https://github.com/lambdasistemi/cardano-keri/pull/197
