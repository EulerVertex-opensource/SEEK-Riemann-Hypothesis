---
type: lemma
title: "Lifting invertible matrices modulo a CM modulus with prescribed adelic support"
status: draft
source:
  kind: note
depends_on: [grh_reduction_surjective, grh_disjoint_places_star]
uses_definitions: [grh_supported_on, grh_modulus_places, grh_modulus_residue]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_reductionK₀_eq"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "24-32"
  statement_hash: "73bc7d1ef9ec"
  proof_hash: "97a567ca6802"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for every finite place $`w`$, if $`\mathfrak m\subseteq w`$ then $`\mathfrak m\nsubseteq\bar w`$. Here finite places are identified with their nonzero prime ideals, and $`\bar w`$ denotes the complex conjugate of $`w`$. Put $`S=\mathrm{places}(\mathfrak m)=\{w:\mathfrak m\subseteq w\}`$, the set of places dividing $`\mathfrak m`$, and $`\bar S=\{\bar w:w\in S\}`$.

Write $`\mathbb A_{E,f}`$ for the finite adeles, $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`G_f=\{u\in\mathrm{GL}_n(\mathbb A_{E,f}):u^*u=I_n\}`$, where $`u^*`$ is the conjugate transpose for the CM involution. Set $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ be the chosen reduction homomorphism, and write also $`\mathrm{red}_{\mathfrak m}\colon K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ for the map obtained by applying it to each matrix entry.

For every $`g\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ there exists $`k\in K_0`$ such that $`k_w=I_n`$ at every finite place $`w\notin S\cup\bar S`$ and $`\mathrm{red}_{\mathfrak m}(k)=g`$. Here $`k_w`$ is the component of $`k`$ in $`\mathrm{GL}_n(E_w)`$, with $`E_w`$ the completion of $`E`$ at $`w`$.

## Proof

Lift $`g`$ entrywise to a matrix $`M`$ over $`\widehat{\mathcal O}_E`$. For $`w\in S`$, the component $`M_w`$ has invertible reduction modulo $`w`$, so $`M_w\in\mathrm{GL}_n(\mathcal O_w)`$. Since $`S\cap\bar S=\varnothing`$, the element with component $`M_w`$ at $`w\in S`$, its conjugate inverse transpose at $`\bar w`$, and $`I_n`$ elsewhere lies in $`K_0`$. It agrees with $`M`$ at the places dividing $`\mathfrak m`$, so it reduces to $`g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L24-L32)

```lean
/-- Every g in GL_n(O_E/𝔪) is the reduction modulo 𝔪 of an element of K₀ supported on the places
dividing 𝔪 and their conjugates. -/
lemma exists_reductionK₀_eq (g : GL n 𝔪.ResRing) : ∃ k, ↑k ∈ Gf.supportedOn n 𝔪.places ∧
  𝔪.reductionK₀ k = g := by
  choose M hM using (𝔪.reduction_surjective <| g · ·)
  use ⟨_, (atSplits_mem_Kf (by grind [disjoint_places_star]) _).2 fun w ↦ ⟨(isUnit_of_mapMatrix
    (IsLocalRing.residue _) ⟨g.map (modulusResidue _ (mem_toFinset.1 w.2)), funext₂
    (by simp [← hM]; tauto)⟩).unit, rfl⟩⟩, (by grind [atSplits_mem_supportedOn, coe_toFinset]); ext
  exact hM .. ▸ reduction_congr _ fun w
    h ↦ by set_option synthInstance.maxHeartbeats 200000 in
      simpa using! congr($(atPlace_atSplits _ _ ⟨w, by simpa⟩) _ _)
```
