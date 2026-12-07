---
type: lemma
title: "Complex expression for the real scalar at an infinite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_kappa, grh_filling_g, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.coe_kappa"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "172-173"
  statement_hash: "aef76a60c12c"
  proof_hash: "60533cbf6985"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak{s}`$ be a shape and $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak{s})`$. Write $`g=g_0g_1\in\mathbb N`$ for the [product of the level primes](../definitions/grh_filling_g.md) of $`S`$, let $`\varpi\in\mathcal O_E`$ be the different generator in $`S`$, and write $`\kappa_v\in\mathbb R`$ for the [real number attached](../definitions/grh_filling_kappa.md) to $`S`$ and $`v`$. For every infinite place $`v`$ of $`E`$, the following equality holds in $`\mathbb C`$, with $`g`$ and $`\kappa_v`$ embedded in $`\mathbb C`$ and $`\varpi`$ viewed as an element of $`E`$.

```math
\kappa_v=\frac{g\,\Phi_v(\varpi)}{2\pi i}.
```

## Proof

Fix an infinite place $`v`$ and set $`z=g\Phi_v(\varpi)/(2\pi i)`$. By the defining properties of $`S`$, $`\varpi^*=-\varpi`$, where the involution on $`\mathcal O_E`$ is the restriction of CM conjugation on $`E`$. Since complex embeddings preserve CM conjugation, and by preservation of negation under $`\Phi_v`$, we have $`\overline{\Phi_v(\varpi)}=\Phi_v(\varpi^*)=-\Phi_v(\varpi)`$. Complex conjugation fixes $`g`$ and $`2\pi`$, sends $`i`$ to $`-i`$, and preserves multiplication and division. Hence

```math
\overline z=\frac{-g\,\Phi_v(\varpi)}{-2\pi i}=z.
```

Writing $`z=x+iy`$ with $`x,y\in\mathbb R`$, the equality $`\overline z=z`$ gives $`-y=y`$, so $`y=0`$. Thus $`z`$ is the complex image of its real part, which is $`\kappa_v`$ by the definition of $`\kappa_v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L172-L173)

```lean
lemma coe_kappa : S.kappa v = S.g * Φ v S.ϖ / (2 * π * .I) := conj_eq_iff_re.1 (by
  simpa [map_ofNat] using congr(-Φ v $S.star_ϖ))
```
