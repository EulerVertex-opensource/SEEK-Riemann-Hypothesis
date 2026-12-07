---
type: lemma
title: "Action on the level space through reduction"
status: draft
source:
  kind: note
depends_on: [grh_mem_level_of]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "levelSpace_levelOf_apply"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "182-183"
  statement_hash: "01856901b3e8"
  proof_hash: "3d43b172883f"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite matrix index set, and let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family of finite places of $`E`$ indexed by an arbitrary set $`\iota`$. Write $`k_{w_i}`$ for the residue field of the ring of integers of the completion at $`w_i`$. Let $`G_f`$ be the unitary group of the identity form over the finite adeles of $`E`$, and put $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. Set $`P=\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$ and let $`\mathrm{red}_{\mathbf w}:K_0\to P`$ be the simultaneous reduction at each $`w_i`$.

Let $`A`$ be a commutative ring, $`W`$ an $`A`$-module, and $`\pi`$ an $`A`$-linear representation of $`G_f`$ on $`W`$. Let $`H\le P`$ and let $`\chi:H\to(A,\cdot,1)`$ be a monoid homomorphism. Put $`L=\{g\in K_0:\mathrm{red}_{\mathbf w}(g)\in H\}`$, viewed as a subgroup of $`G_f`$, and let $`\mathrm{red}_{\mathbf w}|_L:L\to H`$ be the restriction of $`\mathrm{red}_{\mathbf w}`$ to $`L`$ with codomain $`H`$. Suppose $`v\in W`$ belongs to the level submodule for $`L`$ and $`\chi\circ\mathrm{red}_{\mathbf w}|_L`$, meaning that $`\pi(g)v=(\chi\circ\mathrm{red}_{\mathbf w}|_L)(g)\cdot v`$ for every $`g\in L`$. Then for every $`k\in K_0`$ and every $`x\in H`$ whose image in $`P`$ equals $`\mathrm{red}_{\mathbf w}(k)`$, one has

```math
\pi(k)v=\chi(x)\cdot v.
```

## Proof

Since $`\mathrm{red}_{\mathbf w}(k)`$ is the image of $`x\in H`$, we have $`k\in L`$ and $`\mathrm{red}_{\mathbf w}|_L(k)=x`$, so the level condition gives $`\pi(k)v=\chi(x)\cdot v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L182-L183)

```lean
lemma levelSpace_levelOf_apply {v} (hv : v ∈ levelSpace π _ (χ.comp (levelOf.reduction ..))) k (x :
  H) (e : Kf.reduceFamily w k = x.1) : π k v = χ x • v := by cases x; aesop (add simp mem_levelOf)
```
