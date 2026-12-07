---
type: lemma
title: "Integrality of a quotient away from $q$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "div_mem_integralAway"
  module: "New.Seesaw.IntegralAway"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAway.lean"
  lines: "21-23"
  statement_hash: "c22ba87a2d96"
  proof_hash: "43091bdfe7c7"
---

## Statement

Let $`q,c,d,k\in\mathbb N`$. If $`c\mid d q^k`$ in $`\mathbb N`$, then the complex quotient $`d/c`$ belongs to the ring $`\mathbb C^{\mathrm{int},q}`$ of [complex numbers integral away](../definitions/grh_integral_away.md) from $`q`$. In other words, for every prime $`\ell`$ coprime to $`q`$ and every unital ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$ into the $`\ell`$-adic complex field, $`\|\iota(d/c)\|_\ell\le 1`$. The quotient uses the complex images of $`d`$ and $`c`$ and is defined to be $`0`$ when $`c=0`$. Natural-number powers satisfy $`q^0=1`$, including when $`q=0`$.

## Proof

Choose $`m\in\mathbb N`$ with $`d q^k=cm`$. Fix a prime $`\ell`$ coprime to $`q`$ and a unital ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$. Write $`|a|_\ell`$ for the norm of the image of a natural number $`a`$ in $`\mathbb C_\ell`$. Since natural numbers coprime to $`\ell`$ have norm one, applied in $`\mathbb C_\ell`$, we have $`|q|_\ell=1`$. Mapping the equality $`d q^k=cm`$ into $`\mathbb C_\ell`$ and taking norms gives

```math
|d|_\ell=|d|_\ell |q|_\ell^k=|c|_\ell |m|_\ell.
```

Every natural number has norm at most $`1`$ in $`\mathbb C_\ell`$. Indeed, $`|0|_\ell=0`$, $`|1|_\ell=1`$, and the ultrametric inequality gives $`|a+1|_\ell\le\max\{|a|_\ell,1\}`$, so induction gives the bound. In particular, $`|m|_\ell\le 1`$.

The homomorphism $`\iota`$ preserves the images of natural numbers and division, including division by zero. If $`|c|_\ell=0`$, the image of $`c`$ is zero, so $`\iota(d/c)=0`$ and the required bound holds. If $`|c|_\ell>0`$, multiplicativity of the norm gives

```math
\|\iota(d/c)\|_\ell=\frac{|d|_\ell}{|c|_\ell}=|m|_\ell\le 1.
```

Since $`\ell`$ and $`\iota`$ were arbitrary, this is exactly membership in $`\mathbb C^{\mathrm{int},q}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAway.lean#L21-L23)

```lean
lemma div_mem_integralAway (h : c ∣ d * q ^ k) : (d / c : ℂ) ∈ integralAway q := fun l _ c ↦ by
  simp [by simpa [c.norm_natCast_eq_one] using congr(‖($h.choose_spec : ℂ_[l])‖)]; bound
    [natCast_mem (valRingCp l)]
```
