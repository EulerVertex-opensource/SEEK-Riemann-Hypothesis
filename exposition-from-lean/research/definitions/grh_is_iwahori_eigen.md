---
type: definition
title: "Pro-$`p`$ Iwahori eigenvector for a torus character"
status: draft
depends_on: [lib_pro_p_iwahori_gln, grh_compact_mean, grh_class_integral, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsIwahoriEigen"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "249-250"
  statement_hash: "4129f156605e"
  proof_hash: "c4b58f0fc0d5"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite linearly ordered set and let $`F`$ be a field with a valuation $`v`$ taking values in the multiplicative copy of $`\mathbb Z`$ with an adjoined zero. Assume the valuation ring $`\mathcal O_F=\{a\in F:v(a)\le 1\}`$ is compact in the valuation topology. Let $`\rho`$ be a complex representation of $`G=\mathrm{GL}_n(F)`$ on a complex vector space $`V`$. Assume $`\rho`$ is smooth, so each $`y\in V`$ is fixed by every element of some neighborhood of the identity in $`G`$. Let $`\xi:(F^\times)^n\to\mathbb C^\times`$ be a monoid homomorphism, with pointwise multiplication on its domain.

Let $`I(1)`$ be the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) of $`G`$, consisting of the matrices in $`\mathrm{GL}_n(\mathcal O_F)`$ whose reduction modulo the maximal ideal is upper triangular with all diagonal entries equal to $`1`$. A family $`t=(t_i)_{i\in n}`$ of units of $`F`$ is dominant when $`v(t_i)\le v(t_j)`$ for every $`i\le j`$; the dominant families form the submonoid $`T^{+}`$. Write $`\mathrm{diag}(t)`$ for the diagonal matrix with entries $`t_i`$.

For a compact subgroup $`H\le G`$, the [mean operator](grh_compact_mean.md) $`e_H`$ sends $`y`$ to the [class integral](grh_class_integral.md) $`\int_{\{1\}\backslash L}f_y\,dg_L`$, where $`L=H\times H`$ and $`f_y(a,b)=\rho(a^{-1}b)y`$ on $`L`$. More explicitly, with $`S_y=\{s\in L:f_y(ps)=f_y(p)\text{ for all }p\in L\}`$, this is the [class sum](grh_class_sum.md) $`\Sigma_{\{1\}\backslash L/S_y}(f_y)`$ scaled by the reciprocal of the index $`[L:S_y]`$ in $`\mathbb Q`$.

We say that $`x\in V`$ is an $`I(1)`$-eigenvector for $`\xi`$ if $`x\ne 0`$, $`\rho(k)x=x`$ for every $`k\in I(1)`$, and for every $`t\in T^{+}`$,

```math
e_{I(1)}\bigl(\rho(\mathrm{diag}(t))x\bigr)=\xi(t)\,x,
```

where the unit $`\xi(t)`$ is viewed as a complex scalar.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L249-L250)

```lean
/-- x is a nonzero vector fixed by the pro-p Iwahori subgroup I₁ with U_t x = ξ(t) x for all
dominant t, U_t of level I₁. -/
def IsIwahoriEigen x := x ≠ 0 ∧ x ∈ levelSpace ρ.ρ proIwahori ∧ ∀ t ∈ dominantTorus,
  compactMean ρ.ρ proIwahori (ρ (diagGL t) x) = (ξ t).1 • x
```
