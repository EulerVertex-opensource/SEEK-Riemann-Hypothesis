---
type: definition
title: "Forced divisibility at a natural number"
status: draft
depends_on: [grh_local_ask, grh_nominal_weight, grh_tower_deg, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.forcedPart"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "24-24"
  statement_hash: "51e149b8c881"
  proof_hash: "d2799825f678"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record with $`N_0,d\in\mathbb N`$, where $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`D\in\mathrm{Data}(P)`$ be an admissible datum and let $`p\in\mathbb N`$. Write $`s`$ for the exponent of $`D`$ and $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md) at $`s`$ (with $`\lfloor\log_3 s\rfloor`$ read as $`0`$ when $`s=0`$). Let $`E=\mathbb Q(\sqrt{-d})(\zeta)`$, where $`\zeta`$ is a primitive $`N_1`$-th root of unity, and let $`\Phi`$ be the finite group of infinite places of $`E`$, with the group law transported from $`\mathrm{Gal}(E/\mathbb Q(\sqrt{-d}))`$.

Put $`x=\exp(\log x)`$ and $`x_1=\exp(\log x_1)`$, the scales of $`D`$ given by their stored logarithms. With $`b`$ the scale of $`D`$, put $`a=N_1\lceil xb/N_1\rceil`$, the [rounding up](grh_round_up.md) of $`xb`$, that is, the least multiple of $`N_1`$ at least $`xb`$. The [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ for $`\sigma`$ in the set $`\mathrm{Thick}`$ of thick places of $`D`$ and $`a/x_1`$ otherwise. For $`\nu\in\mathbb Z`$, let $`\sigma_\nu`$ be the place corresponding to the residue class of $`\nu`$ under the identification of $`\Phi`$ with $`(\mathbb Z/N_1\mathbb Z)^\times`$ if $`\gcd(\nu,N_1)=1`$, and the identity place otherwise.

For $`y\in\mathbb R`$ and $`\sigma\in\Phi`$, the [local ask](grh_local_ask.md) is

```math
\mathrm{ask}_{D,p}(y,\sigma)=\frac{1-\chi_K(p)}{2}\sum_{e\in\mathbb N}'
\begin{cases}
\max\!\left(\dfrac{y}{p^e}-w^{\mathrm{nom}}\!\left(\sigma_{-(p^e)}\,\sigma\right),0\right), & e>0\ \text{and}\ (e\text{ is odd or }p=d),\\
0, & \text{otherwise}.
\end{cases}
```

Here $`\chi_K(p)=\left(\frac{p}{d}\right)`$ is the Legendre symbol, viewed as a real number. The power in the denominator is real, division by zero is defined to be zero, and the index $`-(p^e)`$ of $`\sigma`$ is an integer. The primed sum is the sum over all $`e\in\mathbb N`$, with the convention that it is zero for a nonsummable family.

We write $`F_D(p)`$ for the forced divisibility at $`p`$, the real number

```math
F_D(p)=\sum_{\sigma\in\Phi}\mathrm{ask}_{D,p}(w^{\mathrm{nom}}(\sigma),\sigma).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L24-L24)

```lean
/-- The forced divisibility F(p) = ∑_σ ask_p(w(σ), σ), the sum over infinite places σ, with w =
`Data.nominalWeight`. -/
def forcedPart := ∑ σ, D.localAsk p (D.nominalWeight σ) σ
```
