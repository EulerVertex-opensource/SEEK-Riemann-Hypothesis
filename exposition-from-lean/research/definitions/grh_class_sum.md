---
type: definition
title: "Stabilizer-weighted sum over double cosets"
status: draft
depends_on: [grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classSum"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "135-136"
  statement_hash: "58335655f67a"
  proof_hash: "29e267b50a6b"
---

## Statement

Let $`G`$ be a group, let $`W`$ be a $`\mathbb Q`$-module, let $`\Gamma`$ and $`K`$ be subgroups of $`G`$, and let $`f\colon G\to W`$. For each double coset $`c\in\Gamma\backslash G/K`$, let $`g_c\in G`$ be a fixed representative of $`c`$. Let $`a_c\in\mathbb N`$ be the cardinality of the stabilizer $`\Gamma\cap g_cKg_c^{-1}`$ if that subgroup is finite, and let $`a_c=0`$ if it is infinite. We write $`\Sigma_{\Gamma\backslash G/K}(f)`$ for the stabilizer-weighted sum

```math
\Sigma_{\Gamma\backslash G/K}(f)
=\sum_{c\in\Gamma\backslash G/K}^{\mathrm{fin}}
a_c^{-1}\cdot f(g_c)\in W,
```

where $`a_c`$ is viewed in $`\mathbb Q`$ before inversion, $`0^{-1}=0`$ in $`\mathbb Q`$, and $`\cdot`$ denotes scalar multiplication on $`W`$. The finite-support sum adds all nonzero summands if there are finitely many, with value zero for the empty sum. If infinitely many summands are nonzero, its value is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L135-L136)

```lean
/-- The class sum of f: the sum over the double cosets c in Γ\G/K of f(g_c)/#(Γ ∩ g_c K g_c⁻¹),
g_c a chosen representative. -/
noncomputable def classSum [Module ℚ W] Γ K (f : G → W) := ∑ᶠ c,
    (Nat.card (classAut Γ K (c : Quotient Γ K).out) : ℚ)⁻¹ • f c.out
```
