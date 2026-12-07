---
type: lemma
title: "Terms with equal frame products and congruent middle parts differ by a lattice translate"
status: draft
source:
  kind: note
depends_on: [grh_det_padded_leading, grh_frame_image_term_position, grh_class_coord_eq_from_blocks, grh_gram_class_coord_x0, grh_is_adelic_ohat, grh_exists_preimage_lattice_eq_col_lattice, lib_strong_approximation, grh_middle_shared_vector_le, grh_col_eq_zero_of_norm_lt_one]
uses_definitions: [grh_cm_type_2, grh_stably_unram, grh_filling_2, grh_filling_classes, grh_filling_g_2, grh_filling_has_level, grh_frame_products, grh_padded_leading, grh_g_idele, grh_term_position, grh_frame_middle, grh_class_coord_x0, grh_frame_image, grh_filling_g, grh_lat_middle, grh_is_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.HasLevel.exists_frameImage_toRows₂_eq_add"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "87-122"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) that is [stably unramified](../definitions/grh_stably_unram.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$ with level element $`g`$, viewed also as a [finite idele](../definitions/grh_g_idele.md). Let $`c,c',c''`$ be in the [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$, let $`\gamma,\gamma'`$ be in the [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$, and let $`j\in\{0,\dots,\varrho+1\}`$. Assume that $`\gamma`$ and $`\gamma'`$ both [have level](../definitions/grh_filling_has_level.md) $`j`$ and have the same [frame product matrix](../definitions/grh_frame_products.md) $`Z=Z(\gamma)=Z(\gamma')`$. Let $`I`$ be a finite set and $`q\colon I\to\{0,\dots,\varrho-1\}`$ an injection whose image contains every $`a< j`$, and let $`\xi`$ be the matrix of the rows $`q(i)`$, $`i\in I`$, of the first $`\varrho`$ rows $`Z_X`$ of $`Z`$. Put $`t=g^{-1}\mathrm{pad}_j(Z)^{-1}`$, with $`\mathrm{pad}_j`$ the [padded leading matrix](../definitions/grh_padded_leading.md).

Write $`\mathrm{pos}_S`$ for the [term position](../definitions/grh_term_position.md), $`(\cdot)_{\mathrm{mid}}`$ for the [middle coordinates of the frame image](../definitions/grh_frame_middle.md), $`\iota(\cdot)`$ for the entrywise embedding into the finite adeles, $`M\widehat{\mathcal O}_E^{\,n}`$ for the column lattice and $`M^{-1}\widehat{\mathcal O}_E^{\,m}`$ for the preimage lattice. Assume that for every middle row index $`r`$, the conjugate transpose of row $`r`$ of

```math
\mathrm{pos}_S(c,c'',\gamma')_{\mathrm{mid}}-\mathrm{pos}_S(c,c',\gamma)_{\mathrm{mid}}
```

lies in $`g\cdot\iota(\xi)^{\mathrm H}\widehat{\mathcal O}_E^{\,I}+\bigl(\iota(t)^{\mathrm H}\bigr)^{-1}\widehat{\mathcal O}_E^{\,\varrho+1}`$. Then there is a $`\kappa\times I`$ matrix $`l`$ over $`E`$ such that $`B_c^{-1}|_{X_0}\,\iota(l)`$ is integral, where $`B_c^{-1}|_{X_0}`$ is the [coordinate matrix of the standard basis](../definitions/grh_class_coord_x0.md) of $`X_0`$, and such that the [frame images](../definitions/grh_frame_image.md) satisfy, in all rows except the first $`\varrho`$ (the rows of $`X_0`$, of $`z`$, and of the last block),

```math
\gamma'[\ast,f]=\gamma[\ast,f]+\begin{pmatrix}g\,l\,\xi\\0\\0\end{pmatrix},
```

the block $`g\,l\,\xi`$ occupying the rows of $`X_0`$.

## Proof

Throughout, $`A=\mathbb A_{E,f}`$, $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$, $`a\mapsto\bar a`$ is the involution of $`A`$ induced by complex conjugation of $`E`$, and a matrix over $`A`$ is *integral* if all its entries lie in $`\widehat{\mathcal O}`$. Put $`F=\{0,\dots,\varrho-1\}`$, $`M=\kappa\sqcup\{z\}`$ and $`n=\{0,\dots,\varrho\}`$, so that rows of frame images are indexed by $`F\sqcup(M\sqcup F)`$ (the blocks $`e`$, middle, $`e^*`$) and columns by $`n`$. Write $`\Gamma=\gamma[\ast,f]`$, $`\Gamma'=\gamma'[\ast,f]`$, $`Z=Z(\gamma)=Z(\gamma')`$, $`P=\mathrm{pad}_j(Z)`$ and $`C=B_c^{-1}|_{X_0}`$, an $`M\times\kappa`$ matrix over $`A`$.

**Step 0: $`P`$ and $`t`$.** Since $`\gamma`$ has level $`j`$, the leading minor $`D_j`$ of $`Z`$ is nonzero, and by [the determinant of the padded leading matrix](grh_det_padded_leading.md), $`\det P=D_j\ne0`$; so $`P`$ is invertible over $`E`$. The number $`g`$ is a [product of two primes](../definitions/grh_filling_g.md), so $`g\in\mathbb N`$, $`g\ge1`$, and $`t=g^{-1}P^{-1}`$. As $`g`$ is rational, $`\iota(g)`$ is fixed by the involution of $`A`$ and $`\Phi_v(g)=g`$ for every infinite place $`v`$.

**Step 1: the rows at $`e^*`$ and $`z`$ agree.** By the [definition of the frame products](../definitions/grh_frame_products.md), $`Z(\gamma)_{a\ell}=(J\gamma)_{f_a,f_\ell}`$. The row of $`J`$ at $`e_a`$ ($`a<\varrho`$) has its only nonzero entry $`1`$ at $`e^*_a`$, and the row of $`J`$ at $`z`$ has its only nonzero entry $`-N`$ at $`z`$. Hence
```math
Z_{a\ell}=\Gamma_{e^*_a,\ell}\quad(a<\varrho),\qquad Z_{\varrho\ell}=-N\,\Gamma_{z,\ell},
```
and the same with $`\Gamma'`$ in place of $`\Gamma`$, since $`Z(\gamma')=Z`$. As $`N\ne0`$ in $`E`$, the rows of $`\Gamma`$ and $`\Gamma'`$ at every $`e^*_a`$ and at $`z`$ coincide. In particular the first $`\varrho`$ rows of $`Z`$ are $`Z_X=\Gamma[e^*,\cdot\,]`$, so
```math
\xi_{i\ell}=Z_{q(i),\ell}=\Gamma_{e^*_{q(i)},\ell}\qquad(i\in I,\ \ell\in n).\qquad\text{(1.1)}
```
Put $`x=\Gamma'[\kappa,\cdot\,]-\Gamma[\kappa,\cdot\,]\in E^{\kappa\times n}`$, the difference of the rows at $`X_0`$. By what was just shown, the claimed identity of frame images (rows $`M\sqcup F`$) is equivalent to $`x=g\,l\,\xi`$.

**Step 2: the middle difference.** Let $`\mathcal D=\mathrm{pos}_S(c,c'',\gamma')_{\mathrm{mid}}-\mathrm{pos}_S(c,c',\gamma)_{\mathrm{mid}}\in A^{M\times n}`$. By [the frame image of a term position](grh_frame_image_term_position.md), $`\mathrm{pos}_S(c,c',\gamma)[\ast,f]=B_c^{-1}\iota(\Gamma)`$ and $`\mathrm{pos}_S(c,c'',\gamma')[\ast,f]=B_c^{-1}\iota(\Gamma')`$, with the same $`B_c^{-1}`$ because the left class is $`c`$ in both. By [the block form of the class coordinates](grh_class_coord_eq_from_blocks.md), the rows of $`B_c^{-1}`$ at $`M`$ are $`(0\mid[\,C\mid e_z\,]\mid0)`$. Taking the middle rows,
```math
\mathrm{pos}_S(c,c',\gamma)_{\mathrm{mid}}=C\,\iota(\Gamma[\kappa,\cdot\,])+e_z\,\iota(\Gamma[z,\cdot\,]),
```
and similarly for $`\gamma'`$. Since $`\Gamma'[z,\cdot\,]=\Gamma[z,\cdot\,]`$ (Step 1), $`\mathcal D=C\,\iota(x)`$.

**Step 3: unpacking the hypothesis.** Fix $`r\in M`$ and let $`\mathcal D_r`$ be row $`r`$ of $`\mathcal D`$. The hypothesis gives $`\Lambda_r\in\widehat{\mathcal O}^{\,I}`$ and $`y_r\in A^{n}`$ with
```math
\mathcal D_r^{\mathrm H}=g\,\iota(\xi)^{\mathrm H}\Lambda_r+y_r,\qquad \iota(t)^{\mathrm H}y_r\in\widehat{\mathcal O}^{\,n}.
```
Taking conjugate transposes (and using $`\bar g=g`$), $`\mathcal D_r=g\,\Lambda_r^{\mathrm H}\iota(\xi)+y_r^{\mathrm H}`$, and $`y_r^{\mathrm H}\iota(t)=(\iota(t)^{\mathrm H}y_r)^{\mathrm H}`$ is integral because $`\widehat{\mathcal O}`$ is stable under the involution. Let $`\Lambda^\ast\in A^{M\times I}`$ be the matrix with rows $`\Lambda_r^{\mathrm H}`$; it is integral for the same reason. Then
```math
\bigl(C\iota(x)-g\Lambda^\ast\iota(\xi)\bigr)\iota(t)\ \text{is integral.}\qquad\text{(3.1)}
```

**Step 4: a left inverse of $`C`$ with integral factors.** By [the Gram identity](grh_gram_class_coord_x0.md) for $`B_c^{-1}|_{X_0}`$, $`C^{\mathrm H}LC=I_\kappa`$ with $`L`$ the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), so $`C`$ has the left inverse $`C^{\mathrm H}L`$ over $`A`$. By [adelicity](grh_is_adelic_ohat.md) of $`\widehat{\mathcal O}_E`$ (here $`E`$ is stably unramified), $`\widehat{\mathcal O}\subseteq A`$ is [adelic](../definitions/grh_is_adelic.md). So [the preimage-lattice lemma](grh_exists_preimage_lattice_eq_col_lattice.md) gives $`a\in\mathrm{GL}_\kappa(A)`$ with $`Ca`$ primitive: $`Ca`$ is integral and there is an integral $`Q\in\widehat{\mathcal O}^{\,\kappa\times M}`$ with $`QCa=I_\kappa`$. Then $`aQC=(aQCa)a^{-1}=a\,a^{-1}=I_\kappa`$.

**Step 5: a rational approximation $`\mu`$.** Put $`V_0=aQ\Lambda^\ast\in A^{\kappa\times I}`$. Then $`CV_0=(Ca)Q\Lambda^\ast`$ is integral. Since $`aQC=I_\kappa`$,
```math
\iota(x)-gV_0\iota(\xi)=aQ\bigl(C\iota(x)-g\Lambda^\ast\iota(\xi)\bigr),\quad\text{so}\quad C\bigl(\iota(x)-gV_0\iota(\xi)\bigr)\iota(t)=(Ca)Q\cdot\bigl(C\iota(x)-g\Lambda^\ast\iota(\xi)\bigr)\iota(t),
```
which is integral by (3.1). Hence $`V_0`$ lies in
```math
U=\bigl\{V\in A^{\kappa\times I}:\ CV\ \text{and}\ C\bigl(\iota(x)-gV\iota(\xi)\bigr)\iota(t)\ \text{are integral}\bigr\}.
```
The set $`\widehat{\mathcal O}`$ is open in $`A`$ (part of adelicity), so integrality is an open condition on a matrix, and the two matrices in the definition of $`U`$ depend continuously on $`V`$ (their entries are polynomials in the entries of $`V`$ with coefficients in the topological ring $`A`$). So $`U`$ is open and nonempty. By [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md), $`\iota(E)`$ is dense in $`A`$, hence $`\iota(E^{\kappa\times I})`$ is dense in $`A^{\kappa\times I}`$ (product topology). Choose $`\mu\in E^{\kappa\times I}`$ with $`\iota(\mu)\in U`$, and put
```math
W:=(x-g\mu\xi)\,t\in E^{\kappa\times n}.
```
As $`\iota`$ is an entrywise ring homomorphism with $`\iota(g)=g`$, we get
```math
C\,\iota(\mu)\ \text{is integral},\qquad C\,\iota(W)\ \text{is integral}.\qquad\text{(5.1)}
```

**Step 6: many columns of $`W`$ vanish.** Let $`b\in n`$ satisfy ($`b< j\Rightarrow b=\varrho`$). Let $`p_b`$ be column $`b`$ of $`P^{-1}`$, and put $`y=\Gamma p_b`$, $`y'=\Gamma'p_b`$. Since $`Z(\gamma')=Z`$, also $`P=\mathrm{pad}_j(Z(\gamma'))`$; as $`\gamma`$ and $`\gamma'`$ both have level $`j`$, [the bound for shared frame combinations](grh_middle_shared_vector_le.md) applies to both: $`y_{e^*_a}=y'_{e^*_a}=0`$ for all $`a<\varrho`$, and $`5\sum_{k\in\kappa}|\Phi_v(y_{x_k})|^2\le1`$, $`5\sum_{k\in\kappa}|\Phi_v(y'_{x_k})|^2\le1`$ for every infinite place $`v`$. By (1.1), $`(\xi p_b)_i=y_{e^*_{q(i)}}=0`$ for every $`i\in I`$. Therefore column $`b`$ of $`W`$ is
```math
We_b=g^{-1}(x-g\mu\xi)p_b=g^{-1}xp_b=g^{-1}\bigl(y'[\kappa]-y[\kappa]\bigr).
```
For every infinite place $`v`$, using $`|u-w|^2\le2|u|^2+2|w|^2`$ and $`g\ge1`$,
```math
\sum_{k\in\kappa}|\Phi_v((W)_{kb})|^2\le\frac{2}{g^2}\sum_{k\in\kappa}\bigl(|\Phi_v(y'_{x_k})|^2+|\Phi_v(y_{x_k})|^2\bigr)\le\frac{2}{g^2}\Bigl(\frac15+\frac15\Bigr)=\frac{4}{5g^2}<1 .
```
With (5.1), [the vanishing criterion for columns](grh_col_eq_zero_of_norm_lt_one.md) (index set $`n`$, matrix $`W`$, column $`b`$) gives $`(W)_{kb}=0`$ for all $`k\in\kappa`$.

**Step 7: the matrix $`l`$.** Define $`l\in E^{\kappa\times I}`$ by $`l_{k,i}=(W)_{k,q(i)}+\mu_{k,i}`$, where $`q(i)\in F\subseteq n`$. Then $`C\iota(l)`$ is the sum of the columns $`q(i)`$ of $`C\iota(W)`$ and of $`C\iota(\mu)`$, so it is integral by (5.1).

**Step 8: $`W[\cdot,q]\,\xi=WP`$.** Fix $`k\in\kappa`$, $`\ell\in n`$; then $`(WP)_{k\ell}=\sum_{b\in n}(W)_{kb}P_{b\ell}`$. If $`b`$ is not of the form $`q(i)`$, then either $`b=\varrho`$, or $`b<\varrho`$ and $`b\notin q(I)`$, in which case $`j\le b`$ by the hypothesis on $`q`$. In both cases ($`b< j\Rightarrow b=\varrho`$) holds, so $`(W)_{kb}=0`$ by Step 6. If $`b=q(i)`$ with $`q(i)< j`$, then by the [definition](../definitions/grh_padded_leading.md) of $`\mathrm{pad}_j`$ and (1.1), $`P_{q(i),\ell}=Z_{q(i),\ell}=\xi_{i\ell}`$. If $`b=q(i)`$ with $`q(i)\ge j`$, then Step 6 gives $`(W)_{k,q(i)}=0`$. In all cases with $`b=q(i)`$, $`(W)_{k,q(i)}P_{q(i),\ell}=(W)_{k,q(i)}\xi_{i\ell}`$. As $`q`$ is injective,
```math
(WP)_{k\ell}=\sum_{i\in I}(W)_{k,q(i)}\,\xi_{i\ell}.
```

**Step 9: conclusion.** By Steps 7 and 8 and $`t=g^{-1}P^{-1}`$,
```math
g\,l\,\xi=g\,W[\cdot,q]\,\xi+g\mu\xi=g\,WP+g\mu\xi=g\,(x-g\mu\xi)\,g^{-1}P^{-1}P+g\mu\xi=x .
```
So $`\Gamma'[\kappa,\cdot\,]=\Gamma[\kappa,\cdot\,]+g\,l\,\xi`$, while the rows at $`z`$ and at $`e^*`$ agree by Step 1. This is the claimed identity on all rows except the first $`\varrho`$. Together with Step 7, $`l`$ has the required properties. $`\blacksquare`$

## Formalization

```lean
lemma HasLevel.exists_frameImage_toRows₂_eq_add [StablyUnram E]
    {c' c'' γ γ' j ι} [Fintype ι] (q : ι ↪ _) (h :
  S.HasLevel j γ) (H : ∀ a ∉ Set.range q, ↑j ≤ a.1) (h' : S.HasLevel j γ') (e : S.frameProducts γ' =
  S.frameProducts γ) : let ξ := (xRows (S.frameProducts γ)).submatrix q id
  let t := (S.g : E)⁻¹ • (paddedLeading j (S.frameProducts γ))⁻¹
  (∀ r, (frameMiddle (S.termPosition c c'' γ') - frameMiddle (S.termPosition c c' γ))ᴴ.col r ∈
    S.gIdele • colLattice (Ô E) (finAdeleMat ξ)ᴴ ⊔ preimageLattice _
  (finAdeleMat tᴴ)) → ∃ l : Matrix _ ι E, IsIntMatrix (Ô E) (S.classCoordX₀ c * finAdeleMat l) ∧
    (frameImage γ').toRows₂ = (frameImage γ).toRows₂ + fromRows
    (fromRows (S.g • (l * ξ)) 0) 0 :=
```
