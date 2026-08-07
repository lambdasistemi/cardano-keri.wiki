# Live witnesses — attestation-first consumability

Updated: 2026-08-07
Status: research recap for [milestone M6][m6]. Nothing below is implemented; this page is the design record the milestone's epics will be cut from.

## The problem: hunter silence proves nothing

The M1 trust model rests on containment: a consumer accepts an ACTIVE checkpoint because, had the identity forked, a hunter would have frozen or convicted it. That inference has a hidden premise — Freeze and Convict evidence must carry the KERI witness threshold's receipts, and receipts only exist if witnesses were **online and receipting** when the fork tried to publish.

If the witnesses were dark, no fork could gather `toad` receipts, no hunter could ever form evidence, and the absence of a Freeze is indistinguishable from the absence of a watchable pipeline. The consumer reads "nothing happened" when the truth may be "nothing could be seen." The trust model files this under *discovery lag* and the `toad > 0` assumption; economically it is an unpriced liveness hole: witness darkness silently converts the fail-closed design into fail-open.

This also frames witness monetization correctly. Witnesses have nothing to sell per receipt — receipts are free to produce. What they can sell is **consumability**: the controller pays them so that arbitrary consumers can, at any moment, obtain proof that the pipeline hunters depend on was actually alive. Bare availability ("I am online") is unfalsifiable and therefore worthless under a bond; the product has to be a falsifiable statement.

## The move: from inference to attestation

Replace the inference-from-silence with a direct, positive, falsifiable claim. Each witness signs, on demand:

> For AID X, the latest event I have ever receipted is (sn, digest) — as of slot s.

Three properties make this the right payload:

1. **It is the negative statement consumers actually need.** Receipts prove "event sn was witnessed" — never "nothing newer exists." Only the *latest* claim closes the door: an Advance to sn+1 can validate perfectly today while witnesses already hold receipts for sn+2; no honest witness can attest "latest = sn+1" in that world.
2. **First-seen makes it cover the whole past.** A witness that ever receipted a conflicting or later event cannot truthfully sign it — its own durable receipt is the contradiction.
3. **Lies are self-incriminating.** Attesting a stale tip after receipting a newer event pairs two signatures by the same key that cannot both be honest. Slashing is objective, not judged.

This is an oracle mechanism, stated plainly: the witness set is the committee, `toad` is the quorum, the attestation fee is the oracle payment — with the one difference that separates it from a price oracle: the attested fact is later falsifiable with cryptographic evidence, so punishment needs no governance.

```mermaid
flowchart LR
    W["Witnesses<br/>sign: latest = (sn, digest) @ slot"]
    C["Consumer<br/>collects signatures"]
    V["Unlocking validator<br/>checkpoint ACTIVE<br/>+ toad fresh matching attestations"]
    K["KERI KELs<br/>receipts, first-seen"]
    K --> W
    W -->|signed replies| C
    C -->|redeemer| V
```

## Minimal mechanism (no funds, no new UTxO)

The reduced core, deliberately without any payment machinery:

1. Witnesses expose a query endpoint returning the signed attestation for an AID.
2. A consumer who wants to rely on a checkpoint collects `toad`-many fresh signatures and passes them in the redeemer of the transaction that consumes/references the checkpoint.
3. The unlocking validator checks: checkpoint ACTIVE, signatures valid against the witness keys in the checkpoint datum, attested (sn, digest) equal to the checkpoint tip, and the signed slot inside (a tolerance of) the transaction validity interval.

Nothing persists, nothing rolls, nobody is paid on-chain. The consumer rule changes from *"ACTIVE"* to *"ACTIVE and freshly attested"* — staleness rejects itself per use, with no on-chain challenge needed.

What this deliberately gives up: the **public liveness history** (retroactive proof that witnesses were online all along) and the payment rail. Both are re-addable (below) without changing the artifact: the signed attestation format is the same either way.

The freshness tolerance is a validator parameter with the same epistemic status as `B` and `D_reg`: a deployment choice reflecting consumer risk policy, not a universal constant.

## The envelope is KERI-native, not a bolted-on protocol

A legitimate objection: witness keys must not sign random foreign blobs, and stock witnesses won't. But KERI already contains the artifact: the signed **reply** (`rpy`) family, whose key-state notice reports the latest sn/digest for an AID, datetime-stamped, signed with the witness's ordinary key. The repo already established the precedent of verifying witness-signed `rpy` records on-chain: the [endpoint-board datum schema][s165] carries exact serialized `/loc/scheme` reply bytes plus the raw Ed25519 signature, verified by the marker policy.

So "special witnesses" reduces to "witnesses that answer key-state queries" — protocol-native behavior, with the same CESR/rpy on-chain parsing discipline 165 established.

**Open verification (own ticket):** whether vanilla keripy witnesses answer key-state queries with witness-signed notices by default, or whether that is config/extension territory. Do not build on the assumption before checking keripy source and the KERI spec.

## What happens to hunters and Freeze

Attestations change the load-bearing argument at consumption time. The consumer no longer infers "no fork, because hunters would have caught it"; they hold a direct quorum claim. Consequences:

- **Hunters demote from consumer protection to liquidation.** Their remaining — essential — role is punishing signed contradictions: a `toad`-witnessed fork (Convict, funded by `D_reg`) or an attestation contradicted by a receipt (slashing the witness bond). Deterrence needs no liveness trail: receipts never expire, so equivocation is convictable whenever evidence surfaces.
- **The Freeze channel stays independent of attestations.** Freeze evidence is the raw witnessed conflicting event, gathered by hunters watching KELs off-chain — it exists whether or not any attestation was ever produced. An identity whose attestation service lapsed loses consumability, not accountability.
- **Freeze is not harmed by attestations** (earlier draft of this analysis wrongly claimed harassment). Verified in code: Freeze stores `deadline = validity_upper + freeze_window` ([checkpoint.ak:346–407][ckpt]), and the response is an ordinary Advance strictly before the deadline, keeping `B` ([freeze_bond.ak][fb]). A mid-rotation freeze therefore costs the controller nothing — the response *is* the Advance they were already submitting — and earns the hunter nothing, since `B` pays only on timeout. Griefing is negative-EV, and each round needs fresh evidence past the advanced tip ([PR #150][pr150] replay wall). The one operational constraint: **`freeze_window` must comfortably exceed normal rotation relay latency.**
- Freeze thereby demotes from consumer protection to a cheap public alarm on abandoned checkpoints. Whether the ARMED/`B` machinery is worth keeping becomes a simplification question, not a safety one.

## Rotation, promptness, and what the chain can know

On rotation, the identity's consumability is at its most fragile: old-tip attestations mismatch the new tip the moment the Advance settles, and nothing unlocks until a new-tip attestation exists.

- **Zero-gap ideal:** attestations ride the Advance transaction itself. Witnesses necessarily receipted the event before the Advance exists (the Advance carries their receipts), so they can hand new-tip attestations to the relayer in the same breath. One transaction: rotation settles, consumability restored.
- **KERI has no clock.** A KEL orders events; it never times them. Datetimes in receipts and notices are self-asserted. The only provable times are chain times: *not-after* from settlement, *not-before* (if ever needed) by embedding a recent Cardano block hash as a beacon. "Prompt" is therefore *defined*, not discovered: the interval between Advance settlement and attestation settlement — which is exactly the interval consumers suffer, so the definition is honest.
- **No attestation-before-Advance through any paid channel:** a payment validator must require the attested tip to match the checkpoint reference input, so a claim for sn+1 is simply unclaimable while the checkpoint shows sn. (Witnesses will still honestly sign ahead-attestations off-chain when queried; in the Freeze channel that is ordinary hunter evidence for genuinely lagging checkpoints, and harmless for live ones per the analysis above.)

## Paying witnesses

Progression of designs, from none to full escrow — all compatible with the same attestation artifact.

### Term service contract (per AID)

A UTxO holding e.g. 365 ADA for the year: the validator releases at most one payment per period, only to witnesses whose fresh signed attestation is in the claiming transaction. Datum records last-paid period; validity interval proves the day; absentees visibly earn nothing; remainder returns to the controller at term end.

This also **restores the liveness history** the ephemeral design dropped: daily on-chain proofs rebuild the retroactive trail, and the claim record itself becomes a consumer-readable quality signal (300/300 days claimed reads differently from a gappy record).

Two service tiers price what the controller actually values:

| Tier | Trigger | Fee |
|---|---|---|
| Heartbeat | attestation of the same sn as last period | small |
| Progress | first attestation of a higher sn | larger, decaying with settlement delay since the Advance |

Progress pays more because promptness after rotation is where consumability is fragile; it is safe because witnesses cannot manufacture progress (a rotation exists only if the controller signed it). Decay should be gentle (steps, not a cliff) since settlement delay includes chain congestion. Each witness races its own clock — no winner-take-all, which would centralize toward one fast witness.

Mechanical requirements: the payment validator reads the **current** witness set from the checkpoint reference input (rotation changes the payroll; fired witnesses must lose their claim from the rotation's slot), and the consumer may fund a roll from their own inputs when the reserve is dry — the validator cares that signers are paid, not from whose inputs (same philosophy as anyone funding a thaw's `B`).

### Root batching (per witness operator)

Per-AID transactions don't scale to fleets. The scalable object inverts ownership: each witness signs a single message per period — the Merkle root of its full (AID, sn, digest) table. One board UTxO **per witness operator**, one transaction per period, O(1) in the number of identities. Consumers present a log-N membership proof alongside the referenced board; the unlocking validator checks root signature + proof + tip match. This is the MPFS shape (facts under an on-chain root, off-chain proofs), and follows the per-witness on-chain record precedent of [endpoint-board][s165].

Root batching moves enforcement into **visibility**: service quality becomes a queryable chain fact (board update history, whether your AID was in each root). Payment can then be graded down in ceremony:

1. **Plain subscription** — controller pays the operator directly; enforcement is "stop paying and rotate away," with on-chain evidence.
2. **Prepaid credit** — small increments into a per-witness payroll UTxO; protection is the short prepay horizon.
3. **Escrowed claims** — the per-AID contract survives for high-value identities wanting the provable payment↔service linkage; witness claims sweep a month of periods with membership proofs. Trustless, but transaction volume scales with (AID × witness).

Recommendation from the research: 1 or 2 by default; 3 where the identity's value warrants it.

## Choosing the facts

A fact belongs in the attestation iff it passes all three filters:

1. **Consumer-needed** — the unlocking validator's decision rule branches on it.
2. **Not derivable on-chain** — never attest what the checkpoint datum already states (key state, thresholds, witness set); the only thing the chain cannot know is what the witness has seen off-chain since. "Latest" is the irreducible payload.
3. **Falsifiable by the attester's own durable signatures** — a false version must be convictable by held evidence. Unfalsifiable facts (timestamps, "available", opinions) are unslashable and therefore worthless.

Schema today: `(AID, sn, digest)` per identity, slot-bound by the transaction, everything else by reference to the checkpoint. First expected extension: "latest TEL event for registry R" (credential revocation currency) — passes the same three filters, lands in the same board rows. The schema grows fact-kind by fact-kind, each justified by a consumer rule, never by generality.

## Choosing the witnesses

The controller picks (they are named in his events), but he is choosing *for his consumers* — shopping for whatever quorum his intended consumers will trust:

1. **Independence** — operators, jurisdictions, infrastructure; a quorum that can't be captured by one phone call.
2. **Bond** — posted, slashable, sized against the value the identity gates.
3. **Track record** — an on-chain queryable fact once boards exist: update history, gaps, past slashes. [Endpoint-board][s165] is already the discovery surface; extended with bond and service history it becomes the marketplace.
4. **Price and consumer reach** — rates, latency, and whether the target consumers' policies already accept this witness.

Witnesses remain in the controller's hand for hiring and firing — never for lying safely: every act is a durable signature, evidence lands in victims' hands by construction (equivocation means showing different signed artifacts to different parties, each of whom keeps theirs), and consumers ultimately decide which witness sets they accept at all — exactly as `toad = 0` is already a consumer policy decision.

The trust floor is unchanged from vanilla KERI: a `toad` quorum colluding with the controller can lie **until any single artifact leaks**. The Cardano layer makes the lie expensive (bonds), the leak fatal (permanent slashing evidence), and the quorum shoppable (consumers demand sets for which the bribe doesn't pencil out).

## The money map

Each role is funded by exactly the party whose interest it serves:

```mermaid
flowchart LR
    CO["Controller"] -->|"consumability<br/>(attestation service)"| W["Witnesses"]
    CU["Consumers"] -->|"vigilance<br/>(subscriptions)"| WA["Watchers"]
    L["Liars<br/>(slashed bonds: D_reg, witness bonds)"] -->|bounties| H["Hunters"]
```

- Controller → witnesses: the product is consumability; witnesses answering arbitrary consumers' queries *is* the paid service, so interests align without any consumer↔witness relationship.
- Consumers → watchers: watchers are the consumer's professional skeptics; a controller-paid watcher would be a corrupted auditor.
- Liars → hunters: no honest party funds punishment; a watcher that catches something cashes in by becoming a hunter for that submission.

Adversarial withholding fails structurally: a forked controller needs witnesses to *lie* (slashable), because honest attestation exposes him and silence merely makes his identity unusable — fail-closed protects the consumer in every branch.

## Open questions / verification tickets

- **KSN stock behavior**: do vanilla keripy witnesses sign key-state notices on query? (spec + source check before anything is built)
- **CESR/rpy on-chain parsing cost** for the attestation envelope, against mainnet execution limits (same discipline as 165, but per consuming transaction in the ephemeral design).
- **`freeze_window` sizing** guidance vs observed rotation relay latency on preprod.
- **Keep or drop ARMED/`B`**: simplification decision now that Freeze is an alarm, not consumer protection.
- **Freshness tolerance parameterization**: per-validator vs per-consumer policy surface.
- **Batch-claim mechanics** for escrowed payments (periods per claim, proof sizes, min-ADA dust handling for per-witness accrual).

[m6]: https://github.com/lambdasistemi/cardano-keri/milestone/9
[s165]: https://github.com/lambdasistemi/cardano-keri/tree/main/specs/165-endpoint-board
[ckpt]: https://github.com/lambdasistemi/cardano-keri/blob/main/onchain/validators/checkpoint.ak
[fb]: https://github.com/lambdasistemi/cardano-keri/blob/main/onchain/lib/cardano_keri/checkpoint/freeze_bond.ak
[pr150]: https://github.com/lambdasistemi/cardano-keri/pull/150
