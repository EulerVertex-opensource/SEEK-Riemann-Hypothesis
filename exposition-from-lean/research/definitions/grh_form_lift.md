---
type: definition
title: "The chosen bilinear theta lift on spaces of automorphic forms"
status: draft
depends_on: [grh_space_form, grh_lift_bilin, grh_rapid_functions, grh_space_2, grh_theta_kernel, grh_space_height, grh_space_quot_measure, grh_space_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "formLift"
  module: "Lib.Weil.Lift.Arrow"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Arrow.lean"
  lines: "19-21"
  statement_hash: "34debd66de2d"
  proof_hash: "9c50ba9f6c84"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$. These space data each consist of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is the prescribed sign diagonal at every infinite place and the identity at the finite places. Write $`G_V=G_{V,\infty}\times G_{V,f}`$ for the corresponding adelic unitary group of $`V=S,T`$, and $`\Gamma_V`$ for the image of its rational unitary group under the adelic embedding conjugated by $`x^{-1}`$. Let $`X`$ be a complex Banach space. A [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$ supplies a representation $`\omega`$ of $`G_S\times G_T`$ by bounded complex-linear operators on $`X`$, with jointly continuous action, and a bounded complex-linear functional $`\theta:X\to\mathbb C`$. The function $`(g,h)\mapsto\theta(\omega(g,h)\varphi)`$ is invariant under left translation by $`\Gamma_S\times\Gamma_T`$ for every $`\varphi\in X`$.

Take any functions $`e:G_{S,\infty}\to\mathbb C`$ and $`e':G_{T,\infty}\to\mathbb C`$. For $`a=e`$ on $`S`$ or $`a=e'`$ on $`T`$, a form in $`\mathcal A(V,a)`$ is a bounded continuous function $`F:G_V\to\mathbb C`$ that is left $`\Gamma_V`$-invariant and right invariant under some open subgroup of $`G_{V,f}`$. It also satisfies the following identity for every $`z\in G_V`$ if $`a`$ is integrable with respect to the archimedean measure used by the right convolution $`R_\infty`$.

```math
\int_{G_{V,\infty}} a(u)F\bigl(z(u,1)\bigr)\,du=F(z).
```

Let $`A_V=\{f:G_V\to\mathbb C\}`$, with pointwise complex vector space operations, and let $`R_S=\mathcal A^{\mathrm{rd}}(S)\subseteq A_S`$ be the subspace of [rapidly decaying automorphic functions](grh_rapid_functions.md). Its elements satisfy the same continuity and invariance conditions as above and, for every $`B\in\mathbb N`$, admit a real constant $`C`$ such that $`|f(g)|\mathrm{ht}_S(g)^B\le C`$ for every $`g\in G_S`$, where $`\mathrm{ht}_S`$ is the [height](grh_space_height.md). Write $`i_S:\mathcal A(S,e)\hookrightarrow A_S`$ and $`i_T:\mathcal A(T,e')\hookrightarrow A_T`$ for the form inclusions, and $`j_S:R_S\hookrightarrow A_S`$ for the rapid-function inclusion. Let $`r_S:A_S\to R_S`$ and $`r_T:A_T\to \mathcal A(T,e')`$ be fixed chosen complex-linear left inverses of $`j_S`$ and $`i_T`$. Thus $`r_Sj_S=\mathrm{id}_{R_S}`$ and $`r_Ti_T=\mathrm{id}_{\mathcal A(T,e')}`$.

We write $`\Theta^{\mathrm{form}}_K`$ for the complex-bilinear map $`X\times \mathcal A(S,e)\to \mathcal A(T,e')`$, equivalently a linear map from $`X`$ into the space of linear maps from $`\mathcal A(S,e)`$ to $`\mathcal A(T,e')`$, given by

```math
\Theta^{\mathrm{form}}_K(\varphi,y)
= r_T\!\left(h\longmapsto\int_{G_S}
\theta\bigl(\omega(g,h)\varphi\bigr)\,\bigl(r_S(i_S(y))\bigr)(g)\,d\mu_S(g)\right),
```

where $`\mu_S`$ is the [cutoff-weighted quotient measure](grh_space_quot_measure.md) and $`h`$ ranges over $`G_T`$. The integral is the [bilinear theta lift](grh_lift_bilin.md) $`\Theta_K`$ evaluated on $`\varphi`$ and the rapid function $`r_S(i_S(y))`$. [The integrand is integrable for each](../assets/grh_integrable_theta_mul.md) $`h`$. If the underlying function of $`y`$ already lies in $`R_S`$ and its ordinary [theta lift](grh_space_lift.md) is a form of type $`e'`$ on $`T`$, the two left inverse identities give that form as the value of $`\Theta^{\mathrm{form}}_K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Arrow.lean#L19-L21)

```lean
/-- A chosen bilinear map (φ, y) ↦ L_φ y to forms of type e' on T, equal to `Space.lift`
when y is rapid and its lift is such a form. -/
def formLift : X →ₗ[ℂ] S.Form e →ₗ[ℂ] T.Form e' := (K.liftBilin.compl₂
  (S.rapidFunctions.1.subtype.leftInverse ∘ₗ Submodule.subtype _)).compr₂ (Submodule.subtype
  _).leftInverse
```
