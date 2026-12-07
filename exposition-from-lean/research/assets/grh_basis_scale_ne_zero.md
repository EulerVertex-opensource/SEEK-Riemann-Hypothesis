---
type: lemma
title: "Nonvanishing of the normalized basis scales"
status: draft
source:
  kind: note
depends_on: [grh_varpi_ne_zero, grh_coe_kappa]
uses_definitions: [grh_basis_scale, grh_filling_2, grh_filling_kappa, grh_filling_g]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.basisScale_ne_zero"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "181-181"
  statement_hash: "8b2b16ff1e48"
  proof_hash: "909a98f57e11"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic planes, finite index set $`\kappa`$, and distinguished index $`k_0 \in \kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak{s}`$. For every infinite place $`v`$ of $`E`$ and every index $`i`$ in the disjoint union $`\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$, the complex [normalized basis scale](../definitions/grh_basis_scale.md) $`\lambda_v(i)`$ is nonzero. Here $`\{z\}`$ denotes the singleton indexing the extra middle basis vector.

## Proof

Fix $`v`$, write $`N`$ for the prime of $`S`$, and write $`\kappa_v`$ for the [real number](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$. Since $`N`$ is prime, $`N>0`$, so the real square root $`\sqrt{N}`$ is strictly positive. Let $`\varpi`$ be the different generator of $`S`$. By [nonvanishing of the different generator](grh_varpi_ne_zero.md) applied to $`S`$, we have $`\varpi\ne 0`$ in $`E`$, so its image under the chosen embedding $`\Phi_v`$ is nonzero. The filling datum satisfies $`\varpi^*=-\varpi`$, so the [complex expression for the real scalar](grh_coe_kappa.md) at $`v`$ gives $`\kappa_v=g\,\Phi_v(\varpi)/(2\pi i)`$ in $`\mathbb C`$. Here $`g`$ is the [product of the two level primes](../definitions/grh_filling_g.md) of $`S`$, so $`g>0`$. Thus the numerator and denominator are both nonzero, proving $`\kappa_v\ne 0`$. Both $`\kappa_v`$ and $`\sqrt N`$ are therefore nonzero in $`\mathbb C`$.

For $`a\in\{0,\dots,\varrho-1\}`$, set $`s(a)=\kappa_v^{\varrho-a}/\sqrt N`$ in $`\mathbb C`$. The exponent is a natural number since $`a<\varrho`$. Every natural power of a nonzero complex number is nonzero, and the quotient of two nonzero complex numbers is nonzero. Thus $`s(a)\ne 0`$.

By the definition of $`\lambda_v`$, the scale is $`s(a)`$ on the first copy of $`\{0,\dots,\varrho-1\}`$, $`1`$ on $`\kappa`$, $`1/\sqrt N`$ at $`z`$, and $`s(a)^{-1}`$ on the last copy of $`\{0,\dots,\varrho-1\}`$. The value at $`z`$ follows by evaluating the defining scale formula at $`a=\varrho`$, where the exponent is zero. The first scale is nonzero by the preceding argument. The middle scales are nonzero because $`1`$ and $`\sqrt N`$ are nonzero, and the final scale is nonzero because the inverse of a nonzero complex number is nonzero. These cases exhaust the index set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L181-L181)

```lean
@[simp] lemma basisScale_ne_zero : ∀ i, S.basisScale v i ≠ 0 := by simp [basisScale]
```
