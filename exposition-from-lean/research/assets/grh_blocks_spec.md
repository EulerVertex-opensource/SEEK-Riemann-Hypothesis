---
type: lemma
title: "Integrality and block identities for an integral frame"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_semilocal_field, grh_integral_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralFrame.blocks_spec"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "147-150"
  statement_hash: "045776414b0b"
  proof_hash: "7e0e7c6c62df"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), with distinguished subring $`O\subseteq F`$. Let $`m,n,p`$ be finite index sets, and let $`A\in\mathrm{Fr}_O(m;n,p)`$ be an [integral frame](../definitions/grh_integral_frame.md) over $`F`$ with these index sets. Denote its blocks by $`K,L\in F^{m\times p}`$, $`I\in F^{m\times n}`$, $`K',L'\in F^{p\times m}`$, and $`I'\in F^{n\times m}`$, where the superscripts specify the row and column index sets. Every entry of each of $`L',I',K,L,K',I`$ lies in $`O`$. With $`1_X`$ denoting the identity matrix indexed by $`X`$ and each zero matrix having the shape of the product on its left, the following identities hold:

```math
\begin{aligned}
K'K&=1_p, & I'K&=0, & L'K&=0,\\
K'I&=0, & I'I&=1_n, & L'I&=0,\\
K'L&=0, & I'L&=0, & L'L&=1_p.
\end{aligned}
```

## Proof

This unfolds the definition of an integral frame: the column assembly $`P=(K\ I\ L)`$ and the row assembly $`Q`$ of $`K',I',L'`$ have entries in $`O`$, so each block does, and $`QP=1`$ on $`p\sqcup(n\sqcup p)`$. Choose a row block $`B'`$ of $`Q`$ and a column block $`C`$ of $`P`$ by their positions in the two assemblies. The corresponding block of $`QP=1`$ is $`B'C`$. It is the identity when the positions agree and zero otherwise, giving the nine identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L147-L150)

```lean
lemma IntegralFrame.blocks_spec : IsIntMatrix O A.L' ∧ IsIntMatrix O A.I' ∧ IsIntMatrix O A.K ∧
  IsIntMatrix O A.L ∧ IsIntMatrix O A.K' ∧ IsIntMatrix O A.I ∧ A.K' * A.K = 1 ∧ A.I' * A.K = 0 ∧
  A.L' * A.K = 0 ∧ A.K' * A.I = 0 ∧ A.I' * A.I = 1 ∧ A.L' * A.I = 0 ∧ A.K' * A.L = 0 ∧
  A.I' * A.L = 0 ∧ A.L' * A.L = 1 := A.7.rec (by simp_all [← ext_iff, IsIntMatrix])
```
