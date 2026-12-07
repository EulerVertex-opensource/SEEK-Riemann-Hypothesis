---
type: lemma
title: "Standard level index of a subgroup defined by reduction"
status: draft
source:
  kind: note
depends_on: [grh_reduction_k0_surjective]
uses_definitions: [grh_std_level_index, grh_level_of_subgroup]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.stdLevelIndex_levelOfSubgroup"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "57-59"
  statement_hash: "9be6822b3781"
  proof_hash: "4364e54aafa0"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set. Let $`\mathfrak m`$ be a nonzero ideal of the ring of integers $`\mathcal O_E`$ such that, for every nonzero prime ideal $`\mathfrak p`$ of $`\mathcal O_E`$, the inclusion $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$. Let $`K_0`$ be the stabilizer of the standard integral lattice $`\widehat{\mathcal O}_E^{\,n}`$ in the finite adelic unitary group for the identity form, and let $`\mathrm{red}_{\mathfrak m}:K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ be the reduction homomorphism. For each subgroup $`H\leq\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$, let $`K_{\mathfrak m}(H)`$ be the [level cut out](../definitions/grh_level_of_subgroup.md) by $`H`$, the image of $`\mathrm{red}_{\mathfrak m}^{-1}(H)`$ under the inclusion of $`K_0`$ into the finite adelic unitary group. Then

```math
[K_0:K_{\mathfrak m}(H)\cap K_0]=[\mathrm{GL}_n(\mathcal O_E/\mathfrak m):H].
```

Each index is the number of left cosets when finite and is defined to be zero when infinite.

## Proof

Because the inclusion $`K_0\hookrightarrow G_f`$ into the finite adelic unitary group is injective, the subgroup of $`K_0`$ corresponding to $`K_{\mathfrak m}(H)\cap K_0`$ is $`L=\mathrm{red}_{\mathfrak m}^{-1}(H)`$. Since $`E`$ is a CM number field, $`n`$ is a finite index set, and $`\mathfrak m`$ is a nonzero ideal of $`\mathcal O_E`$ such that $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$ for every nonzero prime ideal $`\mathfrak p`$, [surjectivity of reduction](grh_reduction_k0_surjective.md) on $`K_0`$ applies and shows that $`\mathrm{red}_{\mathfrak m}\colon K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ is a surjective homomorphism. Consequently, $`kL\mapsto\mathrm{red}_{\mathfrak m}(k)H`$ is a bijection between the left coset sets $`K_0/L`$ and $`\mathrm{GL}_n(\mathcal O_E/\mathfrak m)/H`$. So the two indices agree, also under the convention that an infinite index is $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L57-L59)

```lean
lemma Modulus.stdLevelIndex_levelOfSubgroup {H : Subgroup (GL n 𝔪.ResRing)} :
  stdLevelIndex (𝔪.levelOfSubgroup H) = H.index := by
  simp [relIndex, subgroupOf, comap_map_eq, index_comap_of_surjective]
```
