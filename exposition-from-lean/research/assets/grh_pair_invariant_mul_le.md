---
type: lemma
title: "A product bound for the pair invariants of two terms at the same level"
status: draft
source:
  kind: note
depends_on: [grh_exists_link_split_le_class_gauge, grh_liouville_gram, grh_link_metric_pos_def, grh_one_le_gen_index, grh_mem_link_iff_orthogonal, grh_gram_link_form_eq_zero_of_le_link, grh_is_unimodular_lat_middle, grh_principal_level_eq_unitary_level, grh_terms_over_mul, grh_coe_term_position, grh_map_split_gram_rat_middle, grh_class_coord_conj_split_gram, grh_gram_link_matrix_mul, grh_terms_over_inv, grh_is_adelic_ohat, grh_is_valuation_pair_ohat, grh_exists_i_c0, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_terms_over, grh_filling_has_level, grh_common_link, grh_link_2, grh_pair_invariant, grh_filling_g, grh_class_gauge, grh_link_form, grh_link_metric, grh_link_disc_sq, grh_term_disc_norm, grh_class_coord, grh_g_idele, grh_filling_classes, grh_g_res, grh_agrees, grh_fixes_norm_at_least, grh_is_normal_form, grh_term_disc, grh_has_integral_lifts, grh_rat_gram, grh_split_gram, grh_lat_middle, grh_link_matrix, grh_num_inf_places, grh_formalization_conventions, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.pairInvariant_mul_le"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "284-315"
  statement_hash: "bbdc8d459ea4"
  proof_hash: "f12ed5cd80e6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and suppose that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`k=|\kappa|`$ and $`X_0=E^\kappa`$. Fix filling data $`S`$ of shape $`\mathfrak s`$ over $`E`$. Let $`f`$ be the number of infinite places of $`E`$, let $`N`$ be the prime of $`S`$, and set $`g=g_0g_1`$, the product of the level primes of $`S`$.

Fix $`c,c'\in\mathcal C_S`$, $`\gamma\in G_S(E)`$, $`j\in\{0,\ldots,\varrho+1\}`$, $`s\in\mathsf G_S`$, and $`x\in\mathbb N`$. Here $`\mathcal C_S`$ is the [double-coset space](../definitions/grh_filling_classes.md) of the finite adelic standard unitary group on $`X_0`$ by the rational unitary group on the left and the column level on the right. The group $`G_S(E)`$ is the unitary group over $`E`$ of the orthogonal sum of $`\varrho`$ hyperbolic planes and the middle space $`X_0\oplus Ez`$ with Gram matrix $`\mathrm{diag}(I_k,-N)`$. The group $`\mathsf G_S`$ is the [product](../definitions/grh_g_res.md), over $`a\in\{0,1\}`$ and $`w\in\mathcal P_a`$, of the general linear groups of rank $`2\varrho+k+1`$ over the residue fields at $`w`$.

Assume that $`s`$ [agrees](../definitions/grh_agrees.md) with $`\chi_S`$, that $`\gamma`$ is a [term over](../definitions/grh_terms_over.md) $`(c,s,c')`$, that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, and that $`s`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`x`$. Agreement means that any two elements $`u,u'`$ of the integral lattice stabilizer lying in the Bessel unipotent subgroup have equal unipotent character values whenever $`\overline u s=s\overline{u'}`$, where the bars denote reduction. A term over $`(c,s,c')`$ is an element whose class position lies in the integral lattice stabilizer and reduces to $`s`$. Having level $`j`$ means being [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`j`$, having a nonzero leading principal minor of size $`j`$ in the frame-product matrix, and satisfying $`\varrho< j`$ if and only if the [term discriminant](../definitions/grh_term_disc.md) $`\mathfrak d_S(\gamma)`$ is nonzero. The minor of size zero is $`1`$. The fixing condition means that there is a finite set $`A`$ of triples $`(a,w,\epsilon)`$ with $`a\in\{0,1\}`$, $`w\in\mathcal P_a`$, and $`\epsilon`$ Boolean, such that the product of the level primes $`g_a`$ over the triples in $`A`$ is at least $`x`$. For every triple in $`A`$, the component $`s_{a,w}`$, replaced by its inverse adjoint when $`\epsilon`$ is true, fixes some nonzero vector in the residue-field span of the frame. The empty product is $`1`$.

For every $`\gamma'\in G_S(E)`$ that is a term over $`(c,s,c')`$ and has level $`j`$, put $`T^\circ=\mathrm{link}^\circ(\gamma,\gamma')`$, the [common link](../definitions/grh_common_link.md). If $`X`$ is the span of the first $`\varrho`$ isotropic frame vectors, the [link](../definitions/grh_link_2.md) $`\mathrm{link}_T(\alpha)`$ of $`\alpha\in G_S(E)`$ is the subspace of $`(X^\perp/X)^2`$ consisting of pairs $`([t],[\alpha^{-1}t])`$ for $`t`$ orthogonal to $`X`$ and $`\alpha X`$. Identify $`X^\perp/X`$ with the middle space. Then $`T^\circ\subseteq X_0`$ is the first projection of the pairs in both links whose two components are orthogonal to $`z`$. Write $`\Pi_{c,c'}(\alpha,\beta)`$ for the [pair invariant](../definitions/grh_pair_invariant.md) and $`\mathfrak d^{*}_j(c,c',\alpha)`$ for the [class gauge](../definitions/grh_class_gauge.md), both real-valued.

There exists $`i\in\mathbb N`$ such that

```math
k\le \dim_E T^\circ+i+\max(j-\varrho,0),\qquad
i=0\ \Longrightarrow\ \mathrm{link}_T(\gamma)=\mathrm{link}_T(\gamma'),
```

and, with $`x_i=x`$ when $`\varrho< j`$ and $`i=0`$, and $`x_i=1`$ otherwise,

```math
\Pi_{c,c'}(\gamma,\gamma')\,\Pi_{c,c'}(\gamma',\gamma)\,x_i^2
\le \left(\frac{2}{g}\right)^{2if}\mathfrak d^{*}_j(c,c',\gamma)\,\mathfrak d^{*}_j(c,c',\gamma').
```

The last inequality uses real arithmetic, with $`g`$ and $`x_i`$ viewed as real numbers.

## Proof

Fix $`\gamma'`$ as in the statement. Put $`\alpha_1=\gamma`$, $`\alpha_2=\gamma'`$, $`\mathcal L_r=\mathrm{link}_T(\alpha_r)`$ for $`r=1,2`$, and $`\mathcal L=\mathcal L_1\cap\mathcal L_2`$. Apply the [integral splitting of the link with a class-gauge bound](grh_exists_link_split_le_class_gauge.md) to each ordered pair $`(\alpha_1,\alpha_2)`$ and $`(\alpha_2,\alpha_1)`$. Both applications use the same intersection $`\mathcal L`$ and the same $`T^\circ`$, so both give the integer $`i=\max(k+1-\dim_E\mathcal L,0)`$. The first application gives the required dimension bound. If $`i=0`$, the two applications give $`\mathcal L=\mathcal L_1`$ and $`\mathcal L=\mathcal L_2`$, respectively.

Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of everywhere integral finite adeles. Write $`\iota(M)`$ for the entrywise image of an $`E`$-matrix $`M`$ in $`\mathbb A_{E,f}`$, and use $`*`$ for conjugate transpose. For each $`r`$, the splitting lemma gives rational matrices $`M_r,Y_r`$ such that $`M_r`$ has column span $`\mathcal L`$, $`Y_r`$ has $`i`$ columns in $`\mathcal L_r`$, and the columns of $`(M_r\mid Y_r)`$ span $`\mathcal L_r`$. It also gives the implication $`Y_rt\in\mathcal L\Rightarrow t=0`$ for $`t\in E^i`$. There are matrices $`V_r\in\mathrm{GL}_i(\mathbb A_{E,f})`$ and adelic coefficient matrices $`Z_r`$ such that $`B_r=\iota(M_r) Z_r+\iota(Y_r) V_r`$ [has integral lifts](../definitions/grh_has_integral_lifts.md) for $`(c,\alpha_r)`$. Set $`D_r=\mathrm{disc}_{Q_1}(Y_rV_r)^2`$, the [squared link discriminant](../definitions/grh_link_disc_sq.md). With the same $`x_i`$ in both estimates, the splitting lemma gives

```math
(\Pi_{c,c'}(\gamma,\gamma')x_i)^2D_1\le \mathfrak d^{*}_j(c,c',\gamma)^2,\qquad
(\Pi_{c,c'}(\gamma',\gamma)x_i)^2D_2\le \mathfrak d^{*}_j(c,c',\gamma')^2.
```

Put $`H=T_{S,E}\oplus(-T_{S,E})`$, the [Gram matrix of the difference of two copies of the middle form](../definitions/grh_link_form.md), and let $`Q_1`$ be the [link metric](../definitions/grh_link_metric.md). The square matrix $`Y_1^*HY_2`$ has nonzero determinant. Indeed, suppose $`Y_1^*HY_2t=0`$ and put $`p=Y_2t`$. Every column of $`Y_1`$ pairs to zero with $`p`$ under $`H`$. Every vector in $`\mathcal L`$ also pairs to zero with $`p`$, since both lie in $`\mathcal L_2`$ and the [vanishing of the mixed Gram matrix for column spans contained in the same link](grh_gram_link_form_eq_zero_of_le_link.md) gives vanishing on $`\mathcal L_2\times\mathcal L_2`$. The columns of $`(M_1\mid Y_1)`$ span $`\mathcal L_1`$, so $`q^*Hp=0`$ for every $`q\in\mathcal L_1`$. Since [the link equals its orthogonal complement](grh_mem_link_iff_orthogonal.md), $`p\in\mathcal L_1`$. Hence $`p\in\mathcal L`$, and the implication for $`Y_2`$ gives $`t=0`$. The matrix is therefore injective and, being square over $`E`$, has nonzero determinant.

The adelic mixed Gram matrix satisfies

```math
V_1^*\iota(g^{-1}Y_1^*HY_2)V_2=B_1^*\iota(g^{-1}H)B_2.
```

In the expansion of the right-hand side, the terms pairing $`M_1`$ with $`M_2`$ and $`Y_2`$ vanish because all the columns in those pairings lie in $`\mathcal L_2`$. The term pairing $`Y_1`$ with $`M_2`$ vanishes because both sets of columns lie in $`\mathcal L_1`$. These vanishings follow from the vanishing of the mixed Gram matrix, and entrywise extension to $`\mathbb A_{E,f}`$ preserves matrix products and conjugate transposes.

To see that this matrix has integral entries, let $`C=B_c^{-1}`$ be the [coordinate matrix](../definitions/grh_class_coord.md) of $`c`$, $`J=J_S`$ the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis, and $`J_{\mathrm{lat}}=J_{T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}}`$ the [split Gram matrix](../definitions/grh_split_gram.md) of the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md). The integral lifts supply rational matrices $`T_r`$ whose columns are orthogonal to $`X`$ and $`\alpha_r X`$, and adelic coefficient matrices $`W_r`$ such that

```math
B_r=\iota(L_{\alpha_r}T_r)W_r,\qquad I_r=C\iota(T_r)W_r
```

with $`I_r`$ entrywise integral, where $`L_{\alpha_r}`$ is the [link matrix](../definitions/grh_link_matrix.md). Put $`\delta=\gamma(\gamma')^{-1}`$. As $`g`$ is a product of primes, its inverse exists over $`E`$ and maps to the inverse of the [finite idele](../definitions/grh_g_idele.md) $`g`$ in $`\mathbb A_{E,f}`$. Applying the [Gram pairing of link matrices under isotropic frame orthogonality](grh_gram_link_matrix_mul.md) with both scalars equal to $`g^{-1}`$ gives

```math
B_1^*\iota(g^{-1}H)B_2
=W_1^*\iota(T_1)^{*}\iota(J)\, g^{-1}(1-\iota(\delta))\iota(T_2) W_2.
```

By the [pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md) and the [preservation of the split Gram matrix by entrywise ring maps](grh_map_split_gram_rat_middle.md), $`\iota(J)=C^*J_{\mathrm{lat}}C`$. Substituting this identity and setting $`K_\delta=C\iota(\delta)C^{-1}`$ turns the last expression into

```math
-I_1^*J_{\mathrm{lat}}\,g^{-1}(K_\delta-1)I_2.
```

By [inversion](grh_terms_over_inv.md) and [multiplication](grh_terms_over_mul.md) of terms, $`\delta`$ is a term over $`(c,ss^{-1},c)=(c,1,c)`$. Its class position is $`K_\delta`$ by the [finite adelic matrix of a term position](grh_coe_term_position.md), since $`C`$ is the inverse of the class basis matrix. This position therefore belongs to the principal level $`K(g)`$. Since [the principal level equals the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md) and by the definition of the principal congruence subgroup $`\Gamma_{J_{\mathrm{lat}}}(g)`$, $`g^{-1}(K_\delta-1)`$ has integral entries. The matrix $`J_{\mathrm{lat}}`$ has integral entries by the [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), the passage of unimodularity to the split Gram matrix, and the integrality of a unimodular matrix. The integral adelic subring is stable under conjugation and is closed under sums and products, so the displayed matrix is entrywise integral.

Define $`\Theta`$ to be the diagonal matrix whose diagonal entries are those of $`H`$ divided by the corresponding entries of $`Q_1`$. In each middle copy, $`Q_1`$ has entries $`1/2`$ on $`X_0`$ and $`N/2`$ at $`z`$. At $`z`$, the two contributions in the definition of $`Q_1`$ are $`-N/2`$ from the middle Gram matrix and $`N^{-1}(-N)^2=N`$ from the square of the $`z`$-row. On the first copy, $`H`$ has entries $`1`$ on $`X_0`$ and $`-N`$ at $`z`$. On the second copy the entries have opposite signs. Thus every diagonal entry of $`\Theta`$ is $`2`$ or $`-2`$, and

```math
Q_1\Theta=H,\qquad \Theta^*Q_1\Theta=4Q_1.
```

Apply the [Liouville inequality for Gram determinants](grh_liouville_gram.md) with metric $`Q_1`$, rational matrices $`g^{-1}Y_1`$ and $`\Theta Y_2`$, adelic matrices $`V_1,V_2`$, and lower-bound parameter $`1`$. The metric is positive definite at every infinite place by [positive definiteness of the link metric](grh_link_metric_pos_def.md). Since conjugation fixes the rational scalar $`g^{-1}`$ and $`Q_1\Theta=H`$, the rational mixed Gram matrix is $`g^{-1}Y_1^*HY_2`$, whose determinant $`g^{-i}\det(Y_1^*HY_2)`$ is nonzero because $`g\ne0`$ and $`\det(Y_1^*HY_2)\ne0`$. Its determinant maps to a unit in $`\mathbb A_{E,f}`$, and the determinants of $`V_1^*`$ and $`V_2`$ are units as well. The determinant of the resulting adelic mixed Gram matrix is therefore a unit. Write $`a`$ for this determinant. Its determinant expansion gives $`a\in\widehat{\mathcal O}_E`$ by entrywise integrality.

To apply the [generalized index bound](grh_one_le_gen_index.md) to $`a`$, we verify its ambient topological-ring and adelic-subring hypotheses for $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$. Equip $`\mathbb A_{E,f}=\prod'_w(E_w,\mathcal O_w)`$ with the [restricted-product topology](../definitions/grh_af.md) over the finite places $`w`$ of $`E`$, with basic open sets $`\prod_{w\in\Sigma}U_w\times\prod_{w\notin\Sigma}\mathcal O_w`$ for finite sets $`\Sigma`$ of finite places and open subsets $`U_w\subseteq E_w`$, together with the involution induced by CM conjugation. For each finite set $`\Sigma`$ of finite places, the open subring $`R_\Sigma=\prod_{w\in\Sigma}E_w\times\prod_{w\notin\Sigma}\mathcal O_w`$ carries the product topology, on which componentwise addition, negation, and multiplication are continuous because each completion $`E_w`$ is a topological ring and $`\mathcal O_w\subseteq E_w`$ is a subring. Any two elements of $`\mathbb A_{E,f}`$ lie in a common open subring $`R_\Sigma`$, so the ring operations are locally continuous and hence continuous on $`\mathbb A_{E,f}`$. There are countably many finite places $`w`$ of $`E`$, since each nonzero prime ideal of the countable ring $`\mathcal O_E`$ lies over a rational prime with finitely many primes above each. Each completion $`E_w`$ is a nonarchimedean local field whose topology is induced by its ultrametric absolute value, and its valuation ring $`\mathcal O_w`$ is compact and metrizable. Taking $`\Sigma=\varnothing`$, the integral subring $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is an open additive subgroup with the product topology; as a countable product of compact metrizable spaces, it is compact and metrizable. Because every finite adele lies in $`\mathcal O_w`$ for all but finitely many $`w`$, the additive quotient $`\mathbb A_{E,f}/\widehat{\mathcal O}_E`$ is isomorphic to $`\bigoplus_w E_w/\mathcal O_w`$. For each finite place $`w`$ with uniformizer $`\varpi_w`$, we have $`E_w/\mathcal O_w=\bigcup_{n\ge0}\varpi_w^{-n}\mathcal O_w/\mathcal O_w`$, a countable union of finite groups (each isomorphic to $`\mathcal O_w/\varpi_w^n\mathcal O_w`$, which is finite because the residue field is finite), so $`E_w/\mathcal O_w`$ is countable. A direct sum of countably many countable groups is countable, so $`\widehat{\mathcal O}_E`$ has countably many cosets in $`\mathbb A_{E,f}`$. Since addition is continuous, every coset $`u+\widehat{\mathcal O}_E`$ is an open and closed homeomorphic copy of $`\widehat{\mathcal O}_E`$. Thus $`\mathbb A_{E,f}`$ is a countable disjoint union of compact metrizable open cosets. Every point therefore has a compact open neighborhood and distinct points are separated (within a metrizable coset or by disjoint open cosets), so $`\mathbb A_{E,f}`$ is locally compact Hausdorff. Taking the union of countable dense subsets of the cosets shows separability, and choosing a compatible complete metric bounded by $`1`$ on each compact metrizable coset while setting the distance between distinct cosets to $`2`$ gives a compatible complete metric on $`\mathbb A_{E,f}`$; hence $`\mathbb A_{E,f}`$ is a locally compact Polish topological ring. Moreover, since $`E`$ is a CM number field containing a primitive $`5040`$th root of unity, [its integral finite adeles form an adelic subring](grh_is_adelic_ohat.md): $`\widehat{\mathcal O}_E`$ is compact, open, and stable under conjugation, the [valuation-pair property](grh_is_valuation_pair_ohat.md) holds for every number field, the [integral elements](grh_exists_i_c0.md) $`\eta,\omega`$ embed diagonally in $`\widehat{\mathcal O}_E`$ with $`\eta^2=-1`$, $`\bar\eta=-\eta`$, and $`\omega+\bar\omega=1`$, and the [integral adelic unit of norm](grh_star_norm_neg_one_mul_self.md) $`-1`$ supplies the remaining axiom. Since $`a\in\widehat{\mathcal O}_E`$ is a unit in $`\mathbb A_{E,f}`$, the generalized index bound gives $`1\le\mathrm{ind}(a)`$ as required.

The two self-Gram matrices in this application are $`g^{-2}Y_1^*Q_1Y_1`$ and $`4Y_2^*Q_1Y_2`$. Scaling an $`i\times i`$ matrix by a rational scalar $`a`$ multiplies its determinant by $`a^i`$. By the absolute field norm as a product of squared complex moduli, the absolute field norm of the determinant is then multiplied by $`|a|^{2if}`$, since each of the $`f`$ chosen embeddings fixes $`a`$. The two factors here are $`g^{-4if}`$ and $`2^{4if}`$. The formula for $`\mathrm{disc}_{Q_1}`$ includes the other factors in the Liouville bound, namely the squares of the generalized indices of the determinants of $`V_1`$ and $`V_2`$. We obtain

```math
1\le \left(\frac{2}{g}\right)^{4if}D_1D_2.
```

These calculations include $`i=0`$, with determinant $`1`$ for a matrix indexed by the empty set. Each $`D_r`$ is nonnegative by its absolute-norm and squared-index formula. Set $`A=\Pi_{c,c'}(\gamma,\gamma')\Pi_{c,c'}(\gamma',\gamma)x_i^2`$ and $`F=(2/g)^{2if}`$. The two splitting inequalities have nonnegative sides, so multiplying them gives $`A^2D_1D_2\le (\mathfrak d^{*}_j(c,c',\gamma)\mathfrak d^{*}_j(c,c',\gamma'))^2`$. Multiplying the Liouville bound by $`A^2`$ and the last splitting bound by $`F^2`$ gives

```math
A^2\le F^2A^2D_1D_2\le \bigl(F\mathfrak d^{*}_j(c,c',\gamma)\mathfrak d^{*}_j(c,c',\gamma')\bigr)^2.
```

By the definition of the class gauge, each gauge is nonnegative. Its numerator is the maximum of the term-discriminant norm and the scaled minor norm, both nonnegative, and its denominator is a product of natural-number indices cast to $`\mathbb R`$. When that real denominator is zero, the quotient is zero by item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`F>0`$, the right-hand side is the square of a nonnegative number. Taking square roots gives $`A\le F\mathfrak d^{*}_j(c,c',\gamma)\mathfrak d^{*}_j(c,c',\gamma')`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L284-L315)

```lean
/-- For γ, γ' of level j over one agreeing s with `Filling.FixesNormAtLeast` s x, some i has
|κ| ≤ dim T° + i + (j−ϱ)₊ (T° = `commonLink` γ γ'), is 0
only for equal links, and P(γ,γ')P(γ',γ)x'² ≤ (2/g)^(2if)·G(γ)G(γ') (P = `Filling.pairInvariant`,
G = `Filling.classGauge` j c c'); x' = x if j > ϱ and i = 0, else 1. -/
lemma pairInvariant_mul_le (h' : γ' ∈ S.termsOver c s c') (hd : S.HasLevel j γ') : ∃ i, 𝔰.k ≤
  finrank E (commonLink γ γ') + i + (j - 𝔰.ϱ) ∧ (i = 0 → link γ = link γ') ∧
  S.pairInvariant c c' γ γ' * S.pairInvariant c c' γ' γ * (if 𝔰.ϱ < j ∧ i = 0 then x else 1) ^ 2 ≤
  (2 / S.g) ^ (2 * i * numInfPlaces E) * (S.classGauge j c c' γ * S.classGauge j c c' γ') := by
  obtain ⟨⟨-, _, _, _, _, y, v, z, rfl, r, _, e, e₆, -, e₇, ⟨_, _, _, w, a, i, k⟩, h₉⟩, -, _, _, _,
    _, y', v', _, rfl, -, _, _, y₂, h₇, -, ⟨_, _, _, u, b, l, k'⟩, h₉'⟩ :=
    exists_link_split_le_classGauge hs h hc hq γ',
    inf_comm (link γ) _ ▸ exists_link_split_le_classGauge hs h' hd hq γ
  exists _, r, by grind
  let Q := diagonal (S.linkForm.diag / S.linkMetric.diag)
  have L := by simpa [Matrix.mul_assoc _ _ Q, y'ᴴ.mul_assoc _ S.linkForm, (by
    simp [← ext_iff, Q, linkMetric, mul_apply, diagonal_apply, middleGram]; grind :
    S.linkMetric * Q = S.linkForm ∧ Qᴴ * S.linkForm = (2 : E) ^ 2 • S.linkMetric),
    ← Matrix.mul_assoc, abs_norm_eq_prod_norm_sq, map_ofNat, ← pow_mul, -Nat.cast_mul] using
    (liouville_gram S.linkMetric_posDef ((S.g⁻¹ : E) • y) (Q * y') v v' · zero_le_one <|
    one_le_genIndex <| IsIntMatrix.det_mem ·)
  apply le_of_sq_le_sq <;> simp_rw [linkDiscSq, classGauge, termDiscNorm, abs_norm_eq_prod_norm_sq,
    mul_pow] at *
  grw [← h₉, ← h₉', ← mul_one (_ ^ 2), L (mt exists_mulVec_eq_zero_iff.2 fun ⟨t, ht, h⟩ ↦ ht (h₇ t
    ⟨mem_link_iff_orthogonal.2 (by simp [← e₇, star_mulVec_dotProduct, ← Matrix.mul_assoc, h,
    gram_linkForm_eq_zero_of_le_link _ y₂, e]), y₂ ⟨t, rfl⟩⟩))
    (by simpa [gram_linkForm_eq_zero_of_le_link e₆, gram_linkForm_eq_zero_of_le_link (γ := γ'),
    ← finAdeleMat_conjTranspose, ← Matrix.map_mul, *, ← (finAdeleMat _).mul_assoc, -Nat.cast_mul]
    using (congr($kᴴ * finAdeleMat ((S.g⁻¹ : E) • S.linkForm) * $k').subst (by
    convert ((i.isInt_conjTranspose.mul S.isUnimodular_latMiddle.splitGram.isIntMatrix).mul
      ((S.principalLevel_eq_unitaryLevel.le (mul_inv_cancel s ▸ termsOver.mul h
      (.inv h'))).2.mul l)).neg
    simpa [Matrix.map_sub, Units.smul_def, smul_sub, coe_termPosition, classCoord, gIdele,
      finAdeleMat_conjTranspose, -map_mul, map_splitGram_ratMiddle, ← classCoord_conj_splitGram c,
      fromBlocks_smul] using congr(wᴴ * finAdeleMat ($(gram_linkMatrix_mul a b ..)) * u))))]
  ring_nf; rfl
  positivity
```
