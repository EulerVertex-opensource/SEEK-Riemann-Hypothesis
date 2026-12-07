---
type: definition
title: "Weyl element exchanging the first hyperbolic pairs"
status: draft
depends_on: [grh_weyl_on, grh_shape_2, grh_middle_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylElem"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "54-54"
  statement_hash: "2f7e6fbedaae"
  proof_hash: "ed6d81b1e0c2"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is distinguished. Put $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, the [middle index set](grh_middle_index.md), and let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$. With the basis indexed by the disjoint union of the $`e_a`$ for $`0\le a<\varrho`$, the middle indices $`I_{\mathrm{mid}}`$, and the $`e_a^*`$ for $`0\le a<\varrho`$, the [split Gram matrix](grh_split_gram.md) and its isometry group are

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},
\qquad
U(J_T)=\{g\in\mathrm{GL}_{2\varrho+|I_{\mathrm{mid}}|}(A)\mid g^{\mathrm H}J_Tg=J_T\},
```

where $`g^{\mathrm H}`$ denotes conjugate transpose.

For $`l\in\mathbb N`$ and $`p\colon\mathbb N\to A^\times`$, we write $`w_{T,l}(p)\in U(J_T)`$ for the Weyl element given by the matrix $`M(p)`$ whose columns are the following images of the basis vectors:

```math
\begin{aligned}
M(p)e_a &= \begin{cases}p(a)e_a^* & a< l,\\ e_a & l\le a,\end{cases} && (0\le a<\varrho),\\
M(p)e_a^* &= \begin{cases}\overline{p(a)}^{-1}e_a & a< l,\\ e_a^* & l\le a,\end{cases} && (0\le a<\varrho),\\
M(p)b_j &= b_j && (j\in I_{\mathrm{mid}}),
\end{aligned}
```

where $`b_j`$ is the middle basis vector indexed by $`j`$ and the coefficients are viewed in $`A`$. The inverse in the second line is the multiplicative inverse of a unit. The inverse of $`w_{T,l}(p)`$ is given by the matrix $`M(\bar p)`$, where $`\bar p(a)=\overline{p(a)}`$, and one has $`M(p)M(\bar p)=M(\bar p)M(p)=I`$ and $`M(p)^{\mathrm H}J_TM(p)=J_T`$. Thus $`l=0`$ gives the identity, and $`l\ge\varrho`$ exchanges all $`\varrho`$ hyperbolic pairs with the indicated coefficients.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L54-L54)

```lean
/-- The Weyl element w_p of length l: e_a ↦ p_a e*_a and e*_a ↦ e_a/p̄_a on the first l
hyperbolic pairs, fixing the other basis vectors. -/
def weylElem (p : ℕ → Aˣ) : T.G := weylOn (· < l) (p ·)
```
