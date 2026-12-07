---
type: lemma
title: "Difference of transported frame vectors under equality on the complementary rows"
status: draft
source:
  kind: note
depends_on: [grh_rat_to_inf_apply, grh_bessel_frame_cast_succ]
uses_definitions: [grh_frame_image, grh_frame_vector, grh_rat_to_inf, grh_bessel_frame, grh_basis_scale, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameVector_sub_eq_sum"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "443-447"
  statement_hash: "00affdfada7d"
  proof_hash: "30b3329f5d1f"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and write $`\Phi_v:E\to\mathbb C`$ for the chosen embedding at each infinite place $`v`$. Fix a shape $`\mathfrak s`$ with $`r`$ hyperbolic pairs and finite index set $`\kappa`$, and a filling $`S`$ for $`E`$ and $`\mathfrak s`$. Put $`I=\{0,\ldots,r-1\}\sqcup(I_{\mathrm{mid}}\sqcup\{0,\ldots,r-1\})`$, where $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ is the [middle index set](../definitions/grh_middle_index.md). Write $`\iota_L`$ and $`\iota_R`$ for the two outer coproduct inclusions. For $`b\in\{0,\ldots,r\}`$ let $`p_b=f_{\mathfrak s}(b)\in I`$, where $`f_{\mathfrak s}`$ is the [Bessel frame](../definitions/grh_bessel_frame.md). For $`a\in\{0,\ldots,r-1\}`$ we have $`p_a=\iota_L(a)`$, and the last frame index $`p_r`$ is the coordinate of $`z`$.

Let $`\gamma,\gamma'\in G_S(E)`$, the unitary group of the form with $`r`$ hyperbolic pairs and middle block $`\mathrm{diag}(1_{\kappa},-N)`$, where $`N`$ is the prime of $`S`$. Suppose their [frame images](../definitions/grh_frame_image.md) agree on the second row block. Explicitly, when writing group elements as their underlying matrices, assume $`\gamma_{\iota_R(t),p_b}=\gamma'_{\iota_R(t),p_b}`$ for every $`t\in I_{\mathrm{mid}}\sqcup\{0,\ldots,r-1\}`$ and every $`b\in\{0,\ldots,r\}`$.

Write $`A_v(g)=(g_\infty)_v\in G_1`$ for the [rescaled image](../definitions/grh_rat_to_inf.md) of $`g`$ at $`v`$, and $`\lambda_v(i)\in\mathbb C`$ for the [basis scales](../definitions/grh_basis_scale.md). Here $`G_1`$ is the complex unitary group with the same hyperbolic pairs and middle block $`\mathrm{diag}(1_{\kappa},-1)`$. For $`x\in G_1`$, let $`x^{-1}f_b=x^{-1}e_{p_b}\in\mathbb C^I`$ be the [inverse-translated frame vector](../definitions/grh_frame_vector.md), where $`e_i`$ denotes the coordinate vector at $`i`$. Then for every $`y\in G_1`$, every infinite place $`v`$ of $`E`$, and every $`b\in\{0,\ldots,r\}`$,

```math
\bigl(A_v(\gamma)^{-1}y\bigr)^{-1}f_b-\bigl(A_v(\gamma')^{-1}y\bigr)^{-1}f_b
=\sum_{a=0}^{r-1}
\left(\Phi_v\bigl((\gamma-\gamma')_{\iota_L(a),p_b}\bigr)\,
\frac{\lambda_v(p_b)}{\lambda_v(p_a)}\right)y^{-1}f_a.
```

Complex division is interpreted with the convention $`u/0=0`$.

## Proof

Fix $`y,v,b`$. Since $`(A^{-1}y)^{-1}=y^{-1}A`$ in $`G_1`$, the definition of the frame vectors and linearity of multiplication by $`y^{-1}`$ show that the left-hand side is $`y^{-1}(A_v(\gamma)-A_v(\gamma'))e_{p_b}`$.

By [the matrix entries of the rational-to-archimedean map](grh_rat_to_inf_apply.md), the $`(i,p_b)`$ entry of $`A_v(g)`$ is $`\Phi_v(g_{i,p_b})\lambda_v(p_b)/\lambda_v(i)`$, with the scale ratio formed first. The ratio is the same for both matrices, and the ring homomorphism $`\Phi_v`$ preserves subtraction. Thus the $`i`$-th coordinate of $`(A_v(\gamma)-A_v(\gamma'))e_{p_b}`$ is

```math
\Phi_v\bigl((\gamma-\gamma')_{i,p_b}\bigr)\,\frac{\lambda_v(p_b)}{\lambda_v(i)}.
```

The hypothesis makes this coordinate zero for every $`i`$ in the image of $`\iota_R`$, since the corresponding entries are equal and $`\Phi_v(0)=0`$. The disjoint union defining $`I`$ leaves precisely the indices $`\iota_L(a)`$ for $`a\in\{0,\ldots,r-1\}`$. Expanding the column in the coordinate basis therefore gives

```math
(A_v(\gamma)-A_v(\gamma'))e_{p_b}
=\sum_{a=0}^{r-1}
\left(\Phi_v\bigl((\gamma-\gamma')_{\iota_L(a),p_b}\bigr)\,
\frac{\lambda_v(p_b)}{\lambda_v(\iota_L(a))}\right)e_{\iota_L(a)}.
```

By [the description of the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions, $`\iota_L(a)=p_a`$. Applying $`y^{-1}`$ to the finite sum sends $`e_{p_a}`$ to $`y^{-1}f_a`$ and preserves the coefficients. This yields the stated identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L443-L447)

```lean
lemma frameVector_sub_eq_sum (h : (frameImage γ.1.1).toRows₂ = toRows₂ (frameImage γ')) y v b :
  frameVector ((S.ratToInf γ v)⁻¹ * y) b - frameVector ((S.ratToInf γ' v)⁻¹ * y) b = ∑ a, (Φ v
  ((γ.1.1 - γ') (.inl a) (𝔰.besselFrame b)) * (S.basisScale v (𝔰.besselFrame b) / S.basisScale v
  (𝔰.besselFrame a.castSucc))) • frameVector y
  a.castSucc := by ext; simp_all [frameVector, sub_mul]; grind
```
