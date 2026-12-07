---
type: lemma
title: "Transport of amplitude sums under left and right Bessel translations"
status: draft
source:
  kind: note
depends_on: [grh_terms_over_mul, grh_bessel_s_le_normalizer_bessel_u, grh_tsum_class_cutoff_eq_one, grh_has_sum_amplitude_sum_change_of_weight, grh_terms_over_inv, grh_is_box_partition_epsilon, grh_exists_cutoff_class_unip]
uses_definitions: [grh_terms_over, grh_bessel_kernel, grh_rat_to_inf, grh_amplitude_sum, grh_class_unip, grh_class_cutoff, grh_filling_2, grh_filling_is_admissible, grh_filling_g_2, grh_bessel_u, grh_filling_classes, grh_g_res, grh_bessel_index, grh_rat_to_fin, grh_class_unip0, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_move"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "163-179"
  statement_hash: "7541645d5b89"
  proof_hash: "e985110ffa0e"
---

## Statement

Let $`E`$ be a CM number field with a chosen inducing complex embedding at each infinite place. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape and $`S`$ a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$ satisfying the [admissibility conditions](../definitions/grh_filling_is_admissible.md). Fix a side $`\sigma`$, either full or cut.

Write $`G_S(E)`$ for the [unitary group of the rational filling form](../definitions/grh_filling_g_2.md), with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`\mathsf S`$ and $`\mathsf U(E)`$ be its rational Bessel subgroup and its [Bessel unipotent subgroup](../definitions/grh_bessel_u.md). Put $`G_\infty=\prod_{v\mid\infty}G_1`$ and write $`\gamma_\infty`$ for the tuple of [rescaled archimedean images](../definitions/grh_rat_to_inf.md) of $`\gamma`$. Let $`I_S=\prod_{v\mid\infty}I_v`$, with $`I_v`$ the coordinate set of the local Bessel system $`S_v`$, and let $`V=\mathbb C^{I_S\times I_S}`$ with its Euclidean norm. Write $`\mathcal K_{S,\sigma}(\gamma,y)\in V`$ for the [Bessel kernel](../definitions/grh_bessel_kernel.md), $`\mathcal T(d,r,e)`$ for the set of [terms](../definitions/grh_terms_over.md) over $`(d,r,e)`$, and $`A_{S,\sigma,T}(d,r,e)\in V`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md).

Let $`T\subseteq G_S(E)`$ be stable, meaning that for every $`u,u'\in\mathsf U(E)`$ and $`\gamma\in G_S(E)`$, one has $`u^{-1}\gamma u'\in T`$ if and only if $`\gamma\in T`$. Take $`c,c_1,c',c_1'\in\mathcal C_S`$, the [double coset space](../definitions/grh_filling_classes.md) for the standard unitary group on $`X_0`$ at the column level of $`S`$. Take $`t,t'\in\mathsf G_S`$, the [residue group](../definitions/grh_g_res.md): the product over $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$ (the chosen places over the level prime $`g_i`$) of the general linear groups on the full [basis index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ over the residue field at $`w`$. Suppose $`\eta,\eta'\in G_S(E)`$ satisfy $`\eta\in\mathsf S\cap\mathcal T(c,t,c_1)`$ and $`\eta'\in\mathsf S\cap\mathcal T(c',t',c_1')`$. Assume that for every $`\gamma\in G_S(E)`$,

```math
\gamma\in T\quad\Longleftrightarrow\quad \eta\gamma(\eta')^{-1}\in T.
```

Let $`L:V\to V`$ be continuous and complex-linear. Suppose that for every $`\gamma\in G_S(E)`$ and every $`y\in G_\infty`$,

```math
\mathcal K_{S,\sigma}\bigl(\eta\gamma(\eta')^{-1},\eta_\infty y\bigr)=L\bigl(\mathcal K_{S,\sigma}(\gamma,y)\bigr).
```

Then for every $`s\in\mathsf G_S`$,

```math
A_{S,\sigma,T}(c,t s(t')^{-1},c')=L\bigl(A_{S,\sigma,T}(c_1,s,c_1')\bigr).
```

## Proof

For a class $`d`$, write $`\mathsf U_d(g)`$ for the [class unipotent group](../definitions/grh_class_unip.md) and $`\beta_d:G_\infty\to[0,\infty]`$ for the [archimedean class cutoff](../definitions/grh_class_cutoff.md). Use the product Haar measure $`\mu`$ prescribed by the filling setup on $`G_\infty`$.

First, if $`a\in\mathcal T(d,r,d_1)`$ and $`b\in\mathcal T(e,q,e_1)`$, then [multiplication of terms over matching classes](grh_terms_over_mul.md) and [inversion of terms with prescribed reduction](grh_terms_over_inv.md) give, for every $`\gamma\in G_S(E)`$ and residue element $`s`$,

```math
\gamma\in\mathcal T(d_1,s,e_1)\quad\Longleftrightarrow\quad a\gamma b^{-1}\in\mathcal T(d,r s q^{-1},e).
```

The forward implication multiplies by $`a`$ on the left and by $`b^{-1}`$ on the right. The reverse implication multiplies by $`a^{-1}`$ and $`b`$, and the residue factors simplify to $`r^{-1}(r s q^{-1})q=s`$.

By the definitions of $`\mathsf U_d(g)`$ and of the principal congruence subgroup $`K(g)`$, $`\mathsf U_d(g)=\mathsf U(E)\cap\mathcal T(d,1,d)`$. Indeed, the condition on the finite adelic image in both descriptions is that $`h_d^{-1}\gamma_fh_d`$ belong to the lattice stabilizer and have identity reduction, where $`\gamma\mapsto\gamma_f`$ is the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md). If $`a\in\mathsf S\cap\mathcal T(d,r,d_1)`$, conjugation by $`a`$ preserves membership in $`\mathsf U(E)`$ because [the Bessel subgroup normalizes the unipotent group](grh_bessel_s_le_normalizer_bessel_u.md). The preceding equivalence with $`b=a`$ and $`s=1`$ shows that conjugation also carries $`\mathcal T(d_1,1,d_1)`$ bijectively to $`\mathcal T(d,1,d)`$. Thus $`u\mapsto aua^{-1}`$ bijects $`\mathsf U_{d_1}(g)`$ with $`\mathsf U_d(g)`$. Since $`\gamma\mapsto\gamma_\infty`$ is a homomorphism, reindexing and applying the fact that [the class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md) give, for every $`y\in G_\infty`$,

```math
\sum_{u\in \mathsf U_{d_1}(g)}\beta_d(a_\infty u_\infty y)
=\sum_{w\in \mathsf U_d(g)}\beta_d(w_\infty a_\infty y)=1.
```

Fix $`s`$ and set $`X=T\cap\mathcal T(c_1,s,c_1')`$ and $`X'=T\cap\mathcal T(c,t s(t')^{-1},c')`$. The map $`F(\gamma)=\eta\gamma(\eta')^{-1}`$ bijects $`X`$ with $`X'`$ by the first equivalence and the hypothesis on $`T`$. Its inverse is $`\delta\mapsto\eta^{-1}\delta\eta'`$.

On the source side use the weight

```math
\phi(\gamma,y)=\beta_c(\eta_\infty y)\,\beta_{c'}\bigl((\eta'\gamma^{-1})_\infty y\bigr).
```

For each $`d\in\{c,c'\}`$, admissibility of $`S`$ and the primitive $`5040`$th root of unity in $`E`$ ensure that the [selected box-partition weight](grh_is_box_partition_epsilon.md) $`\omega_d`$ is measurable. The [counting-measure cutoff theorem](grh_exists_cutoff_class_unip.md), applied to the [frame-fixing subgroup](../definitions/grh_class_unip0.md) $`\mathsf U^0_d(g)\leq\mathsf U_d(g)`$, gives the other chosen factor $`\chi_d`$ with its measurability. Hence $`\beta_d=\chi_d\,\omega_d`$ is measurable. For fixed $`\gamma`$, the two left translations in the formula for $`\phi`$ are continuous and therefore Borel measurable. Multiplying the translated cutoffs in $`[0,\infty]`$ gives a measurable section $`y\mapsto\phi(\gamma,y)`$. For $`u\in \mathsf U_{c_1}(g)`$ and $`v\in \mathsf U_{c_1'}(g)`$, the homomorphism property gives

```math
\phi(u\gamma v^{-1},u_\infty y)
=\beta_c(\eta_\infty u_\infty y)\,\beta_{c'}\bigl(\eta'_\infty v_\infty(\gamma^{-1})_\infty y\bigr).
```

The double sum over $`(u,v)`$ is the product of the two separate sums by distributivity of nonnegative extended-real sums. The first sum is $`1`$ by the conjugation identity for $`\eta`$ at $`y`$, and the second is $`1`$ by the same identity for $`\eta'`$ at $`(\gamma^{-1})_\infty y`$. Thus the weight has exactly the normalization required by the [change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md). That theorem, applied with the stability of $`T`$, gives integrability of each $`f_\gamma(y)=\phi(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)`$ for $`\gamma\in X`$, and shows that the family $`\bigl(\int f_\gamma\,d\mu\bigr)_{\gamma\in X}`$ is summable with sum $`A_{S,\sigma,T}(c_1,s,c_1')`$. Here and in the amplitude definition, the product of the cutoff values is formed in $`[0,\infty]`$ before conversion to a real scalar by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

For $`\gamma\in X`$, put $`\delta=F(\gamma)`$. The amplitude of $`\delta`$ for $`(c,c')`$ is the integral of

```math
g_\delta(z)=\beta_c(z)\,\beta_{c'}(\delta_\infty^{-1}z)\,\mathcal K_{S,\sigma}(\delta,z).
```

Since $`\delta_\infty^{-1}\eta_\infty=(\eta'\gamma^{-1})_\infty`$, the kernel hypothesis and linearity give $`g_\delta(\eta_\infty y)=L(f_\gamma(y))`$. The translated integrand is integrable because $`L`$ is continuous and $`f_\gamma`$ is integrable. Left translation preserves $`\mu`$, so $`g_\delta`$ is also integrable and its integral equals that of the translated integrand. Since a continuous linear map commutes with the integral, this yields

```math
\int g_{F(\gamma)}\,d\mu=\int L(f_\gamma(y))\,d\mu(y)=L\left(\int f_\gamma\,d\mu\right).
```

Continuity and additivity of $`L`$ carry the source sum to a sum with value $`L(A_{S,\sigma,T}(c_1,s,c_1'))`$. By the integral identity and the bijection $`F`$, the defining family of amplitudes indexed by $`X'`$ has this sum. Its total sum is therefore $`A_{S,\sigma,T}(c,t s(t')^{-1},c')`$, proving the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L163-L179)

```lean
/-- Let T be stable, σ over (c,t,c₁) and σ' over (c',t',c₁') lie in S, with γ ∈ T iff σγσ'⁻¹ ∈
T. If a continuous linear L takes the kernel at (γ,y) to that at (σγσ'⁻¹,σy), then A_T(c,
tst'⁻¹, c') = L A_T(c₁,s,c₁') for the amplitude sums. -/
lemma amplitudeSum_move {c t c₁ σ c' t' c₁' σ'} (h : σ ∈ besselS) (o : σ ∈ S.termsOver c t c₁) (h' :
  σ' ∈ besselS) (o' : σ' ∈ S.termsOver c' t' c₁') (e : ∀ γ, γ ∈ T ↔ σ * γ * σ'⁻¹ ∈ T) (L : _ →L[ℂ]
  _) (hL : ∀ γ y, S.besselKernel (σ * γ * σ'⁻¹) (S.ratToInf σ * y) = L (S.besselKernel γ y)) s :
  S.amplitudeSum T c (t * s * t'⁻¹) c' = L (S.amplitudeSum T c₁ s c₁') := by
  have m {c t d σ c' t' d' τ s γ} o o' : γ ∈ S.termsOver d s d' ↔
    σ * γ * τ⁻¹ ∈ S.termsOver c (t * s * t'⁻¹)
    c' := ⟨(.mul · (.inv o')) ∘ .mul o, (by simpa using termsOver.mul (.inv o) <| .mul · o')⟩
  have b {c t c₁ σ} h o y := (((MulAut.conj σ).subtypeEquiv (p := (· ∈ S.classUnip c₁)) fun γ ↦
    .trans (.and (besselS_le_normalizer_besselU h γ) (m (t := t) o o)) (by simp; rfl)).tsum_eq
    _).trans (tsum_classCutoff_eq_one c (S.ratToInf σ * y))
  simp [-Subtype.forall] at b
  refine (hasSum_amplitudeSum_change_of_weight hT _ s _ (fun γ y ↦
    S.classCutoff c (S.ratToInf σ * y) * S.classCutoff c' (S.ratToInf (σ' * γ⁻¹) * y))
    (by simp [b h o, b h' o'])).elim fun k f ↦ (((.mulRight σ'⁻¹ * Equiv.mulLeft σ).subtypeEquiv
    (by simp [← e, m o o', -mul_assoc])).hasSum_iff.1 ((k.mapL _).congr_fun fun γ ↦
    (integral_mul_left_eq_self _ (S.ratToInf σ)).symm.trans ?_)).tsum_eq
  simp [↓← L.integral_comp_comm (f.1 γ), ← hL]
```
