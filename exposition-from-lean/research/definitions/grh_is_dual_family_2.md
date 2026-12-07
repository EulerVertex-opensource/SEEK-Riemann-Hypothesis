---
type: definition
title: "Dual Families of Continuous Unitary Characters"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsDualFamily"
  module: "Lib.General.Analysis.FundamentalDomain"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/FundamentalDomain.lean"
  lines: "19-25"
  statement_hash: "c787e7c8ab94"
  proof_hash: "339f7b7448fe"
---

## Statement

Let $`B`$ be an abelian group equipped with a topology, let $`I`$ be an abelian group, and let $`B_0`$ be an additive subgroup of $`B`$. Given a family of functions $`\chi_i:B\to\mathbb C`$ indexed by $`i\in I`$, we say that $`(\chi_i)_{i\in I}`$ is a dual family for $`B_0`$ if the following six conditions hold.

1. For every $`i\in I`$, the function $`\chi_i`$ is continuous and $`B_0`$-periodic: it is continuous and, for every $`\gamma\in B_0`$ and every $`x\in B`$, $`\chi_i(\gamma+x)=\chi_i(x)`$.
2. For every $`i,j\in I`$ and every $`x\in B`$, $`\chi_{i+j}(x)=\chi_i(x)\chi_j(x)`$.
3. For every $`i\in I`$ and every $`x,y\in B`$, $`\chi_i(x+y)=\chi_i(x)\chi_i(y)`$.
4. For every $`i\in I`$ and every $`x\in B`$, $`|\chi_i(x)|=1`$, where $`|\cdot|`$ is the complex modulus.
5. For every $`x\in B`$, if $`\chi_i(x)=1`$ for every $`i\in I`$, then $`x\in B_0`$.
6. For every $`i\in I`$, if $`\chi_i(x)=1`$ for every $`x\in B`$, then $`i=0`$ in $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/FundamentalDomain.lean#L19-L25)

```lean
/-- The property that i ↦ χ_i is an injective homomorphism from I to continuous unitary
characters of B trivial on B₀, whose common kernel lies in B₀. -/
class IsDualFamily (B₀ : AddSubgroup B) (χ : outParam (I → B → ℂ)) where
  periodic i : IsContPeriodic B₀ (χ i)
  add_left i j x : χ (i + j) x = χ i x * χ j x
  add_right i x y : χ i (x + y) = χ i x * χ i y
  norm_eq_one i x : ‖χ i x‖ = 1
  mem_of_forall_eq_one x : (∀ i, χ i x = 1) → x ∈ B₀
  eq_zero_of_forall_eq_one i : (∀ x, χ i x = 1) → i = 0
```
