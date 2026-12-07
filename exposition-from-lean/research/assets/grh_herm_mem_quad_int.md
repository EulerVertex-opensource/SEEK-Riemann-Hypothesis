---
type: lemma
title: "Integrality of the Hermitian pairing on the lattice defined by the finite idele"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_gen_ne_zero, grh_rel_different_spec, grh_is_primitive_root_zeta_int, grh_v_alpha_mul_rel_different_gen]
uses_definitions: [grh_parameters_e, grh_parameters_k, grh_weil_data, grh_parameters_2, grh_parameters_alpha, grh_zeta_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.herm_mem_quadInt"
  module: "New.Curve.TightFrameExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/TightFrameExists.lean"
  lines: "15-23"
  statement_hash: "e8df309c8f48"
  proof_hash: "e62e7e0f18e0"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Fix $`s\in\mathbb N`$. Put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, and $`E=E(P,s)=K(\zeta)`$, where $`\zeta`$ is the chosen primitive $`N_1`$-th root of unity. Here $`\lfloor\log_3 s\rfloor`$ is the natural-number logarithm to base $`3`$, with value $`0`$ at $`s=0`$.

Write $`j_f\colon E\to\mathbb A_{E,f}`$ for the diagonal map into the finite adeles and $`\widehat{\mathcal O}_E=\prod_{w\text{ finite}}\mathcal O_{E_w}`$ for the subring of adeles integral at every finite place. Let $`\Delta=\Phi_{N_1}'(\zeta)`$, where $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial. The [finite idele](../definitions/grh_parameters_alpha.md) $`\alpha=\alpha(P,s)`$ has component $`\Delta^{-1}`$ at the finite places dividing the image of $`(1+i\sqrt d)/2`$ in $`\mathcal O_E`$, and component $`1`$ elsewhere. For each infinite place $`\tau`$ of $`E`$, let $`\Phi_\tau\colon E\to\mathbb C`$ be the chosen embedding over $`K`$ inducing $`\tau`$.

For every $`y\in E`$ and every $`x\in E`$, if $`\alpha^{-1}j_f(x)\in\widehat{\mathcal O}_E`$ and $`\alpha^{-1}j_f(y)\in\widehat{\mathcal O}_E`$, then

```math
\sum_{\tau\text{ infinite}}\Phi_\tau(x)\,\overline{\Phi_\tau(y)}\in\mathcal O_{K_d},
```

where $`\mathcal O_{K_d}`$ is the image of the ring of integers of $`K_d=K`$ under the inclusion into $`\mathbb C`$.

## Proof

Write $`z^*`$ for CM conjugation on $`E`$ and for the induced involution on its finite adeles. Set $`a=\alpha^{-1}j_f(x)`$ and $`b=\alpha^{-1}j_f(y)`$, which are the two finite adelic images $`c_f(x)`$ and $`c_f(y)`$ in the hypotheses. Since complex conjugation preserves everywhere-integral finite adeles, $`b^*`$ belongs to $`\widehat{\mathcal O}_E`$, so $`ab^*`$ belongs to that subring. By [the unit property](grh_v_alpha_mul_rel_different_gen.md) of $`\alpha\alpha^*\Delta`$ at every finite place, the adele $`u=\alpha\alpha^*j_f(\Delta)`$ has multiplicative valuation $`1`$ at every finite place. Thus $`u\in\widehat{\mathcal O}_E`$ by the valuative description of everywhere-integral finite adeles. The diagonal map commutes with conjugation. Since the involution sends the inverse of a unit to the inverse of its image, cancellation in the commutative adele ring gives

```math
uab^*=\alpha\alpha^*j_f(\Delta)\,\alpha^{-1}j_f(x)(\alpha^*)^{-1}j_f(y^*)=j_f(\Delta xy^*).
```

The left side lies in $`\widehat{\mathcal O}_E`$. Hence the characterization of integral diagonal finite adeles gives $`\Delta xy^*\in\mathcal O_E`$.

Applying [the generation of the relative different by the cyclotomic derivative](grh_rel_different_spec.md) to the [primitive root of unity](../definitions/grh_zeta_int.md) $`\zeta\in\mathcal O_E`$ shows that the relative different $`\mathfrak D_{E/K}`$ is $`\Delta\mathcal O_E`$. The generator is nonzero by [the nonvanishing of the relative different generator](grh_rel_different_gen_ne_zero.md), so $`xy^*\in\Delta^{-1}\mathcal O_E=\mathfrak D_{E/K}^{-1}`$. The inverse different is the trace dual of $`\mathcal O_E`$ over $`\mathcal O_K`$. In particular, pairing $`xy^*`$ with $`1\in\mathcal O_E`$ gives $`\mathrm{Tr}_{E/K}(xy^*)\in\mathcal O_K`$.

By the expression of the relative trace as a sum over infinite places, the image in $`\mathbb C`$ of this trace is $`\sum_\tau\Phi_\tau(xy^*)`$. Since each $`\Phi_\tau`$ is multiplicative and complex embeddings preserve CM conjugation, so that $`\Phi_\tau(y^*)=\overline{\Phi_\tau(y)}`$, the trace image is the asserted sum. Its membership in $`\mathcal O_{K_d}`$ follows from the definition of that subring.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/TightFrameExists.lean#L15-L23)

```lean
lemma Parameters.herm_mem_quadInt {y} x (h : finiteImage id x ∈ Ô (P.E s)) (k :
  finiteImage id y ∈ Ô _) : ∑ τ, Φ τ x * conj (Φ τ y) ∈ quadInt P.d :=
  .imp (by simp_all [coe_trace_eq_sum, Algebra.smul_def]) ((differentialIdeal_le_iff
  (K := P.K) (by simpa using mod_cast P.relDifferentGen_ne_zero s)).1
  (relDifferent_spec isPrimitiveRoot_zetaInt).2.1.ge ⟨x * star y, by
  simpa [Submodule.mem_span_singleton, -map_inv₀] using ⟨⟨_, algebraMap_mem_Ô.1 (by
  convert mul_mem (mem_Ô.2 (v_alpha_mul_relDifferentGen · |>.le))
    (mul_mem h (star_mem_Ô k)); simp [finiteImage, WeilData.α]
  grind [Units.mul_inv, star_mul, star_one])⟩, div_eq_of_eq_mul (by simp) rfl⟩, rfl⟩)
```
