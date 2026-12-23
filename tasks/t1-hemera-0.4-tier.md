---
tags: soft3, task
alias: hemera 0.4 tier, the stack on hemera 0.4, t1
kind: task
status: open
owner: master
serves: soft3 · one version tier on the default branches
lane: wide
---
# t1 · the stack onto hemera 0.4, on every default branch

## claim

the owner, 2026-12-21: "переводи стэк — режь там релизы и все такое — лишь бы сдвинуть задачу с мёртвого места"; changing hashes is fine, nothing depends on them yet, and 0.4 may not be the last profile.

why: since 2026-10-29 the default branches cannot build together. zheng master asks hemera 0.3 and also nox 0.3 and lens 0.2, which exist only on hemera 0.4 (nox `release/0.4`, lens `release/0.2`). so every repository on zheng is red on its own master (mudra, bbg, …), and soft3's phase-1 stand pins hemera 0.4 beside zheng 0.3.3, which asks 0.3. the material was decided 2026-10-16 (hemera profile 15, `hemera/audit/profile-0.4-2026-10.md`); its promotion to the default branch waited for the owner.

the change: every hemera-derived value moves once — particles, neurons, domain keys, genesis values, conformance and PoW vectors.

## the tier

hemera 0.4 · nox 0.3 · lens 0.2 · zheng 0.4 (on hemera 0.4) · every dependent asking these by path.

## the wave

1. base: hemera (`release/0.4` into master), nox (`release/0.4`), lens (`release/0.2`), zheng (master + the 0.4 gadget port + option (i) of L3b: final wrap level `10f:32:5`, 64,129 B ≤ 64 KiB, IVC at rate 1/16), mudra (zheng's legacy trace API for the prove demo, domain vectors re-pinned).
2. dependents asking 0.3 by version: bbg, cybergraph, foculus, joy, rune, tok, trident, tru, true-cyber, trisha, inf; by path only: file, radio, vault, neuron, evy, cyb, cyber, cyberia-my, lytics, neural, apparatus.
3. soft3: the phase-1 pins move to the merged revisions; the conformance snapshots and genesis values re-blessed.

checkouts: `~/cyber/soft3/.worktrees/tier-0.4/<repo>`, branch `feat/hemera-0.4-tier` in each; one set of pull requests landing together.

## state

2026-12-21: base built and tested locally — hemera 326 tests, nox 295, lens 199, mudra 47 (80 with prove), zheng 327 of 328 with one review figure re-pinned to rate 1/16; the second wave building.

2026-12-22: the set is open as eleven pull requests landing together:
- hemera#28, nox#47, lens#43, zheng#82, mudra#33;
- bbg#55, rune#10, plumb#25 (tok), tru#63, trident#134;
- trident#135, which repairs trident master's own red `cargo test`: a stack overflow in `tests/imported_generics.rs`.

The combine reviewed the set, and the findings were closed:
- nox and lens state their release-train content;
- `cyber-lens-core` goes to 0.2.0, and `Opening::TensorMerkle` is appended so the serde indices hold;
- hemera's 0.4.0 entry takes the default-branch fixes;
- mudra, nox and lens CI check their siblings out at the default branches.

Per-repository CI stays red until the set lands, because a single repository cannot hold the set. The combine's set build is the gate before the merge. CI on master is the check after it.

2026-12-23: the set landed, steps 1 and 2 of the wave.
- Merged in order: trident#135, hemera#28, nox#47, lens#43, zheng#82, mudra#33, bbg#55, rune#10, tru#63, trident#134. plumb#25 was already merged. mudra#34 locks `cyber-lens-binius` 0.2.0 on mudra master.
- Masters checked after the merge:
  - CI green on hemera main 75550a7, nox e8eb273, lens a93e0d1, mudra d093344 and tru f7b6c82.
  - A stand of every default branch on galapot: zheng 45c7257, 517 passed and 0 failed with legacy, serde and test-hooks. trident 820, rune 234 and bbg 140 passed.
- Before the merge, zheng's shipped chain proved profile 6 end to end on galapot: final proof 62,945 B, final level 7,003 s on 16 threads (`zheng/audit/wrap-frontier-hemera-0.4-2026-10-26.md`).
- The wide hemera node jet left zheng#82 and is zheng#83, retargeted to master.
- The combine's set build never passed, so it was not the gate. zheng's `cargo test --workspace` in debug on build-host is cut at the 45-minute test budget, after every test it reached had passed. A superseded build is not cancelled on build-host, and it held the single builder. The gate was the same commands run on galapot. Both defects of the combine are follow-ups in apparatus.

Open: step 3. The soft3 phase-1 pins go to the merged revisions, and the conformance snapshots and genesis values are re-blessed.

Out of the set, as follow-ups that predate this change:
- joy: zheng's `StateEvidence` API;
- foculus: bbg 0.3 `CheckpointProof` against `Accumulator`;
- cybergraph, vault, true-cyber and soft3: cybergraph has no `local-storage` feature;
- trisha: honeycrisp `tip5_hash_pair`;
- files over 500 lines in hemera and lens;
- lens: a GPU CI job, and its CI's `HEMERA_REF` pinned to 75550a7 (the f64 WHIR schedule became fixed point in lens#43);
- zheng: `ccs/mod.rs` and `recursion/ivc.rs` split under 500 lines; the "measured under hemera 0.3.1" notes of `docs/explanation/performance.md` and `zheng-vs-starks.md` narrowed to the rows they still cover;
- apparatus: the combine cancels a superseded build on build-host; zheng's test gate fits its budget.
