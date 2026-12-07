---
type: lemma
title: "Integration in Bruhat coordinates for complex matrices"
status: draft
source:
  kind: note
depends_on: [lib_jacobian_ldu_complex]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "lintegral_bruhat_coords"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "116-138"
  statement_hash: "1064d8d559d6"
  proof_hash: "d9d80d24090a"
---

## Statement

Let $`n\in\mathbb N`$, let $`F_n=\{0,\ldots,n-1\}`$, and let $`\mathfrak n_n=\mathbb C^{\{(a,b)\in F_n^2:a< b\}}`$ be the space of families of strictly upper-triangular entries. For $`x\in\mathfrak n_n`$, let $`I+x`$ be the unitriangular matrix with entries $`x_{ab}`$ above the diagonal, $`1`$ on the diagonal, and $`0`$ below it. Write $`A^*`$ for conjugate transpose. For every Borel-measurable function $`f\colon\mathbb C^{F_n\times F_n}\to[0,\infty]`$,

```math
\int_{\mathbb C^{F_n}}
\left(\prod_{a\in F_n}|c_a|^{4(n-1-a)}\right)
\left(\int_{\mathfrak n_n\times\mathfrak n_n} f\bigl((I+x)^*\mathrm{diag}(c)(I+y)\bigr)\,d(x,y)\right)\,dc
=\int_{\mathbb C^{F_n\times F_n}} f(Z)\,dZ.
```

All measures are products of planar Lebesgue measure on the indicated complex coordinates, and matrices are identified with their arrays of rows. The integrals are extended nonnegative integrals. Empty products are $`1`$, a coordinate space with no coordinates has unit mass, and the extended nonnegative arithmetic uses $`0^0=1`$ and $`0\cdot\infty=0`$. The diagonal coordinates range over all of $`\mathbb C^{F_n}`$, including tuples with zero entries.

## Proof

For $`n=0`$ all coordinate spaces are points of unit mass, every product is empty, and both sides equal $`f`$ at the empty matrix. Let $`n\ge1`$. Use [the Jacobian of the LDU decomposition](../library/mathai_jacobians_matrix_transformations/assets/lib_jacobian_ldu_complex.md) in its integral form, with $`L=(I+x)^*`$, $`D=\mathrm{diag}(c)`$ and $`U=I+y`$, and match the normalizations as follows.

The map $`x\mapsto(I+x)^*`$ identifies $`\mathfrak n_n`$ with the lower unitriangular matrices, the entry of $`(I+x)^*`$ in position $`(b,a)`$ being $`\overline{x_{ab}}`$; coordinatewise complex conjugation preserves planar Lebesgue measure, so $`dL`$ corresponds to $`dx`$, and $`dU`$ corresponds to $`dy`$. The cited indices run from $`1`$ to $`n`$, so the diagonal index $`i`$ corresponds to $`a=i-1\in F_n`$, and the cited weight $`|d_i|^{4(n-i)}`$ is $`|c_a|^{4(n-1-a)}`$. The cited formula integrates over invertible diagonal matrices; the set of $`c\in\mathbb C^{F_n}`$ with some $`c_a=0`$ is Lebesgue-null, so the integral may be taken over all of $`\mathbb C^{F_n}`$. Finally, all integrands are nonnegative and measurable, so by Tonelli's theorem the integral over $`(L,D,U)`$ may be computed as the iterated integral over $`c`$ and then over $`(x,y)`$, with the weight depending on $`c`$ only. This gives the displayed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L116-L138)

```lean
/-- Integration in Bruhat coordinates Z = x⁻ diag(c) x⁺, x^± unitriangular: for measurable f ≥ 0
on n×n complex matrices, ∫ f dZ = ∫ ∏_a |c_a|^{4(n−1−a)} ∫ f(x⁻ diag(c) x⁺) dx⁻dx⁺ dc, with
a numbered from 0. -/
lemma lintegral_bruhat_coords {n f} (hf : Measurable f) : ∫⁻ c : Fin n → ℂ,
  (∏ a : Fin n, ‖c a‖ₑ ^ (4 * a.rev.1))
  * ∫⁻ q : _ × _, f ((unitriMatrix q.1)ᴴ * diagonal c * unitriMatrix q.2).row = ∫⁻ Z, f Z := by
  have A := volume_measurePreserving_arrowProdEquivProdArrow ℂ ℂ
  induction' n with n ih <;> simp (disch := with_unfolding_all fun_prop [row]) only [volume,
    lintegral_map, lintegral_prod, ← (measurePreserving_piFinSuccAbove _ 0).symm.2,
    ← pi_map_pi, ← (measurePreserving_arrowProdEquivProdArrow ..).symm.2]
  simp [empty_eq]
  apply lintegral_congr_ae ((ae_ne _ 0).mono fun c _ ↦ .symm ?_)
  erw [lintegral_eq_det_mul (c • 1), lintegral_lintegral_swap, lintegral_eq_det_mul
    (c • 1), lintegral_lintegral, ← funext fun u ↦ lintegral_add_left_eq_self _
    (u.1 · • c • u.2), lintegral_lintegral_swap, ← ih]
  simp [consEquiv, prod_univ_succ, ← lintegral_const_mul']
  ring_nf; congr!
  erw [lintegral_lintegral, lintegral_lintegral, ← (((A _).prod ((A _).comp (volume_preserving_pi
    fun _ ↦ conjLIE.measurePreserving.prod (.id _)))).comp ((measurePreserving_sumPiEquivProdPi
    _).comp ((measurePreserving_piCongrLeft _ (.ofBijective ((⟨·.1.map succ succ, by grind⟩) ⊕ᵥ
    (⟨⟨0, succ ·⟩, by simp⟩)) (.of_existsUnique _ ?_))).trans (A _)).symm)).lintegral_comp
    (α := UpperEntries _ × _)]
  congr!
  all_goals first | fun_prop [row] | simp [funext_iff, diagonal, sumPiEquivProdPi, mul_apply,
    unitriMatrix,
    piCongrLeft, arrowProdEquivProdArrow, forall_fin_succ, sum_univ_succ, ExistsUnique]; grind
```
