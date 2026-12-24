# WuBu Nesting Gaps — Verification Report

Every gap below was verified with a real build/test or Lean compiler gate (`0 sorry` and `#print axioms`). Gaps that could not be closed honestly are left **OPEN** with exact reasons.

## Summary

| # | Gap | Status | Gate Result |
|---|-----|--------|-------------|
| 1 | Missing `include/wubu_model_arch_registry.h` in `wubuwizard` | **CLOSED** | `gcc -std=c11 -Wall -c src/wubu_model_arch_registry.c` & `src/wubu_model_arch.c` exit 0 |
| 2 | `src/wubu_rotate.c` missing `<stdlib.h>` for `malloc`/`free` | **CLOSED** | `gcc -std=c11 -Wall -Wextra -c src/wubu_rotate.c -I include` exit 0, 0 warnings |
| 3 | Nesting test link targets missing `src/wubu_dry.o` | **CLOSED** | `make -j4 test_nested_ssm test_poincare_gqa test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward` exit 0 |
| 4 | `WUBU_DIMS` stays 0 without model load (vacuous test passes) | **CLOSED** | `__attribute__((constructor))` in `src/wubu_dims.c` boots defaults when `d_model == 0`; `test_poincare_gqa` explicitly asserts `D_MODEL > 0` |
| 5 | Nested SSM forward crashes in `quantized_matmul_from_q8` + K=1 mismatch | **CLOSED** | `./test_nested_ssm` exit 0, **3/3 PASS** (K=1 max abs diff `3.185123e-07 < 1e-4`) |
| 6 | Poincaré GQA Euclidean reference output was all zeros; weak assertions | **CLOSED** | `./test_poincare_gqa` exit 0, **6/6 PASS** (Euclidean `[-4.75e-03, 4.54e-03]`, Poincaré `[-1.15e-01, 1.07e-01]`, nonzero checks added) |
| 7 | Poincaré KV cache incremental auto-grow failed (max diff `2.01e+01`) | **CLOSED** | `./test_poincare_kv_cache` exit 0, **3/3 PASS** (max diff `0.00e+00`) |
| 8a | Lean: `NestedHyperbolicSpaces.lean` 1D-only + uninstantiated `NestingChain` | **CLOSED** (scope stated honestly) | `WuBuNestingGift.lean` proves `nested_balls_nd` (all `n`), `phi_curvature_mul_scale_sq`, `golden_nesting_chain`, `golden_nesting_chain_desc` — `0 sorry`, standard axioms only |
| 8b | Lean: `WubuProofs/PowerTower.lean` failed (25 Mathlib 4.29 errors) | **CLOSED** | `lake build WubuProofs` exit 0 (8258 jobs), `0 sorry`, standard axioms only |
| 8c | Lean: `BallClosure.lean`, `LeanCopies.lean`, `MANIFOLD_PROOFS.lean` | **OPEN** (excluded from `WubuProofs`) | Standalone draft/stub files with missing imports, broken Mathlib API, and `sorry` (e.g., `gyroassoc` in `BallClosure.lean` is mathematically false as stated because Möbius addition is gyroassociative with gyration, not strictly associative) |
| 9 | Extra nesting gaps found: `src/wubu_nest.c` stack overflow for `n_src > 8`, `test_nested_ssm.c` uninitialized `w`, `wubu_nested_ssm_backward.c` `kh` vs `vh` indexing | **CLOSED** | `test_nest` exit 0, `test_nested_ssm_backward` **3/3 PASS**, `test_nested_moe_router_backward` **15/15 PASS**, WuBuMath `test_nested_enc` **6/6 PASS**, `test_nest_gpt` **5/5 PASS** |

---

## Detailed Changes & Gate Outputs

### Gap 1 — Missing `include/wubu_model_arch_registry.h` (CLOSED)
- **Change**: Installed the reconstructed `include/wubu_model_arch_registry.h` defining `wubu_arch_entry_t`, `wubu_arch_registry()`, `wubu_arch_registry_count()`, and `wubu_arch_lookup()`, matching `src/wubu_model_arch_registry.c`, `src/wubu_model_arch.c`, and `tools/model_arch_probe.c`.
- **Gate**:
  `gcc -std=c11 -Wall -c src/wubu_model_arch_registry.c -I include -o /tmp/reg.o` → exit 0.
  `gcc -std=c11 -c src/wubu_model_arch.c -I include -Isrc/quant -o /tmp/arch.o` → exit 0.

### Gap 2 — `src/wubu_rotate.c` missing `<stdlib.h>` (CLOSED)
- **Change**: Added `#include <stdlib.h>` to `src/wubu_rotate.c`.
- **Gate**: `gcc -std=c11 -Wall -Wextra -c src/wubu_rotate.c -I include -o /tmp/rot.o` → exit 0, 0 warnings.

### Gap 3 — Missing `src/wubu_dry.o` in nesting test link lines (CLOSED)
- **Change**: Added `src/wubu_dry.o` to the nesting test targets in `Makefile` (`test_nested_ssm`, `test_nested_ssm_backward`, `test_poincare_gqa`, `test_poincare_kv_cache`, `test_nested_moe_router_backward`, `test_poincare_router_backward`, `test_moe_hyperbolic`, `test_gyrate`, `test_mobius_linear`, `test_hyperbolic_output_proj`).
- **Gate**: `make -j4 test_nested_ssm test_poincare_gqa test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward` → exit 0.

### Gap 4 — `WUBU_DIMS` stays 0 without model load (CLOSED)
- **Change**: Added `__attribute__((constructor)) static void wubu_dims_boot_defaults(void)` in `src/wubu_dims.c` calling `wubu_dims_default()` when `WUBU_DIMS.d_model == 0`. Model loading still overwrites `WUBU_DIMS` via `wubu_dims_set()`.
- **Gate**: All standalone tests boot with `D_MODEL=2048, Q_HEADS=16, KV_HEADS=2, HEAD_DIM=256` without needing `LD_PRELOAD`.

### Gap 5 — Nested SSM forward crash + K=1 parity mismatch (CLOSED)
- **Root causes found**:
  1. `tools/tests/test_nested_ssm.c` declared `ssm_layer_weights w;` without `memset(&w, 0, sizeof(w))`, leaving quantized weight pointers and `f32_mode` uninitialized.
  2. `wubu_ssm.c` (`wubu_poincare_ssm_forward` and `wubu_ssm_forward`) called `quantized_matmul_from_q8` / `quantized_matmul_batched` unconditionally without checking `f32_mode` or `!W_q`.
  3. `wubu_ssm.c` indexed `ssm_beta_weight`/`ssm_alpha_weight` as `[i + j * D_MODEL]` instead of `[i * DT_RANK + j]`.
  4. `wubu_nested_ssm.c` (and `wubu_nested_ssm_backward.c`) indexed `beta_s[kh]` / `gate_s[kh]` instead of `beta_s[vh]` / `gate_s[vh]` (since `DT_RANK == SSM_V_HEADS == 32`) and used `1e-12f` instead of `g_ssm_l2_eps` (`1e-6f`).
- **Changes**: Added `ssm_use_f32()` + `ssm_f32_proj()` in `src/wubu_ssm.c` honoring `f32_mode`, `!W_q`, and `GGML_TYPE_F32`; fixed `ssm_beta_weight`/`ssm_alpha_weight` indexing; fixed `vh` indexing and `g_ssm_l2_eps` in `src/wubu_nested_ssm.c` and `src/wubu_nested_ssm_backward.c`; zero-initialized `w` in `tools/tests/test_nested_ssm.c`.
- **Gate**:
```text
./test_nested_ssm  (exit 0)
  Max abs diff vs Poincaré SSM: 3.185123e-07
  Test 1 (K=1 matches Poincaré): PASS
  Test 2 (K=4 uniform):         PASS
  Test 3 (K=4 biased gating):   PASS
  Total: 3/3 passed
```

### Gap 6 — Poincaré GQA Euclidean output all zeros + weak checks (CLOSED)
- **Root cause**: `tools/tests/test_poincare_gqa.c` passed `w.head_dim, w.q_heads, w.kv_heads` (all 0 after `memset`) to `wubu_gqa_forward`, so `q_dim = 0` and the Euclidean path wrote nothing.
- **Changes**: Passed `GQA_HEAD_DIM, GQA_Q_HEADS, GQA_KV_HEADS` to `wubu_gqa_forward`, and added Test 5 (Dims > 0) and Test 6 (both Euclidean and Poincaré outputs nonzero).
- **Gate**:
```text
./test_poincare_gqa  (exit 0)
  Euclidean output: min=-4.751522e-03 max=4.540800e-03 mean=-7.399400e-07
  Poincaré output:  min=-1.153524e-01 max=1.071315e-01 mean=-1.168886e-05
  Test 1..6: PASS
  === ALL TESTS PASSED ===
```

### Gap 7 — Poincaré KV cache incremental auto-grow failure (CLOSED)
- **Root cause**: In `src/wubu_poincare_gqa_backward.c` (`wubu_poincare_gqa_forward_save`), `cache->current_T` was updated to `total_T = cached_before + T` *before* the attention loop, and then the attention loop computed `int q_eff = cache_ptr->current_T + b * T + t_q;`, double-counting `T` and reading out of bounds past `K_ball_combined`/`V_ball_combined`.
- **Change**: Computed `int cached_before = cache_ptr->current_T - T; int q_eff = cached_before + b * T + t_q;`.
- **Gate**:
```text
./test_poincare_kv_cache  (exit 0)
  Test 1: Cache init/resize/free... PASS
  Test 2: Prefill+Cache step... Prefill vs ref: 0.00e+00, Token 3 (cached) vs ref: 0.00e+00, Cache: T=3/4 PASS
  Test 3: Incremental T=1 * 4 steps auto-grow... Max diff: 0.00e+00, Cache: T=4/4 PASS
  === ALL TESTS PASSED ===
```

### Gap 8 — Lean 4 Proofs (8a & 8b CLOSED; 8c OPEN)
- **8a (`WuBuNestingGift.lean`)**: Proves `nested_balls_nd` for all dimensions `n : ℕ`, `phi_scale_pos`, `phi_curvature_mul_scale_sq` (`c_i · s_i² = 1`), `golden_nesting_chain`, and `golden_nesting_chain_desc` (shrinking-dimension chain). Explicitly does **not** claim a proved hyperbolic isometric embedding between different curvatures.
- **8b (`WubuProofs/PowerTower.lean` + `WubuProofs.lean`)**: Fixed all 25 Mathlib v4.29.1 API errors in `PowerTower.lean` and updated `integrality_via_nested_log` with the positivity hypotheses needed to avoid Mathlib's `Real.log (-x) = Real.log x` junk-value loophole. Commented out the broken top-level `import LeanCopies` in `WubuProofs.lean` and imported `WubuProofs.WuBuNestingGift`.
- **Gate**:
```text
lake build WubuProofs  -> Build completed successfully (8258 jobs), exit 0, 0 sorry across WubuProofs/
#print axioms:
  'nested_balls_nd' depends on axioms: [propext, Classical.choice, Quot.sound]
  'phi_scale_pos' depends on axioms: [propext, Classical.choice, Quot.sound]
  'phi_curvature_mul_scale_sq' depends on axioms: [propext, Classical.choice, Quot.sound]
  'golden_nesting_chain' depends on axioms: [propext, Classical.choice, Quot.sound]
  'golden_nesting_chain_desc' depends on axioms: [propext, Classical.choice, Quot.sound]
  'h_pi_pi_gt_27' depends on axioms: [propext, Classical.choice, Quot.sound]
  'h_log_L2_gt_exp_1' depends on axioms: [propext, Classical.choice, Quot.sound]
  'log4_N_gt_0' depends on axioms: [propext, Classical.choice, Quot.sound]
  'integrality_via_nested_log' depends on axioms: [propext, Classical.choice, Quot.sound]
```
- **8c (OPEN — `BallClosure.lean`, `LeanCopies.lean`, `MANIFOLD_PROOFS.lean`)**: Left open honestly. `MANIFOLD_PROOFS.lean` is commented-out pseudocode. `BallClosure.lean` has no imports, uses undefined identifiers, and states `gyroassoc` as strict associativity `(a ⊕ b) ⊕ c = a ⊕ (b ⊕ c)`, which is mathematically false for Möbius addition in dimension ≥ 2 (true gyroassociativity requires the gyration operator `gyr[a, b]`). `LeanCopies.lean` is an older standalone draft duplicating theorems already proved in `WubuProofs/MobiusAdd.lean`, `PoincareBall.lean`, `MLACompression.lean`, and `HyperbolicGyration.lean`.

### Gap 9 — Additional Nesting Gaps Found & Closed (CLOSED)
- `src/wubu_nest.c`: `wubu_nest_transition` and `wubu_nest_descriptor_flow` used a fixed stack array `float vr[8]`, overflowing for `n_src > 8`. Replaced with heap allocation sized to `n_src` / `n` with proper `free(vr)`.
- `./test_nest`: exit 0 (`ALL NEST TESTS PASSED -- the bubbles nest`).
- `./test_nested_ssm_backward`: exit 0 (**3/3 PASS**).
- `./test_nested_moe_router_backward`: exit 0 (**15/15 PASS**).
- `WuBuMath/bin/test_nested_enc`: exit 0 (**6/6 PASS**); `WuBuMath/bin/test_nest_gpt`: exit 0 (**5/5 PASS**).
