---
type: lemma
title: "Composition law for the action of a theta kernel"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kernel_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kernel.ω_ω"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "57-57"
  statement_hash: "a40ac6263550"
  proof_hash: "96bf8365ffbf"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ and $`n'`$ be finite index sets. Write $`I`$ for the set of infinite places of $`E`$ and $`G_f(E,m)`$ for the group of invertible matrices indexed by $`m\times m`$ over the finite adeles of $`E`$ that satisfy $`g^*g=1`$. Let $`\kappa:I\to(\mathbb N\to\mathbb N)`$ and $`e,e_a:I\to\mathbb Z`$ be arbitrary. Let $`K\le G_f(E,n)`$ be any subgroup, let $`S`$ be a complex vector space, and let $`k\in\mathcal K^{n,n'}_{\kappa,e,e_a}(K,S)`$ be an [abstract theta kernel](../definitions/grh_kernel_2.md) with representation $`\omega_k`$. For every $`p,q\in G_f(E,n)\times G_f(E,n')`$ and every $`\Phi\in S`$,
```math
\omega_k(p)\bigl(\omega_k(q)\Phi\bigr)=\omega_k(pq)\Phi,
```
where $`pq`$ is the componentwise product.

## Proof

Since $`\omega_k`$ is a representation, $`\omega_k(pq)=\omega_k(p)\,\omega_k(q)`$; evaluate at $`\Phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L57-L57)

```lean
@[local simp] lemma Kernel.ω_ω p q Φ : k.ω p (k.ω q Φ) = k.ω (p * q) Φ := by simp
```
