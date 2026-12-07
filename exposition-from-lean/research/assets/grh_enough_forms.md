---
type: lemma
title: "Enough forms: a few translates of the projected Poincaré maps span almost all of the rows"
status: draft
source:
  kind: note
depends_on: [grh_finrank_rows_ne_zero, grh_exists_few_translates, grh_has_log_bound_pos, grh_ramified_columns_fill_rows, grh_lt_of_has_log_bound, grh_exists_translate_finrank_comap_le, grh_bad_share_le, grh_data_seesaw, grh_exists_is_compact_finite_part, grh_as_algebra_hom_eq_sum, grh_card_res_field_eq_level_prime, grh_card_row_index, grh_finrank_eq_two_mul_card_infinite_place, grh_is_compact_kf, grh_mass_pos, grh_reduce_family_lift_residue, grh_reindex_equiv]
uses_definitions: [grh_column, grh_row_dim, grh_data_b, grh_projected_poincare, grh_data_rows, grh_column_coords, grh_data_2, grh_good_forms, grh_row_index, grh_data_chosen, grh_good_proj_translate, grh_poincare, grh_scaled_inclusion, grh_ramified_columns, grh_ramifying_op, grh_chosen_place, grh_filling_classes, grh_bessel_coord, grh_is_spread, grh_data_e0, grh_filling, grh_kf, grh_label_idem, grh_level_of_2, grh_lift_residue, grh_param_w, grh_pi_places, grh_principal_rep, grh_star_stable, grh_std_rat_points, grh_reduce_family]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.enough_forms"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "173-178"
  statement_hash: "27bd7d53ad8a"
  proof_hash: "b257526befa9"
---

## Statement

Let $`D`$ be an admissible datum for $`P`$. Write $`\mathrm{Col}=\mathcal C_D`$, a $`\mathbb C`$-vector space, namely the level space of the right translation $`R_{\kappa,e_0}`$ for the column level $`K^{\mathrm{col}}_0`$. Write $`R=\mathcal R_D`$, the space of good forms $`\mathcal F_D^{\mathrm{good}}(Y_0)`$, and $`\rho=\dim_{\mathbb C}R`$. Let $`\log b_D`$ be the logarithmic scale of $`D`$ and set $`b=\exp(\log b_D)>0`$. For $`i\in\{0,1\}`$, let $`\mathcal P^{D}(i)`$ be the set of chosen places above the level prime $`g_i`$. Let $`\mathsf G`$ be the finite group $`\prod_{x\in\bigsqcup_{i\in\{0,1\}}\mathcal P^{D}(i)}\mathrm{GL}_{I_{Y_0}}(k_{\mathop{w_D^{\mathrm{ch}}}\,x})`$, where $`I_{Y_0}`$ is the basis index set of the initial row Hermitian space $`Y_0`$ of $`D`$ and $`k_w`$ is the residue field at $`w`$. For $`s\in\mathsf G`$, let $`P_s=P_D^{\mathrm{proj}}(s)=T_D^{\mathrm{good}}(s)\circ \mathcal P_D\circ i_N`$. This is a $`\mathbb C`$-linear map from the ramified columns $`\mathcal C_{\mathrm{ram}}\subseteq \mathrm{Col}`$ to $`R`$. Then:

```math
0<\dim_{\mathbb C}\mathrm{Col}\ \wedge\ 0<\rho\ \wedge\ \exists\, t\subseteq \mathsf G\text{ finite},\ \ \#t\cdot\dim_{\mathbb C}\mathrm{Col}\le 5\,\rho\,\log(1+b^2)\ \wedge\ \Bigl(1-\tfrac{4}{b^2}\Bigr)\rho\le \dim_{\mathbb C}\Bigl(\bigvee_{s\in t}\mathrm{range}P_s\Bigr).
```

Here $`\dim`$ is the complex dimension (with value zero in infinite dimension). The inequalities are in $`\mathbb R`$. The supremum is taken in the lattice of submodules of $`R`$.

## Proof

Fix arithmetic parameters $`P`$ and an admissible datum $`D`$ for $`P`$ as in Definitions 2.1 of the paper and 2.11 of the paper. Put $`d=\dim_{\mathbb C}\mathrm{Col}`$, $`n=\rho`$, and $`\eta=b^{-2}>0`$, so $`\eta^{-1}=b^2`$.

**Column dimension.** Set $`S=\mathrm{filling}(D)`$ and $`E=E_D`$. The column coordinate isomorphism of [Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md) identifies $`\mathrm{Col}`$ with $`\ell^2(\mathcal C_S\times I_S;\mathbb C)`$, where $`\mathcal C_S=\Gamma_f\backslash G_f/K_c`$. Here $`G_f`$ is the finite adelic unitary group of the standard definite column space and $`\Gamma_f`$ is the finite adelic image of its rational unitary group ([Definitions A.132](../definitions/grh_kf.md) and [A.123](../definitions/grh_std_rat_points.md)). The [Filling data attached to admissible data](../definitions/grh_filling.md) supply the open column level $`K_c=K^{\mathrm{col}}_0`$.

To show that $`\mathcal C_S`$ is finite, let $`I`$ be the finite column basis index set $`X_0`$ and let $`k=|I|`$. Put $`K_0=G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)=K_f(E,I)`$ by [Definition A.132](../definitions/grh_kf.md). Fix a bijection $`I\simeq\{0,\ldots,k-1\}`$. Reindexing along it preserves the identity Hermitian form, the CM involution, integrality, and $`E`$-rationality. It therefore identifies $`G_f`$, $`\Gamma_f`$, and $`K_0`$ with the groups $`G_f`$, $`\Gamma`$, and $`K_0`$ of [Lemma A.174](grh_mass_pos.md) at $`\ell=k`$, and induces a bijection on double cosets. The proof of that lemma establishes finiteness of $`\Gamma\backslash G_f/K_0`$. Hence $`\Gamma_f\backslash G_f/K_0`$ is finite.

The filling certifies that $`K_c`$ is open and contained in $`K_f(E,I)=K_0`$. Compactness of $`K_0`$ follows from Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group. [↗](grh_is_compact_kf.md) The left cosets of $`K_c`$ in $`K_0`$ form a disjoint open cover, so $`[K_0:K_c]`$ is finite. The map $`\Gamma_f gK_c\mapsto\Gamma_f gK_0`$ sends $`\mathcal C_S`$ onto $`\Gamma_f\backslash G_f/K_0`$. The fibre over $`\Gamma_f gK_0`$ consists of the classes $`\Gamma_f gaK_c`$ with $`a\in K_0`$, so it has at most $`[K_0:K_c]`$ elements. Thus $`\mathcal C_S`$ is finite, and the identity class shows it is nonempty. The infinite-place set of $`E`$ has $`[E:\mathbb Q]/2`$ elements by [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md). Each local Bessel coordinate index set is finite and nonempty (see [Bessel coordinate tuples at the infinite places](../definitions/grh_bessel_coord.md)). Their product $`I_S`$ is therefore finite and nonempty. Thus $`\mathrm{Col}`$ is finite-dimensional and $`d=|\mathcal C_S||I_S|>0`$.

**Row dimension.** [Lemma A.692](grh_finrank_rows_ne_zero.md) gives $`\dim_{\mathbb C}R\ne0`$. By the stated dimension convention, $`R`$ is finite-dimensional and $`n>0`$.

**Spread.** The sets $`\mathcal P^D(i)`$ are the finite chosen-place sets of $`S`$. Put $`J=\bigsqcup_{i\in\{0,1\}}\mathcal P^D(i)`$ and $`w_J(i,w)=w`$. The [Filling data attached to admissible data](../definitions/grh_filling.md) give injectivity of $`w_J`$ and $`\bar w\notin\mathcal P^D(j)`$ for every $`i,j`$ and every $`w\in\mathcal P^D(i)`$, with conjugation on finite places as in [Definition A.115](../definitions/grh_star_stable.md). Hence $`\overline{w_J(x)}\ne w_J(y)`$ for all $`x,y\in J`$, including $`x=y`$. Thus $`w_J`$ is conjugate-apart in the sense of [Definition A.293](../definitions/grh_lift_residue.md), as required by [Definition A.434](../definitions/grh_principal_rep.md).

For each $`w\in\mathcal P^D(i)`$, we have $`|k_w|=g_i`$ by [residue field cardinality at a chosen place](grh_card_res_field_eq_level_prime.md). Every matrix group in $`\mathsf G`$ is therefore finite. Let $`\beta=\beta_{D,\mathrm{row}}\colon I_{Y_0}\simeq\mathrm{Fin}(r_D)`$ be the fixed row numbering of [Definition A.314](../definitions/grh_param_w.md), which exists by [Lemma A.312](grh_card_row_index.md). The proof of [Lemma A.691](grh_ramified_columns_fill_rows.md) transports its residue-group action along this numbering. We use $`\beta`$ for every reindexing below. Let $`P_\beta`$ be the permutation matrix with $`(P_\beta)_{\beta(a),a}=1`$ for $`a\in I_{Y_0}`$ and all other entries zero. Its entries are integral and $`P_\beta^*P_\beta=I`$. Let $`G=\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P^D(i)}\mathrm{GL}_{r_D}(k_w)`$ be the group of the ramified-column spread lemma. Define $`\varphi\colon\mathsf G\to G`$ by uncurrying the index $`(i,w)`$ and setting

```math
\varphi(s)_{(i,w)}=P_\beta s_{(i,w)}P_\beta^{-1},
\qquad
\varphi(s)_{(i,w)}(\beta(a),\beta(b))=s_{(i,w)}(a,b).
```

This is a group isomorphism, so $`|G|=|\mathsf G|`$.

Let $`H=\mathcal F_D(Y_0)`$ and fix $`s\in\mathsf G`$. Let $`h\in K_f(E,I_{Y_0})`$ be the chosen lift of $`s`$ used by the principal-level representation of [Definition A.434](../definitions/grh_principal_rep.md), and let $`k'\in K_f(E,\mathrm{Fin}(r_D))`$ be the chosen lift of $`\varphi(s)`$ used by the spread lemma's representation. Put $`h'=P_\beta^{-1}k'P_\beta`$, so $`h'`$ expresses $`k'`$ in the $`I_{Y_0}`$ coordinates through $`\beta`$. The change of basis $`k'\mapsto P_\beta^{-1}k'P_\beta`$ carries $`K_f(E,\mathrm{Fin}(r_D))`$ onto $`K_f(E,I_{Y_0})`$ and commutes with entrywise reduction at each place by [Definition A.132](../definitions/grh_kf.md), since $`P_\beta`$ is integral and unitary. The tagged family $`w_J`$ is finite and conjugate-apart. [Lemma A.294](grh_reduce_family_lift_residue.md) therefore gives $`\mathrm{red}_{w_J}(h)=s`$ and $`\mathrm{red}_{w_J}(k')=\varphi(s)`$. Thus the reduction of $`h'`$ at every $`(i,w)\in J`$ is $`P_\beta^{-1}\varphi(s)_{(i,w)}P_\beta=s_{(i,w)}`$. Consequently $`h`$ and $`h'`$ have the same simultaneous reduction $`s`$ in the common tagged coordinates $`I_{Y_0}`$. Simultaneous reduction is a homomorphism by [Definition A.145](../definitions/grh_reduce_family.md), so $`h^{-1}h'`$ belongs to the kernel $`K^{\mathrm{cong}}(w_J,\{1\})`$ of [Definition A.146](../definitions/grh_level_of_2.md), which fixes $`H`$ by [Definition A.434](../definitions/grh_principal_rep.md). Right translation by $`h'=h(h^{-1}h')`$ therefore agrees on $`H`$ with right translation by $`h`$. Thus the spread lemma's action of $`\varphi(s)`$ on $`H`$ equals the principal-level action of $`s`$.

The good polynomial families of [Definition A.323](../definitions/grh_data_e0.md) are indexed by the same pairs $`(i,w)`$. The conjugation $`\varphi(s)_{(i,w)}=P_\beta s_{(i,w)}P_\beta^{-1}`$ preserves the similarity class under the change of basis, and the local groups have the same order. Thus the local label coefficients of [Definition A.180](../definitions/grh_label_idem.md) at $`\varphi(s)`$ in $`G`$ and at $`s`$ in $`\mathsf G`$ agree. Taking their products and summing over the good families gives the same good idempotent coefficients (see [Reindexing quantifiers, finite sums, and finite products along a bijection](grh_reindex_equiv.md)). By the coefficient-weighted formula for the group-algebra action in [Lemma A.15](grh_as_algebra_hom_eq_sum.md) and the equality of the translations on $`H`$, the two projectors act identically on $`H`$. Their image is $`R`$ by [Definition A.439](../definitions/grh_data_rows.md), and $`|G|=|\mathsf G|`$ is the factor in $`T_D^{\mathrm{good}}(s)`$ of [Definition A.339](../definitions/grh_good_proj_translate.md).

Put $`E_{\mathrm{ram}}=R_D^{\mathrm{ram}}(\mathcal P_\pi)`$, where $`\mathcal P_\pi`$ is the full finite set of places dividing the chosen $`\pi`$ with $`\pi\overline{\pi}=N`$ (see Finite places dividing the chosen algebraic integer $`\pi`$ [↗](../definitions/grh_pi_places.md)). For every $`c\in\mathbb C^\times`$, the map of [Lemma A.691](grh_ramified_columns_fill_rows.md) at $`\varphi(s)`$ is therefore $`B_s`$ in the family

```math
B_s=T_D^{\mathrm{good}}(s)\circ\mathcal P_D\circ(cE_{\mathrm{ram}})
 \colon \mathrm{Col}\to R,\qquad s\in\mathsf G.
```

The lemma gives, for every subspace $`F\le R`$, some $`s\in\mathsf G`$ satisfying

```math
\dim_{\mathbb C}B_s^{-1}(F)
\le \left(\frac{1+\dim_{\mathbb C}F/n}{2}+\eta\right)d.
```

Here $`n>0`$ by the row dimension argument.

**Factorization.** Choose $`c=c_D`$, the fixed nonzero seesaw witness of Lemma 3.14 of the paper. Write $`i_N=c_D\jmath_D`$ as in Definition 3.8 of the paper, where $`\jmath_D\colon\mathcal C_{\mathrm{ram}}\hookrightarrow\mathrm{Col}`$ is the inclusion. Every $`P_s`$ uses this same $`i_N`$ by [Definition A.715](../definitions/grh_projected_poincare.md). Let $`A\colon\mathrm{Col}\to\mathcal C_{\mathrm{ram}}`$ be $`E_{\mathrm{ram}}`$ with codomain restricted to its range ([Definition A.391](../definitions/grh_ramified_columns.md)), so $`\jmath_D A=E_{\mathrm{ram}}`$. For every $`v\in\mathrm{Col}`$,

```math
B_s(v)=T_D^{\mathrm{good}}(s)\bigl(\mathcal P_D(c_D\jmath_D A(v))\bigr)=P_s(A(v)).
```

Hence $`\mathrm{range}B_s\subseteq\mathrm{range}P_s`$ for every $`s`$.

**Finite selection.** Equip $`R`$ with the Hermitian inner product making a chosen basis orthonormal. The spread estimate depends only on the maps, preimages, and dimensions. For finite $`t\subseteq\mathsf G`$, set $`F_t=\bigvee_{s\in t}\mathrm{range}B_s`$ and $`q_t=\dim_{\mathbb C}(R/F_t)`$. Use the potential from [Lemma A.483](grh_exists_few_translates.md),

```math
\psi(q)=5n\log\left(1+\frac{q}{n\eta}\right),\qquad
\Phi(t)=|t|d+\psi(q_t),\qquad M=5n\log(1+\eta^{-1}).
```

Since $`\Phi(\varnothing)=M`$, the dimensions attained by finite $`t`$ with $`\Phi(t)\le M`$ form a nonempty subset of $`\{0,\ldots,n\}`$. Choose such a $`t`$ maximizing $`\dim_{\mathbb C}F_t`$. Since $`\psi(q_t)\ge0`$, this $`t`$ satisfies $`|t|d\le M`$.

Suppose $`q=q_t>4n\eta`$. Apply the spread estimate to $`F_t`$, of dimension $`n-q`$, and let $`s`$ be the resulting index. The composite $`\mathrm{Col}\xrightarrow{B_s}R\to R/F_t`$ has kernel $`B_s^{-1}(F_t)`$. By rank–nullity [Lang, *Algebra*, Ch. III, §5, Theorem 5.3, p. 141] and the spread estimate, its rank $`r`$ satisfies

```math
r=d-\dim_{\mathbb C}B_s^{-1}(F_t)
\ge d\left(\frac{q}{2n}-\eta\right)>0.
```

For $`t'=t\cup\{s\}`$ the image of the composite is $`F_{t'}/F_t`$, so $`q_{t'}=q-r\ge0`$. The inequality $`\log u\le u-1`$ for $`u>0`$ gives

```math
\psi(q-r)-\psi(q)=5n\log\left(\frac{n\eta+q-r}{n\eta+q}\right)
\le -\frac{5nr}{n\eta+q}.
```

The rank bound gives $`5nr\ge d(5q/2-5n\eta)\ge d(n\eta+q)`$ since $`q>4n\eta`$. The potential $`\psi`$ decreases by at least $`d`$, and the cardinality cost increases by at most $`d`$. Hence $`\Phi(t')\le M`$, while $`\dim_{\mathbb C}F_{t'}=\dim_{\mathbb C}F_t+r>\dim_{\mathbb C}F_t`$, contradicting maximality. Therefore $`q_t\le4n\eta`$ and $`\dim_{\mathbb C}F_t\ge(1-4\eta)n`$.

**Conclusion.** By the factorization, $`F_t\subseteq\bigvee_{s\in t}\mathrm{range}P_s`$. Substituting $`n=\rho`$ and $`\eta=b^{-2}`$ gives

```math
|t|\,\dim_{\mathbb C}\mathrm{Col}\le5\rho\log(1+b^2),\qquad
\left(1-\frac4{b^2}\right)\rho
\le\dim_{\mathbb C}\left(\bigvee_{s\in t}\mathrm{range}P_s\right).
```

The column and row dimension arguments give the two positivity claims. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L173-L178)

```lean
lemma Data.enough_forms : 0 < finrank ℂ D.Column ∧ 0 < D.rowDim ∧
  ∃ t, #t * finrank ℂ D.Column ≤ 5 * D.rowDim * log (1 + D.b ^ 2) ∧ (1 - 4 / D.b ^ 2) * D.rowDim ≤
  finrank ℂ ↥(⨆ s ∈ t, (D.projectedPoincare s).range) := have := D.columnCoords.nontrivial
  ⟨finrank_pos, D.finrank_rows_ne_zero.pos, (exists_few_translates (W :=
    D.rows) (HasLogBound.pos D) (D.ramifiedColumns_fill_rows _)).imp fun _ ↦ .imp (by simp)
    (·.trans (mod_cast finrank_mono (iSup₂_mono fun _ _ _ ⟨φ, e⟩ ↦ ⟨⟨_, φ, rfl⟩, e⟩)))⟩
```
