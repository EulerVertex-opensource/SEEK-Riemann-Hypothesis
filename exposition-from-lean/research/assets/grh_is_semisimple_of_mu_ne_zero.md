---
type: lemma
title: "A nonzero Hall Möbius value implies semisimplicity"
status: draft
source:
  kind: note
depends_on: [grh_crapo_complementation]
uses_definitions: [grh_moebius]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.isSemisimple_of_mu_ne_zero"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "71-75"
  statement_hash: "2389c3b4def7"
  proof_hash: "4729f2fc8f24"
---

## Statement

Let $`k`$ be a finite field, let $`V`$ be a finite-dimensional $`k`$-vector space, and let $`g\colon V\to V`$ be a $`k`$-linear endomorphism. Write $`[g]`$ for its similarity class and $`\mu`$ for the complex-valued [Hall Möbius function](../definitions/grh_moebius.md), the inverse of the constant-one function under the Hall induction product. If $`\mu([g])\ne 0`$, then $`g`$ is semisimple, that is, $`V`$ is a semisimple $`k[X]`$-module with $`X`$ acting by $`g`$.

## Proof

Let $`L=\mathrm{Lat}(g)`$ be the lattice of $`g`$-stable subspaces of $`V`$, ordered by inclusion, and put $`m(W)=\mu([g|_W])`$ for $`W\in L`$, where $`g|_W`$ is the restriction of $`g`$ to $`W`$. The lattice is finite because $`V`$ is a finite set. Its bottom and top are $`0`$ and $`V`$, its meet is intersection, and its join is subspace sum. For $`A,B,C\in L`$ with $`A\subseteq C`$, the modular identity is $`(A+B)\cap C=A+(B\cap C)`$. Indeed, if $`a+b\in C`$ with $`a\in A`$ and $`b\in B`$, then $`a\in C`$ and hence $`b\in C`$. The reverse inclusion follows from $`A\subseteq C`$.

Fix $`X\in L`$ with $`X\ne 0`$. The inclusion $`X\hookrightarrow V`$ intertwines $`g|_X`$ and $`g`$. Taking inverse images under this inclusion gives a bijection from the members of $`L`$ contained in $`X`$ to the $`g|_X`$-stable subspaces of $`X`$. Under the bijection, the corresponding restrictions are intertwined by the inclusion onto its image, so they have the same similarity class by the equality of similarity classes under an intertwining isomorphism. This is the reindexing of a sum over invariant subspaces by inverse image. Applying the sum of Hall Möbius values over invariant subspaces to $`g|_X`$ therefore gives

```math
\sum_{\substack{W\in L\\W\subseteq X}} m(W)
= (1_{\mathrm{Hall}})([g|_X])
=0.
```

The last equality uses that the Hall multiplicative identity is the constant-one function restricted to the dimension-zero classes and that $`\dim_k X>0`$. At the top of $`L`$, the canonical isomorphism from the top subspace to $`V`$ intertwines the restricted endomorphism and $`g`$, so $`m(V)=\mu([g])\ne 0`$.

Thus [Crapo's complementation criterion for finite modular lattices](grh_crapo_complementation.md) applies and gives a complement in $`L`$ for every $`W\in L`$. Such a complement is a $`g`$-stable subspace $`U`$ with $`W\cap U=0`$ and $`W+U=V`$. Since an endomorphism is semisimple when every stable subspace has a stable complement, this gives the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L71-L75)

```lean
lemma isSemisimple_of_mu_ne_zero (h : moebius (simClassOf g) ≠ 0) : g.IsSemisimple :=
  isSemisimple_iff'.2
  (@crapo_complementation _ _ _ ⟨(sup_inf_le_assoc_of_le ·.1)⟩ fintypeStableSubspace _ (fun X n ↦ by
  simpa +contextual [n, by simpa using sum_comap (g := endOnSub X) X.1.subtype (by aesop)]
    using! sum_inverse_constOne (g := endOnSub X)) (by rwa [simClassOf_eq_of_equiv topEquiv]))
```
