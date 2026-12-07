---
type: lemma
title: "Principal congruence invariance of algebraic level forms"
status: draft
source:
  kind: note
depends_on: [grh_level_space_level_of_apply, grh_mem_level_of]
uses_definitions: [grh_level_of_2, grh_place_at, grh_level_places, grh_level_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.algFormRep_eq_self_of_mem"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "83-84"
  statement_hash: "bc66966a76e5"
  proof_hash: "af756705aaf9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) on $`E`$. Write $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ for the disjoint union of its chosen and twist index sets and $`w_i`$ for the corresponding finite places, the [combined family of level places](../definitions/grh_place_at.md). The family $`(w_i)_{i\in I}`$ is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j\in I`$.

Write $`G_f`$ for the finite adelic unitary group of the identity Hermitian form and $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ for its integral subgroup. For each $`i`$, let $`\mathbf k_{w_i}`$ be the residue field at $`w_i`$, and let $`r:K_0\to\prod_{i\in I}\mathrm{GL}_n(\mathbf k_{w_i})`$ be simultaneous reduction at these places. For a subgroup $`J`$ of this product, write $`K_J=r^{-1}(J)`$, viewed as a subgroup of $`G_f`$.

Let $`H\le\prod_{i\in I}\mathrm{GL}_n(\mathbf k_{w_i})`$, let $`\chi:H\to(\mathbb C,\cdot,1)`$ be a monoid homomorphism, and let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places. Let $`R_{\kappa,e}`$ be the right-translation representation on the algebraic forms of weight $`(\kappa,e)`$ for the standard definite space $`I_n`$. Let $`\phi\in\mathcal A_{\kappa,e}`$ be an [algebraic form with level character](../definitions/grh_level_form.md) $`\chi`$ for $`\mathsf P`$ and $`H`$, so its underlying algebraic form $`f`$ satisfies $`R_{\kappa,e}(g)f=\chi(r(g))f`$ for every $`g\in K_H`$, with $`r(g)`$ viewed as an element of $`H`$. Then for every $`k\in G_f`$ such that $`k\in K_{\{1\}}`$, one has
```math
R_{\kappa,e}(k)f=f.
```

## Proof

An element $`k\in K_{\{1\}}`$ lies in $`K_0`$ with $`r(k)=1\in H`$, so $`k\in K_H`$ and the level relation gives $`R_{\kappa,e}(k)f=\chi(1_H)f=f`$, since a monoid homomorphism sends $`1_H`$ to $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L83-L84)

```lean
lemma LevelForm.algFormRep_eq_self_of_mem {k} (hk : k ∈ levelOf S.placeAt ⊥) :
  algFormRep κ e k φ.1 = φ.1 := by simp [levelSpace_levelOf_apply φ.2 _ 1 (mem_levelOf.1 hk).2]
```
