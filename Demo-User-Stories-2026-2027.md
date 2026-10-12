# Demo user stories: Singular handoff to credential-gated Cardano transaction

Backend reconciliation, 12 October 2026: [warm-up and dependency order](Singular-Backend-Warmup). Calendar dates remain targets; local compatibility is not demo acceptance.

These are the planned stories behind the [dated demo issues on the roadmap](https://github.com/orgs/lambdasistemi/projects/4/views/5) and in the [ticket table](https://github.com/orgs/lambdasistemi/projects/4/views/6). Each issue names an actor, observable success or refusal, evidence and source tickets. A target date is a review checkpoint, not acceptance. The [timeline](Demo-Path-2026-2027) records dependencies and the November presentation pause.

The [MkDocs demo plays](https://github.com/lambdasistemi/cardano-keri/blob/main/docs/demos/index.md) target Cardano preprod with keripy `kli` and `ckeri`. The [recorded V1 baseline](https://github.com/lambdasistemi/cardano-keri/blob/main/docs/demos/preprod-v1-baseline.md) proves only its narrower deployed checkpoint path. Each later story needs its own connected transaction, readback and refusal evidence before a cast is attached.

The accepted Lean models govern behavioral claims. Before accepting a demonstration, record the exact model and implementation revisions, connected execution receipts and uncovered requirements. Where the models conflict or are ambiguous, hold the affected claim and escalate it through the [Lean correspondence register](https://github.com/lambdasistemi/cardano-keri/issues/435).



---

## D-01 — Singular registry handoff (8 October 2026 target)

**User story.** As a Cardano KERI integrator, I want to replay the released Singular registry with its successes and refusals, so that I can decide whether there is an interface ready for a separate consumer mapping.

**Given** the exact accepted Singular Lean revision, the downloaded release archive and a fresh preprod registry with its pinned application and token policies;
**when** an operator runs connected registration, retirement, two terminal-witness reads, and absent-to-active custody consumption, then attempts the corresponding illegal edge or token delta;
**then** confirmed ledger observations must show the model's leaf, token, custody and refund effects for each accepted edge, and the invalid operation must refuse at the claimed boundary.

**Evidence to show:** model and archive identities, installed command/version, script and policy IDs, transaction IDs and node readbacks, named refusal traces, public conformance rows and uncovered rows. A release tag or green CI alone does not pass this gate.

**Tracking:** [Singular registry-mode epic #154](https://github.com/lambdasistemi/singular/issues/154), including [terminal witness #158](https://github.com/lambdasistemi/singular/issues/158), [absent custody #178](https://github.com/lambdasistemi/singular/issues/178), [activation #179](https://github.com/lambdasistemi/singular/issues/179) and [conformance #209](https://github.com/lambdasistemi/singular/issues/209).

**Boundary:** This preserves the broader historical upstream review story. The current KERI prerequisite is the required subset/evidence matrix in #381, not automatic completion of every witness or absent-custody extension. This is not an acceptance result or a Cardano KERI correspondence claim. Any model conflict holds the affected path. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-02 — Registry mapping and parallel naming candidate (2026-10-23 target)

### D-02a — Cardano KERI consumer mapping

**User story.** As a Cardano KERI integrator, I want an explicit mapping from the accepted Singular registry to our accepted identity model, so that an implementation can use the registry without guessing what a similarly named leaf or token means.

**Given** the exact revisions of both accepted Lean models and Singular’s released registry interface;
**when** the team maps registration, application park/revive retaining the token and active registry leaf, permanent conviction, consumer checks and relevant refusals across both models;
**then** every consumed observation has a stated correspondence or an explicit unresolved conflict; affected implementation acceptance stays held until the operator rules a conflict.

### D-02b — Naming candidate in parallel

**User story.** As a name holder, I want a registry-backed name whose destination I can maintain after recovery, so that someone can pay the address I currently use.

**Given** Singular registry-mode handoff has passed and a name is registered on Cardano preprod;
**when** the holder sets a destination and rotates to the precommitted recovery control;
**then** the name identifier remains the same and a fresh read shows the current destination; an unauthorized control change refuses.

**Evidence to show:** A versioned state/transition/refusal mapping with model definitions; for naming, preprod transaction IDs, policy identities and fresh record readbacks. Show any unbound row as an open decision, not a pass.

**Tracking:** [KERI #478](https://github.com/lambdasistemi/cardano-keri/issues/478) owns the full Lean dependency after Singular #588; [#477](https://github.com/lambdasistemi/cardano-keri/issues/477) owns Aiken compatibility; [#381](https://github.com/lambdasistemi/cardano-keri/issues/381) the backend handoff; [#324](https://github.com/lambdasistemi/cardano-keri/issues/324) the application. #437/#438/#439/#468 own the model requirements, with new conflicts recorded in #435. #446/#447 preserve the historical frozen pin. Parallel naming remains Singular #174.

**Boundary:** This is a mapping review and preprod candidate. It does not claim Cardano KERI integration acceptance or naming preprod acceptance.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-03 — Name Your Address on preprod (2026-10-30 target)

**User story.** As Bob, I want to lock funds against the ordered names Alice then Bob, so that Alice can claim at her current address after key recovery, and I can claim only after her name ends permanently.

**Given** both names are active, Bob locks against the ordered list from a downloaded Singular release archive, and the escrow script is identified in the preprod manifest;
**when** Alice rotates control and claims in one connected run; in a second run Alice retires, anyone completes retirement, a terminal witness is minted and Bob claims;
**then** the first run pays Alice’s destination at claim time; the second pays Bob’s current destination; Bob’s early claim, a wrong destination and a missing terminal witness refuse.

**Evidence to show:** Release archive and hash, installed CLI, applied script and policy identities, manifest and verifier readback, confirmed transaction IDs for both connected runs and named refusal controls.

**Tracking:** [Singular #141](https://github.com/lambdasistemi/singular/issues/141), [#130](https://github.com/lambdasistemi/singular/issues/130), [#152](https://github.com/lambdasistemi/singular/issues/152), [#139](https://github.com/lambdasistemi/singular/issues/139), [#153](https://github.com/lambdasistemi/singular/issues/153).

**Boundary:** Stretch target. This is Singular’s application demo; Cardano KERI does not depend on naming or escrow. No timeout, refund or payer privilege is inferred.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-04 — Registry-backed identity registration (2026-12-07 target)

**User story.** As an identity controller, I want my witnessed inception to establish one on-chain checkpoint, so that another party cannot register the same identity as a second live incarnation.

**Given** a valid KERI inception and a registry state in which the AID has no live incarnation, after the CK-to-Singular model mapping is accepted;
**when** a registration request is folded and a second registration for the same live AID is attempted;
**then** the connected transaction creates the checkpoint and registry effect required by the accepted model, while the duplicate attempt is refused on chain.

**Evidence to show:** Exact model and consumer mapping revisions, inception bytes and signatures, registry proof, minted checkpoint asset, confirmed transaction and fresh state readback, plus a duplicate-registration refusal.

**Tracking:** [KERI #324](https://github.com/lambdasistemi/cardano-keri/issues/324), [Singular #154](https://github.com/lambdasistemi/singular/issues/154), [KERI #435](https://github.com/lambdasistemi/cardano-keri/issues/435) for any unresolved conflict.

**Boundary:** Registration candidate only. A seeded live leaf or isolated mint-policy test is not this connected journey.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-05 — Identity registration then advance (2026-12-22 target)

**User story.** As an identity controller, I want a witnessed KERI rotation reflected by my existing Cardano checkpoint, so that consumers can use the newly established keys without losing the identity.

**Given** the D-04 registration was produced by the connected transaction and the controller has a valid next KERI event;
**when** the rotation is submitted and confirmed as an advance;
**then** the same identity’s checkpoint reflects the accepted next key state and required bond/registry effects; stale or unauthorized evidence is refused.

**Evidence to show:** Connected registration and advance transaction IDs, original and resulting datum and registry observations, event bytes, threshold evidence, bond flows and a named stale or unauthorized refusal.

**Tracking:** [KERI owner edges #322](https://github.com/lambdasistemi/cardano-keri/issues/322), [registry integration #324](https://github.com/lambdasistemi/cardano-keri/issues/324).

**Boundary:** Devnet candidate. The owner acts by a KERI rotation; the review does not infer acceptance from a constructed datum or simulator trace alone.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-06 — Hunter advance and short-pool branch (2027-01-06 target)

### D-06a — User story

**User story.** As a hunter, I want to land another controller’s witnessed rotation and receive the model-defined reward, so that checkpoints can stay current without an appointed operator.

**Given** a registered checkpoint, a valid later KERI event and a pool with enough funds for the paid branch;
**when** a hunter submits the advance;
**then** the checkpoint advances and the hunter receives the specified premium; an invalid or stale competing advance is refused.

### D-06b — User story

**User story.** As an identity controller, I want an honest outcome when the hunter pool is short, so that the checkpoint does not pretend a premium was paid.

**Given** the same valid advance evidence but a short pool;
**when** a hunter attempts the model-defined advance or freeze route;
**then** the accepted Lean branch determines an unpaid advance or a freeze with its specified bond effects; the demo names which branch occurred and its proof.

**Evidence to show:** Confirmed transaction IDs, before/after pool and bond values, hunter payout, model branch binding, and a stale or invalid competing transaction refusal.

**Tracking:** [KERI hunter edges #323](https://github.com/lambdasistemi/cardano-keri/issues/323), [owner datum and bonds #322](https://github.com/lambdasistemi/cardano-keri/issues/322).

**Boundary:** The short-pool case is not a blanket refusal in #323. This corrects the earlier review label; exact branch and amounts follow accepted Lean.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-07 — Application park/revive and permanent conviction (2027-01-21 target)

**User story.** As an identity controller, I want to park my checkpoint while retaining its token and last key state, so that a later revival proves the right continuation.

**Given** an identity reached through the D-04/D-05 connected path;
**when** the controller parks with the required next-key authorization, then revives from the retained state, and a separate valid duplicity proof is presented in another trace;
**then** park/revive consumes the correct application outputs, retains the representative token and leaves the Singular leaf active; funds follow #437’s accepted model with minimum ADA retained while parked. Conviction of an active or parked identity permanently retires the key and prevents a new live incarnation; malformed or insufficient evidence refuses.

**Evidence to show:** Separate connected park/revive and active/parked conviction traces, event and duplicity evidence, exact leaf and token readbacks, bond/refund transfers and refused restart or malformed-proof controls.

**Tracking:** [KERI #322](https://github.com/lambdasistemi/cardano-keri/issues/322), [#323](https://github.com/lambdasistemi/cardano-keri/issues/323), [#324](https://github.com/lambdasistemi/cardano-keri/issues/324).

**Boundary:** The two outcomes are distinct. A directly seeded parked output or retired leaf does not demonstrate either journey. Model gates are #437/#438; implementation is #342/#349/#347/#350.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-08 — Commands for identity roles (2027-02-05 target)

**User story.** As an owner, hunter or consumer, I want commands and readbacks for the accepted identity edges, so that I can perform and inspect the demonstrated journey without constructing transaction data by hand.

**Given** the connected registry, owner and hunter operations from earlier reviews;
**when** a person uses the installed ckeri commands for registration, advance, poison, close, reopen, top-up, freeze, conviction and status as applicable to the role;
**then** each named command constructs the intended transaction or refusal, reports its result honestly and a fresh status read agrees with the ledger.

**Evidence to show:** Installed command version, exact command transcripts, transaction IDs, status/query readbacks, role-specific authorization and at least one refused command observed at the chain boundary.

**Tracking:** [KERI off-chain epic #325](https://github.com/lambdasistemi/cardano-keri/issues/325).

**Boundary:** A CLI message or locally built transaction is not a confirmed ledger outcome. This is a candidate review of the demonstrated commands, not acceptance of every #325 child.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-09 — Fifteen identity stories on preprod (2027-02-20 target)

**User story.** As a new integrator, I want the fifteen identity scenarios and their forks to run as connected transactions, so that I can see both promised behavior and named refusals before a preprod cutover.

**Given** the accepted model stories, their generated corpus, a connected Cardano preprod node and the installed operator commands;
**when** the suite replays each trunk and relevant fork from legitimate prior operations;
**then** the ledger observations match the bound model outcomes and every claimed refusal is reached by a refused transaction.

**Evidence to show:** Exact model/corpus and implementation revisions, scenario list, transaction traces, controls showing refusals can fail, pass/fail totals and uncovered rows.

**Tracking:** [KERI story-suite epic #326](https://github.com/lambdasistemi/cardano-keri/issues/326).

**Boundary:** No acceptance from fixture-only terminal states, skipped forks or green CI without observed connected transactions.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-10 — Preprod cutover rehearsal (2027-03-07 target)

**User story.** As the deployment operator, I want to rehearse the new registry and validator cutover against an inventory of existing identities, so that I can identify unsafe state before touching preprod.

**Given** the exact candidate release, the old preprod manifest and the inventory required by #279;
**when** the team checks deployed script identities, proposed new manifests, parameters and each existing identity’s cutover disposition;
**then** the rehearsal names every mismatch and blocks cutover for an ARMED or FROZEN checkpoint or an unaccounted identity.

**Evidence to show:** Candidate archive and hashes, old/new manifest diff, inventory and cutover decisions, parameter values, verifier output and unresolved blockers.

**Tracking:** [KERI preprod cutover #328](https://github.com/lambdasistemi/cardano-keri/issues/328), [inventory #279](https://github.com/lambdasistemi/cardano-keri/issues/279).

**Boundary:** A rehearsal is not a preprod deployment or release acceptance.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-11 — Identity preprod release journey (2027-03-22 target)

**User story.** As a stranger using only the public release and documentation, I want to register, maintain and end an identity on preprod, so that I can rely on the released Cardano KERI interface rather than the team’s local checkout.

**Given** an accepted cutover, downloaded release archive, published manifest and funded operator prerequisites;
**when** the stranger follows the documented connected lifecycle and the fifteen story suite is replayed against deployed scripts;
**then** confirmed preprod readbacks match the named release and model, with required refusal cases visible and any missing story reported as missing.

**Evidence to show:** Release/tag/archive hashes, published script manifest checked against the node, command transcript, connected transaction IDs, story-suite receipt and explicit coverage gaps.

**Tracking:** [KERI preprod cutover and release #328](https://github.com/lambdasistemi/cardano-keri/issues/328), [story suite #326](https://github.com/lambdasistemi/cardano-keri/issues/326).

**Boundary:** This target depends on actual #328 acceptance; a green build or rehearsal alone does not establish the preprod journey.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-12 — Credential under historical issuer keys (2027-04-06 target)

**User story.** As a credential verifier, I want to check the issuer keys that were valid when a credential was issued, so that a later key rotation does not invalidate an authentic older credential.

**Given** an issuer whose inception and two rotations were legitimately replayed into the accepted history interface, and a credential sealed under the first rotation’s keys;
**when** the verifier checks the credential against the historical leaf and the covering sequence range;
**then** the valid historical signature is accepted, while a never-accepted key state, wrong sequence or intervening successor leaf is refused.

**Evidence to show:** Exact #416 producer and #391 consumer revisions, connected history replay, checkpoint reference input, historical leaf proofs, credential bytes/signatures and wrong-state controls.

**Tracking:** [KERI historical credential verification #391](https://github.com/lambdasistemi/cardano-keri/issues/391), [history producer #416](https://github.com/lambdasistemi/cardano-keri/issues/416), [chain verifier #31](https://github.com/lambdasistemi/cardano-keri/issues/31).

**Boundary:** #31 still says “current keys”; #391 explicitly requires keys valid at issuance and says #31 must be amended. Do not accept the consuming demo until that wording and the bound model agree.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-13 — TEL seal walk (2027-04-21 target)

**User story.** As a credential verifier, I want to know that an issuance or revocation event was sealed by its actual issuer under valid keys and witness receipts, so that a forged TEL event cannot influence the on-chain gate.

**Given** a keripy-generated TEL event, its sealing issuer event, the issuer’s accepted historical key state and witness evidence;
**when** the seal walk checks the event digest, issuer and sequence, key-state range, controller threshold and witness quorum;
**then** the genuine event receives the specified final or provisional verdict, while a wrong seal, wrong issuer, wrong historical state or missing quorum is refused.

**Evidence to show:** Pinned model and implementation revision, genuine iss/rev/vcp vectors, one-defect mutants for seal and authority, observed verdicts and execution-unit measurement.

**Tracking:** [KERI seal walk #393](https://github.com/lambdasistemi/cardano-keri/issues/393), [history #391](https://github.com/lambdasistemi/cardano-keri/issues/391), [cost #397](https://github.com/lambdasistemi/cardano-keri/issues/397).

**Boundary:** A library-level seal walk is not a revocation-registry or credential-gate demo. A final/provisional distinction must remain visible.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-14 — Open a revocation registry and record a revocation (2027-05-06 target)

**User story.** As a third party holding only public issuer logs, I want to open the issuer’s revocation registry and record its sealed revocation, so that the on-chain gate can see the issuer’s decision without trusting me.

**Given** a legitimate issuer checkpoint, sealed registry inception and sealed revocation event, each with the historical authority evidence required by the seal walk;
**when** anyone opens the registry and then submits the revocation;
**then** the unique registry token binds its issuer and registry ID, the revoked set gains the credential SAID, and a duplicate or wrong-issuer event refuses.

**Evidence to show:** Connected vcp/open and rev/push transaction IDs, registry token and datum readbacks, before/after revoked root, third-party signer identity and wrong-registry/duplicate controls.

**Tracking:** [KERI revocation mirror #392](https://github.com/lambdasistemi/cardano-keri/issues/392), [open registry #394](https://github.com/lambdasistemi/cardano-keri/issues/394), [push revocation #395](https://github.com/lambdasistemi/cardano-keri/issues/395), [seal walk #393](https://github.com/lambdasistemi/cardano-keri/issues/393).

**Boundary:** This shows a revocation that was actually pushed on chain. It does not prove that every off-chain revocation has arrived; #398 owns the freshness contract.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-15 — Non-revocation at the gate (2027-05-21 target)

**User story.** As a gated application, I want a non-revocation check for every credential in a four-link chain, so that a recorded QVI revocation stops every downstream action.

**Given** four issuer registry reference inputs and legitimate miss proofs for a valid four-link chain;
**when** the gate evaluates each hop, then the D-14 path records a QVI revocation and the same action is retried;
**then** the first action passes the mirrored-revocation check and the retry fails at the QVI hop; a proof against the wrong registry or issuer is also refused.

**Evidence to show:** Four registry token/root identities, miss proofs, original and post-revocation transaction verdicts, and wrong-registry/issuer controls.

**Tracking:** [KERI non-revocation #396](https://github.com/lambdasistemi/cardano-keri/issues/396), [revocation mirror #392](https://github.com/lambdasistemi/cardano-keri/issues/392), [chain verifier #31](https://github.com/lambdasistemi/cardano-keri/issues/31), [freshness design #398](https://github.com/lambdasistemi/cardano-keri/issues/398).

**Boundary:** “Not revoked” means absent from the consulted on-chain mirror. It makes no claim about an unrelayed or unavailable issuer event.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-16 — ACDC proof package (2027-06-05 target)

**User story.** As a transaction builder, I want raw four-link CESR credentials turned into the exact proof data the validator consumes, so that a holder can present evidence without hand-building Plutus data.

**Given** synthetic CESR credentials, issuer history and the on-chain identity and revocation roots;
**when** the builder decodes each credential, recomputes its SAID and builds the issuer and revocation proofs;
**then** it produces the validator’s redeemer for authentic inputs and rejects a corrupted SAID before submission.

**Evidence to show:** Exact input credentials and hashes, builder version, generated redeemer bytes, proof/root identities, wrong-SAID control and a verifier consumption check; record WASM/purity status separately if claiming all of #32.

**Tracking:** [KERI proof builder #32](https://github.com/lambdasistemi/cardano-keri/issues/32), [historical keys #391](https://github.com/lambdasistemi/cardano-keri/issues/391), [revocation mirror #392](https://github.com/lambdasistemi/cardano-keri/issues/392).

**Boundary:** A successfully built package is not an on-chain authorization. If the verifier or upstream proof formats remain unsettled, label this a candidate only.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-17 — Four-link verification and measured budget (2027-06-20 target)

**User story.** As a verifier of an organizational role, I want the full four-link synthetic credential chain checked by Cardano scripts, so that a forged, broken or recorded-revoked link cannot authorize the final action.

**Given** a connected identity and TEL substrate, D-16 proof package, and the chosen transaction or attestation layout from measured issuer shapes;
**when** the full chain is checked under the historical issuer state and every hop’s non-revocation proof;
**then** valid evidence reaches the gate verdict and each deliberate bad link refuses; every transaction in the chosen layout stays within its measured execution budget.

**Evidence to show:** Four-link chain and roots, historical-key and seal bindings, accepted and refused script executions, CPU/memory table for QVI-like and GLEIF-like issuers, selected split and attestation identities if used.

**Tracking:** [KERI verifier #31](https://github.com/lambdasistemi/cardano-keri/issues/31), [cost measurement #397](https://github.com/lambdasistemi/cardano-keri/issues/397), [historical keys #391](https://github.com/lambdasistemi/cardano-keri/issues/391), [revocation mirror #392](https://github.com/lambdasistemi/cardano-keri/issues/392).

**Boundary:** #392 allows verification work to be split across transactions; “one transaction” is not assumed. Hold acceptance until #31’s stale current-key wording is reconciled with #391 and exact Lean bindings are recorded.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-18 — Credential-gated transaction rehearsal (2027-07-05 target)

**User story.** As a credential holder, I want a Cardano preprod transaction to pass with my synthetic credential chain and fail after a relevant revocation is recorded, so that the team can rehearse the first ACDC-gated action end to end.

**Given** the verified four-link package, connected issuer and TEL state, and a gated spending or minting action on Cardano preprod;
**when** the holder submits the valid action, a QVI revocation is recorded through the D-14 path, and the action is retried;
**then** the first transaction is confirmed and the retry is refused by the on-chain gate for the recorded revocation.

**Evidence to show:** Connected setup, positive transaction hash and fresh readback, revocation-push hash, negative script trace, script identities, model revisions and execution units.

**Tracking:** First vertical of [KERI M2 demo #45](https://github.com/lambdasistemi/cardano-keri/issues/45), consuming [#31](https://github.com/lambdasistemi/cardano-keri/issues/31) and [#32](https://github.com/lambdasistemi/cardano-keri/issues/32).

**Boundary:** Rehearsal candidate. This narrower vertical does not close #45’s cache, detached-submission, expiry or scoped-freeze requirements.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).

---

## D-19 — Credential-gated Cardano transaction target (2027-07-20 target)

**User story.** As a relying party, I want the released demo to authorize a Cardano action only while the presented synthetic credential chain is valid under the recorded issuer and revocation state, so that a recorded upstream revocation visibly ends access.

**Given** Cardano preprod, the documented release artifact and synthetic four-link credential fixtures;
**when** an independent operator runs the connected setup, submits the valid action, records a QVI revocation and submits the same action again;
**then** the first ledger action succeeds and is readable back, while the second is refused by the on-chain gate; every result is tied to the exact model, scripts, transaction IDs and evidence package.

**Evidence to show:** One runnable script and independent replay, release/archive and model identities, generated fixture identities, positive and revocation transaction IDs, refusal trace, execution units and explicit unresolved gaps.

**Tracking:** First vertical of [KERI M2 demo #45](https://github.com/lambdasistemi/cardano-keri/issues/45), with [verifier #31](https://github.com/lambdasistemi/cardano-keri/issues/31), [builder #32](https://github.com/lambdasistemi/cardano-keri/issues/32), and [mirror #392](https://github.com/lambdasistemi/cardano-keri/issues/392).

**Boundary:** Target for the narrow credential-gated transaction only. Full #45 still requires its six-step cache, detached-submission, expiry and scoped-override demo. Missing evidence remains missing.

**Planning state:** Review target, not acceptance. Before promotion, bind the exact accepted Lean revision, implementation/release identity, real execution receipts and remaining gaps. If models conflict or a required behavior is ambiguous, hold the affected claim for an operator ruling. [Full timeline](https://github.com/lambdasistemi/cardano-keri/wiki/Demo-Path-2026-2027).
