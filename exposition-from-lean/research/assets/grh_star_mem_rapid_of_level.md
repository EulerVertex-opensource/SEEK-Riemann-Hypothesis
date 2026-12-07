---
type: lemma
title: "Pointwise complex conjugation preserves rapid decay and principal level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rapid_of_level, grh_space_is_rapid, grh_principal_level, grh_rapid_functions, grh_space_2, grh_space_height, grh_space_move, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "star_mem_rapidOfLevel"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "92-93"
  statement_hash: "d81c04545fdf"
  proof_hash: "a9c5a16c9fb8"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`I`$ be a finite index set and $`s:I\to\mathbb Z^\times=\{1,-1\}`$. Write $`G=G(E,s)=G_\infty\times G_f`$, where $`G_\infty`$ is the product, over the infinite places of $`E`$, of the complex unitary groups of $`\mathrm{diag}(s)`$, and $`G_f`$ is the unitary group of the identity matrix over the finite adeles of $`E`$. Let $`V=(J,x)`$ be an [adelic Gram point](../definitions/grh_space_2.md) for the standard form over $`E`$, so $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A_E}x=J_{s,\mathbb A_E}`$, with $`J_{\mathbb A_E}`$ the adelic image of $`J`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A_E}`$ has matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Let $`a\in\mathcal O_E`$ and $`F:G\to\mathbb C`$. The [principal level](../definitions/grh_principal_level.md) $`K(a)`$ is the subgroup of $`G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ consisting of matrices whose difference from the identity has entries in $`a\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. For a subgroup $`K\subseteq G_f`$, having level $`K`$ means $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and every $`g\in G`$. Membership in $`R^{\mathrm{lev}}(V,a)`$ [↗](../definitions/grh_rapid_of_level.md) means that $`F`$ is continuous, is left invariant under the rational subgroup $`\Gamma_V=x^{-1}U(J)(E)x`$, has level $`K`$ for some open subgroup $`K\subseteq G_f`$, satisfies

```math
\forall B\in\mathbb N\;\exists C\in\mathbb R\;\forall g\in G,\qquad |F(g)|\,\mathrm{ht}_V(g)^B\le C,
```

and has level $`K(a)`$. Here $`\mathrm{ht}_V(g)`$ is the [height](../definitions/grh_space_height.md), the reciprocal of the [first minimum](../definitions/grh_first_minimum.md) $`\lambda_{V\cdot g}`$ for the [translated space](../definitions/grh_space_move.md) $`V\cdot g=(J,xg)`$, with the convention $`0^{-1}=0`$.

If $`F\in R^{\mathrm{lev}}(V,a)`$, then the pointwise conjugate $`\overline F`$, defined by $`\overline F(g)=\overline{F(g)}`$, also lies in $`R^{\mathrm{lev}}(V,a)`$.

## Proof

By the definition of $`R^{\mathrm{lev}}(V,a)`$, the hypothesis gives $`V`$-automorphy, the rapid decay bounds, and invariance under the restriction of the finite right-translation representation to $`K(a)`$. The [subspace of rapidly decaying automorphic functions](../definitions/grh_rapid_functions.md) $`\mathcal A^{\mathrm{rd}}(V)`$ consists of functions that are $`V`$-automorphic and satisfy the rapid decay condition relative to $`V`$. The invariant subspace consists of functions fixed by every $`k\in K(a)`$, whose action sends $`F`$ to the function $`g\mapsto F(g(1,k))`$.

Complex conjugation is continuous, and applying it to the left-invariance equations for $`F`$ gives the corresponding equations for $`\overline F`$. The open subgroup witnessing the level condition for $`F`$ witnesses it for $`\overline F`$ by conjugating each right-invariance equation. Thus $`\overline F`$ is $`V`$-automorphic.

Fix $`B\in\mathbb N`$ and take a real bound $`C`$ supplied by the [rapid decay condition relative](../definitions/grh_space_is_rapid.md) to $`V`$ for $`F`$ at this exponent. Since complex conjugation preserves absolute value, for every $`g\in G`$ we have

```math
|\overline F(g)|\,\mathrm{ht}_V(g)^B
=|F(g)|\,\mathrm{ht}_V(g)^B\le C.
```

Thus the same bound works for $`\overline F`$ at each exponent. Finally, for every $`k\in K(a)`$ and every $`g\in G`$, the principal-level invariance of $`F`$ gives

```math
\overline F(g(1,k))=\overline{F(g(1,k))}=\overline{F(g)}=\overline F(g).
```

These properties put $`\overline F`$ in both subspaces defining $`R^{\mathrm{lev}}(V,a)`$, hence in their intersection.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L92-L93)

```lean
lemma star_mem_rapidOfLevel (h : F ∈ rapidOfLevel V a) :
    star F ∈ rapidOfLevel V a := h.imp (.imp .conj (by simp [IsRapid])) (congr(star $(· ·)))
```
