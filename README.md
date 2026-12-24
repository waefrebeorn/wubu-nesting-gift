# WuBu Nesting — Gift Package (C11 + Lean 4)

A self-contained, verified package of the **WuBu Nesting (層疊嵌套)** fixes in C11 and Lean 4, prepared from `wubuwizard` and `WuBuMath` without modifying the original clones.

## What WuBu Nesting Is

WuBu Nesting models multi-scale hierarchies as **nested Poincaré balls arranged like shells** (`H^{n_1}_{c_1, s_1} ⊃ H^{n_2}_{c_2, s_2} ⊃ ... ⊃ H^{n_k}_{c_k, s_k}`):

- **Per-level geometry**: Each shell `i` carries its own dimension `n_i`, curvature `c_i > 0` (radius `R_i = 1/√c_i`), and scale `s_i > 0`.
- **Tangent-space transitions**: Moving from level `i` to level `i+1` happens in the flat Euclidean tangent space at the origin via `T_{i → i+1} = T̃_i ∘ R_i`, where `R_i` is a quaternion SO(4) rotation (preserving norms and relative orientations) and `T̃_i` is a learned affine + nonlinearity map. Level descriptors `ld_i`, boundary landmark relative vectors, and a spread parameter `σ_i` pass through the same transition.
- **Golden-ratio Möbius scaling**: Curvatures follow a `φ`-progression (`c_i = φ^{i-2}`, paired with `s_i = φ^{-(i-2)/2}` so `c_i · s_i² = 1`), and cross-level scaling in `WuBuMath` uses Möbius scalar multiplication by `φ^L`.
- **Multi-ball recurrence & hyperbolic attention**: In `wubuwizard`, `wubu_nested_ssm` runs `K` independent Poincaré-ball state-space recurrences at distinct radii `R_k` combined by softmax gating, and `wubu_poincare_gqa` replaces dot-product attention with negative Poincaré geodesic distance and tangent-space linear combination with an append-only hyperbolic KV cache.

*Honesty note on novelty*: Poincaré ball models, Möbius gyrovector arithmetic, hyperbolic attention/SSMs, and quaternion rotations are well-established tools in geometric deep learning. What is specific to WuBu here is the C11 ground-up synthesis combining nested shells, per-level curvature/scale/dimension schedules, tangent-space quaternion transitions, and multi-ball Poincaré SSMs in one self-contained runtime.

## Contents

- `README.md` — This overview.
- `GAPS.md` — Full gap-by-gap report (closed vs. open), exact changes, and exact build/test/Lean gate outputs.
- `c11/` — Fixed C11 headers, sources, and tests from `wubuwizard`.
- `lean/` — Verified Lean 4 proofs (`WuBuNestingGift.lean`, fixed `PowerTower.lean`, updated `WubuProofs.lean`) with `0 sorry` and standard axioms only.
- `patches/` — Clean unified diffs (`wubuwizard-nesting-gaps.patch` and `WuBuMath-nesting-gaps.patch`) ready to apply to the upstream repos.

## Quick Verification

### C11 (`wubuwizard`)
```bash
make -j4 test_nested_ssm test_poincare_gqa test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward
./test_nested_ssm
./test_poincare_gqa
./test_poincare_kv_cache
./test_nested_ssm_backward
./test_nested_moe_router_backward
gcc -std=c11 -O2 -Wall -Wextra -I include -o test_nest tools/archived/probes/test_nest.c src/wubu_nest.c -lm && ./test_nest
```

### Lean 4 (`WuBuMath/lean`, Lean v4.29.1 / Mathlib v4.29.1)
```bash
lake build WubuProofs
lake env lean WuBuNestingGift.lean
```
