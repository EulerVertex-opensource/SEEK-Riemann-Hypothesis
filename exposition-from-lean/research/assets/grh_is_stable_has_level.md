---
type: lemma
title: "Stability of the level sets under left and right Bessel unipotent multiplication"
status: draft
source:
  kind: note
depends_on: [grh_leading_minor_frame_gram_bessel_u_mul, grh_frame_disc_frame_gram_bessel_u_mul, grh_submatrix_mul_bessel_frame, grh_frame_matrix_unitriangular, grh_frame_image_mul_vec]
uses_definitions: [grh_filling_is_stable, grh_filling_has_level, grh_frame_products, grh_is_normal_form, grh_form_frame_gram, grh_frame_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isStable_hasLevel"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "64-67"
  statement_hash: "9e5931a3a907"
  proof_hash: "4e715880531c"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a CM type, given by a complex embedding inducing each infinite place, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Write $`N`$ for the prime of $`S`$, viewed in $`E`$, and let $`G=G_S(E)`$. This is the unitary group for the Hermitian form $`h`$ with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$ indexed by $`0\le i<\varrho`$, and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, with the final middle coordinate indexed by $`z`$. Let $`\mathsf U(E)\le G`$ be the block upper unitriangular subgroup for the levels $`i`$ on $`e_i`$, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on $`e_i^*`$.

Index the frame $`f=(e_0,\ldots,e_{\varrho-1},z)`$ by $`0,\ldots,\varrho`$. For $`g\in G`$, let $`Z(g)=(h(f_a,gf_b))_{0\le a,b\le\varrho}`$ be the matrix of [frame products](../definitions/grh_frame_products.md) and let $`D_\ell(g)`$ be its leading principal minor of size $`\ell`$, with $`D_0(g)=1`$. Define the term discriminant

```math
\mathfrak d_S(g)=D_{\varrho+1}(g)\overline{D_{\varrho+1}(g)}-N^2D_\varrho(g)\overline{D_\varrho(g)}.
```

For each $`j\in\{0,\ldots,\varrho+1\}`$, let $`L_j`$ consist of those $`g\in G`$ that [have level](../definitions/grh_filling_has_level.md) $`j`$, that is, for which all three conditions hold:

- There is a single $`c\in E`$ with $`c\bar c=1`$ such that, for every frame index $`a\ge j`$, there are coefficient vectors $`x,y\in E^{\{0,\ldots,\varrho\}}`$ with $`x_a=c`$, $`y_a=1`$, and $`x_b=y_b=0`$ for $`b>a`$, satisfying $`\sum_b x_bf_b=g\sum_b y_bf_b`$. At $`j=\varrho+1`$ there are no such frame indices $`a`$.
- $`D_j(g)\ne 0`$.
- $`\varrho< j`$ if and only if $`\mathfrak d_S(g)\ne 0`$.

Then for every $`j\in\{0,\ldots,\varrho+1\}`$, every $`u\in \mathsf U(E)`$, every $`u'\in \mathsf U(E)`$, and every $`\gamma\in G`$,

```math
u^{-1}\gamma u'\in L_j\quad\Longleftrightarrow\quad\gamma\in L_j.
```

## Proof

Fix $`j`$, $`u`$, $`u'`$ and $`\gamma`$ as in the statement. Write $`P(g)`$ for the first condition defining $`L_j`$, namely that $`g`$ is in [normal form from index](../definitions/grh_is_normal_form.md) $`j`$. Let $`F`$ be the matrix with columns $`f_b`$. Suppose $`P(g)`$ holds with scalar $`c`$, and for each frame index $`a\ge j`$ take witnesses $`x,y`$ with $`Fx=gFy`$. For $`v\in\mathsf U(E)`$, let $`A`$ be its submatrix on the frame rows and columns. Applying the [restriction of a matrix product to the Bessel frame](grh_submatrix_mul_bessel_frame.md) with the identity matrix and all rows gives $`vF=FA`$. Thus $`F(Ax)=vgFy`$. Since $`v\in\mathsf U(E)`$, its [frame submatrix is upper unitriangular](grh_frame_matrix_unitriangular.md). As $`x`$ vanishes above $`a`$, so does $`Ax`$, and $`(Ax)_a=x_a=c`$. Hence $`(Ax,y)`$ witnesses $`P(vg)`$ at every such $`a`$ with the same $`c`$.

For inversion, [multiplication using the frame columns](grh_frame_image_mul_vec.md) identifies the frame combination for $`g^{-1}`$ with $`g^{-1}F`$ applied to its coefficient vector. Applying $`g^{-1}`$ to $`Fx=gFy`$ and scaling by $`\bar c`$ gives $`F(\bar c y)=g^{-1}F(\bar c x)`$. Both coefficient vectors still vanish above $`a`$, and their entries at $`a`$ are $`\bar c`$ and $`\bar c c=1`$. The scalar $`\bar c`$ works for every $`a`$ and has norm one since $`\bar c\,\overline{\bar c}=\bar c c=1`$. This proves $`P(g^{-1})`$.

Assume $`P(\gamma)`$. Since $`u^{-1}\in \mathsf U(E)`$, left multiplication gives $`P(u^{-1}\gamma)`$. Inversion gives $`P((u^{-1}\gamma)^{-1})`$. Now $`(u')^{-1}\in \mathsf U(E)`$, so another left multiplication gives $`P((u')^{-1}(u^{-1}\gamma)^{-1})`$. Inverting once more gives $`P(u^{-1}\gamma u')`$. Conversely, if $`P(u^{-1}\gamma u')`$ holds, apply this implication to $`u^{-1}\gamma u'`$ with the subgroup elements $`u^{-1}`$ and $`(u')^{-1}`$. The resulting argument of $`P`$ is $`u(u^{-1}\gamma u')(u')^{-1}=\gamma`$. This proves equivalence of the normal-form conditions.

Apply the [invariance of the leading frame Gram minors under Bessel unipotent multiplication](grh_leading_minor_frame_gram_bessel_u_mul.md) to the middle form of $`S`$ over $`E`$. Since $`Z(g)`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md) $`Z_T(g)`$ for that middle form $`T`$, this gives $`D_j(u^{-1}\gamma u')=D_j(\gamma)`$. For the same form and the scalar $`N\in E`$, the [invariance of the frame discriminant under Bessel unipotent multiplication](grh_frame_disc_frame_gram_bessel_u_mul.md) gives $`\mathfrak d_S(u^{-1}\gamma u')=\mathfrak d_S(\gamma)`$, because $`\mathfrak d_S(g)`$ is the [frame discriminant](../definitions/grh_frame_disc.md) $`\mathfrak d_N(Z(g))`$ with that scalar. The first equality preserves the nonvanishing of $`D_j`$. The second preserves the nonvanishing of $`\mathfrak d_S`$, so it also preserves the third condition with the same $`j`$. Taking the conjunction of the three equivalences gives the required membership equivalence, that is, $`L_j`$ is [stable](../definitions/grh_filling_is_stable.md) under $`\mathsf U(E)`$ on both sides.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L64-L67)

```lean
lemma Filling.isStable_hasLevel j : S.IsStable {γ | S.HasLevel j γ} := fun _ a _ b _ ↦ .and ⟨(by
  simpa [mul_assoc] using ·.besselU_mul a |>.inv.besselU_mul b |>.inv),
  (·.besselU_mul (inv_mem a) |>.inv.besselU_mul (inv_mem b)
  |>.inv)⟩ (by simp [leadingMinor_frameGram_besselU_mul, frameDisc_frameGram_besselU_mul, *])
```
