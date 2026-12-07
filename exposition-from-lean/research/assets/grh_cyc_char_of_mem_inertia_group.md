---
type: lemma
title: "The $l$-adic cyclotomic character is trivial on inertia when $l$ is a unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char, grh_inertia_group, grh_is_frob_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycChar_of_mem_inertiaGroup"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "113-114"
---

## Statement

Let $`\Gamma`$ be a group acting by field automorphisms on an algebraically closed field $`\Omega`$ of characteristic $`0`$, let $`A`$ be a valuation subring of $`\Omega`$, let $`l`$ be a prime, and let $`\sigma \in \Gamma`$. If $`\sigma`$ belongs to the [inertia group](../definitions/grh_inertia_group.md) of $`A`$ in $`\Gamma`$ and $`v_A(l) = 1`$, then the $`l`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) satisfies

```math
\chi_l(\sigma) = 1 \in \mathbb{Z}_l^\times.
```

## Proof

Membership in the [inertia group](../definitions/grh_inertia_group.md) means that $`\sigma`$ is a [Frobenius element](../definitions/grh_is_frob_2.md) for $`A`$ with exponent $`q = 1`$, so $`\sigma`$ stabilizes $`A`$ and fixes every element of the residue field of $`A`$.

Fix $`n \ge 1`$. Every $`l^n`$-th root of unity $`\zeta \in \Omega`$ satisfies $`A.\mathrm{valuation}(\zeta)^{l^n} = 1`$, hence $`A.\mathrm{valuation}(\zeta) = 1`$, so $`\zeta \in A^\times`$. Since $`\Omega`$ is algebraically closed of characteristic $`0`$, the polynomial $`X^{l^n} - 1`$ splits into $`l^n`$ distinct linear factors over $`A`$. Because $`A.\mathrm{valuation}(l) = 1`$, $`l^n`$ is a unit in $`A`$, so the reduced derivative $`l^n X^{l^n - 1}`$ has no common root with $`X^{l^n} - 1`$ in the residue field of $`A`$; thus the reduction of $`X^{l^n} - 1`$ is separable, and distinct $`l^n`$-th roots of unity in $`\Omega`$ have distinct residues in the residue field of $`A`$.

For any $`l^n`$-th root of unity $`\zeta \in \Omega`$, $`\sigma(\zeta)`$ is also an $`l^n`$-th root of unity and has the same residue as $`\zeta`$ because $`\sigma`$ lies in the inertia group. By injectivity of reduction on $`l^n`$-th roots of unity, $`\sigma(\zeta) = \zeta`$. Testing a primitive $`l^n`$-th root of unity at each level $`n \ge 1`$ shows that $`\chi_l(\sigma) \equiv 1 \pmod{l^n}`$ for all $`n \ge 1`$, whence $`\chi_l(\sigma) = 1`$ in $`\mathbb{Z}_l^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L113-L114)

```lean
lemma cycChar_of_mem_inertiaGroup : σ ∈ inertiaGroup Γ A → A l = 1 → cycChar Ω l σ = 1 :=
  (Units.ext ∘ ·.cycChar_eq _)
```
