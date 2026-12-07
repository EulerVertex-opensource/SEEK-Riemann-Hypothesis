---
type: lemma
title: "Frame Gram entries under archimedean rescaling"
status: draft
source:
  kind: note
depends_on: [grh_rat_to_inf_apply]
uses_definitions: [grh_real_frame_gram, grh_rat_to_inf, grh_filling_kappa, grh_frame_products, grh_basis_scale, grh_filling_2, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.realFrameGram_ratToInf"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "375-377"
  statement_hash: "6e7087b8d71e"
  proof_hash: "30f17859f2df"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$. Write $`N`$ for the prime of $`S`$ and $`\kappa_v`$ for the [real number](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$. Let $`J_N`$ be the Gram matrix pairing the two hyperbolic blocks by identity matrices, with identity on $`X_0`$ and entry $`-N`$ at $`z`$. Let $`J_1`$ be the corresponding complex matrix with entry $`-1`$ at $`z`$. Use the frame $`(f_0,\ldots,f_\varrho)=(e_0,\ldots,e_{\varrho-1},z)`$.

For every $`\gamma\in G_S(E)=U(J_N)(E)`$, every infinite place $`v`$ of $`E`$, and all $`a,b\in\{0,\ldots,\varrho\}`$, the following identity holds in $`\mathbb C`$.

```math
Z_{\mathfrak s}\bigl((\gamma_\infty)_v\bigr)_{ab}
=\left(\frac{\kappa_v^{\varrho-a}\kappa_v^{\varrho-b}}{N}\right)\Phi_v\bigl(Z(\gamma)_{ab}\bigr).
```

Here $`\gamma_\infty`$ is the [rational-to-infinite-places image](../definitions/grh_rat_to_inf.md) of $`\gamma`$, the [frame products](../definitions/grh_frame_products.md) are $`Z(\gamma)_{ab}=(J_N\gamma)_{f_a f_b}`$, and the [frame Gram matrix](../definitions/grh_real_frame_gram.md) is $`Z_{\mathfrak s}(y)_{ab}=(J_1y)_{f_a f_b}`$. The quotient on the right is formed in $`\mathbb R`$ and then included in $`\mathbb C`$. Both exponents are natural numbers since $`a,b\le\varrho`$.

## Proof

Fix $`\gamma`$ and $`v`$. Let $`D`$ be the diagonal complex matrix with entries given by the [normalized basis scales](../definitions/grh_basis_scale.md) $`\lambda_v`$. On each $`e_i`$ it has entry $`\kappa_v^{\varrho-i}/\sqrt N`$, and on the paired $`e_i^*`$ it has the reciprocal entry. Its entries on $`X_0`$ are $`1`$ and its entry at $`z`$ is $`1/\sqrt N`$. These entries are nonzero because $`\kappa_v\ne0`$ and $`N>0`$, since $`N`$ is prime. Write $`G=\Phi_v(\gamma)`$ for the entrywise image. By the [entry formula for the rational-to-archimedean map](grh_rat_to_inf_apply.md), the matrix $`Y`$ underlying $`(\gamma_\infty)_v`$ has entries $`Y_{ij}=G_{ij}D_{jj}/D_{ii}`$. Thus $`Y=D^{-1}GD`$.

Apply $`\Phi_v`$ entrywise to $`J_N`$. Multiplying $`\Phi_v(J_N)`$ on both sides by $`D`$ multiplies each entry by its row and column scales. Each hyperbolic pairing is unchanged because the paired scales are reciprocal, and the identity block on $`X_0`$ is unchanged because its scales are $`1`$. At $`z`$ the new entry is $`-N/(\sqrt N)^2=-1`$. Zero entries remain zero. Hence

```math
D\Phi_v(J_N)D=J_1,
\qquad
J_1Y=D\Phi_v(J_N)GD=D\Phi_v(J_N\gamma)D.
```

The last equality uses preservation of finite sums and products by the ring homomorphism $`\Phi_v`$. By the definition of the [frame submatrix of the split Gram product](../definitions/grh_form_frame_gram.md), taking the $`(f_a,f_b)`$ entry gives $`Z(\gamma)_{ab}`$ after applying $`\Phi_v`$, multiplied by the two frame scales. For every frame position $`a`$ the scale is $`\kappa_v^{\varrho-a}/\sqrt N`$, including $`a=\varrho`$ because $`f_\varrho=z`$ and $`\kappa_v^0=1`$. The product of the two scales is the complex image of $`\kappa_v^{\varrho-a}\kappa_v^{\varrho-b}/N`$ since $`(\sqrt N)^2=N`$. This gives the stated entry identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L375-L377)

```lean
@[simp] lemma realFrameGram_ratToInf : ∀ a b, realFrameGram (S.ratToInf γ v) a b =
  ↑(S.kappa v ^ (𝔰.ϱ - a) * S.kappa v ^ (𝔰.ϱ - b) /
  S.N) * Φ v (S.frameProducts γ a b) := by simp [frameGram, mul_apply, basisScale, ← ofReal_pow]
```
