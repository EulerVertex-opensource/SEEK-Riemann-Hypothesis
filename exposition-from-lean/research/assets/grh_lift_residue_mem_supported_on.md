---
type: lemma
title: "Support of the chosen residue lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_residue, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftResidue_mem_supportedOn"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "191-191"
  statement_hash: "ce1a7f7b883a"
  proof_hash: "d0399f85e141"
---

## Statement

Let $`N`$ and $`I`$ be finite sets, and let $`E`$ be a CM number field. Let $`w\colon I\to\Sigma_f`$ be an injective map into the set $`\Sigma_f`$ of finite places of $`E`$, and suppose that $`\overline{w(i)}\ne w(j)`$ for every $`i,j\in I`$, where the bar denotes conjugation of finite places. For each finite place $`v`$, write $`E_v`$ for its completion and $`k_v`$ for its residue field. Given a family $`s=(s_i)_{i\in I}`$ with $`s_i\in\mathrm{GL}_N(k_{w(i)})`$, let $`g_s=\widetilde s_{w}\in K_0(E,N)`$ be the [chosen lift of the family of residue matrices](../definitions/grh_lift_residue.md). Here $`G_f(E,N)`$ is the unitary group of the identity form over the finite adeles of $`E`$, and $`K_0(E,N)`$ is its subgroup of matrices whose entries and inverse entries are integral at every finite place. Viewed in $`G_f(E,N)`$, the element $`g_s`$ has identity component in $`\mathrm{GL}_N(E_v)`$ at every finite place $`v`$ for which both $`v`$ and $`\bar v`$ lie outside $`w(I)`$.

## Proof

By definition, $`\widetilde s_{w}`$ is chosen from the existence of an element of $`K_0(E,N)`$ lying in the subgroup $`G_{f,w(I)}`$ of elements supported on $`w(I)`$ and its conjugate, with reductions $`s`$. Membership in $`G_{f,w(I)}`$ is part of that specification, and it means exactly that the component at every finite place $`v`$ with $`v,\bar v\notin w(I)`$ is the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L191-L191)

```lean
lemma liftResidue_mem_supportedOn : (liftResidue s).1 ∈ Gf.supportedOn n (.range w) := by grind
```
