---
type: lemma
title: "Absolute discriminant of a totally complex number field as a power of the root discriminant"
status: draft
source:
  kind: note
depends_on: [grh_finrank_eq_two_mul_card_infinite_place]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "abs_discr_eq_rootDiscr_pow"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "41-43"
  statement_hash: "4277c4d6ff02"
  proof_hash: "471269547627"
---

## Statement
Let $`K`$ be a number field (a finite extension of $`\mathbb{Q}`$) that is totally complex, meaning that every infinite place of $`K`$ is complex. Let $`d_K \in \mathbb{Z}`$ be its discriminant, computed from a $`\mathbb{Z}`$-basis of its ring of integers $`\mathcal{O}_K`$. Its root discriminant is $`\mathrm{rd}(K) = |d_K|^{1/[K:\mathbb{Q}]} \in \mathbb{R}`$, where the power is taken over the reals. Let $`r = \#\{\text{infinite places of } K\} \in \mathbb{N}`$ be the [number of infinite places](../definitions/grh_num_inf_places.md) of $`K`$. Viewing $`|d_K|`$ as a real number and taking $`r`$ and $`2`$ as natural-number exponents, we have

```math
|d_K| = \bigl(\mathrm{rd}(K)^{\,r}\bigr)^{2}.
```

## Proof

Write $`n = [K:\mathbb{Q}]`$, $`D = |d_K| \in \mathbb{R}`$, and $`\rho = \mathrm{rd}(K) = D^{1/n}`$.

**Step 1. The degree is $`2r`$.** For a number field, the degree formula for infinite places is

```math
\sum_{w \text{ infinite}} \mathrm{mult}(w) = n,
```

where $`\mathrm{mult}(w) = 1`$ for real places and $`2`$ for complex places. Since $`K`$ is totally complex, every infinite place has multiplicity $`2`$, so the sum is $`2r`$. Hence $`n = 2r`$, the equality in the lemma on the [degree of a totally complex number field](grh_finrank_eq_two_mul_card_infinite_place.md).

**Step 2. The degree is positive.** Since $`K`$ is a number field, $`n \ge 1`$. Also, $`K`$ has at least one embedding into $`\mathbb{C}`$, so $`r \ge 1`$ and $`n = 2r \ge 2`$.

**Step 3. Raising $`\rho`$ to the degree gives $`D`$.** We have $`D \ge 0`$ because it is an absolute value, and $`n \ne 0`$ by Step 2. For real $`x \ge 0`$ and natural $`n \ne 0`$, the reciprocal-exponent identity gives $`(x^{1/n})^n = x`$. Applying this with $`x = D`$ gives

```math
\rho^{\,n} = \bigl(D^{1/n}\bigr)^n = D.
```

**Step 4. Compute the stated power.** The power-of-a-power identity $`a^{m\cdot k} = (a^k)^m`$ with $`m = 2`$ and $`k = r`$, followed by the degree equality, gives

```math
\bigl(\rho^{\,r}\bigr)^{2} = \rho^{\,2r} = \rho^{\,n} = D = |d_K|.
```

Substituting $`n=2r`$ into the definition of $`\rho`$ also gives $`\rho^{2r} = (D^{1/(2r)})^{2r} = D`$ by the reciprocal-exponent identity with natural exponent $`2r`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L41-L43)

```lean
lemma abs_discr_eq_rootDiscr_pow : (|discr K| : ℝ) = (rootDiscr K ^ numInfPlaces K) ^ 2 := by
  simp [← pow_mul', finrank_eq_two_mul_card_infinitePlace, rootDiscr,
    Real.rpow_inv_natCast_pow, -Nat.cast_mul]
```
