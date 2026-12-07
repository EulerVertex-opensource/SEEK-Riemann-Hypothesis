---
type: lemma
title: "Action of the split Gram matrix on a vector"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_e_star]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "splitGram_mulVec"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "15-16"
  statement_hash: "1631ca3cef8c"
  proof_hash: "4143c67afaa9"
---

## Statement

Let $`F`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index type, and $`k_0\in\kappa`$. Put $`A=\mathrm{Fin}(\varrho)`$, $`M=\kappa\sqcup\{\ast\}`$, and $`I=A\sqcup(M\sqcup A)`$. Write $`\iota_L`$, $`\iota_M`$, and $`\iota_R`$ for the canonical injections of the three blocks into $`I`$. Let $`T`$ be any $`M\times M`$ matrix over $`F`$, and let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`I`$ with identity blocks in the $`(L,R)`$ and $`(R,L)`$ positions, $`T`$ in the $`(M,M)`$ position, and zero blocks elsewhere. For every $`v:I\to F`$, write $`v_L=v\circ\iota_L`$, $`v_M=v\circ\iota_M`$, and $`v_R=v\circ\iota_R`$. Then
```math
J_Tv=v_R\oplus\bigl(Tv_M\oplus v_L\bigr),
```
where $`\oplus`$ combines functions on disjoint summands in the indicated order.

## Proof

By the definitions of $`J_T`$ and of the hyperbolic Gram matrix $`J_{\varrho,T}`$, the blocks of $`J_T`$, in the order $`L,M,R`$, are
```math
J_T=\begin{pmatrix}0&0&I_A\\0&T&0\\I_A&0&0\end{pmatrix},
```
where $`(I_A)_{ab}=\delta_{ab}`$, with $`\delta_{ab}=1`$ if $`a=b`$ and $`0`$ otherwise. By definition of the matrix-vector product, $`(J_Tv)(i)=\sum_{j\in I}(J_T)_{ij}v(j)`$. The three images of the canonical injections partition $`I`$, so this sum is the sum over the three column blocks. In a left-block row indexed by $`a\in A`$, the left and middle column blocks contribute zero, and the right block contributes $`\sum_{b\in A}\delta_{ab}v_R(b)=v_R(a)`$. In a middle-block row indexed by $`m\in M`$, the outer column blocks contribute zero, and the middle block contributes $`\sum_{n\in M}T_{mn}v_M(n)=(Tv_M)(m)`$. In a right-block row indexed by $`a\in A`$, the middle and right column blocks contribute zero, and the left block contributes $`\sum_{b\in A}\delta_{ab}v_L(b)=v_L(a)`$. Each identity-block sum reduces to the term $`b=a`$ since all other summands vanish. If $`\varrho=0`$, both outer blocks have no rows, and the middle-block calculation still applies. Thus the two vectors agree at every index of $`I`$, which gives the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L15-L16)

```lean
lemma splitGram_mulVec v : T.splitGram *ᵥ v =
  (v <| eStar ·) ⊕ᵥ (T *ᵥ (v <| inr <| inl ·) ⊕ᵥ (v <| inl ·)) := funext (by simp [splitGram])
```
