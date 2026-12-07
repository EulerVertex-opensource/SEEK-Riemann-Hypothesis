---
type: definition
title: "Exponent condition for a linear form via pro-Iwahori averaging"
status: draft
depends_on: [grh_compact_mean, lib_pro_p_iwahori_gln]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsExponent"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "244-245"
  statement_hash: "7de4065dcde4"
  proof_hash: "cb80d602eee3"
---

## Statement

Let $`n`$ be a finite linearly ordered set and let $`F`$ be a field with a valuation $`v`$ valued in the ordered multiplicative group of integers with an absorbing zero adjoined. Assume the valuation ring $`\mathcal O_F`$ is compact. Let $`\rho`$ be a smooth complex representation of $`\mathrm{GL}_n(F)`$ on $`V`$, so each vector is fixed by all elements in some neighborhood of the identity. Let $`\xi\colon(F^\times)^n\to\mathbb C^\times`$ be a multiplicative homomorphism and let $`\ell\colon V\to\mathbb C`$ be a complex-linear form.

Let $`I(1)`$ be the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) of $`\mathrm{GL}_n(\mathcal O_F)`$, whose reduction modulo the maximal ideal is upper triangular with every diagonal entry equal to $`1`$. Write $`e_{I(1)}`$ for the linear [averaging operator](grh_compact_mean.md) over $`I(1)`$. For $`x\in V`$, it is the normalized class mean of $`f_x(a,b)=\rho(a^{-1}b)x`$ on $`I(1)\times I(1)`$, with trivial left subgroup and full level subgroup. Explicitly, if $`S_x`$ is the right-translation stabilizer of $`f_x`$ in $`I(1)\times I(1)`$, the mean sums $`f_x`$ over representatives of the cosets $`pS_x`$ and divides by $`[I(1)\times I(1):S_x]`$. This index is finite. The $`I(1)`$-orbit of $`x`$ is finite by smoothness and compactness, and the subgroup fixing this orbit pointwise is open in $`I(1)`$. Its square lies in $`S_x`$.

We say that $`\ell`$ is an exponent for $`\xi`$ (relative to $`\rho`$) if, for every $`t=(t_i)_{i\in n}`$ in the dominant submonoid $`T^{+}`$, that is, every $`t\in(F^\times)^n`$ with $`v(t_i)\le v(t_j)`$ whenever $`i\le j`$, and for every $`x\in V`$,

```math
\ell\bigl(\rho(\mathrm{diag}(t))\,e_{I(1)}x\bigr)=\xi(t)\,\ell(x).
```

Here the diagonal matrix $`\mathrm{diag}(t)`$ has diagonal entries $`t_i`$, and $`\xi(t)`$ acts as a complex scalar through $`\mathbb C^\times\subseteq\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L244-L245)

```lean
/-- An exponent: a linear form l invariant under the pro-p Iwahori subgroup I₁, with l(ρ(diag
t)x) = ξ(t) l(x) for t dominant and x fixed by I₁. -/
abbrev IsExponent (l : ρ →ₗ[ℂ] ℂ) := ∀ ⦃t⦄, t ∈ dominantTorus → ∀ x,
  l (ρ (diagGL t) (compactMean ρ.ρ proIwahori x)) = ξ t * l x
```
