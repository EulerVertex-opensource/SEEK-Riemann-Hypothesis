---
type: lemma
title: "Inclusion of a principal congruence subgroup in a level defined by residue reduction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_of_2, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "principalLevel_le_levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "133-134"
  statement_hash: "3c72581e983a"
  proof_hash: "7c0dcb767159"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set for the rows and columns of the matrices, and let $`a\in\mathcal O_E`$. Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Put $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$, where $`g^*`$ is conjugate transpose for the CM involution on the finite adeles, and put $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Let $`K(a)`$ be the principal congruence subgroup of $`K_0`$ consisting of matrices whose entries in $`g-I_n`$ all belong to $`a\widehat{\mathcal O}_E`$, with $`a`$ embedded diagonally.

Let $`\iota`$ be any index set, let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family of finite places of $`E`$, and let $`H`$ be a subgroup of $`\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$, where $`k_v`$ is the residue field of the completion of $`E`$ at $`v`$. Write $`K(\mathbf w,H)`$ for the [congruence level subgroup](../definitions/grh_level_of_2.md) of $`G_f`$ consisting of the elements of $`K_0`$ whose tuple of reductions at the places $`w_i`$ belongs to $`H`$. If $`a\in\mathfrak p_{w_i}`$ for every $`i\in\iota`$, where $`\mathfrak p_v\subseteq\mathcal O_E`$ is the prime ideal corresponding to $`v`$, then
```math
K(a)\subseteq K(\mathbf w,H).
```

## Proof

If $`g\in K(a)`$, the entries of $`g-I_n`$ lie in $`a\widehat{\mathcal O}_E`$, and $`a\in\mathfrak p_{w_i}`$ reduces to $`0`$ in $`k_{w_i}`$, so $`\mathrm{red}_{w_i}(g)=1`$ for every $`i\in\iota`$. Since $`H`$ contains the identity, $`g\in K(\mathbf w,H)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L133-L134)

```lean
lemma principalLevel_le_levelOf (h : ∀ i, a ∈ (w i).1) : principalLevel n a ≤ levelOf w H :=
  fun _ k ↦ ⟨_, H.ker_le_comap _ (funext fun _ ↦ map_eq_one_of_principalLevel k (by aesop)), rfl⟩
```
