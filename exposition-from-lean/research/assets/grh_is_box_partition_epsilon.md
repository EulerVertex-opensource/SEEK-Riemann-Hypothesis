---
type: lemma
title: "Hilbert’s epsilon selects a box-partition weight"
status: draft
source:
  kind: note
depends_on: [grh_frame_matrix_unitriangular, grh_exists_rat_near_of_mem_different_ideal, grh_varpi_ne_zero, grh_exists_eichler_class_unip, grh_frame_matrix_mul, grh_apply_inr_of_mem_bessel_u, grh_basis_scale_ne_zero, grh_basis_scale_bessel_frame, grh_bessel_frame_injective, grh_frame_vector_eq_sum, grh_mem_bessel_u0_iff, grh_bessel_size_bessel_s_mul, grh_mem_unitri_group_of_mem_bessel_u, grh_exists_norm_le_of_bessel_size_le, grh_norm_frame_vector_le, grh_finite_class_unip_inter_compact, grh_norm_sum_le_mul_norm_sum_frame_vector, grh_frame_vector_mul, grh_bessel_u0_sup_bessel_h_le_bessel_s, grh_rat_to_inf_apply, grh_continuous_bessel_size]
uses_definitions: [grh_is_box_partition, grh_class_unip, grh_frame_matrix, grh_rat_to_inf, grh_bessel_frame, grh_filling_g, grh_basis_scale, grh_filling_is_admissible, grh_frame_vector, grh_bessel_size, grh_box_size, grh_class_unip0, grh_coset_prod_equiv, grh_filling_2, grh_filling_classes, grh_bessel_u, grh_rat_to_fin, grh_is_free_entry, grh_filling_class_basis, grh_to_bessel_h, grh_lat_basis, grh_filling_kappa, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isBoxPartition_epsilon"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "453-505"
  statement_hash: "7497deca6b8a"
  proof_hash: "97d36173b76b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and let $`c\in \mathcal C_S`$. Here $`\mathcal C_S`$ is the [double-coset space](../definitions/grh_filling_classes.md) for the standard unitary group on $`E^{\kappa}`$, with the diagonally embedded rational points on the left and the column level $`K_c`$ of $`S`$ on the right.

Write $`V_E^\infty`$ for the infinite places of $`E`$, $`G_1`$ for the complex unitary group of the form with $`\rho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_\kappa,-1)`$, and $`Y=\prod_{v\in V_E^\infty}G_1`$ with its product Borel structure. Index the frame $`(e_0,\ldots,e_{\rho-1},z)`$ by $`J=\{0,\ldots,\rho\}`$, and write $`f_a`$ for its $`a`$th vector. Put $`F_a(y_v)=y_v^{-1}f_a`$, the [inverse-translated frame vector](../definitions/grh_frame_vector.md), using the standard Euclidean norm on the coordinate space. Write $`\mathsf U`$, $`\mathsf U^0`$, $`\mathsf H`$, and $`\mathsf S`$ for the [block unitriangular subgroup](../definitions/grh_bessel_u.md), its frame-fixing subgroup, the Bessel middle subgroup, and the Bessel subgroup in $`G_1`$. Thus $`\mathsf U`$ is block upper unitriangular for the basis levels, $`\mathsf U^0`$ fixes the frame pointwise within $`\mathsf U`$, and $`\mathsf H`$ fixes the hyperbolic basis vectors and $`z`$. Let $`b`$ be the scale of $`S`$ and let $`\lVert y_v\rVert_{\mathsf S}=\inf_{s\in\mathsf S}(\|s y_v\|_{\mathrm{op}}+1)`$ be the [Bessel size](../definitions/grh_bessel_size.md).

Let $`\Gamma=\mathsf U_c(g)`$ be the [class unipotent group](../definitions/grh_class_unip.md) of rational Bessel unipotents $`u`$ for which $`h_c^{-1}u_fh_c\in K(g)`$, where $`u_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`u`$ in the lattice basis and $`K(g)`$ is the principal congruence subgroup of $`S`$ in those same coordinates. Obtain $`h_c`$ by extending the chosen finite adelic representative of $`c`$ on $`X_0=E^\kappa`$ to the full space by fixing the other basis vectors, then expressing it in the lattice basis. Let $`K=\mathsf U^0_c(g)`$ be its [subgroup fixing every frame vector](../definitions/grh_class_unip0.md), and let $`T(u)=u_\infty`$ be the [homomorphism](../definitions/grh_rat_to_inf.md) to $`Y`$ given by the rescaled infinite-place images.

For functions $`\eta:Y\to[0,\infty]`$, let $`P(\eta)`$ be the statement that $`\eta`$ is a [box partition](../definitions/grh_is_box_partition.md) for $`c`$. The function $`\omega_*:=\varepsilon\eta\,P(\eta)`$ chosen by Hilbert's $`\varepsilon`$-operator has all the following properties.

- It is measurable.
- For every $`y\in Y`$ and $`v\in V_E^\infty`$, if $`\omega_*(y)\ne0`$ and $`\lVert y_v\rVert_{\mathsf S}\le b^{6(\rho+1)+2}`$, then $`\|F_a(y_v)\|\le b^{2(\rho+1)^2}`$ for every $`a\in J`$.
- For every $`y\in Y`$ and every $`A:\Gamma\to[0,\infty]`$, if $`\sum_{k\in K}A(k\gamma)=1`$ for every $`\gamma\in\Gamma`$, then

  $`\displaystyle \sum_{\gamma\in\Gamma} A(\gamma)\,\omega_*(T(\gamma)y)=1.`$

- For every $`y\in Y`$, $`\omega_*(y)\le1`$.
- For every $`s,y\in Y`$, if $`s_v\in\mathsf U^0\vee\mathsf H`$ for every $`v\in V_E^\infty`$, then $`\omega_*(sy)=\omega_*(y)`$. The join denotes the subgroup generated by the two subgroups.

The products in $`Y`$ are pointwise, and the infinite sums are unconditional sums in the extended nonnegative reals by item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`n=\rho+1`$, $`d=|V_E^\infty|`$, $`N`$ for the prime of $`S`$, $`g=g_0g_1`$ for the [product of its level primes](../definitions/grh_filling_g.md), and $`L=b^{60\rho+91}`$. For a group element $`s`$ in rational or complex coordinates, let $`M(s)=s[f,f]`$ be its [submatrix on the frame](../definitions/grh_frame_matrix.md) rows and columns, indexed by $`J`$. The entrywise embedding $`\Phi_v`$ preserves zero blocks and identity blocks, and conjugation by the diagonal matrix of basis scales preserves those blocks as well. Hence $`T(u)_v\in\mathsf U`$ for every $`u\in\Gamma`$ and every $`v`$. [The upper unitriangularity of the Bessel frame submatrix](grh_frame_matrix_unitriangular.md) and [its multiplicativity under right multiplication by a Bessel unipotent element](grh_frame_matrix_mul.md) say that $`M(s)`$ is upper unitriangular for a Bessel unipotent $`s`$, and that $`M(xs)=M(x)M(s)`$ when the right factor is a Bessel unipotent.

We first prove that for any family $`(t_v)_{v\in V_E^\infty}`$ in $`\mathsf U`$, there is a single $`u\in\Gamma`$ such that

```math
|M(t_vT(u)_v)_{ij}|\le L\qquad(v\in V_E^\infty,\ i,j\in J).
```

Process the pairs $`(i,j)`$ in decreasing order of $`i`$, with any order within a row, starting with $`w=1\in\Gamma`$. At each step put $`D_v=M(t_vT(w)_v)`$. If $`j\le i`$, the entry is $`0`$ or $`1`$ by unitriangularity and already satisfies the bound since $`b\ge1000`$. Suppose $`i< j`$. In this case $`i<\rho`$, so $`i`$ indexes a hyperbolic frame vector. Write $`\lambda_v(f_a)`$ for the [basis scale](../definitions/grh_basis_scale.md) at the coordinate of $`f_a`$, and set

```math
r_v=gN\frac{\lambda_v(f_j)}{\lambda_v(f_i)}.
```

The factors $`g`$ and $`N`$ are positive and all basis scales are nonzero by [the nonvanishing of the normalized basis scales](grh_basis_scale_ne_zero.md). Apply [the simultaneous archimedean approximation with an integral finite adelic remainder](grh_exists_rat_near_of_mem_different_ideal.md) with the different generator $`\varpi`$ of $`S`$, the finite adele $`0`$, and complex targets $`(D_v)_{ij}/r_v`$. The hypotheses on $`\varpi`$ follow from [its nonvanishing](grh_varpi_ne_zero.md) and from the fact, part of the filling datum, that $`\varpi`$ generates the different ideal. It gives $`x\in E`$ with $`-x`$ integral at all finite places and

```math
\left|\frac{(D_v)_{ij}}{r_v}-\Phi_v(x)\right|\le (2d)^2|\Phi_v(\varpi)|\qquad(v\in V_E^\infty).
```

In particular $`x\in\mathcal O_E`$ by the description of integral diagonal finite adeles.

Take the row vector $`\ell`$ with value $`-xN`$ at the coordinate of $`f_j`$ and zero elsewhere. Its support is allowed, since $`(i,f_j)`$ is a [free position](../definitions/grh_is_free_entry.md) for row $`i`$: if $`j<\rho`$, it is a later hyperbolic frame coordinate, and if $`j=\rho`$, it is the middle coordinate $`z`$. To check the integrality condition of [the construction of an Eichler transformation with prescribed entries](grh_exists_eichler_class_unip.md), multiply $`\ell`$ by the [class basis matrix](../definitions/grh_filling_class_basis.md) $`B_c`$. The factor given by the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$, on the left of the [lattice basis matrix](../definitions/grh_lat_basis.md) $`B^{\mathrm{lat}}`$, acts on the $`\kappa`$ coordinates and leaves the frame rows unchanged. For $`j<\rho`$ the $`f_j`$ row of $`B^{\mathrm{lat}}`$ is a standard coordinate row. For $`j=\rho`$ the $`z`$ row has a $`1`$ in the $`z`$ column and $`1/(\overline\pi\,\overline\pi^{*})=1/N`$ in the $`k_0`$ column, with all other entries zero. Multiplication by $`-xN`$ gives integral finite adelic entries in both cases. The Eichler construction, with skew-adjoint parameter zero, therefore gives $`u_0\in\Gamma`$. On the frame, its hyperbolic rows are those of the identity with the single added entry $`-gxN`$ at $`(i,j)`$. These columns exclude the starred coordinate of row $`i`$, so the entry formula of the construction applies throughout. The $`z`$ row on the frame is the identity row by [the identity entries outside the first row block and the last column block](grh_apply_inr_of_mem_bessel_u.md). Applying [the matrix entries of the rational-to-archimedean map](grh_rat_to_inf_apply.md) gives

```math
M(T(u_0)_v)=1-r_v\Phi_v(x)E_{ij},
```

where $`E_{ij}`$ is the matrix unit. Replace $`w`$ by $`wu_0`$. By the multiplicativity of the frame submatrix, the new frame matrix is $`D_v(1-r_v\Phi_v(x)E_{ij})`$. Only column $`j`$ can change, and its change in row $`a`$ is $`-(D_v)_{ai}r_v\Phi_v(x)`$. For $`a>i`$ this is zero, and for $`a=i`$ the coefficient $`(D_v)_{ii}`$ equals $`1`$. This preserves every previously bounded entry and changes the target entry to $`(D_v)_{ij}-r_v\Phi_v(x)`$.

By [the formula for the basis scales along the Bessel frame](grh_basis_scale_bessel_frame.md), the absolute value of the scale ratio is $`|\kappa_v|^{-(j-i)}\le1`$, where $`\kappa_v`$ is the [scalar at infinity](../definitions/grh_filling_kappa.md). Here the two powers of $`\kappa_v`$ have natural exponents $`\rho-j`$ and $`\rho-i`$, and the shared factor $`1/\sqrt N`$ cancels. The inequality uses $`1\le|\kappa_v|`$ from admissibility. The two level-prime bounds give $`g\le b^{22}`$. Also $`N\le b^{60n}`$, $`|\Phi_v(\varpi)|\le b`$, and $`2d\le b`$ since $`d\le b/1000`$. The new target entry therefore has absolute value bounded by

```math
|r_v|(2d)^2|\Phi_v(\varpi)|\le b^{22+60n+2+1}=b^{60\rho+85}\le L.
```

This completes the finite induction.

The map $`u\mapsto(M(T(u)_v))_{v\in V_E^\infty}`$ is a group homomorphism by the frame multiplication identity. Its kernel is $`K`$. Indeed, [the frame stabilizer criterion via the frame submatrix](grh_mem_bessel_u0_iff.md) characterizes frame fixing within the rational unipotent group by $`M(u)=1`$. On each frame entry, the entry formula for the rational-to-archimedean map applies the injective embedding $`\Phi_v`$ and multiplies by a nonzero ratio of scales. The ratio is $`1`$ on the diagonal. Thus a rational frame matrix is the identity exactly when its tuple of infinite images is the identity. A number field has at least one infinite place, so such a tuple detects all rational frame entries. Consequently $`K`$ is normal, and $`Q=\Gamma/K`$ is identified with the image of the homomorphism. Denote the matrix at $`v`$ associated with $`q\in Q`$ by $`M_v(q)`$. The group $`Q`$ is countable since $`\Gamma`$ consists of matrices of fixed finite size over the countable field $`E`$.

Put $`C=b^{60\rho+92}`$. For $`y\in Y`$ and $`q\in Q`$, let $`I(y,q)`$ be the $`[0,\infty]`$-valued indicator of the condition

```math
\left\|\sum_{a\in J} M_v(q)_{aj}F_a(y_v)\right\|\le C \lVert y_v\rVert_{\mathsf S}
\qquad(v\in V_E^\infty,\ j\in J).
```

For fixed $`q`$, the coefficients $`M_v(q)_{aj}`$ are constant, and each coordinate projection $`y\mapsto y_v`$ is continuous. On the same complex unitary group $`G_1`$ with its Euclidean coordinate norms, [continuity of frame vectors and the Bessel size, parts 1 and 3](grh_continuous_bessel_size.md) applies to $`F_a`$ and $`\lVert\cdot\rVert_{\mathsf S}`$. The left side of each inequality is continuous as the norm of a finite linear combination of the frame-vector maps, and the right side is a constant multiple of the Bessel size. The inequalities define a finite intersection of closed sets, so $`I(\cdot,q)`$ is Borel measurable. The sum $`Z(y)=\sum_{q\in Q}I(y,q)`$ is measurable as a countable sum of nonnegative measurable functions. For $`q=[u]`$, the vector in the defining inequality equals $`F_j(T(u)_v^{-1}y_v)`$. The subgroup $`\mathsf U`$ preserves $`\mathrm{span}\{f_a:a\in J\}`$ by block upper triangularity and the identity middle diagonal block. In particular,

```math
T(u)_v f_j=\sum_{a\in J}M_v([u])_{aj}f_a.
```

Applying $`y_v^{-1}`$ gives the asserted equality. This is [the expansion of an inverse-transformed Bessel frame vector](grh_frame_vector_eq_sum.md) with unipotent $`T(u)_v`$ and argument $`T(u)_v^{-1}y_v`$.

For each $`v`$, apply [the operator-norm bound from Bessel size](grh_exists_norm_le_of_bessel_size_le.md) at the threshold $`\lVert y_v\rVert_{\mathsf S}`$, so the size hypothesis holds by equality. This gives $`t_v\in\mathsf U`$ such that $`\|t_v y_v\|_{\mathrm{op}}\le \lVert y_v\rVert_{\mathsf S}`$. Choose $`u\in\Gamma`$ by the simultaneous entry bound proved above. Apply the expansion of an inverse-transformed frame vector to $`T(u)_v^{-1}y_v`$ with unipotent $`t_vT(u)_v`$. It expresses $`F_j(T(u)_v^{-1}y_v)`$ as a sum of $`n`$ vectors with coefficients bounded in absolute value by $`L`$ and frame vectors evaluated at $`t_v y_v`$. Each of those frame vectors has norm at most $`\|t_v y_v\|_{\mathrm{op}}`$ by [the operator-norm bound for a transported Bessel frame vector](grh_norm_frame_vector_le.md). Thus the sum has norm at most $`nL \lVert y_v\rVert_{\mathsf S}\le C \lVert y_v\rVert_{\mathsf S}`$, since $`n\le b`$ is one of the filling datum's bounds. This gives $`I(y,[u])=1`$ and $`Z(y)\ge1`$.

To prove finiteness, fix $`y`$ and suppose $`I(y,q)=1`$. Apply [the operator-norm bound for a coordinate of a Bessel frame sum](grh_norm_sum_le_mul_norm_sum_frame_vector.md) at $`y_v`$, with the identity as the other group element, the frame indexed by $`J`$, and coefficients $`M_v(q)_{aj}`$. The coordinate at $`f_i`$ of $`\sum_{a\in J} M_v(q)_{aj}f_a`$ is $`M_v(q)_{ij}`$ because the frame consists of distinct coordinate vectors. The indicator inequality therefore gives

```math
|M_v(q)_{ij}|\le\|y_v\|_{\mathrm{op}} C \lVert y_v\rVert_{\mathsf S}\qquad(v\in V_E^\infty,\ i,j\in J).
```

The right side is finite because the identity belongs to $`\mathsf S`$, giving $`0\le \lVert y_v\rVert_{\mathsf S}\le\|y_v\|_{\mathrm{op}}+1`$. These coordinate bounds define a compact product of closed disks. By [the finiteness of rescaled unipotent submatrices in compact sets](grh_finite_class_unip_inter_compact.md) applied to the frame inclusion, its intersection with the tuples of frame matrices from $`\Gamma`$ is finite. Since $`Q`$ injects into those tuples, only finitely many $`q`$ have $`I(y,q)=1`$. Hence $`1\le Z(y)<\infty`$.

Define $`\omega_0(y)=I(y,1)Z(y)^{-1}`$. It is measurable because the two factors are measurable, using ordinary real reciprocal on the finite positive values of $`Z`$. The bound $`I(y,1)\le Z(y)`$ gives $`\omega_0(y)\le1`$. If $`\omega_0(y)\ne0`$, then $`I(y,1)=1`$. Since $`M_v(1)`$ is the identity, $`\|F_a(y_v)\|\le C \lVert y_v\rVert_{\mathsf S}`$ for all $`v,a`$. Under the cut at $`v`$, the right side is at most $`b^{66\rho+100}`$. The condition $`\rho\ge10^5`$ gives $`66\rho+100\le2(\rho+1)^2`$, since the difference is $`2\rho(\rho-31)-98`$. This gives the required frame-box bound at $`v`$.

If $`s_v\in\mathsf U^0\vee\mathsf H`$ for each $`v`$, then [the invariance of the inverse-translated Bessel frame under left multiplication](grh_frame_vector_mul.md) gives $`F_a(s_vy_v)=F_a(y_v)`$, and [the containment](grh_bessel_u0_sup_bessel_h_le_bessel_s.md) of $`\mathsf U^0\vee\mathsf H`$ in the Bessel subgroup and [the left invariance of Bessel size under the Bessel subgroup](grh_bessel_size_bessel_s_mul.md) give $`\lVert s_vy_v\rVert_{\mathsf S}=\lVert y_v\rVert_{\mathsf S}`$. Thus $`I(sy,q)=I(y,q)`$ for all $`q`$, and $`\omega_0(sy)=\omega_0(y)`$.

For $`\gamma,u\in\Gamma`$, the vector tested by $`I(T(\gamma)y,[u])`$ at $`(v,j)`$ is $`F_j(T(u)_v^{-1}T(\gamma)_v y_v)=F_j(T(\gamma^{-1}u)_v^{-1}y_v)`$. The size on the right of the test is unchanged because $`T(\gamma)_v\in\mathsf U\subseteq\mathsf S`$, using [the containment of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$ and the left invariance of Bessel size. Hence $`I(T(\gamma)y,q)=I(y,[\gamma]^{-1}q)`$. Left translation permutes $`Q`$, so $`Z(T(\gamma)y)=Z(y)`$ and

```math
\omega_0(T(\gamma)y)=I(y,[\gamma]^{-1})Z(y)^{-1}.
```

Now take any $`y`$ and any $`A`$ satisfying the stipulated coset sums. For each $`q\in Q`$ let $`\gamma_q`$ be the inverse of the chosen representative of $`q`$. The [coset–subgroup product bijection](../definitions/grh_coset_prod_equiv.md) for $`\Gamma`$ and its subgroup $`K`$ sends $`(q,k)`$ to $`k\gamma_q`$. Since $`K`$ is the kernel of the frame-matrix homomorphism, $`[k\gamma_q]^{-1}=q`$ for every $`k\in K`$. Thus the weight is constant on each of these cosets, and regrouping the extended nonnegative sum gives

```math
\begin{aligned}
\sum_{\gamma\in\Gamma} A(\gamma)\,\omega_0(T(\gamma)y)
&=\sum_{q\in Q} I(y,q)Z(y)^{-1}\sum_{k\in K}A(k\gamma_q)\\
&=Z(y)^{-1}\sum_{q\in Q}I(y,q)\\
&=Z(y)^{-1}Z(y)=1.
\end{aligned}
```

The second equality uses the stipulated coset sums, and the last uses $`0< Z(y)<\infty`$. Thus $`\omega_0`$ witnesses $`P`$. Since $`\omega_0`$ is a witness, item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) gives $`P(\omega_*)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L453-L505)

```lean
/-- Under the standing hypotheses, a weight in the sense of `Filling.IsBoxPartition` exists for the
class c: the function chosen by Hilbert's ε has all the properties required there. -/
lemma isBoxPartition_epsilon :
  S.IsBoxPartition c (epsilon (S.IsBoxPartition c)) := have := S.thousand_le_b
  have m (u : S.classUnip c) := u.2.1.ratToInf_mem_unitriangularOn
  have R {t : _ → _} (ht : ∀ v, t v ∈ besselU) (s : Finset (_ × _)) : ∃ u : S.classUnip c, ∀ᵉ (v)
    (p ∈ s), ‖frameMatrix (t v * S.ratToInf u v) p.1 p.2‖ ≤ S.b ^ (60 * 𝔰.ϱ + 91) :=
    s.induction_on_min_value (·.1) (by simp) fun ⟨k, b⟩ s n hs ⟨w, H⟩ ↦ by
    have T v := frameMatrix_unitriangular (mul_mem (ht v) (m w v))
    if h : b ≤ k then use w; simp_all [apply_ite norm]; bound else
      cases' k with k; grind
      choose x o hx using exists_rat_near_of_mem_differentIdeal (mod_cast S.varpi_ne_zero)
        (by simp [S.span_ϖ]) _ 0; simp at T o
      choose u e using exists_eichler_classUnip c k (l :=
        (if · = 𝔰.besselFrame b then -x * S.N else 0)) (by clear * - h; cases b <;> aesop)
        (by cases b <;> simp [intVectors, vecMul, ite_mem, mul_mem, o, apply_ite (algebraMap ..),
        (_ * star S.piBar).mul_inv_of_eq S.piBar_mul_star, -_root_.mul_inv_rev]) 0
      use w * u, fun v ↦ ?_
      let r := S.g * S.N * (S.basisScale v (𝔰.besselFrame b) / S.basisScale v (.inl k))
      erw [map_mul, ← mul_assoc,
        frameMatrix_mul (m u v), show frameMatrix (S.ratToInf u v) = 1 - .single k.castSucc b
        (r * Φ v x) by cases b <;> simp [forall_fin_succ', r, frameMatrix, apply_ite (Φ v),
        apply_inr_of_mem_besselU u.2.1, e] <;> clear * - <;> grind [basisScale_ne_zero], mul_sub]
      simp [ite_and, T] at H ⊢; use ?_, by grind
      grw [← mul_div_cancel₀ (frameMatrix ..), ← mul_sub, norm_mul, hx v,
        S.f_le_b] <;> simp [r, ↓basisScale_besselFrame, basisScale]
      grw [div_le_one_of_le₀ (by gcongr <;> grind [one_le_abs_kappa]), levelPrime_le, levelPrime_le,
        N_le, IsAdmissible.ϖ_le]
      ring_nf; field_simp; repeat bound
  let θ := MonoidHom.toHomUnits ⟨⟨fun (u : S.classUnip c) v ↦ frameMatrix (S.ratToInf u v), by
    simp [frameMatrix, submatrix_one, besselFrame_injective]⟩, by simp [← frameMatrix_mul (m _ _)]⟩
  have := (mk'_surjective θ.ker).countable
  let I y := {q | ∀ v b, ‖∑ a, (kerLift θ q).1 v a b • frameVector (y v) a‖ ≤
    S.b ^ (60 * 𝔰.ϱ + 92) * besselSize (y v)}.indicator (M := ℝ≥0∞) 1
  have _ q : Measurable (I · q) := by apply Measurable.ite <;> measurability
  epsilon_spec ⟨(I · 1) * (∑' q, I · q)⁻¹, by fun_prop, fun y v h r a ↦ by
    simp_all [I]; grw [h.1, r, boxSize, ← pow_add]; gcongr <;> nlinarith [S.ϱ_le], fun y a ha ↦ by
  have f u y v b : ∑ a, (θ u).1 v a b • frameVector y a =
    frameVector ((S.ratToInf u v)⁻¹ * y) b := by simp [frameVector_eq_sum b (m u v), θ]
  rw [show Subgroup.subgroupOf .. = θ.ker by ext u; simp_all [θ, classUnip₀, frameMatrix,
    Subgroup.mem_inf.1 u.2, mem_besselU0_iff, apply_ite, map_eq_one_iff, RingHom.injective]] at ha
  simp [show ∀ (u : S.classUnip c) q, I (S.ratToInf u * y) q = I y (u⁻¹ * q) by simp [forall_mk, I,
    f, indicator, ← mk_mul, -map_mul, -mk_inv, S.ratToInf.map_mul,
    besselSize_besselS_mul (mem_unitriGroup_of_mem_besselU (m _ _))], ha, -mk_inv,
    ← (cosetProdEquiv θ.ker).tsum_eq, (mul_right_injective _).tsum_eq (f := I y), ← image_univ]
  choose w hw r using (exists_norm_le_of_besselSize_le (y := y ·) le_rfl)
  apply ENNReal.mul_inv_cancel _ (mt (tsum_subtype ..).trans _) <;> simp
  exacts [(R hw .univ).imp' (↑) fun u H v b ↦ by grw [kerLift_mk, f, pow_succ', frameVector_eq_sum b
    (mul_mem (hw v) (m _ _)), norm_sum_le, norm_smul_le, H v (_, b), norm_frameVector_le, ← r,
    ← succ_le_b] <;> simp, ((S.finite_classUnip_inter_compact c _ (isCompact_univ_pi fun v ↦
    (isCompact_closedBall 0 _).matrix)).preimage (Units.val_injective.comp (kerLift_injective
    θ)).injOn).subset (forall_mk.2 fun u h ↦ ⟨fun v _ a b ↦ by simpa [besselFrame_injective.eq_iff]
    using! ((norm_sum_le_mul_norm_sum_frameVector (s := 1) (·) _ (𝔰.besselFrame a)).trans (by grw
    [h v b])), u, rfl⟩)], fun _ ↦ div_le_of_le_mul (by simp [ENNReal.le_tsum]), by simp_all [I,
    frameVector_mul, besselSize_besselS_mul (besselU0_sup_besselH_le_besselS _)]⟩
```
