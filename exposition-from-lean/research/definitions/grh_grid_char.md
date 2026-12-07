---
type: definition
title: "Grid character for a Boolean twist choice"
status: draft
depends_on: [grh_lift_char, grh_upsilon_u1, grh_aut_char, grh_mu_flat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridChar"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "83-84"
  statement_hash: "c5adc5818372"
  proof_hash: "6bbe5210e25d"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`E`$ for the CM field of $`D`$, the field of $`P`$ at the exponent $`s`$ of $`D`$, with the CM type specified by $`P`$. Here $`\widehat{[U(1)]}`$ is the group of [continuous circle-valued characters of the norm-one adelic group](grh_aut_char.md) $`U(1)(\mathbb A)`$ that are trivial on the diagonal image of $`U(1)(E)`$.

Let $`\vartheta`$ be an $`m`$-fold twist for $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Its data are an underlying character $`\vartheta_{\mathrm{aut}}\in\widehat{[U(1)]}`$, a finite set $`Q`$ of finite places of $`E`$, and complex-valued multiplicative residue-field characters $`\psi_w`$ at the finite places $`w`$. The character $`\vartheta_{\mathrm{aut}}`$ has weight zero with tame part $`\psi`$: for a norm-one adele $`u`$ with integral finite part, $`\vartheta_{\mathrm{aut}}(u)=\prod_{w\in Q}\psi_w(u\bmod w)`$. The tame part satisfies $`\psi_w=1`$ outside $`Q`$. For every $`w\in Q`$, its conjugate $`\bar w`$ lies outside $`Q`$, and $`\prod_{w\in Q}q_w`$ is coprime to $`gN`$, where $`q_w`$ is the residue-field cardinality, $`g=g_0g_1`$ is the product of the two level primes of $`D`$, and $`N`$ is the chosen level. The twist satisfies $`\psi_w\ne1`$ on $`Q`$, and the $`m`$-fold condition is $`\psi_w^k\ne1`$ for every natural number $`k`$ with $`1\le k\le m`$ and every $`w\in Q`$.

For a Boolean $`c`$, a natural number $`\ell`$, and a finite index set $`n`$, put $`r=|n|`$. Let $`\upsilon_{U(1)}`$ be the [restriction](grh_upsilon_u1.md) to $`U(1)(\mathbb A)`$ of the splitting character from the specified Weil data for $`E`$. For $`j\in\mathbb N`$, set $`\mu^0_j=\mu_{\mathrm{flat}}(\upsilon_{U(1)}^{-h}\,\chi)^j`$, where $`h`$ is the gap of $`D`$, $`\mu_{\mathrm{flat}}`$ is the [chosen character of weight](grh_mu_flat.md) $`-w_0`$ with trivial tame part, and $`\chi`$ is the chosen character of weight zero of $`D`$. We write $`\mu^{c}_{\vartheta,\ell,n}\in\widehat{[U(1)]}`$ for the grid character defined by

```math
\mu^{c}_{\vartheta,\ell,n}=
\begin{cases}
\mu^0_{\ell+1}\,\vartheta_{\mathrm{aut}}^{\ell+1}\,\upsilon_{U(1)}^{\lfloor r/2\rfloor}, & c=\mathrm{true},\\
\mu^0_{\ell+1}\,\upsilon_{U(1)}^{\lceil r/2\rceil}, & c=\mathrm{false}.
\end{cases}
```

Products and powers of characters are pointwise. The exponent of $`\upsilon_{U(1)}`$ is the natural-number quotient of $`r`$ by $`2`$ in the true branch and of $`r+1`$ by $`2`$ in the false branch. Both exponents are zero when $`n`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L83-L84)

```lean
/-- The character μ⁰_{l+1} ϑ^{l+1} υ^⌊|n|/2⌋ if c is true, and the untwisted μ⁰_{l+1} υ^⌈|n|/2⌉
if c is false. -/
def gridChar := D.liftChar (bif c then ϑ.pow (l + 1) else .one) (l + 1) *
  WeilData.upsilonU1 ^ ((Fintype.card n + (!c).toNat) / 2)
```
