---
type: definition
title: "Normalized archimedean projection of the adelic unitary group"
status: draft
depends_on: [grh_filling_g_2, grh_a, grh_cm_type_2, grh_basis_scale_gl, grh_filling_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.adelicToInf"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "205-206"
  statement_hash: "a79eed0bee67"
  proof_hash: "dbb722855c6f"
uses_definitions: []
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](grh_cm_type_2.md). Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$ and let $`N`$ be its level. Let $`V_E^\infty`$ be the set of infinite places of $`E`$. The [adele ring](grh_a.md) is $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, and $`a\mapsto a_v`$ is the evaluation at the complex coordinate at $`v`$.

For a commutative ring $`R`$ with involution, write $`J_R(t)`$ for the split Gram matrix with identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$, middle block $`\mathrm{diag}(I_\kappa,-t)`$ on $`X_0\oplus\langle z\rangle`$, and all other blocks zero. Write $`U(J)`$ for the group of invertible matrices satisfying $`g^*Jg=J`$, where $`g^*`$ is transpose followed by entrywise involution. Then the [unitary group of the filling form](grh_filling_g_2.md) over $`\mathbb A_E`$ is $`G(\mathbb A_E)=U(J_{\mathbb A_E}(N))`$, with $`N`$ viewed in the adele ring, and $`G_1=U(J_{\mathbb C}(1))`$.

For each $`v\in V_E^\infty`$, let $`\mathrm{diag}(\lambda_v)`$ be the [diagonal matrix of normalized basis scales](grh_basis_scale_gl.md) at $`v`$. Its diagonal entries are $`s_v(a)`$ on $`e_a`$, $`1`$ on $`\kappa`$, $`1/\sqrt N`$ on $`z`$, and $`s_v(a)^{-1}`$ on $`e_a^*`$, where $`s_v(a)=\kappa_v^{\varrho-a}/\sqrt N`$ for $`a\in\{0,\dots,\varrho-1\}`$, with $`\kappa_v`$ the [real number attached](grh_filling_kappa.md) to $`v`$. These entries are [nonzero](../assets/grh_basis_scale_ne_zero.md). Moreover, by [the Gram identity for the normalized basis scales](../assets/grh_gram_basis_scale_gl.md), $`\mathrm{diag}(\lambda_v)^*J_{\mathbb C}(N)\mathrm{diag}(\lambda_v)=J_{\mathbb C}(1)`$.

We write $`g\mapsto g_\infty`$ for the group homomorphism from $`G(\mathbb A_E)`$ to $`\prod_{v\in V_E^\infty}G_1`$ given, for each $`g\in G(\mathbb A_E)`$ and each $`v\in V_E^\infty`$, by

```math
\bigl(g_\infty\bigr)_v
= \mathrm{diag}(\lambda_v)^{-1}\,g_v\,\mathrm{diag}(\lambda_v),
```

where $`g_v`$ applies $`a\mapsto a_v`$ to every matrix entry. The coordinate projection commutes with the involutions, and [the split Gram matrix is preserved by entrywise ring maps](../assets/grh_map_split_gram_rat_middle.md), which identifies the evaluated Gram matrix with $`J_{\mathbb C}(N)`$. Thus the entrywise map is the entrywise homomorphism of unitary groups into $`U(J_{\mathbb C}(N))`$, and conjugation by $`\mathrm{diag}(\lambda_v)^{-1}`$ is the inverse of the conjugation isomorphism from $`G_1`$ to that group. The identity and multiplication laws hold coordinatewise because both maps preserve them and the product group uses pointwise multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L205-L206)

```lean
/-- The homomorphism from the adelic unitary group to the product of copies of G₁, taking each
infinite component and conjugating by the diagonal rescaling matrix there. -/
def adelicToInf : S.G (𝔸 E) →* type_of% y := .pi fun v ↦ .comp
  (U.conj _ (S.gram_basisScaleGL v)).symm (U.map (evalInf v) (h := map_splitGram_ratMiddle ..))
```
