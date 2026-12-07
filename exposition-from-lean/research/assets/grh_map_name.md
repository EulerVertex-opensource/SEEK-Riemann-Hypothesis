---
type: lemma
title: "Transport of named vacuum vectors under a standard change of adelic coordinates"
status: draft
source:
  kind: note
depends_on: [grh_exists_schrodinger_comb_eq, grh_apply_fin_vec, grh_map_vac_elem, grh_map_u3f1, grh_name_schrodinger_act_box_indicator, grh_proj_on_vac_elem]
uses_definitions: [grh_std, grh_is_schwartz_bruhat_2, grh_std_map, grh_name, grh_vac_elem, grh_schrodinger_act, grh_weil_data, grh_space_2, grh_proj_on, grh_space_u3f1, grh_fin_vec_2, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.map_name"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "117-125"
  statement_hash: "1250da45fd8b"
  proof_hash: "b314f88d5452"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_1`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s_1:n_1\to\mathbb Z^\times`$. Let $`V`$ and $`V_1`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_1,s_1)`$, respectively. Write $`X_I=\mathbb A_{E,f}^I`$ for the finite adelic vectors indexed by $`I`$. For a subset $`T`$ of the finite places of $`E`$, write $`\overline T`$ for its conjugate and $`e_T`$ for the finite adele that is $`1`$ on $`T`$ and $`0`$ elsewhere, acting on $`X_I`$ by coordinatewise multiplication.

Let $`S`$ be a subset of the finite places, let $`\Psi:X_{n_1}\to\mathbb C`$, and let $`\sigma:\mathbb C\to\mathbb C`$ be an isometric ring homomorphism. Let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md), with adelic additive homeomorphism $`\phi:\mathbb A_E^n\to\mathbb A_E^{n_1}`$ and finite part $`\phi_f:X_n\to X_{n_1}`$. Its [semilinear transport](../definitions/grh_std_map.md) $`\phi^*:\mathcal S(V_1)\to\mathcal S(V)`$ on the adelic Heisenberg models is the continuous $`\sigma`$-semilinear map $`f\mapsto\sigma\circ f\circ\phi`$. For another subset $`S'`$ of the finite places, assume

```math
\begin{aligned}
&\forall x\in X_n,\quad \phi_f(e_{S'}x)=e_S\phi_fx,\\
&\forall x\in X_n,\quad \phi_f(e_{S'\cup\overline{S'}}x)=e_{S\cup\overline S}\phi_fx.
\end{aligned}
```

Assume $`S\cap\overline S=\varnothing`$ and $`S'\cap\overline{S'}=\varnothing`$. Assume that $`\Psi`$ is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$, meaning that $`\Psi(e_Sx)=\Psi(x)`$ for every $`x\in X_{n_1}`$, that $`\Psi`$ is locally constant, and that some compact subset of $`X_{n_1}`$ contains every $`e_Sx`$ for which $`\Psi(x)\ne 0`$.

For a space $`W`$, write $`\varphi^\circ_W`$ for its [vacuum vector](../definitions/grh_vac_elem.md) and $`N_{W,T}(f)=\mathcal N_{W,T}(f)\varphi^\circ_W`$ for the result of applying the linear [naming map](../definitions/grh_name.md) $`\mathcal N_T`$ of $`W`$ to $`f`$ and evaluating the resulting operator at the vacuum. Then

```math
\phi^*\bigl(N_{V_1,S}(\Psi)\bigr)=N_{V,S'}(\sigma\circ\Psi\circ\phi_f).
```

## Proof

For an index set $`I`$, write $`\widehat{\mathcal O}_E^I`$ for the standard lattice of vectors integral at every finite place. Let $`\Lambda^I_T=\{u\in X_I:e_Tu\in\widehat{\mathcal O}_E^I\}`$ be the integral box in $`X_I`$ and let $`\mathbf 1_{\Lambda^I_T}`$ be its complex-valued indicator. Let $`g^I_{T,y}`$ be the [Schrödinger translate](../definitions/grh_schrodinger_act.md) of that indicator by $`y\in X_I`$. Its value at $`x\in X_I`$ is

```math
g^I_{T,y}(x)=\psi_0\!\left(\tfrac12\,y^*\cdot e_T(x+(x+y))\right)\mathbf 1_{\Lambda^I_T}(x+y),
```

where $`y^*\cdot u`$ is the dot product of the componentwise conjugate of $`y`$ with $`u`$ and $`\psi_0(z)=\psi_f(j\alpha\overline\alpha\,z)`$ is the additive character from the Weil datum.

Fix $`t\in X_n`$ and put $`y=\phi_ft`$. By the first projection identity and the lattice condition required of $`D`$, for any $`u\in X_n`$,

```math
e_S\phi_f u\in \widehat{\mathcal O}_E^{n_1}\quad\Longleftrightarrow\quad \phi_f(e_{S'}u)\in \widehat{\mathcal O}_E^{n_1}\quad\Longleftrightarrow\quad e_{S'}u\in \widehat{\mathcal O}_E^{n}.
```

Consequently $`\mathbf 1_{\Lambda^{n_1}_S}(\phi_fu)=\mathbf 1_{\Lambda^n_{S'}}(u)`$. For $`x\in X_n`$, additivity of $`\phi_f`$ gives $`\phi_fx+y=\phi_f(x+t)`$, and the first projection identity gives

```math
e_S\bigl(\phi_fx+(\phi_fx+y)\bigr)=\phi_f\bigl(e_{S'}(x+(x+t))\bigr).
```

Apply the condition on finite adelic character values required of $`D`$ with arguments $`e_{S'}(x+(x+t))`$ and $`t`$. It identifies the source character factor after application of $`\sigma`$ with the target character factor. Since $`\sigma`$ preserves multiplication and fixes $`0`$ and $`1`$, the indicator identity at $`u=x+t`$ gives

```math
\sigma\bigl(g^{n_1}_{S,\phi_ft}(\phi_fx)\bigr)=g^n_{S',t}(x).
```

For any conjugation-disjoint $`T`$, [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md) identifies the named operator on $`g^I_{T,z}`$ with the composite of the [finite-place averaging operator](../definitions/grh_proj_on.md) $`P^T_W`$ followed by the Heisenberg operator at $`\lambda_f(e_{T\cup\overline T}z)`$. The [projection fixes the vacuum](grh_proj_on_vac_elem.md) $`\varphi^\circ_W`$. Thus, writing $`\varrho_W`$ for the [Heisenberg operator](../definitions/grh_space_u3f1.md),

```math
N_{W,T}(g^I_{T,z})=\varrho_W\bigl(\lambda_f(e_{T\cup\overline T}z)\bigr)\varphi^\circ_W.
```

Here the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(u)`$ has zero archimedean part and finite part $`\alpha u`$. By the second projection identity and [the action of a standard coordinate change on finite adelic vectors](grh_apply_fin_vec.md),

```math
\phi\bigl(\lambda_f(e_{S'\cup\overline{S'}}t)\bigr)=\lambda_f(e_{S\cup\overline S}\phi_ft).
```

Apply [the intertwining of the Heisenberg operators by coordinate transport](grh_map_u3f1.md) at the adelic vector $`\lambda_f(e_{S'\cup\overline{S'}}t)`$ and the source vacuum, and use [the preservation of the vacuum vector under transport](grh_map_vac_elem.md) to replace its transported vacuum by $`\varphi^\circ_V`$. The formula for naming a generator at $`S`$ and at $`S'`$ now yields

```math
\phi^*\bigl(N_{V_1,S}(g^{n_1}_{S,\phi_ft})\bigr)=N_{V,S'}(g^n_{S',t}).
```

By the [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md), the Schwartz–Bruhat condition on $`\Psi`$ and conjugation-disjointness of $`S`$ give finitely supported coefficients $`c:X_{n_1}\to\mathbb C`$ such that $`\Psi=\sum_y c(y)g^{n_1}_{S,y}`$, with the sum over the support of $`c`$. The pointwise generator identity and additivity of $`\sigma`$ give

```math
\sigma\circ\Psi\circ\phi_f=\sum_y\sigma(c(y))g^n_{S',\phi_f^{-1}y}.
```

The maps $`N_{V_1,S}`$ and $`N_{V,S'}`$ are complex-linear because the naming map and evaluation at a fixed vector are complex-linear. Apply the generator transport identity with $`t=\phi_f^{-1}y`$ to each term of the source sum. By $`\sigma`$-semilinearity of $`\phi^*`$, the resulting sum is $`\sum_y\sigma(c(y))N_{V,S'}(g^n_{S',\phi_f^{-1}y})`$, which by target linearity equals $`N_{V,S'}(\sigma\circ\Psi\circ\phi_f)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L117-L125)

```lean
/-- Let S ∩ S̄ = S' ∩ S̄' = ∅, and let the finite part B of D carry S'-parts to S-parts and (S'
∪ S̄')-parts to (S ∪ S̄)-parts. For Ψ Schwartz–Bruhat above S, D sends Ψ⊗vac, named at S, to
(σ∘Ψ∘B)⊗vac, named at S'. -/
lemma Std.map_name {σ} [RingHomIsometric σ] (D : Std E σ _ s) {S'} (h : ∀ x, D.finEquiv (idem S' •
  x) = idem S • D.finEquiv x) (h' : ∀ x, D.finEquiv (idem S'.conjClosure • x) = idem S.conjClosure •
  D.finEquiv x) (hS : S.IsConjDisjoint) (hS' : S'.IsConjDisjoint) [hΨ : IsSchwartzBruhat S Ψ] :
  D.map (V₁.name S Ψ V₁.vacElem) = V.name S' (σ <| Ψ <| D.finEquiv ·) V.vacElem := by
  obtain ⟨c, ⟨⟩⟩ := exists_schrodingerComb_eq hS hΨ
  rw [(_ : (fun x ↦ _) = c.sum fun y ↦
    (σ · • schrodingerAct S' (D.finEquiv.symm y) (boxIndicator n S')))]
  simp [*, apply_finVec, ← D.map_vacElem ▸ D.map_ϱ _ V₁.vacElem]
  simp [schrodingerAct, integralBox, ↓← D.psi₀_finEquiv, h, apply_ite, ← D.finEquiv_mem]
```
