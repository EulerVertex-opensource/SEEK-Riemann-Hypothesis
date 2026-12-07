---
type: lemma
title: "The integral of the class cutoff equals the unipotent covolume"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_nat_cast, grh_exists_fundamental_domain_class_lattice, grh_exists_fundamental_domain_im_skew, grh_measure_preserving_free_entries_bessel_haar, grh_exists_unique_mul_mem_box, grh_injective_free_entries_bessel_u, grh_exists_eichler_class_unip, grh_coe_term_position, grh_principal_level_eq_unitary_level, grh_mem_bessel_u, grh_unip_covolume_pos, grh_tsum_class_cutoff_eq_one, grh_rat_to_inf_apply, grh_bessel_s_le_normalizer_bessel_u, grh_is_unimodular_haar_of_free_entries, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon]
uses_definitions: [grh_cm_type_2, grh_stably_unram, grh_filling_2, grh_filling_is_admissible, grh_class_cutoff, grh_unip_covolume, grh_class_unip, grh_e_star, grh_filling_class_basis, grh_gen_index_2, grh_to_bessel_h, grh_bessel_lattice_basis, grh_filling_g, grh_basis_scale, grh_frame_scale_sq, grh_free_entries, grh_g_idele, grh_term_position, grh_frame_scale_prod, grh_filling_classes, grh_bessel_haar, grh_volud4, grh_filling_kappa, grh_rat_to_fin, grh_rat_to_inf, grh_class_lattice, grh_num_inf_places, grh_formalization_conventions, grh_class_unip0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.lintegral_classCutoff_eq_unipCovolume"
  module: "New.Filling.UnipotentCovolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/UnipotentCovolume.lean"
  lines: "24-107"
  statement_hash: "d61909ac24c5"
  proof_hash: "450269b89e41"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$, and suppose $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Take a [filling datum](../definitions/grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$ and a class $`c\in\mathcal C_S`$. Assume that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) for the finite adelic unitary group of the identity form on $`E^\kappa`$, with the rational unitary group on the left and the column level $`K_c`$ of $`S`$ on the right.

Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`G_1`$ be the complex unitary group for the form with $`\rho`$ hyperbolic pairs $`(e_a,e_a^*)`$, the identity form on $`X_0=\mathbb C^\kappa`$, and a vector $`z`$ of norm $`-1`$ orthogonal to $`X_0`$ and the hyperbolic pairs. Let $`U\le G_1`$ be the Bessel unipotent subgroup. In matrix entries, it agrees with the identity at $`(i,j)`$ whenever the level of $`j`$ is at most the level of $`i`$. The levels of $`e_a`$, the middle block $`X_0\oplus\mathbb Cz`$, and $`e_a^*`$ are $`a`$, $`\rho`$, and $`2\rho-a`$, respectively, for $`0\le a<\rho`$. Put $`U_\infty=\prod_{v\in V_E^\infty}U`$ and equip it with the product $`\mu`$ of the [measures](../definitions/grh_bessel_haar.md) $`du_{\mathfrak s}`$. At each place this measure is normalized so that the free complex matrix entries and the imaginary parts of the $`(e_a,e_a^*)`$ entries carry product Lebesgue measure. Write $`\beta_c`$ for the [archimedean class cutoff](../definitions/grh_class_cutoff.md), the chosen $`[0,\infty]`$-valued cutoff on $`\prod_{v\in V_E^\infty}G_1`$.

For every $`y=(y_v)_{v\in V_E^\infty}\in\prod_{v\in V_E^\infty}G_1`$, the nonnegative integral satisfies

```math
\int_{U_\infty}\beta_c\bigl((u_vy_v)_{v\in V_E^\infty}\bigr)\,d\mu(u)
=\nu.
```

Here $`\nu=d_{\mathrm{unip}}(S)`$ is the [unipotent covolume](../definitions/grh_unip_covolume.md), the following positive real number, viewed in $`[0,\infty]`$. Set $`f=|V_E^\infty|`$, $`k=|\kappa|`$, let $`N`$ be the prime of $`S`$, $`g=g_0g_1`$ the product of its two level primes, $`\Delta=|\mathrm{disc}(E)|`$, and $`\eta=2^f/\sqrt{\Delta}=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$, the [volume constant](../definitions/grh_volud4.md). For $`0\le a\le\rho`$ set $`Q_{v,a}=\kappa_v^{2(\rho-a)}/N`$, where $`\kappa_v=\mathrm{Re}(g\Phi_v(\varpi)/(2\pi i))`$ is the [real scalar](../definitions/grh_filling_kappa.md) at $`v`$ and $`\varpi`$ is the different generator of $`S`$. Then

```math
d=\sum_{a=0}^{\rho-1}(2a+k+1),\qquad
P=\prod_{v\in V_E^\infty}\prod_{a=0}^{\rho}Q_{v,a}^{k+2(\rho-a)},\qquad
\nu=\frac{(g^{2d+\rho}/N^k)^f\,\Delta^{\rho/4}}{\eta^dP}.
```

## Proof

Let $`\Gamma_c=\mathsf U_c(g)`$ be the [class unipotent group](../definitions/grh_class_unip.md), the rational Bessel unipotent subgroup of elements $`\gamma`$ satisfying $`h_c^{-1}\gamma_fh_c\in K(g)`$, where $`\gamma\mapsto\gamma_f`$ is the [finite adelic image in the lattice basis](../definitions/grh_rat_to_fin.md) and $`K(g)`$ is the principal congruence subgroup. Let $`\phi`$ be the restriction to this subgroup of the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) $`\gamma\mapsto\gamma_\infty`$, which takes values in $`U_\infty`$, and set $`\Lambda=\phi(\Gamma_c)`$. Write $`s_{v,i}=\lambda_v(i)`$ for the [normalized basis scales](../definitions/grh_basis_scale.md). These nonzero real scales, viewed in $`\mathbb C`$, are $`s_{v,e_a}=\kappa_v^{\rho-a}/\sqrt N`$, $`s_{v,e_a^*}=s_{v,e_a}^{-1}`$, $`s_{v,z}=1/\sqrt N`$, and $`s_{v,i}=1`$ on $`X_0`$. By the [matrix entries of the rational-to-archimedean unitary map](grh_rat_to_inf_apply.md), the $`(i,j)`$ entry of $`\phi(\gamma)_v`$ is $`\Phi_v(\gamma_{ij})s_{v,j}/s_{v,i}`$. Evaluating at any one infinite place and using injectivity of its field embedding proves that $`\phi`$ is injective. The group $`\Lambda`$ is countable because $`E`$ is countable and the matrices have a finite index set.

Let $`B=B_c`$ be the finite adelic [class basis matrix](../definitions/grh_filling_class_basis.md) of $`c`$. In the block order $`(e_a)_a,X_0,z,(e_a^*)_a`$, its only block beyond the diagonal is from the $`X_0`$ columns to the $`z`$ row. Its diagonal blocks are $`1,M,1,1`$. Let $`r_c`$ be the chosen representative of $`c`$ on $`X_0`$. Its image under the [block-diagonal embedding of the identity-form unitary group](../definitions/grh_to_bessel_h.md) is $`H_c=\iota_{\mathfrak s,N}(r_c)=\mathrm{diag}(I,r_c,1,I)`$ in standard coordinates. With $`B^{\mathrm{lat}}=B^{\mathrm{lat}}(p)`$ the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md), the matrix in the congruence is $`h_c=(B^{\mathrm{lat}})^{-1}H_cB^{\mathrm{lat}}`$. Thus $`B_c=H_cB^{\mathrm{lat}}=B^{\mathrm{lat}}h_c`$. Multiplying the $`X_0`$ blocks gives $`M`$ as the product of $`r_c`$ and the diagonal matrix with entry $`\overline p^{-1}`$ at $`k_0`$ and $`1`$ elsewhere, where $`p=\bar\pi`$ is the conjugate generator of $`S`$, viewed as a finite idele, and the bar over $`p`$ denotes the adelic involution. To compute its determinant index, write $`\mathrm{ind}=\mathrm{ind}_{\mathbb A_{E,f}}`$ for the [generalised index](../definitions/grh_gen_index_2.md). The determinant $`h`$ of the unitary representative satisfies $`h\bar h=1`$, and $`p\bar p=N`$. The character $`\mathrm{ind}`$ is multiplicative, positive on units, and invariant under the involution. Thus $`\mathrm{ind}(h)^2=1`$, and $`\mathrm{ind}(p)^2=N^{2f}`$ by the [generalized index of a natural number](grh_gen_index_nat_cast.md). It follows that

```math
\mathrm{ind}(\det B)=\mathrm{ind}(\det M)=N^{-f}.
```

For $`0\le a<\rho`$, let $`J_a`$ consist of all middle-block columns and the columns $`e_b,e_b^*`$ with $`b>a`$. These are precisely the free columns in row $`e_a`$. Set $`n_a=|J_a|=k+1+2(\rho-1-a)`$ and $`m_a=(B_{J_a,J_a})^{\mathsf T}`$. The set $`J_a`$ contains the entire middle block, and $`B`$ is the identity on the remaining hyperbolic indices, with no entries connecting them to the middle block. Consequently $`m_a`$ is invertible and $`\det m_a=\det B`$. If $`l\in E^{J_a}`$ and $`\widetilde l`$ is its zero extension as a row vector, then the restriction of $`\widehat{\widetilde l}B`$ to $`J_a`$, written as a column, is $`m_a\widehat l`$. Here a hat denotes the entrywise embedding into the finite adeles. All the other entries are zero.

For each $`a`$, let $`L_a`$ be the additive lattice of complex coordinate tuples

```math
\left(\frac{g s_{v,j}}{s_{v,e_a}}\Phi_v(l_j)\right)_{j\in J_a,\ v\in V_E^\infty},
\qquad l\in E^{J_a},\quad m_a\widehat l\in\widehat{\mathcal O}_E^{J_a}.
```

Let $`L'_a`$ be the real coordinate lattice consisting of the tuples $`(g\mathrm{Im}\Phi_v(t)/Q_{v,a})_v`$ for $`t\in\mathcal O_E`$ with $`\bar t=-t`$. The congruence defining $`L_a`$ is the zero torsion-class condition for the frame $`m_a^{-1}`$, by the definition of the [class lattice](../definitions/grh_class_lattice.md) and because an adelic torsion class vanishes exactly when every coordinate is integral. Apply the [measurable fundamental domain for the class lattice](grh_exists_fundamental_domain_class_lattice.md) with matrix $`m_a`$ and scales $`g s_{v,j}/s_{v,e_a}`$, and apply the [fundamental domain for scaled imaginary parts of skew algebraic integers](grh_exists_fundamental_domain_im_skew.md) with scales $`g/Q_{v,a}`$. All the scales are nonzero. These theorems give measurable sets $`F_a,F'_a`$ such that each point of the respective coordinate space has a unique translate into the set by the corresponding lattice. Their Lebesgue volumes are

```math
|F_a|=\frac{\displaystyle\prod_{v\in V_E^\infty}\prod_{j\in J_a}|g s_{v,j}/s_{v,e_a}|^2}{\mathrm{ind}(\det m_a)\eta^{n_a}},
\qquad
|F'_a|=\Delta^{1/4}\prod_{v\in V_E^\infty}\frac{g}{Q_{v,a}}.
```

Both formulas are finite and strictly positive. By item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), their strict positivity rules out infinite measure for either domain, so the formulas give the actual volumes.

Use the coordinate map $`C`$ on $`U_\infty`$ whose complex block at $`a`$ is $`(u_{v,e_a,j})_{j\in J_a,v}`$ and whose real block at $`a`$ is $`(\mathrm{Im}u_{v,e_a,e_a^*})_v`$. The map is injective by the [injectivity of the free-entry coordinates on the Bessel unipotent subgroup](grh_injective_free_entries_bessel_u.md). It is measure preserving into the product of the coordinate spaces because [free coordinates send the Bessel subgroup measure to Lebesgue measure](grh_measure_preserving_free_entries_bessel_haar.md), taking the finite product over the places and regrouping the coordinates. Assign degree $`2(\rho-1-a)`$ to the complex block at $`a`$ and degree $`2(\rho-1-a)+1`$ to the real block there. All these coordinates are zero at the identity.

The existence condition in the [unique right multiplication into a coordinate box](grh_exists_unique_mul_mem_box.md) holds for these degrees and lattices. For an element of $`L_a`$ represented by $`l`$, apply the [Eichler transformation with prescribed entries in the first isotropic rows](grh_exists_eichler_class_unip.md) with row $`a`$, the zero extension $`\widetilde l`$, and skew parameter zero. The integrality condition for that lemma is exactly $`\widehat{\widetilde l}B\in\widehat{\mathcal O}_E^{I_{\mathrm{Bessel}}}`$, as shown by the restriction computation. The returned rational element has differences from the identity equal to $`g l_j`$ in the free entries of row $`e_a`$. Its other complex blocks and real blocks in rows $`e_b`$ with $`b>a`$ are zero after rescaling. The exceptional column $`e_a^*`$ in the Eichler formula is outside the free set in row $`a`$ and all earlier blocks. For an element of $`L'_a`$ represented by $`t`$, use the same lemma with $`l=0`$ and skew parameter $`t`$. The formula now holds in every column and produces the entry $`gt`$ at $`(e_a,e_a^*)`$, while all the other coordinate blocks are zero. The formula for $`\phi`$ gives the desired real coordinate because $`s_{v,e_a^*}/s_{v,e_a}=1/Q_{v,a}`$.

To check the translation condition of the box lemma, take $`\lambda=\phi(\gamma)\in\Lambda`$. By the definition of $`\Gamma_c`$, the [finite adelic matrix of a term position](grh_coe_term_position.md), and the [equality of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md), the matrix

```math
g^{-1}B^{-1}(\widehat\gamma-1)B
```

has entries in $`\widehat{\mathcal O}_E`$. The $`e_a`$ row of $`B^{-1}`$ is the corresponding identity row. Hence the vector $`R_a=g^{-1}(\widehat\gamma-1)_{e_a,\bullet}B`$ has integral adelic entries. The row  $`e_a`$ of $`(\widehat\gamma-1)B`$ restricted to $`J_a`$ uses only the free entries of that row of $`\widehat\gamma-1`$, because $`B`$ has no block connecting $`J_a`$ and its complement. Thus the complex coordinates of $`\lambda`$ at $`a`$ lie in $`L_a`$, using $`l_j=g^{-1}\gamma_{e_a,j}`$ for $`j\in J_a`$. The $`e_a^*`$ column of $`B`$ is the corresponding identity column, so the rational element $`t=g^{-1}\gamma_{e_a,e_a^*}`$ is in $`\mathcal O_E`$ by the description of integral diagonal finite adeles. When the free complex block at $`a`$ vanishes, $`t`$ is also skew. Indeed, at any infinite place, the $`e_a`$ row of $`\lambda_v`$ agrees with the identity in all nonstar columns by the vanishing and level conditions. Its self-pairing for the split form is therefore $`2\mathrm{Re}(\lambda_{v,e_a,e_a^*})`$. Unitarity makes this self-pairing zero. Since $`\lambda_{v,e_a,e_a^*}=g\Phi_v(t)/Q_{v,a}`$ with nonzero real scale, the fact that complex embeddings preserve CM conjugation and injectivity of $`\Phi_v`$ give $`\bar t=-t`$. This proves membership in $`L'_a`$ when all blocks of degree below the real block at $`a`$ vanish.

We next show that, when the blocks of $`\lambda`$ of degree below the block under consideration are zero, right multiplication $`x\mapsto x\lambda`$ adds the coordinates of $`\lambda`$ in that block. Work at one place and denote its split Gram matrix by $`J`$. Let $`i\mapsto i^*`$ exchange the two indices of each hyperbolic pair and fix the middle indices. Write $`\ell(i)`$ for the level, so $`\ell(i^*)=2\rho-\ell(i)`$. For any row index $`q`$ whose complex block vanishes at this place, the $`e_q`$ row of $`\lambda_v-1`$ can have nonzero entries only in star columns of level at least $`2\rho-q`$. Indeed, the level conditions and the vanishing of the free entries give the identity in the nonstar columns, and the free block includes all star columns $`e_b^*`$ with $`b>q`$. In the product $`\lambda_v\lambda_v^{-1}=1`$, the terms from these possible nonzero entries therefore vanish in columns of level below $`2\rho-q`$, by the level conditions on $`\lambda_v^{-1}`$. The $`e_q`$ row of the inverse agrees with the identity in those columns. Now the inverse formula for a unitary group with an involutive form matrix gives $`\lambda_v^{-1}=J\lambda_v^*J`$, where the matrix superscript denotes conjugate transpose. As $`J`$ exchanges opposite indices with signs on the middle block, the inverse row identity implies $`(\lambda_v-1)_{i,e_q^*}=0`$ whenever $`\ell(i)>q`$. Also $`(\lambda_v)_{e_q,e_q^*}`$ has zero real part by the same self-pairing calculation as above. It is zero if the real block at $`q`$ vanishes too.

For either block at row $`a`$, the difference between the coordinate of $`x_v\lambda_v`$ and the sum of the two coordinates is the relevant entry of $`(x_v-1)(\lambda_v-1)`$, taking the imaginary part for the real block. In that entry only intermediate indices $`i`$ with $`\ell(i)>a`$ can contribute. For a nonstar free column $`j`$, an intermediate index $`i=e_b`$ has $`b>a`$, and its contribution vanishes by the free-block condition in row $`b`$ or the level condition. For a middle or star intermediate index the level condition gives the same vanishing. For a free star column $`j=e_q^*`$ with $`q>a`$, indices of level above $`q`$ give zero by the inverse row calculation. The remaining possible indices are $`e_b`$ with $`a< b\le q`$. For $`b< q`$ the entry is a free entry in an earlier block, and for $`b=q`$ it is zero because both blocks at $`q`$ are earlier. Finally, for the real block at $`a`$ the complex block at $`a`$ has already vanished, so the inverse row calculation gives zero for all the possible intermediate indices in column $`e_a^*`$. This proves the coordinate addition property in every block.

Apply the [unique right multiplication into a coordinate box](./grh_exists_unique_mul_mem_box.md) to $`C`$, $`\Lambda`$, and these coordinate sets. It gives a unique $`\lambda\in\Lambda`$ with $`x\lambda\in B_0`$ for every $`x\in U_\infty`$, where $`B_0=C^{-1}((\prod_a F_a)\times(\prod_a F'_a))`$. Taking inverses, $`D=B_0^{-1}`$ meets each left $`\Lambda`$-orbit exactly once, so the sets $`\lambda D`$ partition $`U_\infty`$. The coordinate map is measurable and inversion is measurable, hence $`D`$ is measurable. At each place, the [entrywise criterion](grh_mem_bessel_u.md) for $`U`$ fixes the entries with $`\ell(j)\leq\ell(i)`$ at their identity values, and the free columns in row $`e_a`$ are exactly those with $`a<\ell(j)<2\rho-a`$. The [Bessel subgroup normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`U`$. The free-entry map is [injective](grh_injective_free_entries_bessel_u.md) and [carries](grh_measure_preserving_free_entries_bessel_haar.md) $`du_{\mathfrak s}`$ to Lebesgue measure. Thus the [unimodular Haar criterion in free entries](grh_is_unimodular_haar_of_free_entries.md), applied to $`U`$ itself, gives left, right and inversion invariance for this normalization. Left translation and inversion act coordinatewise on $`U_\infty`$, so both preserve the finite product measure $`\mu`$. Therefore

```math
\mu(D)=\mu(B_0)=\prod_{a=0}^{\rho-1}|F_a|\,|F'_a|.
```

By definition $`\beta_c=\chi_c\,\omega_c`$. The [counting-cutoff theorem](grh_exists_cutoff_class_unip.md) gives measurability of the chosen $`\chi_c`$ for the [frame-fixing subgroup](../definitions/grh_class_unip0.md) of $`\Gamma_c`$. Since $`E`$ contains a primitive $`5040`$th root of unity and $`S`$ is admissible, the [chosen box-partition weight](grh_is_box_partition_epsilon.md) $`\omega_c`$ is measurable for this class $`c`$. Their product is measurable, and composing with the continuous map $`x\mapsto xy`$ gives measurability of $`x\mapsto\beta_c(xy)`$. Integration over the partition followed by left translation, as for integrals over a fundamental domain, and Tonelli's theorem for series give

```math
\int_{U_\infty}\beta_c(uy)\,d\mu(u)
=\int_D\sum_{\lambda\in\Lambda}\beta_c\bigl(\lambda(xy)\bigr)\,d\mu(x)
=\mu(D).
```

The second equality uses the bijection $`\phi:\Gamma_c\to\Lambda`$ and the fact that [the class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md), at the point $`xy`$.

It remains to evaluate the product of coordinate volumes. For each $`a,v`$, the paired columns $`e_b,e_b^*`$ with $`b>a`$ give reciprocal squared scales, the columns in $`X_0`$ have scale $`1`$, and the $`z`$ column has squared scale $`1/N`$. Thus

```math
\prod_{j\in J_a}|g s_{v,j}/s_{v,e_a}|^2
=\frac{g^{2n_a}}{N Q_{v,a}^{n_a}}.
```

In $`|F_a|`$ the factor $`N^{-f}`$ from this product over $`v`$ cancels $`\mathrm{ind}(\det m_a)=N^{-f}`$ in the denominator. Including $`|F'_a|`$, summing $`n_a`$ over $`a`$, and using $`n_a+1=k+2(\rho-a)`$ gives

```math
\mu(D)=\frac{g^{f(2d+\rho)}\Delta^{\rho/4}}{\eta^d\displaystyle\prod_{v\in V_E^\infty}\prod_{a<\rho}Q_{v,a}^{k+2(\rho-a)}}.
```

The sum of the $`n_a`$ is $`d`$ by reversing the row indices. Since $`Q_{v,\rho}=1/N`$, the double product in the denominator is $`P N^{kf}`$. Substituting gives the real number $`\nu`$. All factors are finite and positive, so the equality of measures is the stated equality with $`\nu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/UnipotentCovolume.lean#L24-L107)

```lean
/-- Under the standing hypotheses, for every class c and archimedean point y, the integral of
the cutoff β_c(uy) over u in 𝖴_∞, for the product Haar measure, equals the covolume ν, which
does not depend on c. -/
lemma Filling.lintegral_classCutoff_eq_unipCovolume {E} [Field E] [CMType E] [StablyUnram E] {𝔰}
  (S : Filling E 𝔰) c [S.IsAdmissible] (y : _ → _) :
  ∫⁻ u, S.classCutoff c fun v ↦ u v * y v ∂(.pi fun _ ↦ 𝔰.besselHaar) = .ofReal S.unipCovolume := by
  let φ := MonoidHom.mk' (fun (γ : S.classUnip c) v ↦
    (⟨_, γ.2.1.ratToInf_mem_unitriangularOn v⟩ : besselU)) (by aesop)
  have n a (j : Subtype (@IsFreeEntry 𝔰 ⟨a, ·⟩)) : inl a ≠ j.1 ∧ j.1 ≠ eStar a := by grind
  let b := (classBasis c).1
  have ⟨M, e, u⟩ : ∃ m, b = fromBlocks 1 0 0 (fromBlocks m 0 0 1) ∧
    genIndex m.det = 1 / S.N ^ numInfPlaces E := by
    use ?_, by simp [b, classBasis, toBesselH, besselLatticeBasis]; rfl
    obtain _ := congr(genIndex $(c.out.2).det), congr(genIndex $S.piBar_mul_star),
      genIndex_pos c.out.1.det, genIndex_pos S.piBar
    simp_all [genIndex_natCast, ← sq, le_of_lt]
    grind
  let m a := (b.toSquareBlockProp (IsFreeEntry ⟨a, ·⟩))ᵀ
  have d a : (m a).det =
    b.det := by simp [b.twoBlockTriangular_det (IsFreeEntry ⟨a, ·⟩) (by simp [e]; omega), m,
    (by simp [toSquareBlockProp, ← ext_iff, e] : b.toSquareBlockProp (¬IsFreeEntry ⟨a, ·⟩) = 1)]
  have B a l j : (m a *ᵥ l ∘ (↑)) j = (l ᵥ* b) j :=
    sum_of_injective _ Subtype.val_injective _ _ (by revert j; simp [e]; lia) (mul_comm _ <| l ·)
  choose F hF vF uF using fun a ↦ exists_fundamental_domain_classLattice (fun j v ↦
    S.g / S.basisScale v (inl a) * S.basisScale v j.1)
    (by simp [Pi.isUnit_iff]) (.mk'' (m a) (by simp [d, b]))
  choose F' hF' vF' uF' using fun a ↦
    exists_fundamental_domain_im_skew (S.g / S.frameScaleSq · (Fin.val a)) (by simp)
  have p := ((((measurePreserving_sigma (.symm (.subtypeProdEquivSigmaSubtype
    (@IsFreeEntry 𝔰 ⟨·, ·⟩)))).comp measurePreserving_flip).prod measurePreserving_flip).comp
    (measurePreserving_arrowProdEquivProdArrow ..)).comp
    (measurePreserving_pi _ _ fun _ : InfinitePlace E ↦ measurePreserving_freeEntries_besselHaar)
  have hB := (MeasurableSet.univ_pi hF).prod (.univ_pi hF')
  have o := existsUnique_mul_mem_box (V := (fun a ↦ .of (Subtype (IsFreeEntry ⟨a, ·⟩) →
    _)) ⊕ᵥ fun _ ↦ .of _) ((2 * ·.rev) ⊕ᵥ (2 * ·.rev + 1)) (fun u : InfinitePlace E → (𝔰.middleGram
    1).besselU ↦ Sum.rec (fun a j v ↦ (u v).1.1 (inl a) j) fun a v ↦ (freeEntries IsFreeEntry
    (u v).1.1.1).2 a) (fun _ _ e ↦ funext fun v ↦ injective_freeEntries_besselU congr((($e (inl _)
    ⟨_, ·.2⟩ v), swap ($e <| inr ·) v))) φ.range (Sum.rec _ _) (Sum.rec _ _) (Sum.rec uF uF') (by
    rintro (a | a) l ⟨x, hx⟩
    rw [← extend_comp Subtype.val_injective x 0] at hx
    have ⟨γ, H⟩ := exists_eichler_classUnip c a (@extend_val_apply' _ _ _ x 0) (fun j ↦ byCases
      (B a _ ⟨j, ·⟩ ▸ torsionClass_eq_zero.1 hx.1 _) (by revert j; simp +contextual [b, e])) 0
    swap; have ⟨γ, H⟩ := exists_eichler_classUnip c a (l := 0) (by simp) (by simp) ⟨x, hx.1⟩
    all_goals
      use ⟨_, γ, rfl⟩, by simp [← hx.2, φ, basisScale, field, *]
      rintro (b | b) k l <;> simp (disch := clear * - l k; grind) [φ, ite_eq_right, H]) (by
    rintro ⟨u, γ, G⟩ i h
    have R a j : (finAdeleMat ((S.g : E)⁻¹ • (γ.1.1.1 - 1)) (inl a) ᵥ* b) j ∈ Ô E := by
      rw [← mul_apply_eq_vecMul, show _ * _ = b * S.gIdele⁻¹ • ((S.termPosition c ..).1 - 1) by
        simp [b, coe_termPosition, Matrix.map_sub]; rfl]
      simpa [e] using (S.principalLevel_eq_unitaryLevel.le (x := termPosition ..) γ.2.2).2 _ j
    have w v x ⦃a j⦄ (d : i = inr a ∧ j = eStar a ∨ i = inl a ∧ IsFreeEntry (a, j)) :
      (x * u v).1.1 (inl a) j = (u v).1.1 (inl a) j + x.1.1 (inl a) j := by
      simp at h
      clear * - h d
      have r k l : (∀ b, k = inl b → a < b ∨ j = eStar b) → (∀ d, l ≠ eStar d) →
          (u v).1.1 k l = ite (k = l) 1 0 := by simp; grind [by simpa using mem_besselU.1 (u v).2]
      simpa [(by grind : inl a ≠ j), sub_eq_iff_eq_add'] using (sum_eq_zero fun k _ ↦
          mul_eq_zero.2 (or_not.imp (sub_eq_zero_of_eq ∘ x.2 _ k) fun n ↦ by
        have A c (_ : j = eStar c) :=
          congrFun₂ (U.coe_inv IsHermInvolution.mul_self (u v).1 ▸ (u v).1.1.mul_inv) k j
        simp +contextual -dsimp [splitGram, r] at A
        rcases j, k with ⟨_ | _ | _, _ | _ | _⟩ <;> simp at n <;> simp [r, n] at A <;> simp [*]
        grind [Complex.conj_eq_iff_im]) : ((x.1.1.1 - 1) * (_ - 1)) (inl a) j = 0)
    obtain ⟨rfl, a | a⟩ := G, i
    use ⟨_, torsionClass_eq_zero.2 (B a _ · ▸ R a _), by simp [φ, n, field]⟩,
      fun _ ↦ funext₂ fun j ↦ (w · _ (.inr ⟨rfl, j.2⟩))
    use ⟨IsIntegralClosure.mk' _ (_ * _ : E) (algebraMap_mem_Ô.1 (by
      simpa [e] using! R a (eStar a))), RingOfIntegers.ext ((Φ ofNonempty).injective (by
      simpa [φ, basisScale, Complex.ext_iff, self_eq_neg, ← two_mul] using (w ofNonempty
        (φ γ ofNonempty)⁻¹ (.inl ⟨rfl, rfl⟩)).trans congr(_ + $(U.coe_inv IsHermInvolution.mul_self
        _) _ _))), by simp [φ, basisScale, field]⟩, fun x ↦ funext (congr($(w · _ (by simp)).im)))
  have := φ.rangeRestrict_surjective.countable
  apply ((toReal_eq_toReal_iff ..).1 _).resolve_right (by simp [unipCovolume_pos])
  rw [(IsFundamentalDomain.mk' (p.1 hB).inv.nullMeasurableSet (((Equiv.inv _).existsUnique_congr fun
    _ ↦ Sum.forall).1 <| o ·⁻¹)).lintegral_eq_tsum'', ← lintegral_tsum (by fun_prop),
    lintegral_congr fun u ↦ ((φ.ofInjective fun _ ↦ by simp [φ, ← SetLike.coe_eq_coe,
    GeneralLinearGroup.ext_iff, (RingHom.injective _).eq_iff]).tsum_eq _).symm.trans (congr(∑' _,
    S.classCutoff c $(mul_assoc ..)).trans (tsum_classCutoff_eq_one ..)),
    toReal_ofReal S.unipCovolume_pos.le, unipCovolume, ← sum_range_reflect,
    sum_range, frameScaleProd, prod_comm, Fin.prod_univ_castSucc]
  simp [*, volume_pi_pi, ← measureReal_def, Fintype.card_subtype, card_filter,
    basisScale, ↓prod_sum_type, ←
    prod_subtype _ mem_filter_univ, ↓sum_sum_type, prod_filter, filter_lt_eq_Ioi, mul_pow, abs_div,
    pow_right_comm _ _ 2, pow_succ _ (_ + _), prod_pow_eq_pow_sum, ↓p.measure_preimage, prod_ite,
    (by simp; omega : ∀ k (a : Fin 𝔰.ϱ), k + 2 * (𝔰.ϱ - a) = a.rev + (k + 1 + a.rev) + 1)]
  field
```
