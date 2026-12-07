---
type: lemma
title: "The finite Weil action on a mixed-model name supported at conjugate pairs"
status: draft
source:
  kind: note
depends_on: [grh_omega_name, grh_fin_multiplier_ne_zero, grh_eq_zero_of_data_inner_self, grh_data_inner_proj_on, grh_name_box_indicator, grh_data_inner_name, grh_local_inner_box_indicator_mul_vec, grh_proj_on_omega, grh_fin_multiplier_eq_of_supported_on, grh_name_proj_on, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_supported_on, grh_space_omega, grh_name, grh_chi_adelic, grh_det_on_2, grh_chi_fin, grh_weil_data, grh_space_2, grh_is_schwartz_bruhat_2, grh_proj_on, grh_data_inner, grh_fin_multiplier, grh_local_inner, grh_cut_gl, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ω_name_on"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "194-202"
  statement_hash: "479d3e3306da"
  proof_hash: "02a1911d0d3a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign vector, and let $`S`$ be a set of finite places of $`E`$ such that $`S\cap\bar S=\varnothing`$. Take a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, given by a matrix $`J`$ over $`E`$ and a point $`x_0\in\mathrm{GL}_n(\mathbb A_E)`$ for which $`x_0^*J_{\mathbb A_E}x_0`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Write $`\mathcal N_S(\Phi)`$ for the name operator on the Weil model $`\mathcal S(V)`$ given by the [naming map](../definitions/grh_name.md).

Let $`\Psi:(\mathbb A_{E,f})^n\to\mathbb C`$ be [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. This means that $`\Psi(e_S x)=\Psi(x)`$ for every $`x`$, where $`e_S`$ is the finite adelic idempotent equal to $`1`$ on $`S`$ and $`0`$ elsewhere, that $`\Psi`$ is locally constant, and that all $`e_Sx`$ with $`\Psi(x)\ne 0`$ lie in a single compact subset of $`(\mathbb A_{E,f})^n`$. Let $`g\in G_f(E,n)=\{h\in\mathrm{GL}_n(\mathbb A_{E,f}):h^*h=I\}`$ and assume its component is the identity at every finite place outside $`S\cup\bar S`$. Then for every $`f\in\mathcal S(V)`$, with $`\omega_V`$ the [Weil representation](../definitions/grh_space_omega.md),

```math
\omega_V(1,g)\mathcal N_S(\Psi)f
=\overline{\chi_{\mathbb A}(\det_S g)}\,\mathcal N_S\bigl(x\mapsto\Psi(g^{-1}x)\bigr)f.
```

Here $`\det_S g`$ is the [determinant idele supported](../definitions/grh_det_on_2.md) on $`S`$, whose component is $`\det(g_w)`$ at each $`w\in S`$ and $`1`$ at every other place, including the infinite places. The function $`\chi_{\mathbb A}`$ is the [normalized adelic splitting character](../definitions/grh_chi_adelic.md), given by $`\chi_{\mathbb A}(a)=\upsilon(a)|a|_{\mathbb A_E}^{-1/2}`$, with splitting character $`\upsilon`$ and idelic absolute value $`|\cdot|_{\mathbb A_E}`$.

## Proof

Write $`P=P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), $`\langle v,w\rangle_V`$ for the [sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, and $`W(h)=\omega_V(1,h)`$ for $`h\in G_f(E,n)`$. Let $`\mathbf 1_{\Lambda_S}`$ be the indicator of the finite adelic vectors integral at every place in $`S`$, and put $`B_g(x)=\mathbf 1_{\Lambda_S}(gx)`$ and $`\Psi_{g^{-1}}(x)=\Psi(g^{-1}x)`$. By part 2 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), the indicator $`\mathbf 1_{\Lambda_S}`$ is Schwartz–Bruhat above $`S`$. Since the underlying finite adelic matrices of $`g`$ and $`g^{-1}`$ belong to $`\mathrm{GL}_n(\mathbb A_{E,f})`$, part 4 of the same result applied to $`\mathbf 1_{\Lambda_S}`$ and $`\Psi`$ shows that both pullbacks $`B_g`$ and $`\Psi_{g^{-1}}`$ are Schwartz–Bruhat above $`S`$. Since [the integral-box indicator names the adelic projection](grh_name_box_indicator.md), $`\mathcal N_S(\mathbf 1_{\Lambda_S})=P`$. Applying the fact that [the name operator is unchanged by projecting its input](grh_name_proj_on.md) with $`\mathbf 1_{\Lambda_S}`$ gives $`P^2=P`$. Also, the [self-adjointness of the averaging operator](grh_data_inner_proj_on.md) gives $`\langle Pv,w\rangle_V=\langle v,Pw\rangle_V`$.

Apply the [Weil action on mixed-model names](grh_omega_name.md) to $`(1,g)`$ and $`f`$. With $`u=W(g)\mathcal N_S(B_g)f`$, it gives $`Pu=u`$ and

```math
W(g)\mathcal N_S(\Psi)f=\mathcal N_S(\Psi_{g^{-1}})u.
```

Since the set $`G_{f,S}`$ of [elements supported](../definitions/grh_supported_on.md) on $`S\cup\bar S`$ is a subgroup, $`g^{-1}`$ belongs to it. Apply the [projected Weil action of a supported finite adelic element](grh_proj_on_omega.md) to $`g^{-1}`$ and the fixed vector $`u`$. Write $`\Delta=\Delta_f(g)`$ for the [finite multiplier](../definitions/grh_fin_multiplier.md). The composition law for the representation gives $`W(g^{-1})u=\mathcal N_S(B_g)f`$, so the projection formula becomes

```math
\Delta^{-1}u=P \mathcal N_S(B_g)f.
```

Let $`L=\langle \mathbf 1_{\Lambda_S},B_g\rangle_S`$ be the [local inner product](../definitions/grh_local_inner.md). For every $`v`$ with $`Pv=v`$, self-adjointness of $`P`$ and the [factorization of the mixed-model inner product](grh_data_inner_name.md) give

```math
\begin{aligned}
\langle v,P \mathcal N_S(B_g)f\rangle_V
&=\langle Pv,\mathcal N_S(B_g)f\rangle_V\\
&=\langle \mathcal N_S(\mathbf 1_{\Lambda_S})v,\mathcal N_S(B_g)f\rangle_V\\
&=L\langle Pv,Pf\rangle_V
=\langle v,L Pf\rangle_V.
\end{aligned}
```

The difference $`d=\Delta^{-1}u-LPf`$ is fixed by $`P`$, since $`Pu=u`$ and $`P^2=P`$. The pairing identity with $`v=d`$ gives $`\langle d,d\rangle_V=0`$ by linearity in the second argument. Hence $`d=0`$ by the [vanishing self-pairing in the adelic vacuum model](grh_eq_zero_of_data_inner_self.md). Since $`\Delta\ne0`$ by the [nonvanishing of the finite multiplier](grh_fin_multiplier_ne_zero.md), this yields $`u=\Delta L Pf`$.

Let $`a=e_Sg+(1-e_S)I`$ be the [cut](../definitions/grh_cut_gl.md) of the underlying invertible matrix, and put $`m=\lVert\Delta_{\mathrm{GL}}(a)\rVert^2`$, where $`\Delta_{\mathrm{GL}}`$ is the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md). The overlap formula for the [local inner product of the integral-box indicator with its matrix pullback](grh_local_inner_box_indicator_mul_vec.md) gives $`L=m^{-1}`$, viewed in $`\mathbb C`$. The [finite multiplier for support on disjoint conjugate sets](grh_fin_multiplier_eq_of_supported_on.md) gives

```math
\Delta=m\,\overline{\chi_f(\det a)}.
```

Because $`\Delta\ne0`$, the real number $`m`$ is nonzero and cancels in $`\Delta L`$. The [character](../definitions/grh_chi_fin.md) $`\chi_f`$ applies $`\chi_{\mathbb A}`$ after extending a finite idele by $`1`$ at infinity. By the definition of $`\det_S`$, that extension of $`\det a`$ is $`\det_S g`$. Thus $`u=\overline{\chi_{\mathbb A}(\det_S g)}\,Pf`$. Substitute this into the action formula and use linearity of $`\mathcal N_S(\Psi_{g^{-1}})`$ together with the [invariance of the name operator under projecting its input](grh_name_proj_on.md), which gives $`\mathcal N_S(\Psi_{g^{-1}})Pf=\mathcal N_S(\Psi_{g^{-1}})f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L194-L202)

```lean
/-- Let S be disjoint from its conjugate and Ψ Schwartz–Bruhat on S. For a finite unitary g
supported on S ∪ S̄, ω(g)(Ψ⊗f) = υ(det g_S)⁻¹ |det g_S|^(−1/2) Ψ(g⁻¹·)⊗f. -/
lemma Space.ω_name_on {g} (hg : g ∈ Gf.supportedOn n S) f : V.ω g (V.name S Ψ f) = starRingEnd ℂ
    (chiAdelic (detOn S g.1)) • V.name S (Ψ <| ↑g⁻¹ *ᵥ ·) f :=
  (V.omega_name hS (Ψ := Ψ) g f).rec fun h _ ↦ by
  obtain _ := finMultiplier_ne_zero g,
    V.eq_zero_of_dataInner_self (by rw [← dataInner_projOn, map_sub _ _ ((_ : ℂ) • _), ←
    name_boxIndicator, dataInner_name hS (Ψ' := (boxIndicator n S <| g *ᵥ ·)),
    localInner_boxIndicator_mulVec, name_boxIndicator] <;> aesop), (V.projOn_ω (inv_mem hg) h).symm
  simp_all [finMultiplier_eq_of_supportedOn hS, rep_apply_apply, chiFin, detOn, mul_comm, mul_smul,
    inv_smul_eq_iff₀]
```
