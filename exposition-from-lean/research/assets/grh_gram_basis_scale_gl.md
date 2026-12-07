---
type: lemma
title: "The scaled basis has the normalized split Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_basis_scale_gl, grh_basis_scale, grh_filling_kappa, grh_filling_g, grh_rat_middle, grh_middle_gram, grh_split_gram]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.gram_basisScaleGL"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "187-188"
  statement_hash: "dcf8b93feaa1"
  proof_hash: "7af78cb5aa00"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), with embeddings $`\Phi_v`$ for the infinite places $`v`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$ with prime $`N`$, and let $`v`$ be an infinite place of $`E`$. Let $`\kappa_v=\mathrm{Re}\bigl(g\Phi_v(\varpi)/(2\pi i)\bigr)`$ be the [real number](../definitions/grh_filling_kappa.md) at $`v`$, with $`g=g_0g_1`$ the [product of the level primes](../definitions/grh_filling_g.md), and let $`\mathrm{diag}(\lambda_v)`$ be the [diagonal matrix of normalized basis scales](../definitions/grh_basis_scale_gl.md), with $`\lambda_v(e_a)=\kappa_v^{\varrho-a}/\sqrt N`$, $`\lambda_v(x_i)=1`$ on $`\kappa`$, $`\lambda_v(z)=1/\sqrt N`$ and $`\lambda_v(e_a^*)=\lambda_v(e_a)^{-1}`$ (the [basis scales](../definitions/grh_basis_scale.md)). Then
```math
\mathrm{diag}(\lambda_v)^*\,J_{T_{S,\mathbb C}}\,\mathrm{diag}(\lambda_v)=J_{T_1},
```
where $`T_{S,\mathbb C}=\mathrm{diag}(I_\kappa,-N)`$ is the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md) over $`\mathbb C`$, $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the [middle Gram matrix](../definitions/grh_middle_gram.md) for $`N=1`$, $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, and $`^*`$ is the conjugate transpose.

## Proof

The scales $`\lambda_v(i)`$ are nonzero real numbers, so $`\mathrm{diag}(\lambda_v)^*=\mathrm{diag}(\lambda_v)`$ and the entry of the left side at $`(i,j)`$ is $`\lambda_v(i)\,(J_{T_{S,\mathbb C}})_{ij}\,\lambda_v(j)`$. It vanishes wherever $`J_{T_{S,\mathbb C}}`$ does. On the diagonal of the $`\kappa`$ block it equals $`1`$; at the pairing entries of $`e_a`$ and $`e_a^*`$ it equals $`\lambda_v(e_a)\lambda_v(e_a)^{-1}=1`$; and at $`z`$ it equals $`N^{-1/2}(-N)N^{-1/2}=-1`$, since $`N>0`$. These are the entries of $`J_{T_1}`$.

## Formalization

```lean
lemma gram_basisScaleGL : (S.basisScaleGL v).1ᴴ * (S.ratMiddle ℂ).splitGram * (S.basisScaleGL v).1 =
  (𝔰.middleGram 1).splitGram :=
```
