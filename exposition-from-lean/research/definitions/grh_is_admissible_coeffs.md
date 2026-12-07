---
type: definition
title: "Admissible coefficient vectors"
status: draft
depends_on: [grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAdmissibleCoeffs"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "35-38"
  statement_hash: "53739d367507"
  proof_hash: "1a7e9dad454a"
---

## Statement

Let $`X`$ be a set, $`A\subseteq X`$ a subset, $`n`$ and $`d`$ natural numbers, $`p`$ a proposition, $`B`$ a real number, and $`r\colon X\to\mathbb C`$ a finitely supported complex-valued function on $`X`$. We say that $`r`$ is an admissible coefficient vector for $`(A,n,d,p,B)`$ if the following three conditions hold.

1. (Support) Every $`x`$ in the support of $`r`$, that is, every $`x`$ with $`r(x)\ne 0`$, lies in $`A`$.
2. (Integrality) For every $`x\in X`$, one has $`d\,r(x)\in\mathbb C^{\mathrm{int},n}`$. Here $`\mathbb C^{\mathrm{int},n}`$ [↗](grh_integral_away.md) is the subring of $`\mathbb C`$ of all $`z`$ such that $`\lVert\iota(z)\rVert\le 1`$ for every prime $`\ell`$ coprime to $`n`$ and every ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$.
3. (Size) If $`p`$ holds, then for every ring automorphism $`\sigma`$ of $`\mathbb C`$, the finite sum $`\sum_{x\in\mathrm{supp}r}\lvert\sigma(r(x))\rvert`$ over the support of $`r`$ is at most $`B`$.

No condition is placed on the size when $`p`$ is false.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L35-L38)

```lean
/-- The conditions on a finitely supported r: support in A, each d·r(x) integral away from n
and, if p holds, ∑|σ r(x)| ≤ B for all automorphisms σ of ℂ. -/
structure IsAdmissibleCoeffs {X} (A : Set X) (n d : ℕ) (p : Prop) B (r : X →₀ ℂ) where
  support_subset : ∀ x ∈ r.support, x ∈ A
  integral x : d * r x ∈ integralAway n
  size_le : p → ∀ σ : ℂ ≃+* ℂ, r.sum (fun _ ↦ (‖σ ·‖)) ≤ B
```
