---
type: definition
title: "Reduction map from the modulus residue ring to the residue field at a place dividing the modulus"
status: draft
depends_on: [grh_modulus_2, grh_modulus_places, grh_fin_place]
uses_definitions: [grh_modulus_2, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "modulusResidue"
  module: "Lib.Weil.DualPair.ModularDataDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ModularDataDecay.lean"
  lines: "25-26"
  statement_hash: "3cfc9d67aef6"
  proof_hash: "28cf415e0d28"
---

## Statement

**Description.** For a place $`w`$ dividing the modulus $`\mathfrak m`$, $`\mathrm{red}^{\mathfrak m}_w`$ is the ring homomorphism from the residue ring of $`\mathfrak m`$ to the residue field at $`w`$ induced by reduction modulo $`w`$.

**Scope and conventions.** Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. A [modulus](grh_modulus_2.md) $`\mathfrak m`$ of $`E`$ consists of a nonzero ideal $`I\subseteq\mathcal O_E`$ such that, for every finite place $`w`$, if $`I\subseteq\mathfrak p_w`$ then $`I\not\subseteq\overline{\mathfrak p_w}`$. Here $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$, and $`\overline{\mathfrak p_w}`$ is its complex conjugate. With $`\Sigma_f(E)`$ denoting the set of [finite places](grh_fin_place.md) of $`E`$, the [set of places dividing](grh_modulus_places.md) $`\mathfrak m`$ is $`\mathrm{places}(\mathfrak m)=\{w\in\Sigma_f(E): I\subseteq\mathfrak p_w\}`$. The residue ring of $`\mathfrak m`$ is $`\mathcal O_E/I`$. The field $`\kappa(w)`$ is the residue field of the [local ring of integers](grh_loc_int_2.md) at $`w`$, and it is an $`\mathcal O_E`$-algebra via the canonical reduction map $`\iota_w:\mathcal O_E\to\kappa(w)`$.

**Definition.** For $`w\in\mathrm{places}(\mathfrak m)`$, define

```math
\mathrm{red}^{\mathfrak m}_w:\mathcal O_E/I\longrightarrow\kappa(w)
```

as the unique ring homomorphism satisfying

```math
\mathrm{red}^{\mathfrak m}_w(x+I)=\iota_w(x)\quad(x\in\mathcal O_E).
```

An element $`x\in\mathcal O_E`$ reduces to zero under $`\iota_w`$ exactly when $`x\in\mathfrak p_w`$. Since $`I\subseteq\mathfrak p_w`$, the map $`\iota_w`$ vanishes on $`I`$, so the universal property of the quotient ring gives the stated ring homomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ModularDataDecay.lean#L25-L26)

```lean
noncomputable def modulusResidue (𝔪 : Modulus E) {w} (h : w ∈ 𝔪.places) :
    𝔪.ResRing →+* ResField w := Ideal.Quotient.lift _ _ (algebraMap_ResField_eq_zero.2 ∘ @h ·)
```
