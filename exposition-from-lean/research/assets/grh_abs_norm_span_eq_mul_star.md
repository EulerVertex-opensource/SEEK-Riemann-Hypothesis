---
type: lemma
title: "Absolute norm of a principal ideal in an imaginary quadratic field"
status: draft
source:
  kind: note
depends_on: [grh_finrank_eq_two_mul_card_infinite_place]
uses_definitions: [grh_quad_field_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "QuadField.absNorm_span_eq_mul_star"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "113-114"
  statement_hash: "c3337df5884a"
  proof_hash: "3bbd078da52e"
---

## Statement

For every natural number $`d`$ with $`d\equiv 3\pmod 4`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers. For every $`y\in\mathcal O_K`$,
```math
N_{\mathrm{abs}}(y\mathcal O_K)\,1_{\mathcal O_K}=y\,\overline y.
```
Here $`\overline y`$ denotes the involution induced by complex conjugation, and the natural-number-valued absolute ideal norm is viewed in $`\mathcal O_K`$ via the canonical map from $`\mathbb N`$. For a nonzero ideal $`J`$, its absolute norm is $`|\mathcal O_K/J|`$; the zero ideal has absolute norm $`0`$. No primality assumption on $`d`$ is required.

## Proof

Write $`z\in\mathbb C`$ for the image of $`y`$ under the given embedding, and let $`\lVert z\rVert`$ denote its usual complex modulus. First, the principal ideal norm satisfies
```math
N_{\mathrm{abs}}(y\mathcal O_K)=\left|N_{K/\mathbb Q}(y)\right|.
```
To justify this identity, if $`y\ne0`$, multiplication by $`y`$ is an injective endomorphism of the free abelian group $`\mathcal O_K`$. In an integral basis its matrix has integer entries, its image is $`y\mathcal O_K`$, and its determinant is the field norm: extending scalars to $`\mathbb Q`$ gives multiplication by $`y`$ on $`K`$. The index of the image of a nonsingular integer matrix is the absolute value of its determinant, as follows from Smith normal form. This proves the identity for $`y\ne0`$. For $`y=0`$, both sides are zero by the zero-ideal norm convention and the norm of zero.

Under the embedding of the integers into the rationals, the integral algebra norm agrees with the rational field norm, and taking absolute values commutes with this embedding. Since $`d\equiv 3\pmod 4`$, we have $`d>0`$. The generator $`i\sqrt d`$ satisfies $`X^2+d`$, which has no real root. Thus this quadratic is irreducible over $`\mathbb Q`$, so $`[K:\mathbb Q]=2`$, and $`K`$ has no real embedding. By the [degree formula for a totally complex number field](grh_finrank_eq_two_mul_card_infinite_place.md), $`K`$ has exactly one infinite place. The given inclusion represents this complex place, whose value at $`y`$ is $`\lVert z\rVert`$. In the product formula for the absolute field norm, a complex place contributes its value squared. The product therefore has the single factor $`\lVert z\rVert^2`$, giving
```math
N_{\mathrm{abs}}(y\mathcal O_K)=\left|N_{K/\mathbb Q}(y)\right|=\lVert z\rVert^2.
```
The involution on $`K`$ agrees with complex conjugation under the given embedding, and its induced involution on the ring of integers has the same image in $`\mathbb C`$. Thus the identity for the product of a complex number and its conjugate yields
```math
z\overline z=\lVert z\rVert^2.
```
Consequently the two sides of the asserted equality have identical images in $`\mathbb C`$. The inclusion $`\mathcal O_K\hookrightarrow K\hookrightarrow\mathbb C`$ is injective, so they are equal in $`\mathcal O_K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L113-L114)

```lean
lemma absNorm_span_eq_mul_star (y : 𝓞 (QuadField d)) : (span {y}).absNorm = y * star y := by
  ext; simp [← coe_norm_int, ← abs_norm_eq_norm_sq, ← cast_abs, mul_conj']
```
