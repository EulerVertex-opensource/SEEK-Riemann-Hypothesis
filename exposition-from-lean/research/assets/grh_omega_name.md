---
type: lemma
title: "Weil action on mixed-model names"
status: draft
source:
  kind: note
depends_on: [grh_mul_vec_fin_vec, grh_space_omega_u3f1, grh_u3f1_name, grh_exists_schrodinger_comb_eq, grh_name_schrodinger_act_box_indicator, grh_map_proj_on_eq_const, grh_schrodinger_act_box_indicator, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_space_omega, grh_name, grh_proj_on, grh_schrodinger_act, grh_space_u3f1, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_is_schwartz_bruhat_2, grh_std_lattice_psi0, grh_g_mat, grh_semichar, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_name"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "180-190"
  statement_hash: "d8a2e5135a4c"
  proof_hash: "7b7fe7fde0bd"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip it with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`S`$ be a set of finite places of $`E`$ such that $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is the conjugate set of places. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and an invertible adelic matrix $`a`$ such that $`a^*Ja`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, with $`J`$ embedded in the adeles using the chosen embeddings.

Write $`X=\mathbb A_{E,f}^{\,n}`$. Let $`\Psi\colon X\to\mathbb C`$ be [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. This means that $`\Psi(e_Sx)=\Psi(x)`$ for every $`x\in X`$, that $`\Psi`$ is locally constant, and that some compact subset of $`X`$ contains every $`e_Sx`$ with $`\Psi(x)\ne0`$. Here $`e_S`$ is the finite adele equal to $`1`$ at places in $`S`$ and $`0`$ elsewhere.

For any $`g=(g_\infty,g_f)\in G(E,s)`$ and $`f\in\mathcal S(V)`$, let $`\mathbf 1_{\Lambda_S}\colon X\to\mathbb C`$ be the indicator of vectors integral in every coordinate at each place in $`S`$. The group $`G(E,s)`$ is the product of a copy of $`U(\mathrm{diag}(s))`$ at each infinite place and the group of invertible matrices over $`\mathbb A_{E,f}`$ satisfying $`g_f^*g_f=I`$. Write $`\mathcal N_S(\Phi)`$ for the operator on the adelic Heisenberg model $`\mathcal S(V)`$ assigned to $`\Phi`$ by the [naming map](../definitions/grh_name.md), $`P^S_V`$ for the lattice-averaging operator, the [finite-place averaging operator](../definitions/grh_proj_on.md), and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on this model. Set

```math
u=\omega_V(g)\mathcal N_S(x\mapsto \mathbf 1_{\Lambda_S}(g_fx))f.
```

Then both identities hold in $`\mathcal S(V)`$:

```math
P^S_V u=u,
\qquad
\omega_V(g)\mathcal N_S(\Psi)f=\mathcal N_S(x\mapsto\Psi(g_f^{-1}x))u.
```

## Proof

Let $`S\cup\overline S`$ be the conjugation closure of $`S`$, write $`y_+=e_{S\cup\overline S}y`$, and set $`M=g_f`$. Let $`\varrho_V`$ be the [Heisenberg operators](../definitions/grh_space_u3f1.md) of $`V`$, and write $`\lambda_f(y)`$ for the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), the adelic vector with zero archimedean part and finite part $`\alpha y`$, where $`\alpha`$ is the finite idele from the Weil datum. Define the complex-linear map from functions on $`X`$ to $`\mathcal S(V)`$ by

```math
T(\Phi)=\omega_V(g)\mathcal N_S(\Phi\circ M)f.
```

In particular, $`T(\mathbf 1_{\Lambda_S})=u`$. For $`y\in X`$, write $`\sigma_S(y)`$ for the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`S`$. The defining formula, with $`\psi_0`$ the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md) and $`\langle y,x\rangle=y^*x`$, is

```math
(\sigma_S(y)\Phi)(x)=\psi_0\!\left(\tfrac12\langle y,e_S(2x+y)\rangle\right)\Phi(x+y).
```

For any $`y\in X`$, set $`z=M^{-1}y`$. Since $`M`$ is linear over the finite adeles, $`e_S(2Mx+y)=M e_S(2x+z)`$. Unitarity gives $`\langle Mz,Mv\rangle=\langle z,v\rangle`$ for every $`v\in X`$. Thus the character factor in $`(\sigma_S(y)\Phi)(Mx)`$ equals that in $`\sigma_S(z)(\Phi\circ M)(x)`$. The translated arguments agree as well, since $`Mx+y=M(x+z)`$. Hence $`(\sigma_S(y)\Phi)\circ M=\sigma_S(z)(\Phi\circ M)`$.

By parts 2 and 4 of [Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), the box indicator $`\mathbf 1_{\Lambda_S}`$ is Schwartz–Bruhat above $`S`$, and since $`M=g_f\in\mathrm{GL}_n(\mathbb A_{E,f})`$ is invertible, its pullback $`\mathbf 1_{\Lambda_S}\circ M`$ is also Schwartz–Bruhat above $`S`$. Applying the [Heisenberg equivariance of the name map](grh_u3f1_name.md) to this function with parameter $`z`$ gives

```math
T(\sigma_S(y)\mathbf 1_{\Lambda_S})=\omega_V(g)\varrho_V(\lambda_f(z_+))\mathcal N_S(\mathbf 1_{\Lambda_S}\circ M)f.
```

Since [the Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md), moving $`\omega_V(g)`$ past $`\varrho_V`$ replaces $`\lambda_f(z_+)`$ by $`g\,\lambda_f(z_+)`$, with $`g`$ viewed as its [adelic matrix](../definitions/grh_g_mat.md). The latter is $`\lambda_f(Mz_+)`$ by [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md). Since $`M`$ commutes with multiplication by $`e_{S\cup\overline S}`$, $`Mz_+=y_+`$. We obtain

```math
T(\sigma_S(y)\mathbf 1_{\Lambda_S})=\varrho_V(\lambda_f(y_+))u\qquad(y\in X).
```

Now take $`y`$ in the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$, so $`y`$ is integral at every place of $`S\cup\overline S`$. By the [Schrödinger invariance of the box indicator after semicharacter correction](grh_schrodinger_act_box_indicator.md), with $`\mathrm{sc}`$ the [semicharacter](../definitions/grh_semichar.md), $`\mathrm{sc}(y_+)\, \sigma_S(y)\mathbf 1_{\Lambda_S}=\mathbf 1_{\Lambda_S}`$. Applying $`T`$ and using the preceding identity gives

```math
\mathrm{sc}(y_+)\varrho_V(\lambda_f(y_+))u=u.
```

The left side is $`\varrho_f(y_+)u`$ by the definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f`$. It is therefore constant on the lattice over which $`P^S_V`$ averages. Applying the fact that [averaging finite Heisenberg operators preserves a constant image](grh_map_proj_on_eq_const.md) with the identity continuous linear map yields $`P^S_Vu=u`$.

Finally, let $`\Phi=\Psi\circ M^{-1}`$. Since $`\Psi`$ is Schwartz–Bruhat above $`S`$ and $`M^{-1}\in\mathrm{GL}_n(\mathbb A_{E,f})`$, part 4 of [Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that $`\Phi`$ is Schwartz–Bruhat above $`S`$. By the [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md) there are finitely supported coefficients $`c_y\in\mathbb C`$ with $`\Phi=\sum_y c_y \sigma_S(y)\mathbf 1_{\Lambda_S}`$. Applying the identity for $`T`$ to this finite sum gives

```math
T(\Phi)=\sum_y c_y\varrho_V(\lambda_f(y_+))u.
```

On the other hand, [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md) and $`P^S_Vu=u`$ give $`\mathcal N_S(\sigma_S(y)\mathbf 1_{\Lambda_S})u=\varrho_V(\lambda_f(y_+))u`$ for every $`y`$. By linearity, $`\mathcal N_S(\Phi)u`$ equals the same sum. Since $`\Phi\circ M=\Psi`$, the equality $`T(\Phi)=\mathcal N_S(\Phi)u`$ is the claimed Weil action formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L180-L190)

```lean
/-- Let S be disjoint from its conjugate, Ψ Schwartz–Bruhat above S, and u = ω(g)(𝟙(g·)⊗f), 𝟙
the indicator of vectors integral at S. Then P^S u = u and ω(g)(Ψ⊗f) = Ψ(g⁻¹·)⊗u, g acting
on functions through its finite part. -/
lemma Space.omega_name g f : let u := V.ω g (V.name S (boxIndicator n S <| g.2 *ᵥ ·) f)
  V.projOn S u = u ∧ V.ω g (V.name S Ψ f) = V.name S (Ψ <| ↑g.2⁻¹ *ᵥ ·) u := by
  let T := (V.ω g ∘L .apply ℂ _ f).1 ∘ₗ V.name S ∘ₗ .funLeft ℂ ℂ g.2.1.1.mulVec
  intro u
  have A y : T (schrodingerAct S y (boxIndicator n S)) = V.ϱ (finVec (idem S.conjClosure • y))
    u := by erw [← (mulVec_surjective_of_invertible g.2 y).choose_spec, ← mulVec_smul,
    ← mulVec_finVec g.mat, ← ω_ϱ, ϱ_name hS]; simp [T, schrodingerAct, LinearMap.pi]
  exact (exists_schrodingerComb_eq hS (.comp_mulVec _)).rec fun _ e ↦
    (iff_self_and.2 fun _ ↦ .trans (by simp [T]) <| congr(T $e).symm.trans <|
    e ▸ by simp [*, name_schrodingerAct_boxIndicator]).1 (V.map_projOn_eq_const 1 fun y h ↦ by
    simpa [A] using! congr(T $(schrodingerAct_boxIndicator hS (integralBox_compl_inter.ge h).2)))
```
