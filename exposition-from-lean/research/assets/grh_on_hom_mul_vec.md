---
type: lemma
title: "The adelic unitary action on Hom matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_mat_to_vec, grh_vec_to_mat, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_mulVec"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "104-104"
  statement_hash: "6cee0f7d8a5f"
  proof_hash: "26ee90cffd29"
---

## Statement

Let $`E`$ be a CM number field. Let $`I`$ and $`J`$ be finite index sets, and let $`s_1\colon I\to\mathbb Z^\times`$ and $`s'\colon J\to\mathbb Z^\times`$ be sign functions. Write $`\mathbb A_E=\bigl(\prod_{v\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$. For a sign function $`s`$ on a finite index set $`L`$, let $`G(E,s)`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ at the infinite places and the unitary group of the identity matrix over $`\mathbb A_{E,f}`$. As in the [definition of the underlying adelic matrix](../definitions/grh_g_mat.md), write an element $`q`$ of this group also for its associated matrix over $`\mathbb A_E`$.

Let $`p=(g,h)\in G(E,s_1)\times G(E,s')`$ and let $`x\colon J\times I\to\mathbb A_E`$. Write $`X=\mathrm{vec}^{-1}(x)`$ for [the matrix](../definitions/grh_vec_to_mat.md) of $`x`$, so $`X_{ij}=x(i,j)`$, and $`\mathrm{vec}(Y)(i,j)=Y_{ij}`$ for the [vectorization](../definitions/grh_mat_to_vec.md). Let $`\rho_{\mathrm{Hom}}\colon G(E,s_1)\times G(E,s')\to G(E,s'\otimes s_1)`$ be the Hom-action homomorphism, where $`(s'\otimes s_1)(i,j)=s'(i)s_1(j)`$. The underlying adelic matrix of $`\rho_{\mathrm{Hom}}(p)`$ is the Kronecker product $`h\otimes(g^{-1})^{\mathsf T}`$ with rows and columns indexed by $`J\times I`$. This matrix satisfies

```math
\rho_{\mathrm{Hom}}(p)\,x
=\mathrm{vec}\!\left(h\,X\,g^{-1}\right),
```

where the product on the left is matrix-vector multiplication indexed by $`J\times I`$.

## Proof

By definition, the matrix of $`\rho_{\mathrm{Hom}}(p)`$ is the Kronecker product $`h\otimes(g^{-1})^{\mathsf T}`$ of adelic matrices. The standard identity $`(A\otimes B^{\mathsf T})x=\mathrm{vec}(A\mathrm{vec}^{-1}(x)B)`$, checked entrywise from the definitions of the Kronecker product and of matrix multiplication over the commutative ring $`\mathbb A_E`$, applied with $`A=h`$ and $`B=g^{-1}`$, gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L104-L104)

```lean
/-- The image of a pair (g, h) in the unitary group of Hom(S,T) acts on an adelic vector x, read
as an n′ × n matrix, by x ↦ hxg⁻¹. -/
lemma G.onHom_mulVec x : (onHom p).mat *ᵥ x = matToVec (p.2.mat * vecToMat x * p.1⁻¹.mat) := by simp
```
