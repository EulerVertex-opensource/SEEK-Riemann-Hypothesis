---
type: lemma
title: "The name of a residue character is a Heisenberg translate of the lattice projection"
status: draft
source:
  kind: note
depends_on: [grh_name_schrodinger_act_box_indicator, grh_schrodinger_act_star, grh_disjoint_places_star, grh_prim_add_char_reduction, grh_weil_model_complete_schwartz_bruhat, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_space_2, grh_name, grh_modulus_lift_fn, grh_prim_add_char, grh_space_u3f1, grh_fin_vec_2, grh_modulus_generator, grh_proj_on, grh_weil_data, grh_fin_heis_op, grh_schrodinger_act, grh_is_schwartz_bruhat_2, grh_modulus_places, grh_modulus_reduction, grh_std_lattice_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.name_char_eq_translate_projOn"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "182-187"
  statement_hash: "8a87b826a8a7"
  proof_hash: "58c446b13562"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`I`$ be a finite index set. Fix a nonzero ideal $`\mathfrak m`$ of $`\mathcal O_E`$ such that, for every finite place $`w`$, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and write $`\alpha\in\mathbb A_{E,f}^{\times}`$ for its finite idele. For any sign function $`s:I\to\mathbb Z^\times`$, let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$, both indexed by $`I`$, such that $`X^*J_{\mathbb A_E}X`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Take any $`f\in\mathcal S(V)`$, the Banach space of the adelic Heisenberg model, and any $`u\in\widehat{\mathcal O}_E^{\,I}`$, where $`\widehat{\mathcal O}_E`$ is the subring of everywhere integral finite adeles.

Put $`S=\mathrm{places}(\mathfrak m)=\{w:\mathfrak m\subseteq w\}`$, the set of finite places dividing $`\mathfrak m`$, and write $`e_D`$ for the finite adele equal to $`1`$ on a set of places $`D`$ and $`0`$ elsewhere. Write $`R=\mathcal O_E/\mathfrak m`$, let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to R`$ be the reduction map of $`\mathfrak m`$, let $`t_{\mathfrak m}`$ be the [idele generator](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$, and let $`\psi_{\mathfrak m}`$ be the [primitive additive character](../definitions/grh_prim_add_char.md) of $`R`$. Define $`\Psi:R^I\to\mathbb C`$ by

```math
\Psi(r)=\psi_{\mathfrak m}\!\left(\sum_{i\in I}r_i\mathrm{red}_{\mathfrak m}(u_i)\right).
```

Its [lift](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(\Psi)`$ takes the value $`\Psi((\mathrm{red}_{\mathfrak m}(e_Sx_i))_{i\in I})`$ at a finite adelic vector $`x`$ if every $`e_Sx_i`$ is integral, and takes the value $`0`$ otherwise. Let $`b_i=e_St_{\mathfrak m}^{-1}u_i`$ and let $`a\in\mathbb A_E^I`$ have zero archimedean part and finite part $`(\alpha\bar b_i)_{i\in I}`$. Then

```math
\mathcal N_S(\mathrm{infl}_{\mathfrak m}(\Psi))f=\varrho_V(a)P_V^Sf.
```

Here $`\mathcal N_S`$ is the [naming map](../definitions/grh_name.md), $`\varrho_V`$ is the model's [Heisenberg operator](../definitions/grh_space_u3f1.md), and $`P_V^S`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong operator average of $`y\mapsto \varrho_f(e_{S\cup\bar S}y)`$ over $`\widehat{\mathcal O}_E^{\,I}`$ with the lattice's mass-one Haar measure, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). Conjugation on finite adeles sends the component at $`w`$ to the conjugate component at $`\bar w`$, and it acts coordinatewise on vectors.

## Proof

By the [disjointness of the places dividing a modulus from their conjugates](grh_disjoint_places_star.md), the sets $`S`$ and $`\bar S`$ are disjoint. Put $`y=t_{\mathfrak m}^{-1}u`$, let $`\mathbf 1_{\Lambda_S}`$ be the indicator of finite adelic vectors integral at every place of $`S`$, and let $`\sigma_S`$ denote the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`S`$. Conjugation gives $`\bar e_S=e_{\bar S}`$. By part 2 of [the vacuum-model completeness and Schwartz–Bruhat lemma](grh_weil_model_complete_schwartz_bruhat.md), applied to the CM field $`E`$, the finite index set $`I`$, and the set of finite places $`S`$, the box indicator $`\mathbf 1_{\Lambda_S}`$ is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. To see the three properties here, write $`P_Sx=e_Sx`$. Since $`E`$ is a number field and $`I`$ is finite, the [standard lattice](../definitions/grh_std_lattice_2.md) $`L=\widehat{\mathcal O}_E^I`$ is a finite product of copies of the [compact open ring of integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), hence is compact and open. The box is $`P_S^{-1}(L)`$, so $`P_S^2=P_S`$ makes its indicator invariant under $`P_S`$. The box is an open subgroup by continuity of $`P_S`$, hence is also closed, so its indicator is locally constant. Whenever the indicator is nonzero at $`x`$, the projected vector $`P_Sx`$ lies in the compact lattice $`L`$.

Apply the [Schrödinger action of the component at the conjugate places](grh_schrodinger_act_star.md) with parameter $`\bar y`$. Since $`\overline{\bar y}=y`$, for every $`x\in\mathbb A_{E,f}^I`$ we obtain

```math
[\sigma_S(\bar e_S\bar y)\mathbf 1_{\Lambda_S}](x)=\psi_0\!\left(\sum_{i\in I}y_i e_Sx_i\right)\mathbf 1_{\Lambda_S}(x),
```

where $`\psi_0(z)=\psi_f(j\alpha\bar\alpha z)`$ is viewed as complex-valued.

We identify this function with $`\mathrm{infl}_{\mathfrak m}(\Psi)`$. If any $`e_Sx_i`$ fails to lie in $`\widehat{\mathcal O}_E`$, both functions are zero. Indeed, $`e_Sx_i`$ retains $`x_i`$ at the places of $`S`$ and has zero components elsewhere, so the lift and the indicator use the same integrality test. Otherwise set $`z=\sum_{i\in I}(e_Sx_i)u_i`$. This is an element of $`\widehat{\mathcal O}_E`$ because all the factors are integral and that ring is closed under products and sums. Since $`\mathrm{red}_{\mathfrak m}`$ is a ring homomorphism, the argument of $`\psi_{\mathfrak m}`$ in the lift is $`\mathrm{red}_{\mathfrak m}(z)`$. The [evaluation of the primitive residue character on integral finite adeles](grh_prim_add_char_reduction.md) and distributivity give

```math
\mathrm{infl}_{\mathfrak m}(\Psi)(x)=\psi_{\mathfrak m}(\mathrm{red}_{\mathfrak m}(z))=\psi_0(t_{\mathfrak m}^{-1}z)=\psi_0\!\left(\sum_{i\in I}y_i e_Sx_i\right).
```

On the box the indicator equals $`1`$, so the two phases agree there. Together with vanishing off the box, this proves

```math
\mathrm{infl}_{\mathfrak m}(\Psi)=\sigma_S(\bar e_S\bar y)\mathbf 1_{\Lambda_S}.
```

The action parameter is $`\bar e_S\bar y=\overline{e_Sy}=\bar b`$. It is supported on $`\bar S`$, so $`e_{S\cup\bar S}\bar b=\bar b`$ componentwise. Now the formula for [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), applied with this action parameter and the disjointness already established, yields

```math
\mathcal N_S(\mathrm{infl}_{\mathfrak m}(\Psi))f
=\varrho_V\!\left(\lambda_f(e_{S\cup\bar S}\bar b)\right)P_V^Sf
=\varrho_V(a)P_V^Sf.
```

The last equality uses the definition of the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f`$, which gives zero archimedean part and multiplies every finite coordinate by $`\alpha`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L182-L187)

```lean
/-- Let S be the places dividing 𝔪, u in Ô^n, Ψ(x) = ψ′(∑ xᵢuᵢ) modulo 𝔪, ψ′ =
`Modulus.primAddChar`. Then Ψ⊗f = ϱ(αb̄)P^S f for all f, where b is the part above S of 𝗆⁻¹u, 𝗆 =
`Modulus.generator`. -/
lemma name_char_eq_translate_projOn {s} (V : Space E n s) {f} u :
  V.name 𝔪.places (𝔪.liftFn (𝔪.primAddChar <| · ⬝ᵥ 𝔪.reduction ∘ u)) f =
  V.ϱ (finVec (star (idem 𝔪.places • 𝔪.generator⁻¹.1 • (↑) ∘ u))) (V.projOn 𝔪.places f) := by
  rw [star_smul, (by aesop : star _ = idem 𝔪.places.conjClosure * star (idem 𝔪.places)), mul_smul,
    ← name_schrodingerAct_boxIndicator, IsSchwartzBruhat.schrodingerAct_star] <;> congr! <;>
    simp [disjoint_places_star, dotProduct, ← map_mul, ← map_sum, mul_sum]; ac_nf
```
