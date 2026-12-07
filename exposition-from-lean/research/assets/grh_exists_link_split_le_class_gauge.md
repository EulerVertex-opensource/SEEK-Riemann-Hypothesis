---
type: lemma
title: "An integral splitting of the link with a class-gauge bound"
status: draft
source:
  kind: note
depends_on: [grh_gram_link_form_eq_zero_of_le_link, grh_det_gram_link_metric_ne_zero, grh_exists_lifts_link_disc_sq_le, grh_finrank_link, grh_minor_norm_sq_le_link_disc_sq_mul, grh_sublattice_disc_mul_index_sq_le, grh_gen_index_algebra_map, grh_gap_exists_orthogonal_split, grh_exists_is_int_matrix, grh_x_rows_conj_transpose_mul_eq, grh_gram_class_coord_x0]
uses_definitions: [grh_lattice_disc, grh_common_link, grh_frame_value_index, grh_term_position, grh_link_2, grh_has_integral_lifts, grh_pair_invariant, grh_link_disc_sq, grh_class_gauge, grh_z_form_pair, grh_rat_middle, grh_link_metric, grh_gen_index_2, grh_split_gram, grh_isotropic_frame_pair, grh_link_matrix, grh_filling_classes, grh_g_res, grh_agrees, grh_unipotent_char, grh_terms_over, grh_rat_to_fin, grh_filling_has_level, grh_is_normal_form, grh_term_disc, grh_fixes_norm_at_least, grh_vector_fixer, grh_class_coord, grh_lat_middle, grh_x_rows_index, grh_saturation_index, grh_sublattice_basis, grh_minor_norm, grh_af, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_link_split_le_classGauge"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "239-278"
  statement_hash: "0de5acdcc07b"
  proof_hash: "9cb5abfe5577"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho`$, finite index set $`\kappa`$ for $`X_0`$, and distinguished index $`k_0\in\kappa`$. Fix filling data $`S`$ over $`E`$ of shape $`\mathfrak s`$ and a class $`c\in\mathcal C_S`$. Assume that $`E`$ contains a primitive root of unity of order $`5040`$. Write $`A=\mathbb A_{E,f}`$ for the finite adeles and $`R=\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place. Put $`I=\kappa\sqcup\{*\}`$ and $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup I\sqcup\{0,\ldots,\varrho-1\}`$.

Let $`N`$ be the prime of $`S`$ and $`T=\mathrm{diag}(1_\kappa,-N)`$. For a middle Gram matrix $`T'`$, write $`J_{T'}`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T'`$ and identity blocks pairing the two isotropic blocks. Write $`G=G_S(E)=U(J_T)(E)`$ and $`f=(e_1,\ldots,e_\varrho,z_0)`$ for the frame, with $`z_0`$ the last middle basis vector. For $`g\in G`$, let $`C_g=(f_X\mid gf_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), with columns $`(e_1,\ldots,e_\varrho,ge_1,\ldots,ge_\varrho)`$, and let the [link matrix](../definitions/grh_link_matrix.md) $`L_g`$ send $`t`$ to the pair of middle coordinate blocks of $`t`$ and $`g^{-1}t`$. The [link](../definitions/grh_link_2.md) is $`\mathrm{link}_T(g)=L_g(\ker(C_g^*J_T))\subseteq E^{I\sqcup I}`$, where $`*`$ denotes conjugate transpose. Use the same coordinate constructions over $`A`$ in the lattice basis when $`g\in G^{\mathrm{lat}}_f`$. Let $`Z_{T'}=\mathrm{diag}(T'_{z\bullet},T'_{z\bullet})`$ be the [two-row block diagonal matrix](../definitions/grh_z_form_pair.md) with the $`z_0`$-row of $`T'`$ in each diagonal block. The [link metric](../definitions/grh_link_metric.md) is

```math
Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}Z_T^*Z_T.
```

Take $`c'\in\mathcal C_S`$, $`\gamma\in G`$, $`j\in\{0,\ldots,\varrho+1\}`$, $`s\in\mathsf G_S`$, and $`x\in\mathbb N`$. The [classes](../definitions/grh_filling_classes.md) are double cosets of the rational subgroup and the column level in the finite adelic unitary group of the standard form on $`E^\kappa`$. The group $`\mathsf G_S`$ is the [product](../definitions/grh_g_res.md), over the two level-prime indices and their chosen places, of the general linear groups on $`I_{\mathrm{Bessel}}`$ over the corresponding residue fields. Assume the following.

- $`s`$ [agrees](../definitions/grh_agrees.md) with $`\chi_S`$. For any $`u,u'`$ in the integral lattice stabilizer whose underlying elements belong to the Bessel unipotent subgroup, $`\mathrm{red}(u)s=s\mathrm{red}(u')`$ implies $`\chi_S(u)=\chi_S(u')`$, where $`\chi_S`$ is the [unipotent character](../definitions/grh_unipotent_char.md).
- $`\gamma\in\mathcal T(c,s,c')`$, the [set of terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Equivalently, the [term position](../definitions/grh_term_position.md) $`k=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ belongs to the integral lattice stabilizer and reduces to $`s`$. The $`h_c`$ and $`h_{c'}`$ come from the chosen representatives, $`\gamma\mapsto\gamma_f`$ is the [rational-to-finite map](../definitions/grh_rat_to_fin.md), and $`k`$ is written in the lattice basis.
- $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. Thus $`\gamma`$ is [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`j`$, the leading principal minor $`D_j`$ of size $`j`$ of the rational frame Gram matrix $`(h(f_a,\gamma f_b))_{a,b}`$ is nonzero, and $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$, where $`\mathfrak d_S(\gamma)=D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho}`$ is the [term discriminant](../definitions/grh_term_disc.md). The empty minor is $`1`$.
- $`s`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`x`$. There is a finite set of triples $`(a,w,\epsilon)`$ with $`a\in\{0,1\}`$, $`w\in\mathcal P_a`$, and $`\epsilon`$ Boolean, such that the product of the level primes $`g_a`$ over these triples is at least $`x`$. For every triple in the set there exists a nonzero $`t\in k_w^{\{0,\ldots,\varrho\}}`$ with $`s\in\mathrm{Fixer}_S(w,(\epsilon,t))`$, the [stabilizer of that frame vector](../definitions/grh_vector_fixer.md).

For a finite column index set $`F`$, a matrix $`B\in E^{(I\sqcup I)\times F}`$, and $`a\in\mathrm{GL}_F(A)`$, write the [squared link discriminant](../definitions/grh_link_disc_sq.md) as

```math
\mathrm{disc}_{Q_1}(Ba)^2=\left|N_{E/\mathbb Q}(\det(B^*Q_1B))\right|\,\mathrm{ind}(\det a)^2.
```

On an adelic unit, the [generalized index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}`$ is the reciprocal of the factor by which multiplication scales additive Haar measure. Write $`\iota(B)`$ for the entrywise embedding of a matrix over $`E`$ into $`A`$. An adelic matrix $`M\in A^{(I\sqcup I)\times F}`$ [has integral lifts](../definitions/grh_has_integral_lifts.md) for $`(c,\gamma)`$ if there are a finite index set $`P`$, a matrix $`t\in E^{I_{\mathrm{Bessel}}\times P}`$, and a matrix $`w\in A^{P\times F}`$ such that

```math
C_\gamma^*J_Tt=0,\qquad B_c^{-1}\iota(t)\,w\in R^{I_{\mathrm{Bessel}}\times F},\qquad \iota(L_\gamma t)\,w=M.
```

Here the [coordinate matrix](../definitions/grh_class_coord.md) $`B_c^{-1}`$ takes rational-basis coordinates to coordinates in the class lattice basis, and $`L_\gamma`$ acts columnwise.

Write $`\mathrm{im}_B`$ for the column span over a ring $`B`$. Use the relative additive index $`[M':M\cap M']`$, with value $`0`$ for an infinite index. Let $`T_\ell=T^{\mathrm{lat}}_{S,A}`$ be the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) and let $`X_j(k)`$ be the first $`\min(j,\varrho)`$ rows, with all columns, of the frame submatrix of $`J_{T_\ell}k`$. Let $`i_j(k)`$ be the [row-span index](../definitions/grh_x_rows_index.md) and $`\mathrm{sat}(k)`$ the [saturation index](../definitions/grh_saturation_index.md):

```math
\begin{aligned}
i_j(k)&=\bigl[\mathrm{im}_R(X_\varrho(k)^*):\mathrm{im}_R(X_j(k)^*)\cap\mathrm{im}_R(X_\varrho(k)^*)\bigr],\\
\mathrm{sat}(k)&=\bigl[R^{I_{\mathrm{Bessel}}}\cap\mathrm{im}_A(C_k):\mathrm{im}_R(C_k)\cap R^{I_{\mathrm{Bessel}}}\cap\mathrm{im}_A(C_k)\bigr].
\end{aligned}
```

For an **$`E`$-linear subspace** $`V`$ of $`E^\kappa`$, put $`H=B_c^{-1}|_{X_0}`$, the class coordinates restricted to $`X_0`$, and let $`B_H(V)`$ be the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) for $`H`$ and $`V`$, with left inverse $`H^*T_\ell`$ for $`H`$. Thus $`B_H(V)`$ is a rational basis matrix of $`V`$ embedded in $`A`$ and multiplied on the right by an invertible adelic matrix, and $`HB_H(V)`$ has entries in $`R`$ and a left inverse with entries in $`R`$. Let $`F_k`$ be the middle rows of the frame columns of $`k`$. Define the [lattice discriminant](../definitions/grh_lattice_disc.md) and the [frame-value index](../definitions/grh_frame_value_index.md) by

```math
\begin{aligned}
\mathrm{disc}(L_c\cap V)&=\sqrt{\mathrm{ind}(\det(B_H(V)^*B_H(V)))},\\
o_c(k,1,V)&=\bigl[\mathrm{im}_R(F_k^*T_\ell HB_H(V)):\mathrm{im}_R(X_\varrho(k)^*)\cap\mathrm{im}_R(F_k^*T_\ell HB_H(V))\bigr].
\end{aligned}
```

Write $`f_\infty`$ for the number of infinite places of $`E`$ and $`(j-\varrho)_+=\max(j-\varrho,0)`$, using the natural-number value of $`j`$. Write $`d_j=m_j(\gamma)`$ for the [normalized minor norm](../definitions/grh_minor_norm.md) and put

```math
\begin{aligned}
d_j&=\frac{|N_{E/\mathbb Q}(D_j)|}{N^{2(j-\varrho)_+ f_\infty}},\\
B_\gamma&=\max\left\{\prod_{w\mid\infty}|\Phi_w(\mathfrak d_S(\gamma))|,\ N^{f_\infty}d_j\right\},\\
\mathfrak d^{*}_j(c,c',\gamma)&=\frac{B_\gamma}{i_j(k)i_j(k^{-1})}.
\end{aligned}
```

In the last formula, the [class gauge](../definitions/grh_class_gauge.md), the row indices are viewed as real numbers, and division by zero has value $`0`$.

For every $`\gamma'\in G`$, let $`\mathcal L=\mathrm{link}_T(\gamma)\cap\mathrm{link}_T(\gamma')`$ and let $`V^\circ=\mathrm{link}^\circ(\gamma,\gamma')`$, the [common link](../definitions/grh_common_link.md), be the projection of $`\mathcal L\cap\ker Z_T`$ onto the $`\kappa`$ coordinates of the first middle block. Put $`\Pi_{c,c'}(\gamma,\gamma')=\mathrm{disc}(L_c\cap V^\circ)\,o_c(k,1,V^\circ)\mathrm{sat}(k)`$, the [pair invariant](../definitions/grh_pair_invariant.md), with the natural-number factors viewed as reals. Then $`\mathrm{disc}(L_c\cap V^\circ)>0`$ and $`o_c(k,1,V^\circ)\ge1`$. Moreover, there exist $`i\in\mathbb N`$, a finite index set $`\rho`$, and matrices

```math
m\in E^{(I\sqcup I)\times\rho},\qquad y\in E^{(I\sqcup I)\times\{0,\ldots,i-1\}},\qquad v\in\mathrm{GL}_{\{0,\ldots,i-1\}}(A),\qquad z\in A^{\rho\times\{0,\ldots,i-1\}}
```

with the following properties. The number $`i`$ is the truncated difference $`\max\{|\kappa|+1-\dim_E\mathcal L,0\}`$, and $`|\kappa|\le\dim_E V^\circ+i+(j-\varrho)_+`$. If $`i=0`$, then $`\mathcal L=\mathrm{link}_T(\gamma)`$. The columns of $`m`$ span $`\mathcal L`$, the columns of $`y`$ lie in $`\mathrm{link}_T(\gamma)`$, and for every $`t\in E^{\{0,\ldots,i-1\}}`$, $`yt\in\mathcal L`$ implies $`t=0`$. The columns of $`[m\;y]`$ span $`\mathrm{link}_T(\gamma)`$, and $`\iota(m)z+\iota(y)v`$ has integral lifts for $`(c,\gamma)`$. Finally, let $`x'=x`$ when $`\varrho< j`$ and $`i=0`$, and let $`x'=1`$ otherwise. Then

```math
(\Pi_{c,c'}(\gamma,\gamma')\,x')^2\mathrm{disc}_{Q_1}(yv)^2\le \mathfrak d^{*}_j(c,c',\gamma)^2,
```

where $`x'`$ is viewed as a real number in the inequality.

## Proof

Fix $`\gamma'`$, and put $`W=\mathcal L\cap\ker Z_T`$. Choose a basis matrix $`m_0`$ for $`W`$ indexed by $`\{0,\ldots,\dim_E W-1\}`$. It has a left inverse over $`E`$. Let $`p`$ be its projection onto the $`\kappa`$ coordinates of the first middle block, so $`\mathrm{im}_E(p)=V^\circ`$. Since $`N`$ is prime, the equation $`Z_Tm_0=0`$ makes the $`z_0`$-row of each middle block vanish. Also, the [vanishing of the mixed Gram matrix for column spans contained in the same link](grh_gram_link_form_eq_zero_of_le_link.md) gives $`m_0^*\mathrm{diag}(T,-T)m_0=0`$ because $`W\subseteq\mathrm{link}_T(\gamma)`$. The two middle blocks therefore contribute equal Gram matrices to $`m_0^*\mathrm{diag}(T,T)m_0`$. Each is $`p^*p`$, and the $`Z_T^*Z_T`$ term in $`Q_1`$ vanishes on $`m_0`$. Hence

```math
m_0^*Q_1m_0=p^*p.
```

By the [nonvanishing of the Gram determinant for the link metric](grh_det_gram_link_metric_ne_zero.md), this Gram matrix is nonsingular. Thus $`(p^*p)^{-1}p^*`$ is a left inverse of $`p`$, and its columns are a basis of $`V^\circ`$. In particular, $`\dim_E W=\dim_E V^\circ`$.

Extend a column basis by vectors in the kernel inside $`\mathcal L`$ with the matrix $`m_0^*Q_1`$, using the invertibility of $`m_0^*Q_1m_0`$. Obtain a matrix $`u`$ with $`r`$ columns such that $`m=[m_0\;u]`$ is a basis matrix for $`\mathcal L`$, $`m_0^*Q_1u=0`$, and $`ut\in W`$ implies $`t=0`$. Since $`m`$ has a left inverse, the nonvanishing of the Gram determinant gives the invertibility of $`m^*Q_1m`$. Extend again, inside $`\mathrm{link}_T(\gamma)`$ with the matrix $`m^*Q_1`$. Obtain a matrix $`y`$ with $`i`$ columns in $`\mathrm{link}_T(\gamma)`$ such that $`[m\;y]`$ is a basis matrix of the link, $`m^*Q_1y=0`$, and $`yt\in\mathcal L`$ implies $`t=0`$. Take $`\rho`$ to be the column index set of $`m`$. Counting the columns of the successive bases and using the [dimension of the link](grh_finrank_link.md) gives

```math
\dim_E\mathcal L=\dim_E W+r,\qquad \dim_E\mathcal L+i=|\kappa|+1.
```

These equalities give the claimed formula for $`i`$. If $`i=0`$, the inclusion $`\mathcal L\subseteq\mathrm{link}_T(\gamma)`$ is an equality because the two dimensions agree.

Put $`I_0=i_j(k)i_j(k^{-1})`$ and $`w_0=I_0\mathrm{sat}(k)`$, viewed as reals. Apply [integral lifts of a link basis with a squared discriminant bound](grh_exists_lifts_link_disc_sq_le.md) to $`[m\;y]`$, using its left inverse and its column span. It supplies an invertible adelic matrix $`e`$ for which $`\iota([m\;y])e`$ has integral lifts, with

```math
\mathrm{disc}_{Q_1}([m\;y]e)^2w_0^2\le d_j^2,\qquad w_0\ne0.
```

Apply the [orthogonal splitting of integral lifts](grh_gap_exists_orthogonal_split.md) to that lift and the equality $`m^*Q_1y=0`$. It gives an invertible adelic matrix $`a_{\mathcal L}`$ on the column set of $`m`$, along with $`v`$ and $`z`$ of the required sizes. Both $`\iota(m)a_{\mathcal L}`$ and $`\iota(m)z+\iota(y)v`$ have integral lifts, and $`\mathrm{disc}_{Q_1}(ma_{\mathcal L})^2\mathrm{disc}_{Q_1}(yv)^2=\mathrm{disc}_{Q_1}([m\;y]e)^2`$. Apply the same splitting to $`\iota(m)a_{\mathcal L}`$ and $`m_0^*Q_1u=0`$. This gives invertible adelic matrices $`a`$ and $`g`$ on the column sets of $`m_0`$ and $`u`$, respectively, and a matrix $`b`$ such that $`\iota(m_0)a`$ and $`M_u=\iota(m_0)b+\iota(u)g`$ have integral lifts. With $`\Delta_0=\mathrm{disc}_{Q_1}(m_0a)^2`$, $`\Delta_u=\mathrm{disc}_{Q_1}(ug)^2`$, and $`\Delta_y=\mathrm{disc}_{Q_1}(yv)^2`$, the second splitting gives $`\Delta_0\Delta_u=\mathrm{disc}_{Q_1}(ma_{\mathcal L})^2`$. Consequently,

```math
\Delta_0\Delta_u\Delta_y w_0^2\le d_j^2.
```

If $`Z_Tut=0`$, then $`ut\in\mathcal L\cap\ker Z_T=W`$, so $`t=0`$ by the first basis extension. Hence $`Z_Tu`$ has a left inverse because a matrix with trivial kernel has a left inverse. Also, $`\iota(Z_T)M_u=\iota(Z_Tu)\,g`$ because $`Z_Tm_0=0`$. When $`i=0`$, the equality $`\mathcal L=\mathrm{link}_T(\gamma)`$ gives $`W=\mathrm{link}_T(\gamma)\cap\ker Z_T`$, and the first dimension identity gives $`\dim_E W+r=\dim_E\mathrm{link}_T(\gamma)`$. These facts, the inclusion of the columns of $`u`$ in the link, and the integral lift of $`M_u`$ verify the hypotheses of the [rank and squared minor norm bounds from the link discriminant](grh_minor_norm_sq_le_link_disc_sq_mul.md) for the rational matrix $`u`$, the adelic matrix $`g`$, and the liftable matrix $`M_u`$. With the standing hypotheses, that lemma gives

```math
r\le 1+(j-\varrho)_+,\qquad (x')^2d_j^2\le\Delta_u B_\gamma^2.
```

Since $`|\kappa|+1=\dim_E V^\circ+r+i`$, the bound on $`r`$ gives $`|\kappa|\le\dim_E V^\circ+i+(j-\varrho)_+`$.

Apply the [existence of an integral matrix in lattice coordinates from integral lifts](grh_exists_is_int_matrix.md) to $`\iota(m_0)a`$ and the class $`c'`$. It gives an integral matrix $`n`$ in lattice coordinates with $`C_k^*J_{T_\ell}n=0`$ and

```math
Z_{T_\ell}L_k n=\iota(Z_T)\,\iota(m_0)a=0.
```

The first middle block of $`\iota(m_0)a`$ is $`\iota(p)a`$ with a zero $`z_0`$-row appended. The coordinate conclusion of the lemma therefore identifies the middle block $`n_M`$ of $`n`$ with $`H\iota(p)a`$. In particular, $`H\iota(p)a`$ is integral. Write $`n_X`$ for the first isotropic block of $`n`$. By the [middle-coordinate pairing identity for two orthogonal frames](grh_x_rows_conj_transpose_mul_eq.md), the two vanishing equations for $`n`$ imply

```math
F_k^*T_\ell n_M=X_\varrho(k)^*(-n_X).
```

The entries of $`-n_X`$ belong to $`R`$, so each column of $`F_k^*T_\ell n_M`$ lies in $`K=\mathrm{im}_R(X_\varrho(k)^*)`$.

Use the [discriminant and relative index bound for an integral adelic matrix](grh_sublattice_disc_mul_index_sq_le.md) with the subspace $`V^\circ`$, rational basis $`p`$, adelic change of basis $`a`$, frame-value matrix $`F_k^*T_\ell`$, and submodule $`K`$. The left inverse of $`H`$ is $`H^*T_\ell`$ by the [Gram matrix of the standard basis](grh_gram_class_coord_x0.md) of $`X_0`$ in class coordinates. The dimension and spanning hypotheses follow from the basis property of $`p`$. The integrality of $`H\iota(p)a`$ and the membership of each frame-value column in $`K`$ were established above. The discriminant input to the lemma equals $`\Delta_0`$. Indeed, entrywise embedding commutes with determinants, the [generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md) identifies the generalized index of the embedded rational determinant with its absolute field norm, and $`p^*p=m_0^*Q_1m_0`$. The determinant of this Gram matrix is nonzero, so its field norm is nonzero. The determinant of $`a`$ is a unit in $`A`$, hence has nonzero generalized index. The relative index in the lemma is $`o_c(k,1,V^\circ)`$ by the definition of the frame-value index at scalar $`1`$. Writing $`d=\mathrm{disc}(L_c\cap V^\circ)`$ and $`o=o_c(k,1,V^\circ)`$, we obtain

```math
(do)^2\le\Delta_0,\qquad d>0,\qquad o\ge1.
```

Finally, $`w_0\ne0`$ gives $`I_0>0`$ since the row indices are natural numbers, and the positivity of the normalized minor norm at level $`j`$ gives $`d_j>0`$. The squared discriminants are nonnegative by definition. Multiplying the bound for $`(x')^2d_j^2`$ by $`(do)^2\Delta_yw_0^2`$, applying the bound for $`(do)^2`$, and then using the discriminant bound for the full lifted basis give

```math
\begin{aligned}
(do\mathrm{sat}(k)x')^2\Delta_y\, d_j^2 I_0^2
&\le (do)^2\Delta_y\Delta_u B_\gamma^2 w_0^2\\
&\le \Delta_0\Delta_y\Delta_u B_\gamma^2 w_0^2\\
&\le d_j^2 B_\gamma^2.
\end{aligned}
```

Divide by the positive number $`d_j^2I_0^2`$. Since $`\Pi_{c,c'}(\gamma,\gamma')=do\mathrm{sat}(k)`$ and the class gauge is $`B_\gamma/I_0`$, this is the claimed inequality for the same $`y,v,z`$ supplied by the first orthogonal splitting. It holds also when $`x'=0`$. Empty column sets are allowed throughout, with the empty determinant equal to $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L239-L278)

```lean
/-- Let γ have level j over an agreeing s with `Filling.FixesNormAtLeast` s x. Then link γ ∩ link γ'
has codimension i in link γ, |κ| ≤ dim T° + i + (j−ϱ)₊ (T° = `commonLink` γ γ'),
and a lifting complement (y,v) has
(`Filling.pairInvariant`·x')²·`Filling.linkDiscSq`(y,v) ≤ `Filling.classGauge`²; x' = x if j > ϱ, i
= 0, else 1. -/
lemma exists_link_split_le_classGauge γ' : (0 < S.latticeDisc c (commonLink γ γ') ∧ 1 ≤
  S.frameValueIndex c (S.termPosition c c' γ) 1 (commonLink γ γ')) ∧ ∃ᵉ (i) (ρ) (_ : Fintype ρ) (m :
  Matrix _ ρ E) (y : Matrix _ (Fin i) E) (v) (z : Matrix ρ _ (𝔸f E)), let L := link γ ⊓ link γ'; i =
    𝔰.k + 1 - finrank E L ∧ 𝔰.k ≤ finrank E (commonLink γ γ') + i + (j - 𝔰.ϱ) ∧ (i = 0 → L =
    link γ) ∧ colSpan m = L ∧ colSpan y ≤ link γ ∧ (∀ t, y *ᵥ t ∈ L → t = 0) ∧ colSpan (fromCols
  m y) = link γ ∧ HasIntegralLifts c γ (finAdeleMat m * z + finAdeleMat y * v.1) ∧ (S.pairInvariant
    c c' γ γ' * ite (𝔰.ϱ < j ∧ i = 0) x 1) ^ 2 * S.linkDiscSq y v ≤ S.classGauge j c c' γ ^ 2 := by
  choose m b e using
    exists_basis_matrix (link γ ⊓ link γ' ⊓ (zFormPair (S.ratMiddle E)).mulVecLin.ker)
  choose i hl using (le_inf_iff.1 e.le).imp inf_le_left.trans' mul_eq_zero_of_range_le_ker
  let p := m.toRows₁.toRows₁
  have hQ : mᴴ * S.linkMetric * m = pᴴ * p := have := gram_linkForm_eq_zero_of_le_link i i
    by simp_all [← ext_iff, linkMetric, mul_apply, p, middleGram, add_neg_eq_zero, ← two_mul]
  rw [pairInvariant, latticeDisc, frameValueIndex, one_smul,
    (by ext; simp [commonLink, ← e]; rfl : commonLink γ γ' = colSpan p)]
  choose r u _ i k l O o using
    exists_basis_extend_ker (det_gram_linkMetric_ne_zero b) (e ▸ inf_le_left)
  choose s y _ i' k' l' O' o' using
    exists_basis_extend_ker (det_gram_linkMetric_ne_zero i) (k ▸ inf_le_left)
  choose _ P q w using exists_lifts_linkDiscSq_le h hc i' k'
  choose _ v z P p₂ q₁ using P.exists_orthogonal_split O'
  choose a g _ p₃ p₄ q₂ using P.exists_orthogonal_split O
  obtain ⟨⟨_, hn, _, h₁, e'⟩, n, n₁, n₂, _⟩ := p₃.exists_isIntMatrix c', card_eq_finrank_colSpan
    (v := p) ⟨(pᴴ * p)⁻¹ * pᴴ, by simp [hQ ▸ det_gram_linkMetric_ne_zero b]⟩,
    k ▸ card_eq_finrank_colSpan i, k' ▸ card_eq_finrank_colSpan i', finrank_link γ
  specialize e' (finAdeleMat p * a.1) (by clear * - hl; simp_all [← ext_iff, mul_apply, p,
    middleGram])
  simp at n n₁ n₂
  have L (z : s = 0) := eq_of_le_of_finrank_eq inf_le_left (n₁ ▸ z ▸ n₂)
  have ⟨B, G⟩ := minorNorm_sq_le_linkDiscSq_mul hs h hc hq u g (L · ▸ n₁) (by order) (.of_ker_le_bot
    fun t _ ↦ o t (by simp_all [l _])) p₄ (by simp [← Matrix.mul_assoc, ← Matrix.map_mul, hl])
  refine (sublatticeDisc_mul_index_sq_le _ _ _ n le_rfl a (D :=
    S.linkDiscSq m a) (by simp [← genIndex_algebraMap, RingHom.map_det, linkDiscSq,
    hQ]) (by simp [linkDiscSq, hQ ▸ det_gram_linkMetric_ne_zero b, hQ, genIndex.apply_ne_zero_iff])
    (e' ▸ by tauto) fun j ↦ e' ▸ ⟨_, fun _ ↦ hn.neg _ j, congr($(xRows_conjTranspose_mul_eq h₁
    (by simp [*, ← Matrix.mul_assoc, ← Matrix.map_mul]))ᵀ j)⟩
    ).elim fun X Y ↦ ⟨Y, s, _, _, _, y, v, z, by omega, by omega, L, k, l', k ▸ o', k', p₂, ?_⟩
  unfold linkDiscSq at *; grw [← mul_le_mul_iff_left₀ (pow_pos hc.minorNorm_pos 2), mul_pow,
    mul_right_comm (_ ^ 2), mul_assoc, G, ← q, ← q₁, ← q₂, mul_pow, X,
    classGauge]; apply le_of_eq; clear * - w; grind-linarith
```
