---
type: lemma
title: "Local inner product of lifted residue-ring functions"
status: draft
source:
  kind: note
depends_on: [grh_reduction_surjective, grh_lift_fn_single, grh_weil_model_complete_schwartz_bruhat, grh_is_schwartz_bruhat_integrable_on, grh_generator_spec]
uses_definitions: [grh_local_inner, grh_modulus_lift_fn, grh_is_schwartz_bruhat_2, grh_weil_data, grh_lattice_measure, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.localInner_liftFn"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "154-163"
  statement_hash: "ee81eb0efb4d"
  proof_hash: "6bc66e4c9e19"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type, let $`I`$ be a finite index set, and let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Write $`R=\mathcal O_E/\mathfrak m`$ and let $`S=\mathrm{places}(\mathfrak m)`$ be the set of finite places dividing $`\mathfrak m`$. Fix a function $`\Psi:R^I\to\mathbb C`$, equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\Psi':R^I\to\mathbb C`$ be any function.

For $`G:R^I\to\mathbb C`$, write $`\widetilde G=\mathrm{infl}_{\mathfrak m}(G)`$ for its [lift](../definitions/grh_modulus_lift_fn.md) to $`\mathbb A_{E,f}^I`$. At a vector integral at every place in $`S`$, the lift evaluates $`G`$ on the coordinatewise reduction modulo $`\mathfrak m`$ of the vector obtained by setting the components outside $`S`$ to zero. At all other vectors the lift is zero. Let $`\Lambda_{S^c}`$ be the integral box of finite adelic vectors integral at every place outside $`S`$, and let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) giving $`\widehat{\mathcal O}_E^I`$ mass one. Then, for the [local inner product](../definitions/grh_local_inner.md) $`\langle\cdot,\cdot\rangle_S`$,

```math
\langle\widetilde\Psi,\widetilde{\Psi'}\rangle_S
=\int_{\Lambda_{S^c}}\overline{\widetilde\Psi(x)}\,\widetilde{\Psi'}(x)\,d\mu_f(x)
=\frac{1}{|R^I|}\sum_{y\in R^I}\overline{\Psi(y)}\,\Psi'(y).
```

## Proof

The first equality is the definition of the [local inner product](../definitions/grh_local_inner.md) $`\langle\cdot,\cdot\rangle_S`$. Set $`F=\overline\Psi\,\Psi'\colon R^I\to\mathbb C`$. By definition of the lift, $`\overline{\widetilde\Psi(x)}\,\widetilde{\Psi'}(x)=\widetilde F(x)`$ for every $`x\in\mathbb A_{E,f}^I`$, since both sides agree on the set $`\Lambda_S`$ of finite adelic vectors whose coordinates are integral at every place in $`S`$, and vanish outside it.

For each $`y\in R^I`$, define $`F_y\colon R^I\to\mathbb C`$ by $`F_y(z)=F(y+z)`$. For every $`x\in\mathbb A_{E,f}^I`$,

```math
\sum_{y\in R^I}\widetilde{F_y}(x)=\mathbf 1_{\Lambda_S}(x)\sum_{y\in R^I}F(y),
```

because both sides vanish for $`x\notin\Lambda_S`$, while for $`x\in\Lambda_S`$ the translation $`y\mapsto y+(\mathrm{red}_{\mathfrak m}(e_Sx_i))_{i\in I}`$ is a bijection of $`R^I`$. By part 6 of [Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), each lift $`\widetilde{F_y}`$ is Schwartz–Bruhat above $`S`$. Applying [integrability on an integral box](grh_is_schwartz_bruhat_integrable_on.md) with the constant continuous function $`1`$, each $`\widetilde{F_y}`$ is integrable on $`\Lambda_{S^c}`$ with respect to $`\mu_f`$. Finite linearity of the integral therefore gives

```math
\sum_{y\in R^I}\int_{\Lambda_{S^c}}\widetilde{F_y}(x)\,d\mu_f(x)
=\int_{\Lambda_{S^c}}\mathbf 1_{\Lambda_S}(x)\Bigl(\sum_{y\in R^I}F(y)\Bigr)\,d\mu_f(x)
=\mu_f(\Lambda_S\cap\Lambda_{S^c})\sum_{y\in R^I}F(y)
=\sum_{y\in R^I}F(y).
```

Here $`\Lambda_S`$ is open as the preimage of the open lattice $`\widehat{\mathcal O}_E^I`$ under the continuous projection $`x\mapsto e_Sx`$, hence measurable, and $`\Lambda_S\cap\Lambda_{S^c}=\widehat{\mathcal O}_E^I`$ has $`\mu_f`$-mass $`1`$.

We now show that every summand on the left equals $`\int_{\Lambda_{S^c}}\widetilde F(x)\,d\mu_f(x)`$. Fix $`y\in R^I`$. By [surjectivity of reduction](grh_reduction_surjective.md) applied coordinatewise, there exists $`u\in\widehat{\mathcal O}_E^I`$ with $`\mathrm{red}_{\mathfrak m}(u_i)=y_i`$ for every $`i\in I`$. Since $`u\in\widehat{\mathcal O}_E^I\subseteq\Lambda_{S^c}`$ and $`\Lambda_{S^c}`$ is an additive subgroup, translation invariance of the Haar measure $`\mu_f`$ yields

```math
\int_{\Lambda_{S^c}}\widetilde F(x)\,d\mu_f(x)=\int_{\Lambda_{S^c}}\widetilde F(x+u)\,d\mu_f(x).
```

For each $`i\in I`$, the difference $`d_i=u_i-e_Su_i\in\widehat{\mathcal O}_E`$ vanishes at every place in $`S`$. By the [generator specification](grh_generator_spec.md), the chosen idele generator $`t_{\mathfrak m}`$ equals $`1`$ outside $`S`$, so $`t_{\mathfrak m}^{-1}d_i=d_i\in\widehat{\mathcal O}_E`$; the kernel criterion in the same lemma gives $`\mathrm{red}_{\mathfrak m}(d_i)=0`$, and hence $`\mathrm{red}_{\mathfrak m}(e_Su_i)=\mathrm{red}_{\mathfrak m}(u_i)=y_i`$. Since $`u\in\widehat{\mathcal O}_E^I\subseteq\Lambda_S`$, we have $`x+u\in\Lambda_S`$ if and only if $`x\in\Lambda_S`$, and on $`\Lambda_S`$ additivity of $`\mathrm{red}_{\mathfrak m}`$ gives

```math
\mathrm{red}_{\mathfrak m}(e_S(x_i+u_i))=\mathrm{red}_{\mathfrak m}(e_Sx_i)+\mathrm{red}_{\mathfrak m}(e_Su_i)=y_i+\mathrm{red}_{\mathfrak m}(e_Sx_i).
```

Thus $`\widetilde F(x+u)=\widetilde{F_y}(x)`$ for all $`x\in\mathbb A_{E,f}^I`$, so $`\int_{\Lambda_{S^c}}\widetilde{F_y}(x)\,d\mu_f(x)=\int_{\Lambda_{S^c}}\widetilde F(x)\,d\mu_f(x)`$. Substituting into the sum identity gives

```math
|R^I|\int_{\Lambda_{S^c}}\widetilde F(x)\,d\mu_f(x)=\sum_{y\in R^I}F(y)=\sum_{y\in R^I}\overline{\Psi(y)}\,\Psi'(y).
```

Since $`0\in R`$, the set $`R^I`$ is nonempty, so $`|R^I|\ge 1`$. Dividing by $`|R^I|`$ yields the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L154-L163)

```lean
/-- The inner product, over the places dividing 𝔪, of the lifts of two functions Ψ, Ψ' on
(O_E/𝔪)^n is the mean over y ∈ (O_E/𝔪)^n of the conjugate of Ψ(y) times Ψ'(y). -/
lemma localInner_liftFn Ψ' : localInner 𝔪.places (𝔪.liftFn Ψ) (𝔪.liftFn Ψ') =
  star Ψ ⬝ᵥ Ψ' / Fintype.card (n → 𝔪.ResRing) := by
  let F := star Ψ * Ψ'
  have := (fourier_boxIndicator 0 0 (univ.sum F)
    (by simp [(AddGroup.addRight_bijective _).sum_comp])).symm.trans
    ((integral_finsetSum ⊤ fun y _ ↦ (isSchwartzBruhat_liftFn _ (F <| y + ·)).integrableOn
    continuous_one).trans (sum_eq_card_nsmul (𝔪.reduction_surjective.comp_left.forall.2 fun y ↦ by
    simpa [Pi.add_def, ← 𝔪.reduction_idem_mul (y _), ← map_add, -map_mul] using!
    setIntegral_add_mem (𝔪.liftFn F) (m := (y ·)) (by simp))))
  simp_all [localInner, F, dotProduct]
```
