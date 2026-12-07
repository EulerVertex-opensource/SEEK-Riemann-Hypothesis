---
type: definition
title: "Conjugation-equivariant root choice over a group element"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootChoice"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "36-40"
  statement_hash: "208d1a60fa58"
  proof_hash: "fdc7e21ebfc5"
---

## Statement

Let $`E`$, $`\Gamma`$, and $`G`$ be groups. Fix a group homomorphism $`\pi\colon E\to\Gamma`$, an element $`\sigma\in\Gamma`$, a group homomorphism $`j\colon G\to E`$, and a function $`r\colon G\to E`$. Let $`m=\mathrm{ord}(\sigma)`$, the least positive integer such that $`\sigma^m=1_\Gamma`$ if $`\sigma`$ has finite order, and $`0`$ if $`\sigma`$ has infinite order. In the latter case $`r(\gamma)^m=1_E`$ for every $`\gamma\in G`$.

We say that $`r`$ is a root choice for $`(\pi,\sigma,j)`$ if the following four conditions hold.

1. $`j`$ is injective.
2. For every $`\gamma\in G`$, $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^m=j(\gamma)`$.
3. For every $`v\in G`$ and every $`\gamma\in G`$,

   $`\displaystyle r(v\gamma v^{-1})=j(v)r(\gamma)j(v)^{-1}.`$

4. For every $`x\in E`$, every $`\gamma\in G`$, and every $`\delta\in G`$, if $`\pi(x)=1_\Gamma`$ and $`x r(\delta)x^{-1}=r(\gamma)`$, then $`x\in j(G)`$, the image of $`j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L36-L40)

```lean
/-- j is injective and r(γ) is a conjugation-equivariant (ord σ)-th root of j(γ) over σ, such
that any x ∈ ker π conjugating one r(δ) to an r(γ) lies in j(G). -/
@[local grind] structure IsRootChoice (j : G →* E) (r : G → E) where
  injective : Injective j
  pow_eq γ : π (r γ) = σ ∧ r γ ^ orderOf σ = j γ
  map_conj v γ : r (v * γ * v⁻¹) = j v * r γ * (j v)⁻¹
  mem_range_of_conj x γ δ : π x = 1 → x * r δ * x⁻¹ = r γ → x ∈ j.range
```
