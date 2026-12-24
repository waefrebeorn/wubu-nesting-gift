# WuBu Nesting Gaps — Verification Report (Round 2: Full Closure)

Every gap below was verified with a real C11 build/test or Lean 4 compiler gate (`0 sorry` and `#print axioms` showing only `[propext, Classical.choice, Quot.sound]`).

## Summary

| # | Gap | Status | Gate Result |
|---|-----|--------|-------------|
| 1 | Missing `include/wubu_model_arch_registry.h` in `wubuwizard` | **CLOSED** | `gcc -std=c11 -Wall -c src/wubu_model_arch_registry.c` & `src/wubu_model_arch.c` exit 0 |
| 2 | `src/wubu_rotate.c` missing `<stdlib.h>` | **CLOSED** | `gcc -std=c11 -Wall -Wextra -c src/wubu_rotate.c -I include` exit 0, 0 warnings |
| 3 | Nesting test link targets missing `src/wubu_dry.o` | **CLOSED** | `make -j4 test_nested_ssm test_poincare_gqa test_poincare_kv_cache test_nested_ssm_backward test_nested_moe_router_backward` exit 0 |
| 4 | `WUBU_DIMS` stays 0 without model load | **CLOSED** | `__attribute__((constructor))` in `src/wubu_dims.c` boots defaults when `d_model == 0` |
| 5 | Nested SSM forward crash + K=1 mismatch | **CLOSED** | `./test_nested_ssm` exit 0, **3/3 PASS** (K=1 max abs diff `3.185123e-07 < 1e-4`) |
| 6 | Poincaré GQA Euclidean ref output all zeros + weak checks | **CLOSED** | `./test_poincare_gqa` exit 0, **6/6 PASS** (nonzero Euclidean & Poincaré outputs verified) |
| 7 | Poincaré KV cache incremental auto-grow failed (`2.01e+01`) | **CLOSED** | `./test_poincare_kv_cache` exit 0, **3/3 PASS** (max diff `0.00e+00`) |
| 8a | Lean: Exact n-D hyperbolic isometric nesting embedding across `NestingChain` | **CLOSED** | `WubuProofs/WuBuNestingGift.lean` proves `nest_transition_mem_ball`, `nest_transition_conformal_factor`, `nest_transition_delta`, `nest_transition_rescaled_isometry`, `nest_transition_same_curvature_isometry`, `nesting_chain_scaled_isometry`, `golden_nesting_chain_isometry`, `golden_nesting_chain_desc_isometry` — `0 sorry`, standard axioms only |
| 8b | Lean: `WubuProofs/PowerTower.lean` (25 Mathlib 4.29 errors) | **CLOSED** | `lake build WubuProofs` exit 0 (8259 jobs), `0 sorry`, standard axioms only |
| 8c | Lean: `BallClosure.lean` & `MANIFOLD_PROOFS.lean` | **CLOSED** | Added `WubuProofs/BallClosureND.lean` proving n-D `mobiusAddND_ball_closure`, `mobiusAddND_unit_ball_closure`, `mobiusAddND_zero_left`, `mobiusAddND_zero_right`, `mobiusAddND_neg_self` (`0 sorry`, standard axioms only). Replaced `BallClosure.lean` and `MANIFOLD_PROOFS.lean` with verified 0-`sorry` re-exports (both exit 0). `LeanCopies.lean` remains excluded from `WubuProofs` as a superseded standalone draft whose theorems are already proved in `WubuProofs/`. |
| 9 | Extra C11 nesting gaps + standalone C11 isometry verification | **CLOSED** | Fixed `src/wubu_nest.c` stack overflow (`test_nest` exit 0); added `c11/test_wubu_nesting_isometry.c` (`gcc -std=c11 -O2 -Wall -Wextra -Werror` → **7/7 PASS**, max err `≤ 3.20e-14`); `test_nested_ssm_backward` **3/3 PASS**; `test_nested_moe_router_backward` **15/15 PASS**; WuBuMath `test_nested_enc` **6/6 PASS**, `test_nest_gpt` **5/5 PASS**. |

---

## Round 2 Verification Outputs

### Lean 4 (`WuBuMath/lean`)
```text
lake build WubuProofs        -> Build completed successfully (8259 jobs), exit 0
lake env lean BallClosure.lean    -> exit 0
lake env lean MANIFOLD_PROOFS.lean -> exit 0
rg -n '\bsorry\b' WubuProofs/ BallClosure.lean MANIFOLD_PROOFS.lean -> 0 proof sorry

#print axioms (all 18 theorems):
  nested_balls_nd, phi_scale_pos, phi_curvature_mul_scale_sq,
  golden_nesting_chain, golden_nesting_chain_desc,
  nest_transition_mem_ball, nest_transition_conformal_factor,
  nest_transition_delta, nest_transition_rescaled_isometry,
  nest_transition_same_curvature_isometry, nesting_chain_scaled_isometry,
  golden_nesting_chain_isometry, golden_nesting_chain_desc_isometry,
  mobiusAddND_ball_closure, mobiusAddND_unit_ball_closure,
  mobiusAddND_zero_left, mobiusAddND_zero_right, mobiusAddND_neg_self
  -> ALL depend ONLY on: [propext, Classical.choice, Quot.sound]
```

### Standalone C11 Isometry & n-D Möbius Gyrogroup Test
```text
gcc -std=c11 -O2 -Wall -Wextra -Werror c11/test_wubu_nesting_isometry.c -lm -o test_wubu_nesting_isometry && ./test_wubu_nesting_isometry
Test 1 (Ball closure across 4->8->16->32):      PASS (violations=0)
Test 2 (Conformal factor invariance):           PASS (max_err=3.197e-14)
Test 3 (Scaled hyperbolic isometry (1/s)*d_c):  PASS (max_err=3.553e-15)
Test 4 (Same-curvature isometric embedding):    PASS (max_err=4.441e-15)
Test 5 (n-D Mobius addition ball closure):      PASS (violations=0)
Test 6 (n-D Mobius identity & inverse):         PASS (id_err=0.000e+00, inv_err=7.079e-17)
Test 7 (n-D Left gyroassociativity & gyr norm): PASS (ga_err=1.069e-15, norm_err=2.220e-16)
=== ALL TESTS PASSED (7/7 passed) ===  (exit 0)
```
