---
type: lemma
title: "Splitting a descending convolution into consecutive blocks"
status: draft
source:
  kind: note
depends_on: [grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_desc_conv, grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "descConv_add"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "412-413"
  statement_hash: "4aa5266eca42"
  proof_hash: "50d70358ce95"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index type, and $`k_0\in\kappa`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{\ast\}`$. Write $`G=U(J_T)`$ for the subgroup of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and the split Gram matrix $`J_T`$ has $`T`$ as its middle block, identity blocks pairing the two outer copies of $`\{0,\dots,\varrho-1\}`$, and zero blocks elsewhere. Let $`\sigma=(\sigma_\ell)_{\ell\in\mathbb N}`$ be a sequence of measures on $`G`$, and suppose each $`\sigma_\ell`$ is s-finite.

Write $`*_m`$ for measure convolution on $`G`$. Write $`D(a,r)=\sigma_{a+r-1}\ast_m\cdots\ast_m\sigma_a`$ for the [descending convolution](../definitions/grh_desc_conv.md), so that $`D(a,0)=\delta_1`$ and $`D(a,r+1)=D(a+1,r)*_m\sigma_a`$, where $`\delta_1`$ is the Dirac measure at the group identity. Then for every $`i,j,a\in\mathbb N`$,

```math
D(a,i+j)=D(a+i,j)*_m D(a,i).
```

## Proof

Multiplication on $`G`$ is continuous by the place's topological ring structure, hence measurable for the Borel $`\sigma`$-algebra on $`G`$. Every $`D(b,r)`$ is s-finite by [part 6 of the convolution facts](grh_big_cell_measurable_and_conv_sfinite.md), since each $`\sigma_\ell`$ is s-finite. The induction in that result starts with the finite measure $`\delta_1`$ and uses closure under convolution. Indeed, for two s-finite measures, the product measure is the countable sum of products of their finite summands by monotone convergence in the iterated integral defining the product. Pushing those products forward by multiplication gives a countable sum of finite measures.

Induct on $`i`$, for all $`j`$ and $`a`$. For $`i=0`$ the identity is $`D(a,j)=D(a,j)*_m\delta_1`$, since convolution on the right with $`\delta_1`$ pushes the s-finite measure $`D(a,j)`$ forward by the identity map.

For the induction step, unfold $`D(a,(i+1)+j)`$ as $`D(a+1,i+j)*_m\sigma_a`$ and apply the induction hypothesis at $`a+1`$. The middle factor $`D(a+1,i)`$ is s-finite by part 6, and the right factor $`\sigma_a`$ is s-finite by hypothesis. Associativity and the defining recursion give

```math
\begin{aligned}
\bigl(D(a+i+1,j)*_m D(a+1,i)\bigr)*_m\sigma_a
&=D(a+i+1,j)*_m\bigl(D(a+1,i)*_m\sigma_a\bigr)\\
&=D(a+i+1,j)*_m D(a,i+1).
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L412-L413)

```lean
lemma descConv_add i j a : descConv σ a (i + j) = descConv σ (a + i) j ∗ₘ descConv σ a i := by
  fun_induction descConv <;> simp_all +arith [descConv, mconv_assoc]
```
