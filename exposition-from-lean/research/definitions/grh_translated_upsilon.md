---
type: definition
title: "Translation of the finite datum Υ by the twisted Weil action"
status: draft
depends_on: [grh_lift_weil_fin, grh_chain_char, grh_upsilon_y, grh_space_y, grh_row_index, grh_data_tame_char, grh_g_prod, grh_pair_weil_finite]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.translatedUpsilon"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "216-217"
  statement_hash: "a8591e2595ca"
  proof_hash: "cdbe87fdd0e5"
uses_definitions: []
---

## Statement

Fix parameters $`P`$ and admissible data $`D`$ for $`P`$. Write $`E`$ for the CM field of $`D`$. For each $`j\in\mathbb N`$, let $`I_j`$ be the basis index set and let $`Y_j`$ be the [chosen Hermitian space](grh_space_y.md) with its adelic frame. The index set $`I_j`$ consists of the [row indices](grh_row_index.md) $`I_Y`$ followed by $`j`$ blocks of $`t=5r`$ indices each.

Take a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, then a family $`y=(y_j)_{j\in\mathbb N}`$ with $`y_j\in G_f(E,I_j)`$ for every $`j`$, and then $`k\in\mathbb N`$. Here $`G_f(E,I_j)`$ consists of invertible $`I_j`$-indexed matrices $`M`$ over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`M^*M=1`$, with $`M^*`$ the conjugate transpose. The tame character data consist of a continuous circle-valued character of the norm-one adeles, trivial on the rational norm-one elements, together with a finite set $`Q`$ of finite places and residue-field characters $`\psi_w`$. The character has weight zero with tame part $`\psi`$, each $`\psi_w`$ is trivial outside $`Q`$, $`Q`$ is disjoint from its conjugate, and $`\prod_{w\in Q}q_w`$ is coprime to $`gN`$, where $`g`$ is the [product of the two primes](grh_g_prod.md), $`N`$ is the level prime, and $`q_w`$ is the residue-field cardinality.

Let $`H_k=\mathrm{Hom}(Y_k,Y_{k+1})`$ be the Hermitian Hom space with Gram matrix $`J_{k+1}\otimes J_k^{-T}`$ and adelic frame $`x_{k+1}\otimes x_k^{-T}`$, where $`J_j`$ and $`x_j`$ are the Gram matrix and frame of $`Y_j`$. Write $`\mathcal W_f(H_k)`$ for the complex linear span in the Weil model $`\mathcal S(H_k)`$ of the finite Heisenberg translates of its vacuum.

Let $`\mathfrak m=\mathfrak m_{\vartheta,1}`$ be the level modulus, the product of the chosen places and the places in $`Q`$. The [vacuum datum](grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,k}`$ in $`\mathcal W_f(H_k)`$ is obtained by applying the vacuum naming operator at the places dividing $`\mathfrak m`$ to the indicator of the single block inclusion matrix $`\binom{1}{0}`$ modulo $`\mathfrak m`$. This matrix has row set $`I_{k+1}`$ and column set $`I_k`$. The indicator takes value $`1`$ at the reduction of the first-summand inclusion matrix and $`0`$ at every other residue matrix. Its lift takes value $`0`$ on finite adelic matrices that are nonintegral at any place dividing $`\mathfrak m`$.

Let $`a=\mu^0_{k+1}\vartheta^{k+1}`$ be the [chain character](grh_chain_char.md), where the power uses the underlying automorphic character of $`\vartheta`$. Let $`\upsilon_{U(1)}`$ be the splitting character restricted to the norm-one ideles. With $`\omega^f_{a',b'}`$ denoting the [finite adelic Weil representation](grh_pair_weil_finite.md) of the pair $`(Y_k,Y_{k+1})`$ with characters $`a',b'`$, restricted to the two finite adelic factors and to $`\mathcal W_f(H_k)`$, we write $`y\cdot\Upsilon^Y_{\vartheta,k}\in\mathcal W_f(H_k)`$ for the element
```math
y\cdot\Upsilon^Y_{\vartheta,k}=
\omega^f_{a',b'}(y_k,y_{k+1})\,\Upsilon^Y_{\vartheta,k},\qquad
a'=a\,\upsilon_{U(1)}^{\lfloor |I_k|/2\rfloor},\quad
b'=a\,\upsilon_{U(1)}^{\lfloor |I_{k+1}|/2\rfloor}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L216-L217)

```lean
/-- For a tuple y of finite adelic group elements of the Y_k, the family of finite data Υ on
Hom(Y_k, Y_{k+1}) moved by y under the twisted Weil action. -/
def Data.translatedUpsilon ϑ (y : ∀ _, _) k :=
  liftWeilFin (D.chainChar ϑ (k + 1)) (y k, y _) (upsilonY ϑ k)
```
