---
type: lemma
title: "The CM sign determines the images of the quadratic generator and the chosen root of unity"
status: draft
source:
  kind: note
depends_on: [grh_phi_algebra_map]
uses_definitions: [grh_data_e, grh_cm_sign, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cmSign_spec"
  module: "New.Selmer.ThickSpacing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ThickSpacing.lean"
  lines: "18-20"
  statement_hash: "20d5ee9d8a1f"
  proof_hash: "6cb2ff6210a5"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`d`$ be the prime of $`P`$ and $`s`$ the tower exponent of $`D`$, and put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. Write $`a=\sqrt{-d}`$ for the image of $`i\sqrt d\in K`$ in $`E`$ (the generator of $`K`$ viewed in $`E`$), and let $`\zeta\in E`$ be the chosen primitive $`N_1(s)`$-th root of unity. For any unital ring homomorphism $`\sigma:E\to\mathbb C`$, let $`w_\sigma`$ be its infinite place and $`\Phi(w_\sigma)`$ the embedding chosen there by the specified CM type on $`E`$. Let the [sign](../definitions/grh_cm_sign.md) $`\mathrm{sgn}_\Phi(\sigma)`$ be $`1`$ if $`\sigma=\Phi(w_\sigma)`$ and $`-1`$ otherwise. Then both identities hold:

```math
\sigma(a)=\mathrm{sgn}_\Phi(\sigma)\,i\sqrt d,
\qquad
\Phi(w_\sigma)(\zeta)=\sigma(\zeta)^{\mathrm{sgn}_\Phi(\sigma)}.
```

The sign is viewed as a complex scalar in the first identity and as an integer exponent in the second.

## Proof

Set $`\tau=\Phi(w_\sigma)`$ and $`q=i\sqrt d`$. By definition, the element $`\sqrt{-d}`$ of $`E`$ is the image of $`q\in K`$ under the structure map $`K\to E`$. Since [the chosen infinite-place embeddings restrict to the inclusion of the base field](grh_phi_algebra_map.md), $`\tau`$ restricts to the given inclusion $`K\hookrightarrow\mathbb C`$, so $`\tau(a)=q`$.

Since the chosen embedding of an infinite place agrees with any inducing embedding up to complex conjugation, either $`\sigma=\tau`$ or $`\sigma`$ is the pointwise complex conjugate of $`\tau`$. In the first case the definition of the sign gives $`\mathrm{sgn}_\Phi(\sigma)=1`$. Thus $`\sigma(a)=\tau(a)=q`$ and $`\tau(\zeta)=\sigma(\zeta)=\sigma(\zeta)^1`$.

In the conjugate case, $`E`$ is totally complex, so no complex embedding of $`E`$ equals its complex conjugate; this gives $`\sigma\ne\tau`$ and hence $`\mathrm{sgn}_\Phi(\sigma)=-1`$. Therefore $`\sigma(a)=\overline{\tau(a)}=\overline q=-q`$, since $`\sqrt d`$ is real. Write $`x\mapsto x^*`$ for the CM involution on $`E`$. Since complex embeddings preserve CM conjugation, $`\tau(x^*)=\overline{\tau(x)}`$ for every $`x\in E`$. Applying this to $`\zeta`$ and using $`\zeta^*=\zeta^{-1}`$ yields

```math
\sigma(\zeta)=\overline{\tau(\zeta)}=\tau(\zeta^*)=\tau(\zeta^{-1})=\tau(\zeta)^{-1}.
```

The last equality holds because $`\tau`$ is a field embedding and $`\zeta`$ is a root of unity, hence nonzero. Taking inverses gives $`\tau(\zeta)=\sigma(\zeta)^{-1}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ThickSpacing.lean#L18-L20)

```lean
lemma cmSign_spec (σ : D.E →+* _) : σ (P.sqrtNegDInE D.s) = cmSign σ * QuadField.sqrtNegD P.d ∧
  Φ (.mk σ) (P.ζ _) = σ (P.ζ _) ^ (cmSign σ).1 := by cases Φ_eq_or σ with exact ‹_› ▸ (by
       simp [cmSign, ← RCLike.star_def, ← map_star_complex])
```
