---
type: lemma
title: "The inverse adelic frame on vectorized Hom matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_space_2, grh_space_hom, grh_mat_to_vec, grh_hom_at_point, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "x_inv_mulVec_matToVec"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "15-17"
  statement_hash: "6b4b5dfb5fe4"
  proof_hash: "9ad45cfd28db"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`R=\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`I`$ and $`I'`$ be finite index sets, let $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon':I'\to\mathbb Z^\times`$, and let $`V`$ and $`V'`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,\varepsilon)`$ and $`(E,I',\varepsilon')`$. Here such a space for $`(E,I,\varepsilon)`$ consists of a matrix $`J\in\mathrm{Mat}_{I\times I}(E)`$ and an invertible adelic matrix $`x\in\mathrm{GL}_I(R)`$ satisfying $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is the image of $`J`$ under the entrywise adelic embedding. The [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is diagonal with entries $`\varepsilon(i)`$ at every infinite place and is the identity at the finite places. Write $`x_V`$ and $`x_{V'}`$ for the two frames and $`X`$ for the adelic frame of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(V,V')`$ indexed by $`I'\times I`$.

For every $`w\in\mathrm{Mat}_{I'\times I}(R)`$, let $`\mathrm{vec}(w)(i',i)=w_{i'i}`$ be its [vectorization](../definitions/grh_mat_to_vec.md). Then, as functions from $`I'\times I`$ to $`R`$,

```math
X^{-1}\mathrm{vec}(w)=\mathrm{vec}_{V,V'}(w)=\mathrm{vec}(x_{V'}^{-1}wx_V),
```

where $`\mathrm{vec}_{V,V'}`$ denotes the [frame coordinates of a homomorphism](../definitions/grh_hom_at_point.md). The product on the left is matrix–vector multiplication, and the inverses are taken in the corresponding general linear groups.

## Proof

The inverse of the Hom frame is $`x_{V'}^{-1}\otimes x_V^{\mathsf T}`$, and the identity $`(A\otimes B^{\mathsf T})\mathrm{vec}(w)=\mathrm{vec}(AwB)`$, checked entrywise from the definitions of the Kronecker and matrix products over the commutative ring $`R`$, with $`A=x_{V'}^{-1}`$ and $`B=x_V`$, gives $`X^{-1}\mathrm{vec}(w)=\mathrm{vec}(x_{V'}^{-1}wx_V)`$, which is $`\mathrm{vec}_{V,V'}(w)`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L15-L17)

```lean
lemma x_inv_mulVec_matToVec {E ι ι'} [Field E] [CMType E] [Fintype ι] [Fintype ι'] {ε ε'} {V :
  Space E ι ε} {V' : Space E ι' ε'} w : (V.hom V').x⁻¹.1.mulVec (matToVec w) = V.homAtPoint V' w :=
  kronecker_mulVec_eq_matToVec ..
```
