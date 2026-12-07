---
type: lemma
title: "Action of a Heisenberg element on a vector"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_elem, grh_e_star, grh_eichler_map, grh_split_gram, grh_floor_of, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heisenbergElem_mulVec"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "127-130"
  statement_hash: "5abf5b5b8a92"
  proof_hash: "173c59780c1e"
---

## Statement

Let $`A`$ be a commutative ring with involution $`r\mapsto\bar r`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\rho-1\}`$, $`M=\kappa\sqcup\{z\}`$, and $`I=F\sqcup(M\sqcup F)`$. Write $`i_a`$ and $`i_a^*`$ for the copies of $`a\in F`$ in the first and last blocks of $`I`$, respectively. The floor function on $`I`$ sends $`i_b`$ and $`i_b^*`$ to $`b`$, the middle index $`z`$ to $`\rho`$, and the middle indices in $`\kappa`$ to $`\rho+1`$.

Let $`T`$ be an $`M\times M`$ matrix over $`A`$, and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), with block rows $`(0,0,1_F)`$, $`(0,T,0)`$, and $`(1_F,0,0)`$ in the order of the three blocks of $`I`$. Fix $`a\in F`$ and assume that $`J_T`$ is Hermitian and invertible. Put $`I_{>a}=\{i\in I\mid a+1\le\mathrm{fl}(i)\}`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). For every pair $`p=(f,\beta)`$ with $`f:I_{>a}\to A`$ and $`\bar\beta=-\beta`$, and every $`w:I\to A`$, let $`v\in A^I`$ be the extension of $`f`$ by zero. Set $`h(y,w)=\sum_{i\in I}\overline{y(i)}(J_Tw)(i)`$ and write $`E_i`$ for the coordinate vector with entry $`1`$ at $`i`$ and $`0`$ elsewhere. The underlying matrix of the [Heisenberg element](../definitions/grh_heisenberg_elem.md) $`\nu_a(p)\in U(J_T)`$ acts by

```math
\nu_a(p)w = w+w(i_a^*)v+\bigl((\beta-\tau h(v,v))w(i_a^*)-h(v,w)\bigr)E_{i_a}.
```

## Proof

By definition the underlying matrix of $`\nu_a(p)`$ is the [Eichler matrix](../definitions/grh_eichler_map.md) $`\mathrm{Eich}_{J_T}(E_{i_a},-v,c)`$ with $`c=\tau h(v,v)-\beta`$, which acts by $`w\mapsto w+h(-v,w)E_{i_a}-h(E_{i_a},w)(-v+cE_{i_a})`$. Substituting $`h(E_{i_a},w)=(J_Tw)(i_a)=w(i_a^*)`$, from the hyperbolic pairing, and $`h(-v,w)=-h(v,w)`$ gives the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L127-L130)

```lean
@[local simp ↓] lemma heisenbergElem_mulVec w : let v := inclMatrix A (↑) *ᵥ p.1; heisenbergElem
    (T := T) a p *ᵥ w = w + w (eStar a) • v + ((p.2 - τ * star v ⬝ᵥ T.splitGram *ᵥ v) * w
    (eStar a) - star v ⬝ᵥ T.splitGram *ᵥ w) • Pi.single (inl
    a) 1 := by simp [heisenbergElem, eichlerMap_mulVec, -eichlerMap]; module
```
