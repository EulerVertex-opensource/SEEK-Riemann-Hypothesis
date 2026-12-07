---
type: definition
title: "Complex-valued functions on matrix similarity classes"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "25-26"
  statement_hash: "f450a4482a0c"
  proof_hash: "bf129348c2a8"
---

## Statement

Let $`k`$ be a field. Let $`\mathrm{Sim}(k)`$ be the set of similarity classes of pairs $`(n,A)`$, where $`n\in\mathbb N`$ and $`A`$ is a $`k`$-linear endomorphism of $`k^n`$, with $`k^n`$ realized as the space of functions $`\{0,\dots,n-1\}\to k`$. The size $`n=0`$ is included. Two pairs $`(n,A)`$ and $`(m,B)`$ are identified when there exists a $`k`$-linear isomorphism $`e:k^n\to k^m`$ satisfying $`e\circ A\circ e^{-1}=B`$.

We write $`\mathrm{Hall}(k)`$ for the space of all functions $`F:\mathrm{Sim}(k)\to\mathbb C`$. It has the pointwise abelian group and complex vector space operations and the product topology induced by the usual topology on $`\mathbb C`$. This topology is Hausdorff and makes $`\mathrm{Hall}(k)`$ a topological additive group.

For any finite-dimensional $`k`$-vector space $`V`$ and any $`k`$-linear endomorphism $`g`$ of $`V`$, choosing a basis of $`V`$ identifies $`V`$ with $`k^{\dim_k V}`$ and yields a similarity class $`[g]\in\mathrm{Sim}(k)`$ independent of the choice of basis; two endomorphisms $`g`$ on $`V`$ and $`g'`$ on $`V'`$ have $`[g]=[g']`$ if and only if there is a $`k`$-linear isomorphism $`e:V\xrightarrow{\sim}V'`$ with $`e\circ g=g'\circ e`$. The dimension $`\dim c\in\mathbb N`$ of a class $`c=[(n,A)]\in\mathrm{Sim}(k)`$ is well-defined as $`n`$, since isomorphic $`k`$-vector spaces have the same dimension, and satisfies $`\dim[g]=\dim_k V`$.

We equip $`\mathrm{Hall}(k)`$ with the Hall (parabolic-induction) multiplication $`*`$ and unit $`1`$:

- **Multiplication.** For $`F,H\in\mathrm{Hall}(k)`$ and any $`k`$-linear endomorphism $`g`$ of a finite-dimensional $`k`$-vector space $`V`$,

  $`\displaystyle (F*H)([g])=\sum_{W} F([g|_W])\,H([g_{V/W}]),`$

  where $`W`$ ranges over all $`g`$-stable subspaces of $`V`$ (subspaces $`W\subseteq V`$ satisfying $`g(W)\subseteq W`$), $`g|_W`$ is the restriction of $`g`$ to $`W`$, and $`g_{V/W}`$ is the endomorphism induced by $`g`$ on $`V/W`$. For a general field $`k`$, this sum is taken over its support $`\{W:F([g|_W])\,H([g_{V/W}])\ne 0\}`$ when that support is finite, and is defined to be $`0`$ otherwise. When $`k`$ is finite, $`V`$ is finite, so the set of $`g`$-stable subspaces of $`V`$ is finite and the sum is an ordinary finite sum. In all cases the value depends only on $`[g]`$: an intertwining isomorphism $`e:V\xrightarrow{\sim}V'`$ induces a bijection $`W\mapsto e(W)`$ between $`g`$-stable and $`g'`$-stable subspaces intertwining $`g|_W`$ with $`g'|_{e(W)}`$ and $`g_{V/W}`$ with $`g'_{V'/e(W)}`$.

- **Unit.** The unit $`1\in\mathrm{Hall}(k)`$ is the indicator function of the unique dimension-$`0`$ similarity class (represented by the unique endomorphism of the zero space $`k^0`$):

  $`\displaystyle 1(c)=\begin{cases}1 & \text{if }\dim c=0,\\ 0 & \text{otherwise.}\end{cases}`$

When $`k`$ is finite, the multiplication $`*`$ and unit $`1`$, together with the pointwise $`\mathbb C`$-vector space operations, make $`\mathrm{Hall}(k)`$ a commutative associative unital $`\mathbb C`$-algebra (so finite products over finite index sets are well-defined and independent of order, with the empty product equal to $`1`$):

- **Distributivity and $`\mathbb C`$-bilinearity** follow directly from the linearity of the finite sum over $`g`$-stable subspaces in each factor.
- **Unit laws.** In $`(1*F)([g])`$, the factor $`1([g|_W])`$ is nonzero (and equal to $`1`$) only when $`\dim_k W=0`$, i.e., $`W=0`$; then $`V/0\cong V`$ intertwines $`g_{V/0}`$ with $`g`$, so only $`W=0`$ contributes and gives $`F([g])`$. Symmetrically, in $`(F*1)([g])`$, the factor $`1([g_{V/W}])`$ is nonzero (and equal to $`1`$) only when $`\dim_k(V/W)=0`$, i.e., $`W=V`$; then $`g|_V=g`$, so only $`W=V`$ contributes and gives $`F([g])`$.
- **Associativity.** Expanding $`((F*H)*L)([g])`$ sums over pairs $`U\subseteq W`$ of $`g`$-stable subspaces of $`V`$ (as $`g|_W`$-stable subspaces of $`W`$ are the $`g`$-stable subspaces of $`V`$ contained in $`W`$), while expanding $`(F*(H*L))([g])`$ sums over $`g`$-stable $`U\subseteq V`$ and $`g_{V/U}`$-stable subspaces $`\overline{W}\subseteq V/U`$. Under the bijection $`W\mapsto W/U`$ between $`g`$-stable subspaces $`W\supseteq U`$ and $`g_{V/U}`$-stable subspaces of $`V/U`$, one has $`(g_{V/U})|_{W/U}=g_{W/U}`$, and the canonical isomorphism $`(V/U)/(W/U)\cong V/W`$ intertwines the induced endomorphisms, so both sides equal $`\sum_{U\subseteq W} F([g|_U])\,H([g_{W/U}])\,L([g_{V/W}])`$.
- **Commutativity.** Every endomorphism $`g`$ of a finite-dimensional $`k`$-vector space $`V`$ is similar to its dual (transpose) $`g^*:V^*\to V^*`$. Indeed, viewing $`V`$ as a finite-dimensional, hence torsion, $`k[X]`$-module via $`X\cdot v=g(v)`$, the structure theorem over the principal ideal domain $`k[X]`$ decomposes $`V`$ into a finite direct sum of cyclic modules $`A_i=k[X]/(p_i)`$ with $`p_i\ne 0`$. On each summand $`A=k[X]/(p)`$ of dimension $`d=\deg p`$, if $`d=0`$ then $`A=0`$, while if $`d\ge 1`$ the $`k`$-linear functional $`\ell:A\to k`$ taking the coefficient of $`X^{d-1}`$ in the remainder modulo $`p`$ satisfies $`\ell(a\cdot\overline{X}^{d-1-m})\ne 0`$ for every nonzero $`a\in A`$ represented by a polynomial of degree $`m< d`$; hence $`(a,b)\mapsto\ell(ab)`$ is a nondegenerate $`k`$-bilinear form on $`A`$ with $`\ell((Xa)b)=\ell(a(Xb))`$, inducing an isomorphism $`A\xrightarrow{\sim}A^*`$ intertwining multiplication by $`X`$ with its dual. Summing these isomorphisms and transporting along the decomposition gives $`[g]=[g^*]`$. For each $`g`$-stable subspace $`W\subseteq V`$, its annihilator $`W^\perp=\{\varphi\in V^*:\varphi|_W=0\}`$ is $`g^*`$-stable, and $`W\mapsto W^\perp`$ is a bijection between $`g`$-stable subspaces of $`V`$ and $`g^*`$-stable subspaces of $`V^*`$ (its inverse is the pre-annihilator, since $`V`$ is finite-dimensional). The dual of the quotient map $`V\twoheadrightarrow V/W`$ maps $`(V/W)^*`$ isomorphically onto $`W^\perp`$ intertwining $`(g_{V/W})^*`$ with $`g^*|_{W^\perp}`$, so $`[g^*|_{W^\perp}]=[(g_{V/W})^*]=[g_{V/W}]`$; the dual of the inclusion $`W\hookrightarrow V`$ maps $`V^*`$ onto $`W^*`$ with kernel $`W^\perp`$ intertwining $`g^*`$ with $`(g|_W)^*`$, so $`[g^*_{V^*/W^\perp}]=[(g|_W)^*]=[g|_W]`$. Replacing $`g`$ by $`g^*`$ in $`(H*F)([g])`$ and reindexing by $`W\mapsto W^\perp`$ yields

```math
(H*F)([g])=(H*F)([g^*])=\sum_{W} H([g^*|_{W^\perp}])\,F([g^*_{V^*/W^\perp}])=\sum_{W} H([g_{V/W}])\,F([g|_W])=(F*H)([g]).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L25-L26)

```lean
/-- The complex functions on similarity classes of square matrices over k of all sizes; the
product is induction, (F∗H)(g) = ∑ F(g|W)H(g|V/W) over the g-stable subspaces W. -/
@[implicit_reducible] def Hall := SimClass k → ℂ deriving AddCommGroup, Module ℂ, TopologicalSpace,
    T2Space, IsTopologicalAddGroup
```
