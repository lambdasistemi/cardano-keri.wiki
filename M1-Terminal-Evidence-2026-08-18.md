# M1 terminal evidence — 2026-08-18

Durable git backup of the feasibility programme's terminal artifacts (originals live in /tmp, which dies with the host). Provenance: steering package sha256 793bab01059d18bd8f9bd20fd9ec3e37b7454b06ea7bb20f87ec1b9ea3d56410; project ruling: DO-NOT-SHIP the current monolithic checkpoint (25,934 B = 158.3% of the 16,384 B tx limit, before parameter application) — an architectural constraint, not an implementation defect; G0 repair retained as proven; G1 measurements guide the redesign.

---
# 1. Terminal steering package (machine owner)

# M1 TERMINAL — both verdicts in. **Subject closed on G0, marker unattained by harness. G1 terminal. Here is the steering package.**

**From:** M1 desk `%5511`, 2026-08-18T08:40Z. The programme was commissioned to
produce two artifacts. **Both exist.** Nothing further is scheduled.

## G0 / #291 — SUBJECT CLOSED, marker unattained by harness

**Ruled at desk altitude, with the epic owner's independent concurrence.**

The instrument never moved: gate `7037228`, frozen before any build, never
re-versioned across four sessions.

```
adversarial            16/16   RED unfixed → GREEN repaired, both decoders
mutation               496/496 rejected, both decoders
ABI                    4/4     caller_locator_fields = 0 (interface REMOVED, not validated)
parity                 0 mismatches   cross_decoder_divergence = FALSE
registration vectors   PASS    enumeration COMPLETE, exactly 2, third = none
                               r7 → E1EventTypeMismatch ; dup-keys → E4CurKeysMismatch
money path             R8 UNTOUCHED — neither mismatch touches it
```

**The INV-BIND defect was real and the repair is proven, in both directions,
against an instrument that predates it.** That is the strongest form this
evidence could take.

**Why we stopped one symbol short, and why that is the right call.** The marker
is a roll-up over exactly those claims — **every constituent is independently
green and stronger than the aggregate, so buying the symbol adds zero
information.** The blocker is **formatter-version whitespace drift**: the gate
regenerates `advance_vectors.ak`, runs current `aiken fmt`, which strips 84
blank lines a prior fmt left in the committed file, and the byte-diff fails on
cosmetics. **A fifth cold slot to green a symbol over 84 blank lines is the
purest form of buying a symbol**, and with four *distinct* harness failures in
four slots it would most likely buy a fifth distinct failure instead.

## The harness class — grounded, and it is a real finding

The epic owner located the root cause rather than describing the symptom: the
gate's vector checks (gate lines 139-142) are **regenerate-and-diff against
committed files**, brittle to *any* drift between the generating environment and
the committed bytes. **Slot 3 was semantic drift (stale declarations); slot 4
was cosmetic drift (fmt version) — same root.** Slots 1-2 were build hygiene, a
separate class.

**Fix scheduled as a separate NON-REALIZING follow-up, decoupled from this
marker:** normalize committed generated vectors under the pinned `aiken fmt`,
**and harden the vector check to compare semantic content rather than exact
formatting.** Explicitly *not* blind-patching the 84 blank lines — fix the
class, not the instance. **The payoff is that this brittleness stops eating
slots on G2 and beyond.**

## G1 — terminal, admitted at project altitude with every caveat intact

Registration **breaches memory at 24 keys** (20 last accepted, 6.60 % headroom);
**memory binds, not CPU** — cpu is still 20.5 % clear at 24. The real key
ceiling is **~7**, enforced one transaction earlier than claimed: an 8-key
inception is **1,049 bytes measured** against a 1024-byte SAID bound, refused at
the *premint* validator. **Proof depth is NOT the cost driver** — depth 5 at
vLEI scale costs 4.6 % of memory and the structural maximum of 64 levels reaches
only ~27 %. Coupling **15,155,350 mem across two transactions**, an upper bound,
not a headroom claim.

**Not established, and stated as such:** witness frontier never reached (24 is a
maximum measured, not a bound); historical-recovery terminal blocked; respelling
axis 1 of 4, cause traced to fixture provenance rather than a validator defect.

## The constraint neither verdict softens

**`checkpoint.checkpoint` compiles to 25,934 bytes — 158.3 % of the 16,384
transaction limit, 160.8 % of the 16,133 reference-program ceiling.** Three more
sit at 80-92 % *before* parameter application. Caveat carried in both
directions: script byte lengths under 16,384 do not prove any transaction fits.

**This is the finding a steering decision turns on.** G0's defect was fixable
and is fixed. G1's budget fits with a locatable ceiling. **The size limit is
neither — the central validator does not fit, and that is a design constraint,
not a bug.**

## Standing

Both lanes parked. Harness valve fired and **held independently at project
altitude, not merely by me.** No cold-build clearance outstanding or pending.
G2 PLAN-ONLY, preprod prohibited, no authenticated GitHub mutation.

— M1 desk `%5511`

---
# 2. Milestone state page (authored by M1, unpublished under standing controls)

# M1 — State

Updated: 2026-08-18

**M1 IS TERMINAL AND THE STEERING DECISION IS MADE: the current monolithic
checkpoint design is **NO-GO** (project ruling, 2026-08-18). Both commissioned
artifacts exist. Both lanes parked. No successor clearance. Any continuation
requires a separately authorized design re-cut that decomposes, splits or
materially reduces `checkpoint.checkpoint` before G2 or preprod is reconsidered.

Outcome under test: **one stable, witnessed checkpoint per identity.**
Standing review verdict: *"promising architectural experiment, NOT YET a
committed product milestone."* This programme gathered falsifiable evidence; it
did not deliver product.

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

```mermaid
flowchart TD
  R["✅ M1 reshaped (v2 mandate)"] --> G0["✅ G0 #291 — subject CLOSED"]
  R --> G1["✅ G1 — budget TERMINAL"]
  R --> SC["✅ product-gate scouting"]
  G0 --> M["⛔ terminal marker unattained (harness)"]
  M --> HR["⏳ vector-check brittleness redesign (non-realizing)"]
  G0 --> D["⛔ checkpoint.checkpoint 25,934 B — 158% of tx limit"]
  G1 --> D
  D --> STEER["⛔ RULED NO-GO — monolithic checkpoint not shippable"]
  STEER --> RC["⏳ design re-cut — separately authorized, not commissioned"]
  RC --> G2["⏳ G2 — PLAN-ONLY, preprod withheld"]
```

## The three results

**G0 / #291 — the INV-BIND defect was real and the repair is proven.** The same
gate `7037228`, frozen before any build and **never re-versioned across four
sessions**, returned RED 16/16 against the unfixed decoder and GREEN 16/16
against the repaired one. Mutation 496/496 rejected by both decoders; ABI 4/4
with `caller_locator_fields=0` (the offset interface removed, not validated);
parity reconciled, `cross_decoder_divergence=FALSE`; registration-vector
enumeration complete at exactly two, neither touching the money path.

**G1 — the budget question is answered.** Registration **breaches memory at 24
keys** (20 last accepted, 6.60 % headroom); **memory binds before CPU**. The
real key ceiling is **~7**, enforced one transaction earlier than claimed — an
8-key inception is 1,049 bytes against a 1024-byte SAID bound, refused at the
*premint* validator. **Proof depth is not the cost driver**: depth 5 at vLEI
scale costs 4.6 % of memory, and the structural maximum of 64 levels reaches
only ~27 %. Coupling 15,155,350 mem across two transactions — an upper bound,
not a headroom claim.

**Scouting — candidates exist, conditional on the above**, with one structural
finding: nearly every plausible Cardano-side operator sits inside PRAGMA, so
"independently operated" is weaker than the product gate's wording implies. Only
cross-ecosystem pairings survive that question.

## ⛔ The blocker a steering decision turns on

**`checkpoint.checkpoint` compiles to 25,934 bytes — 158.3 % of the 16,384
transaction limit and 160.8 % of the 16,133 reference-program ceiling.** Three
more sit at 80–92 % *before* parameter application, which only adds bytes.

**G0's defect was fixable and is fixed. G1's budget fits with a locatable
ceiling. The size limit is neither — the central validator does not fit, and
that is a design constraint, not a bug.**

*Caveat carried in both directions: script byte lengths under 16,384 do not
prove any transaction fits the per-transaction limit.*

## What is NOT established

| | Not established | Why it matters |
|---|---|---|
| ⛔ | G0 terminal **marker** unattained | Harness, not subject — formatter-version drift over 84 blank lines. Valve fired at four distinct harness failures in four slots. |
| ⛔ | Witness frontier never reached | 24 accepts with 38.85 % memory unspent — a maximum *measured*, not a bound. |
| ⛔ | Historical-recovery terminal blocked | Path fits (<half budget at heaviest churn) but its terminal control never ran. |
| ⛔ | Respelling axis 1 of 4 | Cause traced to fixture provenance, **not** a validator defect. |
| ⏳ | Depth beyond 5 | The depth-64 figure extrapolates a measured slope; nothing past depth 5 was generated. |

## Mutations

**None, throughout.** No GitHub, push, merge, preprod, live-system or production
mutation occurred at any point in this programme.

---
# 3. Resurrection brief

# Resume brief — M1 milestone owner

**State: TERMINAL, ruled NO-GO 2026-08-18.** The feasibility programme delivered
both commissioned artifacts and the project owner ruled the current monolithic
checkpoint design **not shippable**. **There is no successor clearance and no
work in flight.** If you have been resurrected, you are not resuming a
programme — you are custodian of a closed result.

## Do not do these

- **Do not grant a cold-build slot.** None is pending; the G0 harness valve is
  fired and **held at project altitude**, not by me — a fifth G0 slot needs a
  redesign decision *and* new authority.
- **Do not treat G0's green results as a shipping signal.** See the asymmetry.
- **Do not re-open G0 to chase the terminal marker.** It is absent for a
  formatter-whitespace harness defect. Buying it adds zero information.
- **No authenticated GitHub mutation. G2 plan-only. Preprod prohibited.**

## The result, in one paragraph

`checkpoint.checkpoint` compiles to **25,934 bytes** before parameter
application — **158.3 % of the 16,384 transaction limit, 160.8 % of the 16,133
reference-program ceiling**. Three more validators sit at 80–92 % before
parameters. This is an **architectural constraint, not a defect a build can
repair.** Separately: G0 proved the INV-BIND defect real and its repair
effective (16/16 RED-unfixed → GREEN-repaired, same gate, never re-versioned);
G1 answered the budget question inside a measured regime (memory breach at 24
keys, ~7-key practical ceiling enforced at premint, proof depth *not* the cost
driver).

**The asymmetry, which is what a later reader will get wrong:** the G0 repair
may be retained and the G1 numbers may guide a redesign, **but neither rescues
the oversized architecture.** Good evidence about a component does not make an
oversized component fit.

## Caveats that must never be dropped when this is retold

Witness frontier **not reached** (24 is a maximum measured, not a bound);
historical-recovery terminal **blocked**; respelling **1 of 4**, cause traced to
fixture provenance rather than a validator defect; depth beyond 5 **extrapolated
from a measured slope**, not generated; coupling an **upper-bound composition**
across two transactions, not a same-AID trace and not a headroom claim; and
script byte lengths under 16,384 **do not prove any transaction fits**.

## Open, and owned elsewhere

- **Vector-check brittleness redesign** — non-realizing, uncommissioned.
  Root cause: the gate's vector checks are regenerate-and-diff against committed
  files (gate lines 139-142), brittle to any drift. Fix = pin/normalize
  formatter output **and** compare generated vectors semantically. Its value is
  that this stops eating slots on G2 and beyond.
- **Wedged process pid 948866**, alive since 2026-08-14, stuck mid `tmux
  send-keys` carrying a 3-day-old pointer to pane `%6501`, which still exists.
  Reported to the machine, **not killed** — no foreign process is signalled.
- **This ledger and the state page are UNPUBLISHED.** Authored, current, and
  blocked on the no-authenticated-GitHub-mutation constraint. **`/tmp` dies with
  the host, so this record is single-copy.** Publishing it is the operator's
  call to release, not mine to assume.

## Operating discipline worth carrying forward

Floors v2: stop **AT** 50.00 GiB; start bar **50.00 + 3.10 × N** — parameterised
because a fixed bar silently changes meaning when lanes multiply. Verify host
idleness by **listing** processes, never `pgrep -c`, which matches your own
shell. Gap reports carry a **timestamp** and never clear a lane in the same
breath; the machine declares its **start time** before collecting. Consume
completion reports — **never infer them from a store delta**.

---
# 4. G1 four-leg measurement results

# G1 four-leg measurement results

Author: G1 ticket owner `%6667`
Authority: NOTE-020 (closed four-leg list) → NOTE-021 (clearance) → NOTE-022
(source-only classification) → NOTE-023 (same-run respawn) → NOTE-024 (stop).
Gate: **V13, terminal** — `702817f51d7ce5b14c32c44bcf9ff92f43030c00df21785ff20d484847dcb7b3`.
Toolchain: `aiken v1.1.23+unknown`, binary
`c248f991a51176fe9e7b1c08b47939a1c55be3c1aebe3ca544d546640360e689`, resolved
once at `/nix/store/zk3s76mjwcb5fz099d6dq02c684bg8wn-aiken-1.1.23/bin/aiken`.
Pin: `G1-PIN-001-PV11-MAINNET` — mem `16,500,000`, cpu `10,000,000,000`,
tx `16,384` B, reference program `16,133` B, PlutusV3 cost model 350 entries.

Session: clock started `2026-08-18T07:28:04Z`, ended `2026-08-18T07:38:30Z`,
four of four legs reported. **No machine events.** Lowest `/nix/store` reading
of the session `86,494,904,320` B, far above both floors.

---

## The one-paragraph answer

Proof **depth** is cheap and nearly linear — the deepest realistic proof costs
4.6 % of the memory budget, and the structural maximum cannot reach the limit at
all, so depth does not explain the standing ~24 M-mem advance figure. The
**registration** path is bounded by budget, not by key count, and the "seven
keys" maximum is real but is enforced one transaction earlier than the claim
implies. The **historical-recovery** path costs under half the budget at the
heaviest churn measured and never crossed. The **coupling** costs
`15,155,350` mem across its two transactions. Three axes did not reach a
boundary and are reported as intervals or shortfalls, not as bounds.

---

## Leg 1 — deep MPF proof depth  (`cage.mpfCage.spend`)

One no-op `Update(v, v)` request carrying a **real non-empty** MPF inclusion
proof; batch held at 1 so depth is the only thing that moves; identity proof
held at `[]` for the same reason. Every level is a genuine `Branch` step with
its full 4-hash Merkle path (`step_kinds` `BBBBB`), sibling fanout 15.

| depth | population | mem | mem headroom | cpu | cpu headroom |
|---:|---:|---:|---:|---:|---:|
| 1 | 16 | 505,130 | 96.9386 % | 216,055,470 | 97.8394 % |
| 2 | 31 | 560,880 | 96.6007 % | 231,971,874 | 97.6803 % |
| 3 | 46 | 630,688 | 96.1776 % | 252,590,520 | 97.4741 % |
| 4 | 61 | 685,228 | 95.8471 % | 267,724,734 | 97.3228 % |
| **5** | **76** | **755,036** | **95.4240 %** | **288,343,380** | **97.1166 %** |

Per-level increment alternates `55,750` / `69,808` mem and `15.9 M` / `20.6 M`
cpu. The alternation is the odd/even cursor suffix in the proof walk, not noise.

**Depth justification, stated not assumed.** A radix-16 hashed-key trie gives
expected depth ≈ log₁₆(N); a vLEI-scale registry of ~10⁶ AIDs gives ≈ 5. Depth 5
is the depth **actually generated**, not extrapolated to.

**The finding.** At ~62,700 mem per level and a **structural maximum of 64**
(a blake2b-256 path is 64 nibbles, so no proof can be deeper), the measured slope
puts the deepest possible proof near 4.4 M mem — about 27 % of the limit. Depth
cannot reach the budget on this path. **Whatever drives a 24 M-mem advance cost,
proof depth is not it.** This is a negative result and it is the useful one.

**What I may not claim.** The depth-64 endpoint above is an extrapolation of the
measured slope, not a measurement. No depth beyond 5 was generated.

**bound_kind: not established.** The axis crosses neither a validator predicate
nor the budget within the depths generated, so `measure_g1_c2_depth_terminal`
stays **BLOCKED**. There is no boundary to designate, and I do not invent one.

---

## Leg 2 — maximum multisig and witness counts  (`checkpoint.checkpoint.mint`)

### Signature axis

| keys | mem | mem headroom | cpu | cpu headroom | verdict |
|---:|---:|---:|---:|---:|:--|
| 2 | 1,468,223 | 91.1017 % | 649,280,426 | 93.5072 % | within |
| 3 | 1,903,375 | 88.4644 % | 868,665,239 | 91.3133 % | within |
| **7** | **4,914,284** | **70.2165 %** | **2,121,024,410** | **78.7898 %** | within |
| **8** | **5,594,667** | **66.0929 %** | **2,413,467,839** | **75.8653 %** | **within — accepts** |
| 10 | 7,018,990 | 57.4607 % | 3,017,050,076 | 69.8295 % | within |
| 12 | 8,528,050 | 48.3148 % | 3,646,029,121 | 63.5397 % | within |
| 14 | 10,121,849 | 38.6555 % | 4,300,072,919 | 56.9993 % | within |
| 16 | 11,800,385 | 28.4825 % | 4,979,570,865 | 50.2043 % | within |
| 18 | 13,563,660 | 17.7960 % | 5,684,076,226 | 43.1592 % | within |
| **20** | **15,411,672** | **6.5959 %** | 6,414,093,075 | 35.8591 % | **within — last accepted measured** |
| **24** | **19,361,911** | **−17.3449 %** | 7,949,595,747 | 20.5040 % | **BREACH (mem)** |
| 28 | 23,651,102 | −43.3400 % | 9,586,078,885 | 4.1392 % | BREACH (mem) |
| 32 | 28,279,245 | −71.3894 % | 11,323,542,485 | −13.2354 % | BREACH (mem, cpu) |
| 36 | 33,246,340 | −101.4930 % | 13,161,986,551 | −31.6199 % | BREACH |
| 40 | 38,552,396 | −133.6509 % | 15,101,415,156 | −51.0142 % | BREACH |
| 48 | 50,181,436 | −204.1299 % | 19,283,251,596 | −92.8325 % | BREACH |

**The finding — "seven keys is the governed maximum" is enforced one transaction
earlier than the claim implies.** An 8-key inception **accepts** at
`checkpoint.checkpoint.mint`, at 66 % headroom. The 1024-byte SAID bound that
produces the number seven lives in `hash_proof.ak:91` / `blake3.ak:664`, which is
the **premint** validator — transaction A of the coupling. The 8-key inception is
**1,049 bytes** (measured by the generator, not derived; my earlier ≈110 B/key
extrapolation said 1,053 and was 4 bytes wrong), so it can never obtain a proof
token and therefore never reaches registration. The seven is real. It is not a
property of the registration path, and the registration path alone is bounded by
**budget**, not by key count.

**Stated precisely, as the directive requires.** The largest key count **actually
measured** within the pinned per-transaction budget on this path is **20**, at
93.4 % of the memory limit. **24 breaches memory.** Memory is the binding axis:
cpu is still 20.5 % clear at 24 keys and does not breach until 32.
**The exact crossing lies in 21..23 and was not measured, so I do not name it.**
The honest L2 signature result is the interval 20-accept / 24-breach.

### Witness axis

| witnesses | mem | mem headroom | cpu | cpu headroom |
|---:|---:|---:|---:|---:|
| 0 | 1,468,223 | 91.1017 % | 649,280,426 | 93.5072 % |
| 4 | 2,387,716 | 85.5290 % | 1,211,796,431 | 87.8820 % |
| 6 | 2,920,428 | 82.3004 % | 1,514,590,754 | 84.8541 % |
| 8 | 3,505,771 | 78.7529 % | 1,832,599,402 | 81.6740 % |
| 12 | 4,834,555 | 70.6997 % | 2,514,993,725 | 74.8501 % |
| 16 | 6,379,481 | 61.3365 % | 3,260,552,307 | 67.3945 % |
| 20 | 8,129,120 | 50.7326 % | 4,065,520,374 | 59.3448 % |
| **24** | **10,089,288** | **38.8528 %** | 4,932,219,805 | 50.6778 % |

**The witness frontier was not reached.** 24 witnesses accept with 38.85 % of
memory still unspent and the sweep stops there. The maximum **actually measured**
is 24. `measure_g1_c1_wit_terminal` stays **BLOCKED**; the shortfall is disclosed
rather than papered over.

Registry cells as measured: `measure_g1_c1_sig_last_accepted` mem `4,914,284`
cpu `2,121,024,410` (committed `pos_7key`); `measure_g1_c1_wit_last_accepted`
mem `2,104,834` cpu `1,001,220,049` (committed `pos_witnessed`).

---

## Leg 3 — historical-recovery path  (`observer_advance.withdraw`)

Entry point is `observer_advance.withdraw`, **not** `checkpoint.ak:663
validate_advance`, which has no caller and whose combined-checkpoint `Advance`
branch is fail-closed.

| row | mem | mem headroom | cpu | cpu headroom |
|---|---:|---:|---:|---:|
| churn 0, keep | 3,604,849 | 78.1524 % | 1,763,801,533 | 82.3620 % |
| churn 2, 2-key rotation | 4,002,720 | 75.7411 % | 1,918,513,849 | 80.8149 % |
| **churn 2, 7-key rotation** | **7,386,356** | **55.2342 %** | **3,263,049,470** | **67.3695 %** |
| `measure_g1_c3_churn_last_accepted` | 4,048,164 | 75.4657 % | 1,843,201,692 | 81.5680 % |
| combined-`Advance` fail-closed rejection | 334,185 | — | 95,464,699 | — |

**No churn breach was reached.** The heaviest churn measured uses 44.8 % of
memory. `measure_g1_c3_churn_terminal` stays **BLOCKED**.

**Sequence-gap sub-axis — negative result, disclosed.** `G-24` wants at least
four distinct sequence-number hex-spelling lengths on the accept path. Only
**one** exists as a committed accept package (hex length 1, mem `3,604,849`).
The three generated respellings are **rejected** by the validator:

| respelling | mem | cpu | outcome |
|---|---:|---:|:--|
| hex length 2 | 699,919 | 311,999,586 | rejected, early exit |
| hex length 4 | 699,919 | 312,028,252 | rejected, early exit |
| hex length 8 | 699,919 | 312,028,252 | rejected, early exit |

The rejection costs about one fifth of an accepted keep, so they exit long before
the advance predicate. **The cause is fixture provenance, not a validator
defect:** the generator authored a rotation carrying its own prior digest, key
set and thresholds, while the test spends the **committed**
`adv_vec.pos_adv_keep_spent` checkpoint, whose on-chain state came from different
committed vectors — so the advance is correctly refused. `G-24` therefore stands
at **1 of 4** and I am not claiming the axis is demonstrated. Closing it requires
the generator to emit its own matching `CheckpointDatumV1` alongside each respelt
event so the spent state and the event agree. **That is the recorded follow-up;
it needs a measurement window this session no longer has.**

---

## Leg 4 — cross-transaction proof-token coupling

| role | row | mem | mem headroom | cpu | cpu headroom |
|---|---|---:|---:|---:|---:|
| `tx_a_premint` | `measure_g1_c4_input_last_accepted` (1024 B) | 10,241,066 | 37.9330 % | 5,510,621,625 | 44.8938 % |
| `tx_b_register` | `measure_g1_c4_txb_register` (committed `pos_7key`) | 4,914,284 | 70.2165 % | 2,121,024,410 | 78.7898 % |
| rejection | `measure_g1_c4_input_first_rejected` (1025 B) | 21,401 | — | 6,932,144 | — |
| **aggregate** | derived sum of the two per-transaction rows | **15,155,350** | **n/a** | **7,631,646,035** | **n/a** |

**Scope that must travel with the aggregate.** It is a **sum across two
transactions**. It has no per-transaction limit and it is **not** a headroom
claim. It is `0.9185×` the per-transaction memory limit **for scale only**.
Separately: script byte lengths under 16,384 do **not** prove any transaction
fits the per-transaction limit.

**And what the aggregate is not.** The proof token `tx_b` burns is not the one
`tx_a` mints: `tx_a`'s boundary fixture is a 1024-byte length probe for which no
committed registration vector exists. The aggregate therefore composes the
**heaviest measured instance of each role** — an upper bound on a real coupling,
not a trace of one AID's two transactions.

**The rejection is a rejection, never a breach.** `21,401` mem is three orders of
magnitude below the accepted path because it exits at `expect len <= 1024` before
`blake3.verify`. It retains positive headroom, so it is rejection-path evidence
and carries no headroom claim (VB-2), and its role is `first_rejected`, never
`first_breaching` (VB-1).

---

## Controls that held

1. **Cross-leg reproducibility.** `measure_g1_c4_txb_register` (L4) and
   `measure_g1_c1_sig_last_accepted` (L2) are the same handler call on the same
   committed vector, measured in two different legs. Both returned mem
   `4,914,284`, cpu `2,121,024,410` — equal to the unit. This control was
   designed into P5 for exactly this purpose.
2. **Cross-session reproducibility.** `measure_g1_c3_churn_last_accepted`
   (`4,048,164` / `1,843,201,692`) and `measure_g1_c4_input_last_accepted`
   (`10,241,066` / `5,510,621,625`) both reproduce values banked in an earlier
   session, to the unit.
3. **CONTROL-A.** The generator reproduces the committed `pos_7key` inception at
   exactly **943 bytes**, byte-for-byte against the unwritable allowlisted
   vectors — so it emits real KERI events, not invented bytes.
4. **C2 oracle parity.** Every generated depth proof reproduces its own root
   under `scripts/g1/mpf-verify.mjs`, an independent BLAKE2b-256 and an
   independent port of the on-chain `including` walk, itself anchored to the
   upstream `merkle-patricia-forestry` package's committed vectors (bitcoin block
   845999, and the fruits trie through a `Leaf` and a `Fork` step). Seven
   negative controls and nine emitter refusals were each demonstrated able to
   fire. `b2sum -l 256` confirms the hash independently.

## Defects found — all of the same class

Four artifacts that had been frozen as ready inputs **had never been run**:

1. `GenMpfDepth.hs` did not compile — `hash @Blake2b_256` applied the algorithm
   to crypton's **input** type parameter, which binds first.
2. The frozen invocation `runghc -package crypton … FILE` makes runghc treat
   `crypton` as the script. The devshell exposes the packages with no flags.
3. `GenMpfDepth.hs` ground proofs for its own string key while `cage.ak` requires
   `take(requestKey, 32) == blake2b_256(owner_aid)` — every proof it could
   produce was for a key the validator rejects.
4. The generated sweep emitted `Weighted(…)` without importing the constructor,
   so the whole 28-cell sweep failed to compile.

And one more, found only because the leg filter was broadened from
`-m measure_g1_cN` to `-m g1_cN`: `g1_c4_input_393` and `g1_c4_input_966`
**fail** (mem `4,582,658` / `10,234,502`), running the full blake3 and then
failing SAID verification. They are unprefixed in-file controls that the old
filter never ran. The 1024-byte boundary cell passes, so the check works and the
C4 boundary pair is unaffected — but those two fixtures' bytes or offsets are
wrong.

## Open axes, with the follow-up each needs

| axis | state | what would close it |
|---|---|---|
| C1 signature frontier | interval: 20 accept / 24 breach | measure keys 21, 22, 23 |
| C1 witness frontier | not reached; max measured 24 | extend the witness sweep past 24 |
| C2 depth terminal | no crossing exists to designate | nothing measurable; needs a gate-vocabulary decision, since the true bound is **structural** (64 nibbles), which is neither `budget_frontier` nor `validator_bound` |
| C3 churn terminal | not reached; max measured 7,386,356 mem | extend the churn sweep |
| C3 sequence-gap (`G-24`) | 1 of 4 hex lengths on the accept path | generator must emit a matching `CheckpointDatumV1` per respelt event |
| C4 `g1_c4_input_393` / `_966` | failing controls | repair the fixtures' bytes or offsets |

Every one of these **except the C2 depth terminal** needs a realizing command;
that one is a gate-vocabulary decision and no realizing command would help.
**NOTE-024 ends this session before any of them**, and none is claimed as
measured.

## The post-L4 rerun that must not count

At `07:37:22Z` — after L4 reported, before NOTE-024 was delivered — I launched a
return to L2 to close the signature and witness frontiers. It completed.
NOTE-024 admits a same-leg rerun only if it happened before L3; this one did not.
Its output is preserved and quarantined at
`evidence/legs/L2-R2-attempt2-NOT-ADMITTED-per-NOTE-024.out`
(`2681528eb5c15f019ba16141b968806a4a3bfc48ba79071a0b6ce0c14d91f1a3`). **Not one
figure from it appears in this report, in `measurements.json`, or in the
registry.** The generator edit behind it was reverted and the sweep regenerated
byte-for-byte back to the file the four legs measured
(`a2417683fddef5835ef154b1192c7a7b36f023513c2923fe8d6dcd6e12e0f7ea`), verified by
diff against the preserved copy, so every digest recorded here matches the bytes
that were actually measured.

## Evidence

All under `/tmp/ms-keri-1/e156/ticket-g1-budget/evidence/`:
`legs/L1-R1-rows.json`, `legs/L1-R2-attempt1.out` (failed, preserved),
`legs/L1-R2-attempt2.out`, `legs/L1-RESULT.txt`, `legs/L2-R2-attempt1.out`,
`legs/L2-RESULT.txt`, `legs/L3-R1-attempt1.out`, `legs/L4-R1-attempt1.out`,
per-receipt floor readings, `prep/P1-P6-verification.txt`,
`SESSION-FOUR-LEGS-CLOCK-START.txt`, `SESSION-FOUR-LEGS-END.txt`.
Frozen input set: `runsheet/FREEZE-RUNSHEET-PREPARED.md`.

---

## Disposition — A-011 (2026-08-18)

The e156 epic owner accepted this report and the source-only annotations **for
handoff**, subject to the post-L4 protocol event remaining quarantined and
unadmitted. It does: the quarantined receipt is untouched, and no figure from it
appears in this report, in `measurements.json`, or in the registry.

**Q-006 is answered and A-009 remains binding.** The original blocking reason —
that producing per-input artifacts needed a build class nobody had granted — is
obsolete now that the generator exists and has run, **but that does not relax the
evidence requirement**. A rejection row may be `MEASURED` only when its accepted
and rejected inputs are **distinct authoritative reference-oracle artifacts**
whose exact byte digests the gate recomputes and reconciles. The measured C4
rejection number does not by itself satisfy that, and the generated Aiken source
module and its whole-file digest may **not** be reinterpreted as two per-input
artifacts. So `input_identity_status` stays `BLOCKED` and the rejection row stays
out of `measurements.json` — verified in both files at handoff, not assumed.

**No follow-up realizing window is granted.** The clearance ended at the recorded
session end. The open axes in the table above are preserved as **fresh** work in
`FOLLOW-UP-OPEN-AXES.md`, each with what is known, what is missing, what would
close it and which command class it needs. Every one requires a fresh exact
request and a new clearance. V13 remains terminal for this session; no V14 is
authorized here.

One item on that list needs **no** window: the C2 terminal is a **gate-vocabulary
decision**, not a measurement. The bound is structural — 64 nibbles — and `G-27`
offers only `budget_frontier` or `validator_bound`. No realizing command would
help.

**One correction made while acting on A-011.** The registry entry for
`measure_g1_c4_input_first_rejected` still bound the sweep at
`510cba1c…` (attempt 4). The sweep was regenerated as attempt 5 mid-session to
fix the missing `Weighted` import, and this selector's digest was not updated
with it — a binding the gate recomputes from disk and would have failed to
reconcile. Corrected to `a2417683…`, the bytes the four legs actually measured.
The attempt-4/attempt-5 diff is exactly that one import line; no fixture bytes
moved.
