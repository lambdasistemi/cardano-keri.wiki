# Cardano KERI warm-up with Singular

Updated 13 October 2026: [KERI PR #479](https://github.com/lambdasistemi/cardano-keri/pull/479) merged at `7cb4e716107d8ca7cc53dcdb0cd26549315ee256`; #478 is complete for dependency compatibility. #446/#447 are closed as superseded with their historical evidence preserved. Model correspondence and application integration remain open. Earlier dated observations below are historical.

Reconciled 12 October 2026. This is the active dependency plan for [M1](Milestone-1), not a product acceptance report.

| Step | Work | Start / acceptance boundary |
|---|---|---|
| Aiken preparation | [#477](https://github.com/lambdasistemi/cardano-keri/issues/477) | Can start now: pinned separate consumer, reusable KERI libraries, Singular on-chain package, required CI |
| Lean compatibility | [Singular #588](https://github.com/lambdasistemi/singular/issues/588) → [KERI #478](https://github.com/lambdasistemi/cardano-keri/issues/478) | Upstream Lean 4.27 branch first; full public dependency build and proposition controls |
| Model correspondence | [#409](https://github.com/lambdasistemi/cardano-keri/issues/409): #437, #438, #439, #468 | Existing dormancy ruling; concrete duplicity; consumer predicate; accepted upstream protected-rejection contract |
| Application | [#324](https://github.com/lambdasistemi/cardano-keri/issues/324): #348, #342/#349, #347/#350 | Registration; application park/revive; permanent conviction, each following its model contract |
| Usable product | [#325](https://github.com/lambdasistemi/cardano-keri/issues/325), [#326](https://github.com/lambdasistemi/cardano-keri/issues/326), [#328](https://github.com/lambdasistemi/cardano-keri/issues/328) | Commands, connected fifteen-story receipts, inventoried preprod cutover and release |

## Application boundary

Singular owns the canonical registry and representative token. KERI mints an application approval bound to the accepted edge/key/owner/destination commitment, including datum hash. Folding validates the pinned approval; it does not call a KERI MPFS plugin. Reusing a registration predicate does not transplant the old V1 validator as the new policy.

The already settled [#437 ruling](https://github.com/lambdasistemi/cardano-keri/issues/437) retains the representative token and last key state in a parked KERI output. Park and revival leave the Singular leaf active. Revival consumes that output and rotates from its retained state; only conviction permanently retires the identity. Consumers explicitly refuse parked identities.

## Upstream repair merged

[Singular PR #589](https://github.com/lambdasistemi/singular/pull/589) merged at `f844a8f423eaf65009c587b9d7dd9ad3e00d21af`, declaring Lean 4.27.0. The compiler blocker is cleared. KERI #478 owns the exact downstream pin and fresh combined build/CI verification in cardano-keri; no KERI dependency or consumer harness was added to Singular. The failing baseline below is historical.

## Evidence on 12 October

Baseline KERI main: `99bc98c085d6968da501e0cc86595759bf74450c`. Singular main: `6cb27c70dca7c91b4986ee2ae95b918111e63109`.

A fresh local Nix consumer under Aiken 1.1.23 passed 2/2 compatibility and 64/64 legacy registration tests. #477 must turn that probe into a repository-owned hosted check. It does not demonstrate the new approval policy or current-model correspondence. Singular's blueprint built locally and its script identity check passed; cached tests were not a fresh execution.

The combined Lean 4.27 build compiled KERI's libraries but failed five Singular.Lemmas proof applications. #588 owns the upstream repair and toolchain bump; #478 then pins its accepted candidate. #446 and draft #447 remain frozen to their historical v0.6.1 contract pending explicit disposition.

## Milestone and history boundaries

KERI M1 owns identity and the identity demo targets #451–#459 plus indexed manifests #449 and version reconciliation #450. KERI M2 owns credential demonstrations #460–#467. Later wallet, pilot and hardening milestones retain their existing outcomes. Milestone numbers do not imply a dependency on similarly numbered Singular milestones: naming/escrow and unused registry extensions are separate work.

#381 replaces the delivery containers #329/#330, closed as superseded rather than completed. Permissionless processing, economic, rejection and race obligations remain in #381's required consumer handoff matrix. #468 must consume the accepted protected-rejection contract from Singular #494/#498; current-main unconditional rejection is not that contract.

Existing demo dates remain targets. #450 resolves the old 0.5.0 versus planned major-release policy before tagging. Existing deployed identities require an explicit #279/#356 cutover disposition. No frozen worker lane, deployment, release or merge is authorized by this planning refresh.

This is a scoped backend reconciliation. Other issue inventory and historical evidence remain with their existing story/epic owners; their delivery status was not re-audited here.
