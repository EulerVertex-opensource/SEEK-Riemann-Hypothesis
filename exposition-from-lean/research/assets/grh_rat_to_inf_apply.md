---
type: lemma
title: "Matrix entries of the rational-to-archimedean unitary map"
status: draft
source:
  kind: note
depends_on: [grh_adelic_to_inf_apply]
uses_definitions: [grh_rat_to_inf, grh_basis_scale, grh_filling_2, grh_to_adele_2, grh_adelic_to_inf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratToInf_apply"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "323-324"
  statement_hash: "b2c181652507"
  proof_hash: "f808db696a17"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$, with prime $`N`$. The matrix index set is $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\})`$, where $`\{0,\ldots,\varrho-1\}`$ is empty when $`\varrho=0`$. Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic pairs, identity Gram matrix on the $`\kappa`$-summand, and Gram entry $`-N`$ at $`z`$. Write $`G_1`$ for the corresponding complex unitary group with Gram entry $`-1`$ at $`z`$.

For every $`\gamma\in G_S(E)`$, every infinite place $`v`$ of $`E`$, and all $`i,j\in I`$, the $`v`$-component of the [rational-to-infinite-places image](../definitions/grh_rat_to_inf.md) $`\gamma_\infty`$, viewed as a matrix in $`G_1`$, has entry

```math
\bigl((\gamma_\infty)_v\bigr)_{ij}
=\Phi_v(\gamma_{ij})\,\frac{\lambda_v(j)}{\lambda_v(i)},
```

where $`\lambda_v(i)\in\mathbb C`$ is the [scale of the normalized basis](../definitions/grh_basis_scale.md) at $`v`$. Division is totalized in $`\mathbb C`$, with $`x/0=0`$.

## Proof

Fix $`\gamma`$, $`v`$, $`i`$, and $`j`$, and let $`A=\iota(\gamma)\in G_S(\mathbb A_E)`$ be its image under the diagonal homomorphism into the adelic group. This homomorphism is the entrywise homomorphism of unitary groups induced by the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$. Since it applies the ring map entrywise, $`A_{ij}=\iota(\gamma_{ij})`$. The first component of $`\iota`$ is the function $`x\mapsto (w\mapsto\Phi_w(x))`$. Thus, writing $`\mathrm{pr}_\infty`$ for the projection of the adele ring onto its product of archimedean factors, we have

```math
\mathrm{pr}_\infty(A_{ij})(v)=\Phi_v(\gamma_{ij}).
```

By definition, $`\gamma_\infty=A_\infty`$, the [normalized archimedean projection](../definitions/grh_adelic_to_inf.md) of $`A`$. Applying the [entry formula for the normalized archimedean projection](grh_adelic_to_inf_apply.md) to $`A`$ at $`v,i,j`$ gives

```math
\bigl((A_\infty)_v\bigr)_{ij}
=\mathrm{pr}_\infty(A_{ij})(v)\,\frac{\lambda_v(j)}{\lambda_v(i)}.
```

Substituting the archimedean component of $`A_{ij}`$ yields the claimed formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L323-L324)

```lean
@[simp] lemma ratToInf_apply : (S.ratToInf γ v).1 i j =
  Φ v (γ.1 i j) * (S.basisScale v j / S.basisScale v i) := adelicToInf_apply ..
```
