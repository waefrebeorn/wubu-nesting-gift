# WuBu Nesting Gap Ledger

All gates were run locally on Linux (`gcc`, C11, Lean 4 `v4.29.1` with `WuBuMath/lean`).

## Closed Gaps

### 1. Missing `include/wubu_model_arch_registry.h`
- **Problem:** `wubuwizard` failed to compile because `include/wubu_model_arch_registry.h` was absent from the repository.
- **Fix:** Reconstructed `include/wubu_model_arch_registry.h` from the registry table initializers and `tools/model_arch_probe.c`.
- **Gate:** `make test_poincare_gqa test_nested_ssm test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward` compiles cleanly.

### 2. Missing `<stdlib.h>` in `src/wubu_rotate.c`
- **Problem:** `src/wubu_rotate.c` called `malloc`/`free` without `#include <stdlib.h>`.
- **Fix:** Added `#include <stdlib.h>`.
- **Gate:** `src/wubu_rotate.o` compiles without implicit declaration errors.

### 3. Missing `src/wubu_dry.o` in nesting test link targets
- **Problem:** Nesting test targets in `Makefile` failed to link with undefined references to `wubu_dry_params_valid` and `wubu_dry_apply`.
- **Fix:** Added `src/wubu_dry.o` to the nesting test link recipes in `Makefile`.
- **Gate:** All nesting test binaries link cleanly.

### 4. Uninitialized `WUBU_DIMS` (`D_MODEL = 0`) in standalone tests
- **Problem:** Standalone tests that never loaded a GGUF model ran with `WUBU_DIMS.d_model == 0`, causing vacuous passes or division-by-zero failures.
- **Fix:** Added a `__attribute__((constructor))` initializer in `src/wubu_dims.c` that calls `wubu_dims_default()` if `WUBU_DIMS.d_model == 0` (model loading still overrides via `wubu_dims_set()`).
- **Gate:** All tests run with `D_MODEL=2048` and full default geometry.

### 5. Nested SSM forward crash and K=1 parity mismatch
- **Problem:** `test_nested_ssm` crashed with `SIGSEGV` in `quantized_matmul_from_q8` because the batched path read quantized pointers while the test supplied F32 weights. After adding F32 projection support, K=1 differed from single Poincaré SSM by `2.26e-03` due to `1e-12f` vs `g_ssm_l2_eps` and indexing `beta_s[kh]`/`gate_s[kh]` instead of `vh`.
- **Fix:** Added `ssm_use_f32` / `ssm_f32_proj` fallback and fixed `[i * DT_RANK + j]` indexing in `src/wubu_ssm.c`; updated `src/wubu_nested_ssm.c` to use `g_ssm_l2_eps` and per-value-head `beta_s[vh]`/`gate_s[vh]`.
- **Gate (`./test_nested_ssm`):**
  - Test 1 (K=1 vs single Poincaré SSM): `Max abs diff: 3.185123e-07` — **PASS** (`< 1e-4`)
  - Test 2 (K=4 uniform): **PASS** (`NaN=0, Inf=0`)
  - Test 3 (K=4 biased gating): **PASS** (`NaN=0, Inf=0`)
  - Test 4 (R=0.5, 1.0, 2.0, 5.0): **PASS**
  - Summary: **3/3 passed**.

### 6. Poincaré GQA vacuous pass with all-zero Euclidean reference
- **Problem:** `tools/tests/test_poincare_gqa.c` passed `w.head_dim, w.q_heads, w.kv_heads` (all zero) to `wubu_gqa_forward`, producing an all-zero Euclidean reference, and only checked NaN/Inf/range.
- **Fix:** Passed `GQA_HEAD_DIM, GQA_Q_HEADS, GQA_KV_HEADS` and added explicit `Test 5 (Dims)` and `Test 6 (Nonzero)` assertions requiring both Euclidean and Poincaré outputs to be nonzero.
- **Gate (`./test_poincare_gqa`):**
  - `Test 5 (Dims): PASS — D_MODEL=2048 q_dim=4096 kv_dim=512`
  - `Test 6 (Nonzero): PASS — Euclidean nonzero=1, Poincare nonzero=1`
  - **ALL TESTS PASSED**.

### 7. Poincaré KV cache incremental auto-grow mismatch (`20.1` max diff)
- **Problem:** `src/wubu_poincare_gqa_backward.c` computed `q_eff = cache_ptr->current_T + b * T + t_q` after `current_T` had already been advanced by `T`, double-counting the appended tokens and reading past the combined buffer.
- **Fix:** Computed `int cached_before = cache_ptr->current_T - T; int q_eff = cached_before + b * T + t_q;`.
- **Gate (`./test_poincare_kv_cache`):**
  - Test 1 (init/resize/free): **PASS**
  - Test 2 (Prefill+Cache): `Prefill vs ref: 0.00e+00`, `Token 3 (cached) vs ref: 0.00e+00` — **PASS**
  - Test 3 (Incremental T=1 * 4 auto-grow): `Max diff: 0.00e+00` — **PASS**
  - **ALL TESTS PASSED**.

### 8. Lean 4 n-dimensional ball nesting and concrete golden-ratio `NestingChain`
- **Problem:** `WuBuMath/lean/WubuProofs/NestedHyperbolicSpaces.lean` proved `nested_balls` only in 1D and defined `NestingChain` without instantiating it.
- **Fix:** Added `lean/WuBuNestingGift.lean` proving `nested_balls_nd` for all `n : ℕ`, `phi_scale_pos`, `phi_curvature_mul_scale_sq` (`φ^(i-2) · (φ^(-(i-2)/2))² = 1`), `golden_nesting_chain`, and `golden_nesting_chain_desc`.
- **Gate (`lake env lean lean/WuBuNestingGift.lean`):** Exit 0, 0 `sorry`, `#print axioms` reports only `[propext, Classical.choice, Quot.sound]`.

## Open Gaps (Honestly Documented)

1. **Full Riemannian isometric embedding proof in Lean 4:** `WuBuNestingGift.lean` proves n-dimensional ball inclusion and constructs concrete `NestingChain` instances preserving `c_i · s_i² = 1`, but does not prove an isometric embedding of one hyperbolic metric ball into another.
2. **Legacy broken Lean files in `WuBuMath/lean`:** `PowerTower.lean` (27 errors), `BallClosure.lean` (26 errors, `sorry`), `LeanCopies.lean` (22 errors, `sorry`), and commented-out `MANIFOLD_PROOFS.lean` remain unfixed upstream.
3. **Additional passing tests verified in this build:** `test_nested_ssm_backward` (3/3 PASS) and `test_nested_moe_router_backward` (15/15 PASS).
