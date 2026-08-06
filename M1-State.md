# Milestone 1 — Identity core, witnessed checkpoints on Cardano

**Updated: 2026-08-06.** Rendered companion to the [milestone description](https://github.com/lambdasistemi/cardano-keri/milestone/1) — GitHub renders Mermaid on wiki pages but not in milestone descriptions, so the charts live here.

**Outcome test:** a stranger installs packaged `ckeri` from a published release and completes the full witnessed preprod identity lifecycle — register (incl. 2-of-5 multisig), witnessed rotate, freeze/respond/claim/thaw, close + escrow reclaim — following published docs alone, every step with a reproducible transcript and settled txids. Issue #166 audits exactly that.

## Delivery week — dated, not estimated

Every bar below has a real start and end taken from the record. Nothing here is an estimate.

```mermaid
gantt
    title M1 delivery week (real dates)
    dateFormat YYYY-MM-DD HH:mm
    axisFormat %m-%d
    section Landed
    permissionless advance 219 - PR 222 merged  :done, a1, 2026-08-03 07:05, 2026-08-04 10:19
    backends 177 + query API - closed           :done, a2, 2026-08-03 09:00, 2026-08-05 10:39
    v0.4.0 first TESTED release                 :milestone, a3, 2026-08-04 08:52, 0d
    branch protection strict all-20             :done, a4, 2026-08-04 09:59, 20m
    section 181 in-process tx path (PR 221)
    whole ticket                                :active, b0, 2026-08-03 09:00, 2026-08-06 08:00
    slice 2B-v2 first full alternation          :done, b1, 2026-08-05 06:00, 2026-08-05 09:47
    slice 2C - two submissions, four findings   :done, b2, 2026-08-05 11:39, 2026-08-05 14:53
    deposit-oracle slice - audit PASS           :done, b3, 2026-08-05 15:43, 2026-08-06 06:35
    stamp, push, CI at the new head             :active, b4, 2026-08-06 06:35, 45m
    slices 3 and 4 then 221 merged              :crit, b5, 2026-08-06 07:30, 1d
    section Interruptions and gates
    capacity pause - operator ordered           :crit, c1, 2026-08-05 15:57, 2026-08-06 06:20
    milestone due                               :milestone, c2, 2026-08-07 17:00, 0d
```

The one bar above that is **not** measured is `slices 3 and 4` — it carries a nominal width so the chart stays readable, and it is the only thing on this chart you should not plan against.

## Remaining chain — order only

Sequence is known; durations are not. Every node below is zero-duration on purpose: inventing bar widths would manufacture confidence this milestone does not have.

```mermaid
gantt
    title Remaining chain - ORDER ONLY, no durations claimed
    dateFormat YYYY-MM-DD
    axisFormat %m-%d
    section Critical path
    181 tx path - in flight                :milestone, active, r1, 2026-08-06, 0d
    240 Koios hot-path                     :milestone, r2, after r1, 0d
    253 endpoint-board OOBI binds no nonce  :milestone, crit, r3, after r2, 0d
    254 checkpoint-validator migration      :milestone, crit, r4, after r3, 0d
    preprod CUTOVER - moves every identity  :milestone, crit, r5, after r4, 0d
    162 relayer                             :milestone, r6, after r5, 0d
    163 and 164 hunters                     :milestone, r7, after r6, 0d
    166 stranger-run outcome audit          :milestone, r8, after r7, 0d
    186 hardening - 184, remediation, 185   :milestone, r9, after r8, 0d
    section Close gate
    formal verification evidence bundle     :milestone, crit, r10, after r8, 0d
```

## The two blockers filed 2026-08-05

| | |
|---|---|
| **#253** | Endpoint-board OOBI registration binds no nonce. The signed preimage covers the endpoint record only — not the owner key hash, and no sequence or TxOutRef. Consequences: **custody squatting** (anyone replaying a valid signature can post an entry under their own owner key and seize lifecycle custody) and **stale-endpoint resurrection** (a superseded endpoint's signature stays valid forever, with no on-chain revocation). Bounded: the endpoint URL itself cannot be forged. |
| **#254** | No checkpoint-validator version migration. The preprod cutover is the **first migration event**, so existing checkpoints and the live board must be carried across the new validator hashes rather than orphaned. The follower pins a single checkpoint address at startup with no version awareness, so a migration blinds it on one side whichever way it is pinned — and the failure is silent, because an empty interest match is indistinguishable from a quiet chain. |

Both are consumer-side stories of epic #171; both **validator halves are unplaced** — no lane, no owner, no brief yet.

## Artifact

`ckeri` **v0.4.0** is live and is the first *tested* release (honest input-addressed end-to-end gate; three assets verified). It graduates into the product `ckeri` release line when the milestone closes. An erratum is published on v0.1.0–v0.3.0.

Production rollout and operations are outside this milestone. Issue #220 is out of scope and is the first post-milestone item.
