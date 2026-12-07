---
type: lemma
title: "The bordered Gram determinant of a term of level j"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_algebra_map, grh_frame_gram_inv, grh_det_padded_leading, grh_exists_frame_image_eq_of_is_normal_form, grh_frame_products_mul_vec_of_frame_image_eq, grh_star_mul_last_eq_of_frame_image_eq]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_2, grh_filling_has_level, grh_rat_gram, grh_minor_norm, grh_gen_index_2, grh_frame_products, grh_frame_image, grh_padded_leading, grh_is_normal_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.HasLevel.abs_norm_bordered_det"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "25-50"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$ with prime $`N`$. Let $`J_S`$ be its [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis, with basis vectors $`e_a`$ ($`0\le a<\varrho`$) in the first summand, the middle vectors including $`z`$, and the dual vectors $`e^*_a`$ ($`0\le a<\varrho`$) in the last summand. Let $`\gamma`$ be in the [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$ and assume that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j\in\{0,\dots,\varrho+1\}`$.

Let $`P`$ be the matrix over $`E`$ whose columns are, in this order of groups,

```math
e_a\ (0\le a<\varrho),\qquad \gamma e_a\ (a< j),\qquad e^*_a\ (j\le a<\varrho),\qquad z,\qquad \gamma z,
```

and let $`M=P^{\mathrm H}J_SP+N\,\Delta`$, where $`\Delta`$ is the diagonal matrix with entry $`1`$ at the columns of the last three groups ($`e^*_a`$ for $`j\le a<\varrho`$, $`z`$ and $`\gamma z`$) and $`0`$ elsewhere. Then

```math
\mathrm{ind}_{\mathbb A_{E,f}}\bigl(\iota(\det M)\bigr)=\bigl(N^{2f}\,m_j(\gamma)\bigr)^2,
```

where $`\iota(\det M)`$ is the image of $`\det M`$ in the finite adeles (the entrywise embedding of $`M`$ followed by the determinant), $`\mathrm{ind}_{\mathbb A_{E,f}}`$ is the [generalised index](../definitions/grh_gen_index_2.md), $`f=\#\mathrm{Inf}(E)`$ is the number of infinite places, and $`m_j(\gamma)`$ is the [normalized norm of the leading frame minor](../definitions/grh_minor_norm.md).

## Proof

Write $`x\mapsto\bar x`$ for the CM involution of $`E`$, $`\mathrm N=\mathrm N_{E/\mathbb Q}`$, and $`D_m(\gamma)`$ for the leading principal minor of order $`m`$ of the [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$. The frame is $`f_b=e_b`$ for $`b<\varrho`$ and $`f_\varrho=z`$.

**Step 1 (the Hermitian form).** For column vectors $`u,w`$ over $`E`$ put $`h(u,w)=\bar u^{\mathsf T}J_Sw`$. The entries of $`J_S`$ are $`0`$, $`1`$ and $`-N`$, which are fixed by the involution, so $`J_S^{\mathrm H}=J_S`$ and $`h(w,u)=\overline{h(u,w)}`$. For any matrix $`Q`$ the entry of $`Q^{\mathrm H}J_SQ`$ at the columns $`x,y`$ of $`Q`$ is $`h(Q_x,Q_y)`$. Since $`\gamma^{\mathrm H}J_S\gamma=J_S`$, we have $`h(\gamma u,\gamma w)=h(u,w)`$, and $`\gamma^{-1}\in G_S(E)`$ as $`G_S(E)`$ is a group. From the block form of $`J_S`$ in the [definition](../definitions/grh_rat_gram.md):

```math
h(e_a,e_b)=h(e^*_a,e^*_b)=0,\qquad h(e^*_a,e_b)=\delta_{ab},\qquad h(e_a,z)=h(e^*_a,z)=0,\qquad h(z,z)=-N .
```

By definition $`Z(\gamma)_{ab}=h(f_a,\gamma f_b)`$. Applying the invariance to $`\gamma`$ gives

```math
Z(\gamma^{-1})_{ab}=h(f_a,\gamma^{-1}f_b)=h(\gamma f_a,f_b).
```

Finally, $`N`$ is prime, so $`N\ne0`$ in $`E`$ (characteristic $`0`$), and $`J_S`$ is invertible: the hyperbolic part is its own inverse and the middle block $`\mathrm{diag}(I_\kappa,-N)`$ is invertible. Hence [the frame Gram matrix of an inverse](../assets/grh_frame_gram_inv.md) applies to $`T=\mathrm{diag}(I_\kappa,-N)`$ and gives

```math
Z(\gamma^{-1})=Z(\gamma)^{\mathrm H}. \qquad\text{(1)}
```

**Step 2 (block form of $`M`$).** For $`a\in\{0,\dots,\varrho\}`$ put

```math
v_a=\gamma e_a\ (a< j,\ a<\varrho),\qquad v_a=e^*_a\ (j\le a<\varrho),\qquad v_\varrho=\gamma z .
```

The columns of $`P`$ are then exactly the vectors $`f_0,\dots,f_\varrho`$ (the $`e_a`$ and $`z`$) and $`v_0,\dots,v_\varrho`$ (the $`\gamma e_a`$ with $`a< j`$, the $`e^*_a`$ with $`j\le a<\varrho`$, and $`\gamma z`$), each appearing once. Let $`\Pi`$ be the permutation matrix with $`P\Pi=(F\mid V)`$, where $`F=(f_0,\dots,f_\varrho)`$ and $`V=(v_0,\dots,v_\varrho)`$. Then

```math
\Pi^{\mathsf T}M\Pi=(P\Pi)^{\mathrm H}J_S(P\Pi)+N\,\Pi^{\mathsf T}\Delta\Pi,
```

and $`\Pi^{\mathsf T}\Delta\Pi`$ is diagonal, with entry $`1`$ exactly at the columns $`e^*_a`$ ($`j\le a<\varrho`$), $`z=f_\varrho`$ and $`\gamma z=v_\varrho`$. Write $`\Pi^{\mathsf T}M\Pi=\begin{pmatrix}M_{FF}&M_{FV}\\ M_{VF}&M_{VV}\end{pmatrix}`$, all blocks of size $`\varrho+1`$. By Step 1:

- $`(M_{FF})_{ab}=h(f_a,f_b)+N\,\delta_{ab}\,[a=\varrho]`$. This is $`0`$ for $`a,b<\varrho`$, and $`0`$ when exactly one of $`a,b`$ equals $`\varrho`$, since $`h(e_a,z)=0`$. At $`a=b=\varrho`$ it is $`-N+N=0`$. So $`M_{FF}=0`$.
- $`(M_{VF})_{ab}=h(v_a,f_b)=:A_{ab}`$, since $`\Delta`$ has no entries off the diagonal. For $`a< j`$ with $`a<\varrho`$, $`A_{ab}=h(\gamma f_a,f_b)=Z(\gamma^{-1})_{ab}`$, and likewise $`A_{\varrho b}=h(\gamma z,f_b)=Z(\gamma^{-1})_{\varrho b}`$. For $`j\le a<\varrho`$, $`A_{ab}=h(e^*_a,f_b)=\delta_{ab}`$, because $`h(e^*_a,e_b)=\delta_{ab}`$ and $`h(e^*_a,z)=0`$.
- $`(M_{FV})_{ab}=h(f_a,v_b)=\overline{h(v_b,f_a)}=\overline{A_{ba}}`$, so $`M_{FV}=A^{\mathrm H}`$.

Thus $`A_{ab}=Z(\gamma^{-1})_{ab}`$ if $`a< j`$ or $`a=\varrho`$, and $`A_{ab}=\delta_{ab}`$ otherwise. In other words, $`A`$ is the [padded leading matrix](../definitions/grh_padded_leading.md) $`\mathrm{pad}_j(Z(\gamma^{-1}))`$ with its row $`\varrho`$ replaced by the row $`\varrho`$ of $`Z(\gamma^{-1})`$.

**Step 3 (the determinant and its index).** Conjugation by the permutation matrix $`\Pi`$ does not change the determinant, so $`\det M=\det\begin{pmatrix}0&A^{\mathrm H}\\ A&M_{VV}\end{pmatrix}`$. With $`n=\varrho+1`$,

```math
\begin{pmatrix}0&A^{\mathrm H}\\ A&M_{VV}\end{pmatrix}=\begin{pmatrix}0&I_n\\ I_n&0\end{pmatrix}\begin{pmatrix}A&M_{VV}\\ 0&A^{\mathrm H}\end{pmatrix}.
```

The first factor is a product of $`n`$ transpositions, so its determinant is $`(-1)^n`$. The second factor is block upper triangular, so its determinant is $`\det A\det A^{\mathrm H}`$. The involution is a ring homomorphism and $`\det`$ is invariant under transposition, so $`\det A^{\mathrm H}=\overline{\det A}`$. Hence

```math
\det M=(-1)^{\varrho+1}\det A\,\overline{\det A}.
```

The embedding $`\iota\colon E\to\mathbb A_{E,f}`$ is a ring homomorphism, so the determinant of the entrywise image of $`M`$ is $`\iota(\det M)`$. By [the generalised index of a principal finite adele](../assets/grh_gen_index_algebra_map.md), $`\mathrm{ind}_{\mathbb A_{E,f}}(\iota(\det M))=|\mathrm N(\det M)|`$. The involution is a field automorphism $`\sigma`$ of $`E`$, and $`\mathrm N(\sigma x)=\mathrm N(x)`$ for every $`x\in E`$: multiplication by $`\sigma x`$ is the $`\mathbb Q`$-linear map $`\sigma\circ m_x\circ\sigma^{-1}`$, which has the same determinant as $`m_x`$. Together with multiplicativity of $`\mathrm N`$ and $`|\mathrm N(-1)|=1`$, this gives

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\iota(\det M))=|\mathrm N(\det A)|^2 .
```

So it suffices to prove

```math
|\mathrm N(\det A)|=N^{2f}\,m_j(\gamma). \qquad\text{(2)}
```

We also use $`|\mathrm N(N)|=N^{[E:\mathbb Q]}=N^{2f}`$. Indeed $`E`$ is CM, hence totally complex, so all $`f`$ infinite places are complex and $`[E:\mathbb Q]=r_1+2r_2=2f`$.

**Step 4 (the case $`j=\varrho+1`$).** Here every $`a\in\{0,\dots,\varrho\}`$ satisfies $`a< j`$, so $`A=Z(\gamma^{-1})=Z(\gamma)^{\mathrm H}`$ by (1). Then $`\det A=\overline{\det Z(\gamma)}=\overline{D_{\varrho+1}(\gamma)}`$ and $`|\mathrm N(\det A)|=|\mathrm N(D_{\varrho+1}(\gamma))|`$. By the [definition](../definitions/grh_minor_norm.md), $`m_{\varrho+1}(\gamma)=|\mathrm N(D_{\varrho+1}(\gamma))|/N^{2f}`$, since $`\max(\varrho+1-\varrho,0)=1`$. As $`N^{2f}\ne0`$, this is (2).

**Step 5 (the case $`j\le\varrho`$).** Put $`Z'=Z(\gamma^{-1})`$ and $`P_0=\mathrm{pad}_j(Z')`$. Since $`\varrho\ge j`$, the row $`\varrho`$ of $`P_0`$ is the identity row $`\delta_\varrho^{\mathsf T}`$. By Step 2, $`A`$ differs from $`P_0`$ only in row $`\varrho`$, which is $`r=(Z'_{\varrho b})_b`$.

By [the determinant of a padded leading matrix](../assets/grh_det_padded_leading.md), $`\det P_0=D_j(\gamma^{-1})`$. By (1), the leading $`j\times j`$ block of $`Z'`$ is the conjugate transpose of the leading $`j\times j`$ block of $`Z(\gamma)`$, so $`\det P_0=\overline{D_j(\gamma)}`$. This is nonzero by condition 2 of the [level](../definitions/grh_filling_has_level.md), because the involution is injective. Hence $`P_0`$ is invertible over the field $`E`$.

Let $`U=AP_0^{-1}`$. For $`a\ne\varrho`$ the rows $`a`$ of $`A`$ and $`P_0`$ agree, so the row $`a`$ of $`U`$ is $`\delta_a^{\mathsf T}`$. The row $`\varrho`$ of $`U`$ is $`u=rP_0^{-1}`$. By multilinearity of the determinant in row $`\varrho`$, $`\det U=\sum_bu_b\det U_b`$, where $`U_b`$ is the identity with row $`\varrho`$ replaced by $`\delta_b^{\mathsf T}`$. For $`b\ne\varrho`$ the rows $`b`$ and $`\varrho`$ of $`U_b`$ coincide, so $`\det U_b=0`$; and $`U_\varrho=I`$. So $`\det U=u_\varrho=rP_0^{-1}\delta_\varrho`$. With

```math
y=P_0^{-1}\delta_\varrho\quad(\text{the column }\varrho\text{ of }P_0^{-1}),
```

we get $`\det U=(Z'y)_\varrho`$, and therefore

```math
\det A=\det U\,\det P_0=\overline{D_j(\gamma)}\,(Z'y)_\varrho . \qquad\text{(3)}
```

For a coefficient vector $`x\in E^{\{0,\dots,\varrho\}}`$ we have $`Fx=\sum_ix_if_i`$ and $`\gamma'Fx=\gamma'\bigl(\sum_ix_if_i\bigr)`$ for any matrix $`\gamma'`$, by the definition of the [frame image](../definitions/grh_frame_image.md).

**Claim 1.** $`\gamma^{-1}`$ is [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`j`$: there is $`c'\in E`$ with $`c'\bar c'=1`$ such that for every $`a\in\{0,\dots,\varrho\}`$ with $`j\le a`$ there are $`x',y'\in E^{\{0,\dots,\varrho\}}`$ with $`\sum_ix'_if_i=\gamma^{-1}\bigl(\sum_iy'_if_i\bigr)`$, $`x'_a=c'`$, $`y'_a=1`$ and $`x'_b=y'_b=0`$ for all $`b>a`$.

*Proof of Claim 1.* By condition 1 of the [level](../definitions/grh_filling_has_level.md) for $`\gamma`$ there is $`c\in E`$ with $`c\bar c=1`$ such that for each $`a\ge j`$ there are $`x,y`$ with $`\sum_ix_if_i=\gamma\bigl(\sum_iy_if_i\bigr)`$, $`x_a=c`$, $`y_a=1`$ and $`x_b=y_b=0`$ for $`b>a`$. Put $`c'=\bar c`$; then $`c'\bar c'=\bar c\,c=c\bar c=1`$, since $`E`$ is commutative and the involution has order $`2`$. Given $`a\ge j`$, take $`x,y`$ as above, apply $`\gamma^{-1}`$ to the identity and multiply by $`\bar c`$:

```math
\sum_i\bar c\,y_if_i=\gamma^{-1}\Bigl(\sum_i\bar c\,x_if_i\Bigr).
```

So $`x'=\bar c\,y`$ and $`y'=\bar c\,x`$ satisfy $`x'_a=\bar c=c'`$, $`y'_a=\bar c\,c=1`$, and $`x'_b=y'_b=0`$ for $`b>a`$. $`\square`$

**Claim 2.** There is $`w\in E^{\{0,\dots,\varrho\}}`$ with

```math
Fw=\gamma^{-1}Fy .
```

*Proof of Claim 2.* Recall $`j\le\varrho`$ in this step. By Claim 1 and [matching frame images with prescribed tail coefficients](../assets/grh_exists_frame_image_eq_of_is_normal_form.md), applied to $`\gamma^{-1}\in G_S(E)`$ and the vector $`\delta_\varrho`$, there are $`w,y'\in E^{\{0,\dots,\varrho\}}`$ with $`y'_a=(\delta_\varrho)_a`$ for all $`a\ge j`$ and $`Fw=\gamma^{-1}Fy'`$. We show $`P_0y'=\delta_\varrho`$. For $`a\ge j`$ the row $`a`$ of $`P_0`$ is $`\delta_a^{\mathsf T}`$, so $`(P_0y')_a=y'_a=(\delta_\varrho)_a`$. For $`a< j`$ the row $`a`$ of $`P_0`$ is the row $`a`$ of $`Z'`$, so $`(P_0y')_a=(Z'y')_a`$. By [the frame product identity for shared vectors](../assets/grh_frame_products_mul_vec_of_frame_image_eq.md), applied to $`\gamma^{-1}`$ and the pair $`(w,y')`$, $`Z'y'=-N\,w_\varrho\,\delta_\varrho`$; since $`a< j\le\varrho`$, its entry $`a`$ is $`0=(\delta_\varrho)_a`$. Hence $`P_0y'=\delta_\varrho`$, and as $`P_0`$ is invertible, $`y'=P_0^{-1}\delta_\varrho=y`$. So $`w`$ satisfies the claim. $`\square`$

Fix $`w`$ as in Claim 2.

Applied to $`\gamma^{-1}\in G_S(E)`$ with $`x=w`$, [the frame product identity for shared vectors](../assets/grh_frame_products_mul_vec_of_frame_image_eq.md) gives $`Z'y=-N\,w_\varrho\,\delta_\varrho`$, so $`(Z'y)_\varrho=-Nw_\varrho`$. Applied to the same equation, [the equality of last coordinates](../assets/grh_star_mul_last_eq_of_frame_image_eq.md) gives $`\bar w_\varrho w_\varrho=\bar y_\varrho y_\varrho`$. Since the row $`\varrho`$ of $`P_0`$ is $`\delta_\varrho^{\mathsf T}`$,

```math
y_\varrho=(P_0^{-1})_{\varrho\varrho}=\sum_b(P_0)_{\varrho b}(P_0^{-1})_{b\varrho}=(P_0P_0^{-1})_{\varrho\varrho}=1,
```

so $`\bar w_\varrho w_\varrho=1`$. Then $`\mathrm N(w_\varrho)^2=\mathrm N(\bar w_\varrho)\mathrm N(w_\varrho)=\mathrm N(1)=1`$ (Step 3), so $`|\mathrm N(w_\varrho)|=1`$.

By (3), $`\det A=-N\,w_\varrho\,\overline{D_j(\gamma)}`$. Multiplicativity of $`\mathrm N`$, $`|\mathrm N(N)|=N^{2f}`$ and $`\mathrm N(\bar x)=\mathrm N(x)`$ give

```math
|\mathrm N(\det A)|=N^{2f}\cdot1\cdot|\mathrm N(D_j(\gamma))|.
```

Since $`j\le\varrho`$, the exponent $`\max(j-\varrho,0)`$ in the [definition](../definitions/grh_minor_norm.md) of $`m_j`$ vanishes, so $`m_j(\gamma)=|\mathrm N(D_j(\gamma))|`$. This is (2).

Combining (2) with Step 3 gives $`\mathrm{ind}_{\mathbb A_{E,f}}(\iota(\det M))=(N^{2f}m_j(\gamma))^2`$. $`\square`$

## Formalization

```lean
lemma HasLevel.abs_norm_bordered_det (h :
  S.HasLevel j γ) : let r := sumCompl (@val _ · < j); let m := isotropicFramePair γ
    let f := .map r (r ∘ inl); let s := (diagonal 1).submatrix id (inr ∘ inr ∘ r ∘ inr)
      let p := (framePair γ).submatrix id (.map (fun () ↦ 𝔰.top) fun () ↦ 𝔰.top); let P :=
          ((m.submatrix id f).fromCols
          (s.fromCols p)); let M := Pᴴ * S.ratGram * P + fromBlocks 0 0 0 ((S.N : E) • 1)
          genIndex (finAdeleMat M).det = (S.N ^ (2 * numInfPlaces E) * S.minorNorm j γ) ^ 2 :=
```
