# WuBu Nesting Gift (C11 + Lean 4)

A self-contained, verified C11 and Lean 4 package closing the build, test, and formal-proof gaps found while auditing `~ WuBu ~` hyperbolic nesting (`wubuwizard` and `WuBuMath`).

## What WuBu Nesting Is

In `~ WuBu ~`, nesting is a geometric construction: Poincaré balls nested as concentric shells with per-level dimension, curvature, and scale, tangent-space transitions between shells, and golden-ratio Möbius scaling (`c_i = φ^(i-2)`, `s_i = φ^(-(i-2)/2)` so `c_i · s_i² = 1` across levels).

Individual mathematical components (Poincaré ball models, Möbius gyrovector spaces, hyperbolic neural layers, nested hyperbolic subspaces) have prior literature; this package documents and verifies the concrete C11 implementation and Lean 4 statements as they exist in `wubuwizard` and `WuBuMath`, without overclaiming beyond what the code and proofs establish.

## Contents

- `include/wubu_model_arch_registry.h` — clean C11 reconstruction of the missing architecture registry header required to build `wubuwizard`.
- `patches/wubuwizard-nesting-gaps.patch` — unified patch fixing the `wubuwizard` C11 build, runtime default dimensions, batched F32 SSM projections, nested SSM per-head gating and L2 epsilon, Poincaré GQA Euclidean reference head dimensions and nonzero assertions, and Poincaré KV-cache incremental `current_T` indexing.
- `lean/WuBuNestingGift.lean` — Lean 4 module (0 `sorry`, standard axioms only: `propext`, `Classical.choice`, `Quot.sound`) proving n-dimensional Euclidean ball inclusion (`nested_balls_nd`) and constructing concrete constant-dimension and descending-dimension golden-ratio `NestingChain` instances (`golden_nesting_chain`, `golden_nesting_chain_desc`).
- `GAPS.md` — full gap-by-gap ledger with exact commands and verified gate outputs, including what remains open.

## Applying the C11 Patch

```bash
cd wubuwizard
cp /path/to/wubu-nesting-gift/include/wubu_model_arch_registry.h include/
patch -p1 < /path/to/wubu-nesting-gift/patches/wubuwizard-nesting-gaps.patch
make test_poincare_gqa test_nested_ssm test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward
./test_poincare_gqa
./test_nested_ssm
./test_poincare_kv_cache
./test_nested_ssm_backward
./test_nested_moe_router_backward
```

## Checking the Lean 4 Proofs

```bash
cd WuBuMath/lean
lake env lean /path/to/wubu-nesting-gift/lean/WuBuNestingGift.lean
```
