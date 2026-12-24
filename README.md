# WuBu Nesting — Gift Package (C11 + Lean 4)

A self-contained, verified package of the **WuBu Nesting (層疊嵌套)** fixes and formal proofs in C11 and Lean 4, prepared from `wubuwizard` and `WuBuMath` without modifying the original clones.

## What WuBu Nesting Is

WuBu Nesting models multi-scale hierarchies as **nested Poincaré balls arranged like shells** (`H^{n_1}_{c_1, s_1} ⊃ H^{n_2}_{c_2, s_2} ⊃ ... ⊃ H^{n_k}_{c_k, s_k}`):

- **Per-level geometry**: Each shell `i` carries its own dimension `n_i`, curvature `c_i > 0` (radius `R_i = 1/√c_i`), and scale `s_i > 0`.
- **Tangent-space & isometric transitions**: Moving from level `i` to level `j` applies `R ∘ T`: zero-padding (`d_i ≤ d_j`), curvature rescaling by `√(c_i / c_j)`, and an orthogonal/SO(4) rotation `R`. In Lean 4 (`WuBuNestingGift.lean`) and C11 (`test_wubu_nesting_isometry.c`), we prove and verify that this transition preserves strict ball membership, the conformal factor `λ_c(x)`, the hyperbolic invariant `δ_c(x, y)`, and the scale-normalized hyperbolic distance `(1 / s_i) · d_{c_i}` identically across every level of any `NestingChain`.
- **Golden-ratio Möbius scaling**: Curvatures follow a `φ`-progression (`c_i = φ^{i-2}`, paired with `s_i = φ^{-(i-2)/2}` so `c_i · s_i² = 1`), and n-D Möbius addition is closed on every open Poincaré ball `c · ‖x‖² < 1` (`BallClosureND.lean`).
- **Multi-ball recurrence & hyperbolic attention**: In `wubuwizard`, `wubu_nested_ssm` runs `K` independent Poincaré-ball state-space recurrences at distinct radii `R_k` combined by softmax gating, and `wubu_poincare_gqa` replaces dot-product attention with negative Poincaré geodesic distance and tangent-space linear combination with an append-only hyperbolic KV cache.

*Honesty note on novelty*: Poincaré ball models, Möbius gyrovector arithmetic, hyperbolic attention/SSMs, and quaternion/orthogonal rotations are established tools in geometric deep learning. What is specific to WuBu here is the ground-up C11 runtime synthesis and the paired Lean 4 formalization of the nested shell invariants.

## Contents

- `README.md` — This overview.
- `GAPS.md` — Full gap-by-gap report, exact changes, and exact C11 + Lean 4 gate outputs.
- `c11/` — Fixed C11 headers/sources/tests from `wubuwizard` plus standalone `test_wubu_nesting_isometry.c`.
- `lean/` — Verified Lean 4 proofs (`WuBuNestingGift.lean`, `BallClosureND.lean`, `BallClosure.lean`, `MANIFOLD_PROOFS.lean`, `PowerTower.lean`, `WubuProofs.lean`) — all `0 sorry`, standard axioms only.
- `patches/` — Clean unified diffs (`wubuwizard-nesting-gaps.patch` and `WuBuMath-nesting-gaps.patch`).

## Quick Verification

### Standalone C11 Isometry & n-D Möbius Gyrogroup Test
```bash
gcc -std=c11 -O2 -Wall -Wextra -Werror c11/test_wubu_nesting_isometry.c -lm -o test_wubu_nesting_isometry
./test_wubu_nesting_isometry
```

### C11 (`wubuwizard`)
```bash
make -j4 test_nested_ssm test_poincare_gqa test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward
./test_nested_ssm && ./test_poincare_gqa && ./test_poincare_kv_cache && ./test_nested_ssm_backward && ./test_nested_moe_router_backward
```

### Lean 4 (`WuBuMath/lean`, Lean v4.29.1 / Mathlib v4.29.1)
```bash
lake build WubuProofs
lake env lean BallClosure.lean
lake env lean MANIFOLD_PROOFS.lean
```
