---
type: lemma
title: "Decomposition groups above auxiliary split places lie in the prescribed subgroup"
status: draft
source:
  kind: note
depends_on: [grh_decomp_group_spec, grh_frobenius_spec]
uses_definitions: [grh_is_pro_galois, grh_split_places, grh_is_place_over_2, grh_is_local_galois]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces.decompGroup_le"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "128-130"
  statement_hash: "411fa3302710"
  proof_hash: "f3741476884b"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`K`$ be a number field with a chosen embedding into $`\Omega`$, and let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Let $`m,N\in\mathbb N`$ with $`m\ne 0`$, let $`I\subseteq G`$, let $`B`$ be a valuation subring of $`\Omega`$, let $`U`$ be an open normal subgroup of $`G`$, and let $`\iota`$ be an arbitrary index type. Given a [splitting datum](../definitions/grh_split_places.md) $`s\in\mathrm{Split}_\iota(m,N,I,U)`$, with places $`v_i`$, valuation subrings $`A_i`$ and Frobenius elements $`\varphi_i`$, and an index $`i\in\iota`$, suppose that $`B`$ lies over the finite place $`v_i`$ of $`K`$. This means that for every $`x\in\mathcal O_K`$, the valuation of the image of $`x`$ in $`\Omega`$ associated to $`B`$ is strictly less than $`1`$ if and only if $`x`$ belongs to the prime ideal defining $`v_i`$. Then the decomposition group $`D_B`$ of $`B`$, namely its stabilizer under the action of $`G`$ on valuation subrings, is contained in $`U`$.

## Proof

Since $`B`$ and $`A_i`$ both lie over $`v_i`$, we have $`B=g\cdot A_i`$ for some $`g\in G`$, and $`\psi=g\varphi_ig^{-1}`$ is a $`q_{v_i}`$-Frobenius at $`B`$. It lies in $`U`$ because $`\varphi_i\in U`$ and $`U`$ is normal. The datum also gives $`I_B\le U`$, since $`N\notin v_i`$.

To conclude that $`D_B\le U`$, we apply [the local decomposition-group specification](grh_decomp_group_spec.md) to the number field $`K`$ embedded in $`\Omega`$, the profinite Galois group $`G`$ of $`\Omega/K`$, the finite place $`v_i`$ of $`K`$, and the valuation subring $`B`$ lying over $`v_i`$. This shows that $`D_B`$ (with the subspace topology) is a [local Galois group](../definitions/grh_is_local_galois.md) at $`B`$ over its fixed field $`F=\Omega^{D_B}`$ and that the residue field of $`B\cap F`$ has cardinality $`q_{v_i}`$. Since $`\psi`$ is a $`q_{v_i}`$-Frobenius at $`B`$, we have $`\psi\in D_B`$, so $`\psi`$ is an arithmetic Frobenius at $`B`$ for $`D_B`$ over $`F`$. Moreover, $`I_B\le D_B`$ by definition, so the inertia group of $`B`$ in $`D_B`$ equals $`I_B`$. By [the local Frobenius and density theorem](grh_frobenius_spec.md) applied to the local Galois group $`D_B=\mathrm{Gal}(\Omega/F)`$ at $`B`$ and $`\psi`$, the map $`(n,\gamma)\mapsto\psi^n\gamma`$ from $`\mathbb N\times I_B`$ to $`D_B`$ has dense range in $`D_B`$. Since $`U`$ is an open subgroup of the topological group $`G`$, it is also closed in $`G`$ (its complement is a union of open cosets), so $`D_B\cap U`$ is closed in $`D_B`$. Every product $`\psi^n\gamma`$ ($`n\in\mathbb N`$, $`\gamma\in I_B`$) lies in $`D_B\cap U`$ because $`\psi\in U`$, $`I_B\le U`$, and $`U`$ is a subgroup. Hence the closure of this dense subset, namely all of $`D_B`$, is contained in $`D_B\cap U`$, giving $`D_B\le U`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L128-L130)

```lean
lemma SplitPlaces.decompGroup_le {i} (h : IsPlaceOver B (s.v i)) : decompGroup G B ≤ U :=
  h.decompGroup_le (((s.isPlaceOver i).exists_smul G h).choose_spec ▸ (s.isFrob i).1.conj _) U.1.2
  (s.inertiaGroup_le (s.level_notMem i) h) (U.2.1 _ (s.isFrob i).2 _)
```
