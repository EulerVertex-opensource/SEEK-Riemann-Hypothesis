---
type: lemma
title: "Determinant scaling for frame Gram submatrices at an infinite place"
status: draft
source:
  kind: note
depends_on: [grh_real_frame_gram_rat_to_inf]
uses_definitions: [grh_real_frame_gram, grh_rat_to_inf, grh_frame_scale_sq, grh_frame_products, grh_filling_2, grh_filling_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.det_submatrix_realFrameGram_ratToInf"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "379-382"
  statement_hash: "0bb5bb8e8da9"
  proof_hash: "6401bd994c73"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`v`$, with a chosen complex embedding $`\Phi_v:E\to\mathbb C`$ inducing $`v`$. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho`$, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with prime $`N`$. Take $`\gamma\in G_S(E)`$, the unitary group of the form with $`\varrho`$ hyperbolic pairs, the identity on $`X_0`$, and coefficient $`-N`$ at $`z`$. Take an infinite place $`v`$ of $`E`$, a finite index set $`I`$, and any map $`e:I\to\{0,\ldots,\varrho\}`$. For a matrix $`M`$ indexed by $`\{0,\ldots,\varrho\}`$, write $`M[e,e]=(M_{e(a),e(b)})_{a,b\in I}`$.

Let $`\kappa_v=\mathrm{Re}\bigl(g\,\Phi_v(\varpi)/(2\pi i)\bigr)`$ be the [real number](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$, where $`g`$ is the product of the two level primes of $`S`$ and $`\varpi`$ is its different generator. Let $`P=Z(\gamma)`$ be the matrix over $`E`$ of [pairings between the frame and its image](../definitions/grh_frame_products.md) under $`\gamma`$. Let $`Z=Z_{\mathfrak s}((\gamma_\infty)_v)`$ be the complex [frame-pairing matrix](../definitions/grh_real_frame_gram.md) for the [rescaled image](../definitions/grh_rat_to_inf.md) of $`\gamma`$ at $`v`$, with middle form given by the identity on $`X_0`$ and coefficient $`-1`$ at $`z`$. Then

```math
\det Z[e,e]=\left(\prod_{a\in I}\frac{\kappa_v^{2(\varrho-e(a))}}{N}\right)\Phi_v\bigl(\det P[e,e]\bigr).
```

The product is formed in $`\mathbb R`$ and then viewed in $`\mathbb C`$. The exponents are natural numbers, since $`e(a)\le\varrho`$. The map $`e`$ may repeat indices, and $`I`$ may be empty, in which case both determinants and the product are $`1`$.

## Proof

For $`a\in I`$, set $`d_a=\kappa_v^{\varrho-e(a)}\in\mathbb R`$. The [entrywise identity for frame Gram entries under archimedean rescaling](grh_real_frame_gram_rat_to_inf.md), applied at $`e(a),e(b)`$, gives

```math
Z[e,e]_{a,b}=\frac{d_a d_b}{N}\,\Phi_v(P[e,e]_{a,b}),
```

where the real quotient is viewed in $`\mathbb C`$. The filling axiom $`N\ge 5`$ ensures that $`N`$ is nonzero. For any permutation $`\sigma`$ of $`I`$, the corresponding product in the Leibniz expansion is therefore

```math
\begin{aligned}
\prod_{a\in I} Z[e,e]_{a,\sigma(a)}
&=\left(\prod_{a\in I}\frac{d_a d_{\sigma(a)}}{N}\right)\prod_{a\in I}\Phi_v(P[e,e]_{a,\sigma(a)})\\
&=\left(\prod_{a\in I}\frac{d_a^2}{N}\right)\prod_{a\in I}\Phi_v(P[e,e]_{a,\sigma(a)}).
\end{aligned}
```

Indeed, the first scalar product is $`\bigl(\prod_a d_a/N\bigr)\bigl(\prod_a d_{\sigma(a)}\bigr)`$, with the division by $`N`$ in each factor of the first product. Since $`\sigma`$ is a bijection of $`I`$, the second product is $`\prod_a d_a`$. Combining the two products gives the displayed factor, and the power law gives $`d_a^2=\kappa_v^{2(\varrho-e(a))}`$.

Now sum over the permutations with their signs, as in the Leibniz formula for the determinant. The scalar factor is independent of $`\sigma`$, so it comes outside the sum. The remaining signed sum is $`\Phi_v(\det P[e,e])`$ because the ring homomorphism $`\Phi_v`$ preserves finite sums, finite products, and the signs $`1`$ and $`-1`$. This gives the claimed identity. The reindexing uses only the permutation of $`I`$, so repeated values of $`e`$ are allowed. For empty $`I`$, the same expansion has the unique empty permutation with sign $`1`$ and empty product $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L379-L382)

```lean
lemma det_submatrix_realFrameGram_ratToInf {n} [Fintype n] (e : n → _) :
  ((realFrameGram (S.ratToInf γ v)).submatrix e e).det = (∏ a, delta% S.frameScaleSq v (e a)) * Φ v
  ((S.frameProducts γ).submatrix e e).det := by simp [det_apply, sq,
  mul_sum, mul_smul_comm, prod_pow_eq_pow_sum, Equiv.sum_comp _ (𝔰.ϱ - e ·)]
```
