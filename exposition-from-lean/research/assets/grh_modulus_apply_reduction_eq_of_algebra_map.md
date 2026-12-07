---
type: lemma
title: "Agreement after reduction of integral finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2, grh_modulus_reduction, grh_modulus_res_ring]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Modulus.apply_reduction_eq_of_algebraMap"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "127-131"
---

## Statement

Let $`E`$ be a CM number field, let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, let $`S`$ be a commutative ring, and let $`f : \mathfrak{m}.\mathrm{ResRing} \to S`$ and $`g : \widehat{\mathcal{O}}_E \to S`$ be ring homomorphisms from the [residue ring](../definitions/grh_modulus_res_ring.md) and $`\widehat{\mathcal{O}}_E`$ respectively. Let $`\mathrm{algebraMap}\colon\mathcal{O}_E\to\widehat{\mathcal{O}}_E`$ denote the canonical diagonal map. If $`f(\bar{a}) = g(\mathrm{algebraMap}(a))`$ for all $`a \in \mathcal{O}_E`$, then for every $`x \in \widehat{\mathcal{O}}_E`$,

```math
f\bigl(\mathfrak{m}.\mathrm{reduction}(x)\bigr) = g(x),
```

where $`\mathfrak{m}.\mathrm{reduction}`$ is the [adelic reduction map](../definitions/grh_modulus_reduction.md).

## Proof

Since $`\mathfrak{m}`$ is a nonzero ideal of $`\mathcal{O}_E`$, pick a nonzero element $`a \in \mathfrak{m}`$. By strong approximation in $`\widehat{\mathcal{O}}_E`$, there exist $`b \in \mathcal{O}_E`$ and $`y \in \widehat{\mathcal{O}}_E`$ such that $`x = \mathrm{algebraMap}(b) + \mathrm{algebraMap}(a) \cdot y`$. Applying $`\mathfrak{m}.\mathrm{reduction}`$ kills $`\mathrm{algebraMap}(a)`$ (as $`a \in \mathfrak{m}`$) and sends $`\mathrm{algebraMap}(b)`$ to $`\bar{b}`$, while $`g(\mathrm{algebraMap}(a)) = f(\bar{a}) = f(0) = 0`$. Hence

```math
f\bigl(\mathfrak{m}.\mathrm{reduction}(x)\bigr) = f(\bar{b}) = g(\mathrm{algebraMap}(b)) = g(x).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L127-L131)

```lean
lemma apply_reduction_eq_of_algebraMap {S} [CommRing S] {f : 𝔪.ResRing →+* S} {g : _ →+* S} (h :
  ∀ a : 𝓞 E, f a = g (algebraMap _
  _ a) := by aesop) : f (𝔪.reduction x) = g x := have ⟨_, a, d⟩ := 𝔪.ideal.ne_bot_iff.1 𝔪.2
  (exists_dvd_sub_algebraMap d x).rec fun _ ⟨_, e⟩ ↦
    sub_eq_iff_comm.1 e ▸ by simp_all [← h, eq_zero_iff_mem.2]
```
