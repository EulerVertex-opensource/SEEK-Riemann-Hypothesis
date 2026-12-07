---
type: lemma
title: "Haar volume of the standard lattice intersected with its inverse image"
status: draft
source:
  kind: note
depends_on: [lib_module_gln_finite_adeles]
uses_definitions: [grh_lattice_measure, grh_std_lattice_2, grh_gl_multiplier, grh_saturating_elem, grh_chi_fin, grh_weil_data, grh_chi_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "latticeMeasure_inter_eq_glMultiplier"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "156-163"
  statement_hash: "869f87f64e12"
  proof_hash: "4e0bf69976be"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\iota`$ be a finite index set, and let $`g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$. Assume that $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place, let $`\widehat{\mathcal O}_E^{\,\iota}`$ be the [standard lattice](../definitions/grh_std_lattice_2.md), and let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`\mathbb A_{E,f}^\iota`$ normalized by $`\mu_f(\widehat{\mathcal O}_E^{\,\iota})=1`$. Let $`u_g`$ be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`g`$: the chosen invertible matrix for which $`u_g`$ and $`gu_g`$ have entries in $`\widehat{\mathcal O}_E`$ and $`u_g^{-1}=L+Mg`$ for matrices $`L,M`$ with entries in $`\widehat{\mathcal O}_E`$. Write $`\lvert a\rvert_{\mathbb A_f}`$ for the absolute value of the finite idele $`a`$, that is, the idele modulus of $`a`$ extended by $`1`$ at every infinite place, and write $`\upsilon`$ for the splitting character in the Weil datum. The [finite adelic multiplier](../definitions/grh_gl_multiplier.md) is $`\Delta_{\mathrm{GL}}(g)=\upsilon((1,\det u_g))\,\lvert\det u_g\rvert_{\mathbb A_f}^{-1/2}`$. Then

```math
\mu_{f,\mathbb R}\bigl(\{x\in\mathbb A_{E,f}^\iota:gx\in\widehat{\mathcal O}_E^{\,\iota}\ \text{and}\ x\in\widehat{\mathcal O}_E^{\,\iota}\}\bigr)
=\bigl(|\Delta_{\mathrm{GL}}(g)|^2\bigr)^{-1}.
```

Here $`\mu_{f,\mathbb R}(S)`$ is the real-valued measure of $`S`$, obtained by converting the extended nonnegative measure $`\mu_f(S)`$ to a real number, with $`+\infty`$ sent to $`0`$. The set in the formula has finite measure.

## Proof

Let $`S=\{x\in\mathbb A_{E,f}^\iota:gx\in\widehat{\mathcal O}_E^{\,\iota}\ \text{and}\ x\in\widehat{\mathcal O}_E^{\,\iota}\}`$ and define $`T(x)=u_g^{-1}x`$. If $`x\in S`$, then $`T(x)=Lx+M(gx)\in\widehat{\mathcal O}_E^{\,\iota}`$. Indeed, a matrix with entries in $`\widehat{\mathcal O}_E`$ preserves $`\widehat{\mathcal O}_E^{\,\iota}`$, since each output coordinate is a finite sum of products in that subring; this is preservation of integral vectors by integral matrices. Conversely, if $`y=T(x)\in\widehat{\mathcal O}_E^{\,\iota}`$, then $`x=u_gy`$ and $`gx=(gu_g)y`$ both lie in $`\widehat{\mathcal O}_E^{\,\iota}`$ by the same integrality argument. Thus $`S=T^{-1}(\widehat{\mathcal O}_E^{\,\iota})`$.

The map $`T`$ is continuous because each coordinate is a finite sum of continuous scalar multiplications. The lattice is open, hence Borel measurable. The definition of the pushforward measure therefore gives $`\mu_f(S)=(T_*\mu_f)(\widehat{\mathcal O}_E^{\,\iota})`$.

Set $`d=\lvert\det u_g\rvert_{\mathbb A_f}`$. The determinant is a finite idele, and its extension by $`1`$ at infinity has positive modulus because the idelic modulus is nonnegative and nonzero, so $`d>0`$. Since $`\det`$ and $`\lvert\cdot\rvert_{\mathbb A_f}`$ are multiplicative, $`\lvert\det(u_g^{-1})\rvert_{\mathbb A_f}=d^{-1}`$. If $`\iota`$ is empty, then $`\mathbb A_{E,f}^\iota`$, $`\widehat{\mathcal O}_E^{\,\iota}`$, and $`S`$ all consist of the unique empty tuple, so $`T`$ is the identity map and $`T_*\mu_f=\mu_f`$. Moreover, the empty matrix $`u_g`$ has determinant $`1`$, whose extension to the identity idele $`(1,1)`$ has modulus $`d=1`$, so $`T_*\mu_f=d\,\mu_f`$ holds with $`d`$ viewed in $`[0,\infty]`$. If $`\iota`$ is nonempty, let $`n=|\iota|\ge 1`$ and fix a bijection between $`\{1,\dots,n\}`$ and $`\iota`$; the resulting coordinate reindexing identifies $`\mathbb A_{E,f}^\iota`$ with $`\mathbb A_{E,f}^n`$ as a topological group and measurable space, transports $`\mu_f`$ to an additive Haar measure on $`\mathbb A_{E,f}^n`$, and conjugates $`u_g^{-1}`$ to a matrix in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ with the same determinant. Applying the [pushforward formula for Haar measure under a finite adelic matrix](../library/weil_basic_number_theory/assets/lib_module_gln_finite_adeles.md) to this matrix and pulling back along the reindexing gives $`T_*\mu_f=\lvert\det(u_g^{-1})\rvert_{\mathbb A_f}^{-1}\,\mu_f=d\,\mu_f`$, with $`d`$ viewed in $`[0,\infty]`$. In either case, evaluating on $`\widehat{\mathcal O}_E^{\,\iota}`$ and using its mass-one normalization yields $`\mu_f(S)=d`$. In particular this measure is finite and $`\mu_{f,\mathbb R}(S)=d`$.

The character $`\upsilon`$ takes values on the unit circle, so its value at $`(1,\det u_g)`$ has complex norm one. By the definitions of $`\Delta_{\mathrm{GL}}`$, of the [normalized finite idele character](../definitions/grh_chi_fin.md) $`\chi_f`$, and of the [normalized adelic splitting character](../definitions/grh_chi_adelic.md) $`\chi_{\mathbb A}`$, the remaining factor in $`\Delta_{\mathrm{GL}}(g)`$ is the reciprocal of the positive real square root of $`d`$, viewed in $`\mathbb C`$. Taking the squared complex norm gives $`|\Delta_{\mathrm{GL}}(g)|^2=d^{-1}`$. Its reciprocal is $`d`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L156-L163)

```lean
/-- For g in GL_ι(𝔸_f), the set of x in Ô^ι with gx in Ô^ι has volume |Δ_f(g)|⁻², for the Haar
measure giving Ô^ι mass one. -/
lemma latticeMeasure_inter_eq_glMultiplier : (latticeMeasure E ι).real
  {x | g *ᵥ x ∈ stdLattice E ι ∧ x ∈ stdLattice E ι} = (‖glMultiplier g‖ ^ 2)⁻¹ := by
  rw [Measure.real, @Set.ext _ {x | _} ((saturatingElem g).1⁻¹.1.mulVec ⁻¹' stdLattice E ι) fun x ↦
    ⟨fun e i ↦ (saturatingElem g).2.inv_mul_mem (replicateCol ι x) True (by aesop) i i, fun e ↦ by
    simpa using! (saturatingElem g).2.symm.imp (IsIntMatrix.mulVec ·.1 e) (IsIntMatrix.mulVec · e)⟩,
    ← Measure.map_apply
    (by fun_prop) isOpen_stdLattice.measurableSet, map_mulVec_haar_finAdele, glMultiplier]
  simp [chiFin, finIdeleAbs]
```
