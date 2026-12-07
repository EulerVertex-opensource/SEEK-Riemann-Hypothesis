---
type: lemma
title: "Basis scales along the Bessel frame"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_cast_succ]
uses_definitions: [grh_basis_scale, grh_bessel_frame, grh_filling_kappa, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.basisScale_besselFrame"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "169-170"
  statement_hash: "f4bc55b8b8ab"
  proof_hash: "65b364cdf69a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak{s}`$ be a shape with hyperbolic rank $`\varrho`$, finite middle-summand index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak{s}`$ and an infinite place $`v`$ of $`E`$. Write $`N`$ for the prime of $`S`$, let $`g`$ be the product of the two level primes of $`S`$, and let $`\kappa_v=\mathrm{Re}\bigl(g\Phi_v(\varpi)/(2\pi i)\bigr)`$ be the [real number](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$, where $`\varpi`$ is the different generator of $`S`$ viewed in $`E`$. Denote by $`f_{\mathfrak s}`$ the [Bessel frame](../definitions/grh_bessel_frame.md) of $`\mathfrak{s}`$, with positions $`0,\ldots,\varrho`$, and by $`\lambda_v`$ the complex-valued [normalized basis scale](../definitions/grh_basis_scale.md) on the full basis index set. Then for every $`b\in\{0,\ldots,\varrho\}`$,

```math
\lambda_v(f_{\mathfrak s}(b))=\frac{\kappa_v^{\varrho-b}}{\sqrt N}.
```

The exponent is a natural number since $`b\le\varrho`$. The square root is the real square root of $`N`$, and both it and $`\kappa_v`$ are viewed in $`\mathbb C`$ in the formula.

## Proof

Fix $`b\in\{0,\ldots,\varrho\}`$. If $`b<\varrho`$, then $`b`$ is an index $`a\in\{0,\dots,\varrho-1\}`$. Since [the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions is the left injection, $`f_{\mathfrak s}(b)`$ is the first-summand basis index $`e_a`$. The value of $`\lambda_v`$ at this index is $`\kappa_v^{\varrho-a}/\sqrt N`$. This is the desired expression because $`a=b`$.

If $`b=\varrho`$, then $`b`$ is the last position of the frame. By the definition of $`f_{\mathfrak s}`$, $`f_{\mathfrak s}(b)=z`$, the extra index of the middle summand. The value of $`\lambda_v`$ at $`z`$ evaluates the same scaling expression at the natural number $`\varrho`$. Its value is $`\kappa_v^{\varrho-\varrho}/\sqrt N=1/\sqrt N`$, using the zeroth-power convention, which also applies when $`\kappa_v=0`$. This is exactly the right-hand side for $`b=\varrho`$. These two cases exhaust the frame positions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L169-L170)

```lean
lemma basisScale_besselFrame : ∀ b, S.basisScale v (𝔰.besselFrame b) =
  S.kappa v ^ (𝔰.ϱ - b) / √S.N := by simp [basisScale]
```
