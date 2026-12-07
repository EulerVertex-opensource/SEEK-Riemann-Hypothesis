---
type: definition
title: "A valuation subring lies over a height-one prime of the ring of integers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsPlaceOver"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "80-80"
  statement_hash: "fd8e3760c959"
  proof_hash: "bd228cdd6f38"
---

## Statement

Write $`A\mid v`$ for the proposition that the valuation subring $`A`$ of $`\Omega`$ lies over the height-one prime $`v`$ of $`\mathcal O_K`$.

**Scope and conventions.** Let $`K`$ be any field and $`\Omega`$ a field with a $`K`$-algebra structure. The structure map is $`\iota^{\mathrm{alg}}:K\to\Omega`$. The ring $`\mathcal O_K`$ is the ring of integers of $`K`$, the integral closure of $`\mathbb Z`$ in $`K`$. Let $`v`$ be a point of the height-one spectrum of $`\mathcal O_K`$ with corresponding prime ideal $`\mathfrak p_v`$. Let $`A\subseteq\Omega`$ be a valuation subring. Its valuation $`\nu_A`$ on $`\Omega`$ takes values in $`\Gamma_A`$, a linearly ordered commutative group with zero.

**Definition.**

```math
\forall x\in\mathcal O_K,\quad \nu_A\big(\iota^{\mathrm{alg}}(x)\big)<1 \iff x\in\mathfrak p_v .
```

Here $`x\in\mathcal O_K`$ is viewed as an element of $`K`$ before applying $`\iota^{\mathrm{alg}}`$. The comparison with $`1`$ takes place in $`\Gamma_A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L80-L80)

```lean
def IsPlaceOver := ∀ x : 𝓞 K, A.valuation (algebraMap K Ω x) < 1 ↔ x ∈ v.asIdeal
```
