---
type: lemma
title: "Inclusion of a principal congruence subgroup in the level defined by reduction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_of_subgroup, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.principalLevel_le_levelOfSubgroup"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "49-51"
  statement_hash: "a0d022b4b4b3"
  proof_hash: "499ca26fc9f2"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set. Write $`\mathcal O_E`$ for its ring of integers, $`\mathbb A_{E,f}`$ for its finite adele ring, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`G_f`$ be the group of matrices $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose for the involution induced by complex conjugation on $`E`$. Put $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$.

Let $`\mathfrak m`$ be a modulus with underlying nonzero ideal, also denoted $`\mathfrak m\subseteq\mathcal O_E`$. For each finite prime $`\mathfrak p`$ of $`E`$, if $`\mathfrak m\subseteq\mathfrak p`$, then $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$. Write $`\mathrm{red}_{\mathfrak m}`$ for the chosen ring homomorphism $`\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ extending quotient reduction on $`\mathcal O_E`$, and write also $`\mathrm{red}_{\mathfrak m}`$ for the homomorphism $`K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ obtained by applying it entrywise. For $`a\in\mathcal O_E`$ and $`H\leq\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$, let $`K(a)`$ be the principal congruence subgroup and $`K_{\mathfrak m}(H)`$ the [level cut out](../definitions/grh_level_of_subgroup.md) by $`H`$:

```math
K(a)=\{g\in K_0 : (g-1)_{ij}\in a\widehat{\mathcal O}_E\text{ for all }i,j\in n\},
\qquad
K_{\mathfrak m}(H)=\{g\in K_0 : \mathrm{red}_{\mathfrak m}(g)\in H\},
```

where $`a\widehat{\mathcal O}_E`$ uses the diagonal image of $`a`$. If $`a\in\mathfrak m`$, then $`K(a)\subseteq K_{\mathfrak m}(H)`$ as subgroups of $`G_f`$.

## Proof

If $`a\in\mathfrak m`$, then $`\mathrm{red}_{\mathfrak m}(a)=0`$, so $`\mathrm{red}_{\mathfrak m}`$ kills $`a\widehat{\mathcal O}_E`$. Hence every $`g\in K(a)`$ satisfies $`\mathrm{red}_{\mathfrak m}(g)=1\in H`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L49-L51)

```lean
lemma Modulus.principalLevel_le_levelOfSubgroup {a} {H : Subgroup (GL n 𝔪.ResRing)} (h :
  a ∈ 𝔪.ideal) : principalLevel n a ≤ 𝔪.levelOfSubgroup H := fun _ k ↦
  ⟨_, H.ker_le_comap _ (map_eq_one_of_principalLevel k (by simpa [← RingHom.mem_ker])), rfl⟩
```
