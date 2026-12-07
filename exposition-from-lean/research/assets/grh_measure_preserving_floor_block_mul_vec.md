---
type: lemma
title: "Volume preservation by the principal block on indices of floor at least ℓ"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_of, grh_place_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measurePreserving_floor_block_mulVec"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "345-349"
  statement_hash: "883f46beb407"
  proof_hash: "d02b74305c82"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology and a measure space structure. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$, and fix $`\ell\in\mathbb N`$. Assume that $`A`$ carries a [place structure](../definitions/grh_place_2.md) for the given topology and measure. Put $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ and let $`I`$ consist of $`I_{\mathrm{mid}}`$ and the two families of indices $`e_{a+1}`$ and $`e^*_{a+1}`$ for $`0\le a<\varrho`$. Let $`T\in\mathrm{Mat}_{I_{\mathrm{mid}}\times I_{\mathrm{mid}}}(A)`$ and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), the extension to $`I`$ with middle block $`T`$ and identity blocks pairing the two hyperbolic index families. Take $`s\in U(J_T)`$, the group of invertible matrices with $`s^*J_Ts=J_T`$, where $`*`$ on matrices denotes conjugate transpose. Assume that $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ assigns $`a`$ to $`e_{a+1}`$ and $`e^*_{a+1}`$, $`\varrho`$ to $`z`$, and $`\varrho+1`$ to each index in $`\kappa`$. Let $`I_{\ge\ell}=\{i\in I:\ell\le\mathrm{fl}(i)\}`$. If $`s`$ lies in the floor subgroup $`H_\ell`$, meaning that $`s_{ij}=\delta_{ij}`$ for every $`i\in I`$ and every $`j\in I`$ with $`\mathrm{fl}(j)<\ell`$, then multiplication by the principal block $`B=(s_{ij})_{i,j\in I_{\ge\ell}}`$ defines a measurable map $`x\mapsto Bx`$ on $`A^{I_{\ge\ell}}`$ whose pushforward of the product volume measure equals that same measure.

## Proof

The columns of $`s`$ of floor below $`\ell`$ are identity columns, so $`s`$ is block triangular with diagonal blocks $`\mathrm{Id}`$ and $`B`$, and $`\det s=\det B`$. Taking determinants in $`s^*J_Ts=J_T`$ and cancelling the unit $`\det J_T`$ gives $`\overline{\det B}\det B=1`$. Put $`d=\det B`$. Since $`\bar d d=1`$ and $`A`$ is commutative, $`d`$ is a unit with inverse $`\bar d`$. The modulus of the [place structure](../definitions/grh_place_2.md) is multiplicative and invariant under involution, so $`\mathrm{mod}_A(d)^2=\mathrm{mod}_A(\bar d d)=1`$. Thus $`\mathrm{mod}_A(d)=1`$ in $`[0,\infty]`$. Each coordinate of $`x\mapsto Bx`$ is a finite sum of continuous functions $`x\mapsto B_{ij}x_j`$, so the map is continuous and hence Borel measurable. For the product volume $`\mu`$ on $`A^{I_{\ge\ell}}`$, the determinant scaling axiom applies to $`B`$ because $`I_{\ge\ell}`$ is finite and $`d`$ is a unit. It gives $`(x\mapsto Bx)_*\mu=\mathrm{mod}_A(d)^{-1}\mu=\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L345-L349)

```lean
lemma measurePreserving_floor_block_mulVec [H : IsHermUnit T.splitGram] (h : s ∈ GT l) :
  MeasurePreserving (s.1.1.toSquareBlockProp (l ≤ floorOf ·) *ᵥ ·) := measurePreserving_mulVec _
  (by simpa [U.det, twoBlockTriangular_det' s.1.1 (l ≤ floorOf ·) (by grind [one_apply_ne]), show
  toSquareBlockProp s.1.1 (¬l ≤ floorOf ·) = toBlock 1 _ _ by ext; apply h; grind]
  using (det (H.2.map detMonoidHom) s).2.1)
```
