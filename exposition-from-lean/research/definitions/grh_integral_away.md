---
type: definition
title: "Subring of complex numbers integral at all primes l coprime to n"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integralAway"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "30-31"
  statement_hash: "82bd9bbaa93c"
  proof_hash: "edb29aa68e08"
---

## Statement

For a natural number $`n`$, we write $`\mathbb C^{\mathrm{int},n}`$ for the subring of $`\mathbb C`$ given by the set

```math
\mathbb C^{\mathrm{int},n}=\bigl\{z\in\mathbb C:\ \lVert\iota(z)\rVert\le 1\ \text{for every prime }\ell\text{ with }\gcd(\ell,n)=1\text{ and every ring homomorphism }\iota\colon\mathbb C\to\mathbb C_\ell\bigr\}.
```

Here $`\mathbb C_\ell`$ is the completion of an algebraic closure of $`\mathbb Q_\ell`$, with its $`\ell`$-adic norm, which is ultrametric. The set contains $`0`$ and $`1`$ and is closed under addition, negation and multiplication. Closure under multiplication holds because a product of two real numbers in $`[0,1]`$ is at most $`1`$. Closure under addition uses the ultrametric inequality $`\lVert a+b\rVert\le\max(\lVert a\rVert,\lVert b\rVert)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L30-L31)

```lean
/-- The subring of complex numbers whose image under every ring homomorphism ℂ → ℂ_l is
integral, for every prime l coprime to n. -/
def integralAway n := (by use! {z | ∀ l [Fact l.Prime], l.Coprime n → ∀ ι : _ →+* ℂ_[l], ‖ι z‖ ≤
        1} <;> simp <;> grind [mul_le_one₀, IsUltrametricDist.norm_add_le_max] : Subring ℂ)
```
