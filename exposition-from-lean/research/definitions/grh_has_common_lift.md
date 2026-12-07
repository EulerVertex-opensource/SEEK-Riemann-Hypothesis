---
type: definition
title: "Common virtual-character lift under descent"
status: draft
depends_on: [grh_descends_to]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasCommonLift"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "234-234"
  statement_hash: "bdd1ca2ff076"
  proof_hash: "5755c6ef18c7"
---

## Statement

Let $`k`$ and $`k'`$ be fields with a specified $`k`$-algebra structure on $`k'`$. Let $`Z`$ be a commutative semiring with a specified algebra map $`Z\to\mathbb C`$, and let $`n`$ be a finite index set. Let $`F`$ and $`F'`$ be complex-valued functions on similarity classes of square matrices of all sizes over $`k`$ and $`k'`$, respectively. These classes include singular matrices.

Set $`\Gamma=\mathrm{Gal}(k'/k)`$, the group of $`k`$-algebra automorphisms of $`k'`$, and set $`E=\mathrm{GL}_n(k')\rtimes\Gamma`$, where $`\Gamma`$ acts entrywise on matrices. Write $`\pi:E\to\Gamma`$ for the projection. For $`K=k`$ or $`K=k'`$, write $`\iota_K:K\to k'`$ for the specified algebra map when $`K=k`$ and the identity when $`K=k'`$. Let $`j_K:\mathrm{GL}_n(K)\to E`$ map $`\gamma`$ to $`(\iota_K(\gamma),1)`$, with $`\iota_K`$ applied entrywise.

We say that $`F`$ and $`F'`$ have a common virtual-character lift (a common $`Z`$-lift, in size $`n`$) if there exists a function $`\Phi:E\to\mathbb C`$ in the $`Z`$-linear span of the characters of finite-dimensional complex representations of $`E`$ such that $`\Phi`$ [descends](grh_descends_to.md) both to $`F`$ over $`k`$ and to $`F'`$ over $`k'`$. The span consists of finite linear combinations with coefficients acting through $`Z\to\mathbb C`$. For either pair $`(K,X)=(k,F)`$ or $`(k',F')`$, descent means that for every $`\sigma\in\Gamma`$ satisfying

```math
\iota_K(K)=\{a\in k':\sigma(a)=a\},
```

and for every $`s\in E`$ and $`\gamma\in\mathrm{GL}_n(K)`$, the two equalities $`\pi(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=j_K(\gamma)`$ imply $`\Phi(s)=X([\gamma])`$, where $`[\gamma]`$ is the similarity class of the linear endomorphism represented by $`\gamma`$. Here $`\mathrm{ord}(\sigma)`$ is the order of $`\sigma`$, taken to be $`0`$ for an element of infinite order, so the power in that case is $`s^0=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L234-L234)

```lean
/-- Some Z-combination Φ of characters of GL_n(k') ⋊ Gal(k'/k) descends, in the sense of
`DescendsTo`, both to F over k and to F' over k'. -/
def HasCommonLift := ∃ Φ ∈ virtualChars Z (GalSemidirect k k' n), DescendsTo Φ F ∧ DescendsTo Φ F'
```
