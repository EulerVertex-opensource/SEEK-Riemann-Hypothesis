---
type: lemma
title: "Cuspidality of Green’s class function for every polynomial"
status: draft
source:
  kind: note
depends_on: [grh_is_cuspidal_green_cuspidal]
uses_definitions: [grh_green_tau, grh_hall_green_cuspidal, grh_block_average, grh_hall_is_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isCuspidal_greenTau"
  module: "Lib.LocalGL.Green.GreenTau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/GreenTau.lean"
  lines: "26-27"
  statement_hash: "dd0aa8fcb573"
  proof_hash: "1f5912c2328c"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, let $`T`$ be a complex-valued multiplicative character of $`K`$, and let $`P\in k[X]`$. Set $`q=|k|`$ and $`d=\deg P`$, with $`d=0`$ for the zero polynomial. Put $`Q=q^d`$. Use the choice operator $`\varepsilon`$ to select $`x\in K`$ satisfying $`P(x)=0`$, with evaluation through the given $`k`$-algebra structure, and then to select $`e\in\mathbb N`$ satisfying $`T(x)=\exp(2\pi i/(Q-1))^e`$. Each selection satisfies its predicate whenever a witness exists and has an unspecified value otherwise. The quotient in the exponential is complex division, with value $`0`$ when $`Q=1`$.

Write $`C_\eta`$ for [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md) of $`\eta`$ over $`k`$, where $`\eta`$ is the function $`K\to\mathbb C`$ underlying the character $`T^e`$. Thus $`C_\eta=(\beta_\eta\cdot\mu)*\mathbf 1`$, where $`\beta_\eta`$ sums $`\eta`$ over the roots in $`K`$ of the characteristic polynomial, counted with multiplicity, $`\cdot`$ is pointwise multiplication, $`*`$ is the Hall induction product, and $`\mu`$ is the inverse of the constant function $`\mathbf 1`$ for that product. [Green's class function](../definitions/grh_green_tau.md) $`\tau_P`$ of $`P`$, formed with $`T`$, takes the value $`(-1)^dC_\eta`$ on similarity classes of dimension $`d`$ and is zero on classes of every other dimension.

For every pair of similarity classes $`a,b`$ of square matrices over $`k`$, if their dimensions $`m,n`$ are both nonzero, the following average vanishes. With representatives $`A`$ on $`k^m`$ and $`B`$ on $`k^n`$, set $`U_Y(w,v)=(Bw,Yw+Av)`$ on $`k^n\oplus k^m`$. Then

```math
\frac{1}{q^{mn}}\sum_{Y\in\mathrm{Hom}_k(k^n,k^m)}\tau_P([U_Y])=0.
```

Here $`[U_Y]`$ denotes the similarity class of $`U_Y`$.

## Proof

Fix $`a,b`$ of nonzero dimensions $`m,n`$. The average is independent of the representatives. If $`A'=SAS^{-1}`$ and $`B'=RBR^{-1}`$, conjugation by $`R\oplus S`$ sends $`U_X`$ to the corresponding block endomorphism for $`A',B'`$ with off-diagonal map $`SXR^{-1}`$. The map $`X\mapsto SXR^{-1}`$ is a bijection of the indexing set, so the average agrees with the [block average](../definitions/grh_block_average.md) $`\mathrm{Av}\tau_P(a,b)`$, which uses the chosen representatives of $`a,b`$. There are $`q^{mn}`$ off-diagonal maps because each is determined by the $`mn`$ entries of its matrix over $`k`$.

For every $`X`$, the class $`[U_X]`$ has dimension $`n+m`$ by the dimension of the similarity class of an endomorphism, since $`U_X`$ acts on $`k^n\oplus k^m`$. If $`n+m\ne d`$, the restriction to dimension $`d`$ in the dimension-$`d`$ part therefore makes every summand zero. This also covers $`d=0`$, since both block dimensions are nonzero.

If $`n+m=d`$, the same restriction gives $`\tau_P([U_X])=(-1)^d C_\eta([U_X])`$ for every $`X`$. Pulling this common scalar out of the finite mean, as in the rule that a constant factor pulls out of a finite mean, gives
```math
\frac{1}{q^{mn}}\sum_{X\in\mathrm{Hom}_k(k^n,k^m)}\tau_P([U_X])
= (-1)^d \mathrm{Av}C_\eta(a,b).
```
[Cuspidality of the Green class function](grh_is_cuspidal_green_cuspidal.md) holds for $`C_\eta`$ for every function $`\eta\colon K\to\mathbb C`$, so it applies to the function underlying $`T^e`$. By the definition of [cuspidality](../definitions/grh_hall_is_cuspidal.md), its block average at $`a,b`$ is zero because $`m`$ and $`n`$ are both nonzero. Thus the displayed average vanishes in this case as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/GreenTau.lean#L26-L27)

```lean
/-- For every polynomial P and multiplicative character T of K, τ_P is cuspidal: its mean over block
triangular matrices with given diagonal blocks vanishes whenever both blocks have nonzero
dimension. -/
lemma isCuspidal_greenTau : (greenTau T P).IsCuspidal := fun _ ↦ by
  simp_intro ..; split <;> simp; apply_rules [isCuspidal_greenCuspidal]
```
