---
type: lemma
title: "Local inner product of the integral-box indicator with its matrix pullback"
status: draft
source:
  kind: note
depends_on: [grh_lattice_measure_inter_eq_gl_multiplier, grh_is_open_integral_box]
uses_definitions: [grh_local_inner, grh_gl_multiplier, grh_cut_gl, grh_weil_data, grh_chi_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.localInner_boxIndicator_mulVec"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "44-49"
  statement_hash: "df0520492686"
  proof_hash: "105470f58868"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`S`$ any subset of the finite places of $`E`$. Write $`A=\mathbb A_{E,f}`$ and let $`\mu_f`$ be the additive Haar measure on $`A^n`$ that gives $`\widehat{\mathcal O}_E^{\,n}`$ mass one, where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. For a set $`T`$ of finite places, let $`\Lambda_T`$ be the integral box, the set of vectors in $`A^n`$ whose coordinates are integral at each place in $`T`$. Write $`\mathbf 1_{\Lambda_S}`$ for its complex-valued indicator. The [local pairing](../definitions/grh_local_inner.md) $`\langle f,f'\rangle_S`$ is the integral of $`\overline{f(x)}f'(x)`$ over $`\Lambda_{S^c}`$ with respect to $`\mu_f`$.

For every $`g\in\mathrm{GL}_n(A)`$, let $`e_S\in A`$ have component $`1`$ at places in $`S`$ and $`0`$ elsewhere, and put $`g_S=e_Sg+(1-e_S)I_n`$. Then

```math
\bigl\langle \mathbf 1_{\Lambda_S},\,x\mapsto \mathbf 1_{\Lambda_S}(gx)\bigr\rangle_S
=\bigl|\Delta_{\mathrm{GL}}(g_S)\bigr|^{-2},
```

with the real number on the right viewed in $`\mathbb C`$. The multiplier $`\Delta_{\mathrm{GL}}`$ is the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md), given by $`\chi_f(\det u_{g_S})`$ for the chosen saturating matrix $`u_{g_S}`$ of $`g_S`$. Here $`u_{g_S}`$ and $`g_Su_{g_S}`$ have entries in $`\widehat{\mathcal O}_E`$, and $`u_{g_S}^{-1}=\ell+m g_S`$ for matrices $`\ell,m`$ with entries in that subring. The map $`\chi_f`$ is the [splitting character on finite ideles](../definitions/grh_chi_fin.md) extended by $`1`$ at infinity, multiplied by the idelic norm to the power $`-1/2`$. The inverse on the right is taken in $`\mathbb R`$ before passing to $`\mathbb C`$.

## Proof

Put $`L=\widehat{\mathcal O}_E^{\,n}`$ and $`D=\{x\in A^n:g_Sx\in L,\ x\in L\}`$. Since $`e_S^2=e_S`$, its product with $`1-e_S`$ is zero, and $`e_Sg^{-1}+(1-e_S)I_n`$ is the inverse of $`g_S`$. Thus $`g_S`$ is the matrix given by the [cut](../definitions/grh_cut_gl.md) $`eg+(1-e)`$ at the idempotent $`e=e_S`$.

At each finite place $`w`$, evaluation is a ring homomorphism and therefore commutes with matrix-vector multiplication. For $`w\in S`$, the $`w`$-component of $`g_Sx`$ equals that of $`gx`$. For $`w\notin S`$, it equals the $`w`$-component of $`x`$. Also, $`\Lambda_S\cap \Lambda_{S^c}=L`$ because these two sets together impose coordinatewise integrality at all finite places, which is membership in $`\widehat{\mathcal O}_E`$. For $`x\in L`$, the components of $`g_Sx`$ outside $`S`$ are already integral, so $`g_Sx\in L`$ holds exactly when $`gx\in \Lambda_S`$. Consequently,

```math
D=\Lambda_{S^c}\cap \Lambda_S\cap\{x\in A^n:gx\in \Lambda_S\}.
```

Multiplication by the fixed matrix $`g_S`$ is continuous because each coordinate is a finite sum of products by fixed adeles. The standard lattice $`L`$ is open, and it is closed because the complement of an open subgroup is a union of open cosets. Hence $`D=L\cap g_S^{-1}(L)`$, with the second term denoting the preimage under matrix multiplication, is open and closed. It is compact as a closed subset of the compact lattice $`L`$ and has measure at most $`1`$. The domain $`\Lambda_{S^c}`$ is measurable since it is open.

By the definition of the local pairing, the left side is the integral over $`A^n`$ of $`\mathbf 1_{\Lambda_{S^c}}(x)\overline{\mathbf 1_{\Lambda_S}(x)}\mathbf 1_{\Lambda_S}(gx)`$. Complex conjugation fixes the indicator values $`0`$ and $`1`$. The set identity above therefore identifies the integrand pointwise with the complex-valued indicator of $`D`$. This indicator is integrable since $`D`$ is measurable and has finite measure. Its integral is the real value $`\mu_f(D)`$ of the measure of $`D`$, viewed in $`\mathbb C`$. Applying the [Haar volume of the standard lattice intersected with its inverse image](grh_lattice_measure_inter_eq_gl_multiplier.md) to $`g_S`$ gives $`\mu_f(D)=(|\Delta_{\mathrm{GL}}(g_S)|^2)^{-1}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L44-L49)

```lean
lemma localInner_boxIndicator_mulVec (g : GL n _) : localInner S (boxIndicator n S)
  (boxIndicator n S <| g.1 *ᵥ ·) = (‖glMultiplier (cutGL (idem_mul_self S) g)‖ ^ 2 :)⁻¹ := by
  erw [← latticeMeasure_inter_eq_glMultiplier, ← integral_indicator_one
    (isOpen_stdLattice.preimage_of_continuous.inter isOpen_stdLattice).measurableSet,
    ← integral_complex_ofReal, localInner, ← integral_indicator isOpen_integralBox.measurableSet]
  simp [mem_Ô, cutGL, ↓idem_mul_mem_Ô, apply_ite, ite_apply]; grind
```
