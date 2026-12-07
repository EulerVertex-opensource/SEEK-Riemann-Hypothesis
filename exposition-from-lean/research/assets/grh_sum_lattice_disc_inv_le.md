---
type: lemma
title: "Bound for the sum of inverse powers of lattice discriminants"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_principal_level_eq_unitary_level, grh_tsum_sublattice_disc_inv_le, grh_tsum_inv_index_pow_le_of_congr, grh_incl_h_fin_mem_lat_stabilizer, grh_gen_index_nat_cast, grh_tail_scale_pow_four, grh_is_int_matrix_middle_base_change_mul, grh_sublattice_disc_mul_index_sq_le, grh_gen_index_det_conj, grh_class_sum_eq_sum, lib_finite_class_number, grh_is_adelic_ohat, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_stably_unram, grh_filling_is_admissible, grh_shape_k, grh_lattice_disc, grh_filling_classes, grh_tail_scale, grh_incl_h_fin, grh_sublattice_basis, grh_gen_index_2, grh_sublattice_disc, grh_class_coord_x0, grh_middle_base_change, grh_class_integral, grh_kf, grh_lat_stabilizer, grh_num_inf_places, grh_formalization_conventions, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sum_latticeDisc_inv_le"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "21-75"
  statement_hash: "2f91d56c8ed6"
  proof_hash: "8a13bc875eff"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak s`$ such that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Put $`X_0=E^\kappa`$ with the identity Hermitian form, $`k=|\kappa|`$, and $`f=\#\mathrm{Inf}(E)`$. Write $`N`$ and $`b`$ for the prime and the scale of $`S`$, and $`\tau=\tau_S=b^{kf/4}`$ for the [tail scale](../definitions/grh_tail_scale.md), with real exponent $`kf/4`$.

Let $`G_f`$ be the unitary group of the identity form on $`\mathbb A_{E,f}^{\kappa}`$, where $`A=\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Let $`\Gamma`$ be the image in $`G_f`$ of the unitary matrices over $`E`$ and let $`K_c`$ be the column level of $`S`$. Write $`\mathcal C_S=\Gamma\backslash G_f/K_c`$ for the finite [set of classes](../definitions/grh_filling_classes.md). For $`c\in\mathcal C_S`$ and an $`E`$-linear subspace $`T\le X_0`$, write $`d_c(T)=\mathrm{disc}(L_c\cap T)`$ for the [discriminant of the class lattice](../definitions/grh_lattice_disc.md) on $`T`$. Specifically, with $`g_c`$ the chosen representative of $`c`$, the coordinate matrix is $`H_c=B_c^{-1}|_{X_0}=M g_c^{-1}`$, where $`M=B^{\mathrm{lat}}(\bar\pi)^{-1}|_{X_0}`$ is the [middle base-change matrix](../definitions/grh_middle_base_change.md) for the conjugate generator $`\bar\pi`$ of $`S`$. The discriminant is $`\sqrt{\mathrm{ind}_A(\det(q^*q))}`$, where $`\mathrm{ind}_A`$ is the [generalised index](../definitions/grh_gen_index_2.md) and $`q=B_{H_c}(T)`$ is the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) of $`T`$ for $`H_c`$. Its columns span the adelic extension of $`T`$, and $`H_cq`$ is integral and has an integral left inverse. Here $`*`$ denotes conjugate transpose on matrices.

For every $`s\in\mathbb N`$, the following inequality holds in $`[0,\infty]`$:

```math
\sum_{c\in\mathcal C_S}\ 
\sum_{\substack{T\le_E X_0\\ \dim_E T+s=k}}^{\!\prime}
\max\!\left((d_c(T)^{k+1})^{-1},0\right)
\le
\max\!\left(\frac{|\mathcal C_S|}{N^{kf}}\,\tau^{s+1},0\right).
```

The inner sum is the extended-nonnegative sum over the indicated subspaces. The inverse is taken in $`\mathbb R`$ with $`0^{-1}=0`$, and $`\max(x,0)`$ is viewed in $`[0,\infty]`$. The inner sum is empty when $`s>k`$.

## Proof

For $`s>k`$ the left side is zero, so assume $`s\le k`$. Put $`r=k-s`$, $`\ell=k+1`$, and let $`\mathcal T`$ be the set of $`E`$-subspaces of $`X_0`$ with dimension $`r`$. Write $`R=\widehat{\mathcal O}_E`$ for the subring of integral finite adeles and put $`p=\bar\pi`$. The [filling datum](../definitions/grh_filling_2.md) gives $`p\in A^\times`$ and $`p\in R`$. For a nonnegative real $`x`$ write $`[x]=\max(x,0)\in[0,\infty]`$, and set

```math
F(c)=\sum_{T\in\mathcal T}^{\prime}[(d_c(T)^\ell)^{-1}],
\qquad B=\frac{\tau^{s+1}}{N^{kf}}.
```

Let $`K_0=G_f\cap\mathrm{GL}_{\kappa}(R)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and let $`H\le G_f`$ be the preimage of the lattice stabilizer $`K^{\mathrm{lat}}`$ under the [finite adelic inclusion in the lattice basis](../definitions/grh_incl_h_fin.md). Admissibility identifies $`K_c`$ with the preimage of the principal congruence subgroup $`K(g_0g_1)`$. The principal level is the reduction kernel inside the lattice stabilizer, so $`K_c\subseteq H`$. Also $`K_c\subseteq K_0`$ since $`K_c`$ is a level subgroup. Let $`\mathcal A`$ be the set of left cosets $`t(K_0\cap H)`$ in $`K_0`$. By the relative-index condition in the admissibility of $`S`$, the relative index is at least $`(N^k/b)^f>0`$. This positive relative index is the natural-number cardinality of $`\mathcal A`$, so item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md) implies that $`\mathcal A`$ is finite and

```math
|\mathcal A|\ge (N^k/b)^f.
```

Choose representatives $`t_a\in K_0`$ for $`a\in \mathcal A`$. We first bound $`\sum_{a\in \mathcal A}F([ut_a]_{\mathcal C})`$ for an arbitrary $`u\in G_f`$, where $`[g]_{\mathcal C}`$ denotes the double coset of $`g`$. Set $`c_a=[ut_a]_{\mathcal C}`$. Since $`g_{c_a}`$ and $`ut_a`$ represent the same double coset, there are $`\gamma_a\in\Gamma`$ and $`k_a\in K_c`$ such that $`g_{c_a}=\gamma_a u t_a k_a`$. Set $`y_a=t_a k_a\in K_0`$, which still represents $`a`$ because $`K_c\subseteq K_0\cap H`$. Let $`\eta_a`$ be the rational unitary matrix whose adelic image is $`\gamma_a^{-1}`$. Write $`Y_a`$ for the one-row matrix given by row $`k_0`$ of $`y_a^{-1}`$. Its entries are in $`R`$ because $`y_a\in K_0`$.

For each $`V\in\mathcal T`$, take the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) using $`u^{-1}`$ as the coordinate matrix and $`u`$ as its left inverse. Write $`m_V=B_{u^{-1}}(V)`$ for the resulting basis matrix, $`D_u(V)=\mathrm{disc}(L_{u^{-1}}\cap V)`$ for the corresponding [sublattice discriminant](../definitions/grh_sublattice_disc.md), and $`Q_V=u^{-1}m_V`$. Thus $`Q_V`$ has $`r`$ columns, has entries in $`R`$, and has a left inverse over $`R`$. In the one-dimensional adelic space let $`J=pR`$. For each $`a\in \mathcal A`$ let $`L_a(V)`$ be the $`R`$-span of the columns of $`Y_a Q_V`$, and put

```math
i_a(V)=[L_a(V):J\cap L_a(V)].
```

This is the additive index of $`J\cap L_a(V)`$ in $`L_a(V)`$, with value zero for infinite index.

Fix $`a`$ and $`T\in\mathcal T`$, and put $`V=\eta_a T`$. Let $`q=X_f w`$ be the basis matrix used for $`d_{c_a}(T)`$, where $`X`$ is an $`E`$-basis matrix of $`T`$, $`X_f`$ is its entrywise image in the finite adeles, and $`w\in\mathrm{GL}_r(\mathbb A_{E,f})`$. The formula for the [standard basis coordinates](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice gives

```math
H_{c_a}q=M y_a^{-1}u^{-1}(\eta_a X)_f w.
```

Set $`Z=u^{-1}(\eta_a X)_f w`$. The matrix $`H_{c_a}q`$ is integral by the choice of $`q`$. By [the entrywise integrality under the middle base change](grh_is_int_matrix_middle_base_change_mul.md), integrality of $`M y_a^{-1}Z`$ implies that $`y_a^{-1}Z`$ is integral and that every entry of its $`k_0`$th row lies in $`pR`$. Multiplying by the integral matrix $`y_a`$ shows that $`Z`$ is integral. Its row image $`Y_a Z`$ has all columns in $`J`$.

Let $`D=\mathrm{ind}_A(\det(q^*q))`$. If $`D=0`$, then $`d_{c_a}(T)=\sqrt D=0`$ and $`\ell=k+1>0`$, so the term $`[(d_{c_a}(T)^\ell)^{-1}]`$ vanishes by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Suppose $`D\ne0`$ and put $`G=((\eta_a X)^*(\eta_a X))_f`$. Since $`q=X_f w`$, $`\eta_a`$ is unitary, and the adelic embedding preserves conjugate transpose, $`q^*q=w^*G w`$. With its restricted-product topology and CM involution, $`A`$ is a locally compact Polish topological ring. Since $`E`$ is a stably unramified CM number field, [the integral finite adeles form an adelic subring](grh_is_adelic_ohat.md), giving the required hypothesis on $`R\subseteq A`$. Applying [the determinant congruence formula](grh_gen_index_det_conj.md) to the $`r\times r`$ matrices $`G`$ and $`w`$ gives

```math
D=\mathrm{ind}_A\!\left(\det\!\left(((\eta_aX)^*(\eta_aX))_f\right)\right)
\mathrm{ind}_A(\det w)^2.
```

The columns of $`\eta_aX`$ span $`V`$ and their number is $`\dim_E V=r`$. Hence [the discriminant and relative index bound for an integral adelic matrix](grh_sublattice_disc_mul_index_sq_le.md) applies with subspace $`V`$, coordinate matrix $`u^{-1}`$, test matrix $`Y_a`$, target $`J`$, and basis candidate $`(\eta_a X)_f w`$. Its integrality and column conditions are exactly the conditions on $`Z`$ and $`Y_a Z`$ above. It yields

```math
(D_u(V)i_a(V))^2\le D,
\qquad D_u(V)>0,
\qquad i_a(V)\ge1.
```

Taking square roots and using $`\sqrt D=d_{c_a}(T)`$ permits inversion and raising to the power $`\ell`$. Including the case $`D=0`$, we have

```math
[(d_{c_a}(T)^\ell)^{-1}]
\le [(D_u(V)^\ell)^{-1}]\,[(i_a(V)^\ell)^{-1}],
```

where the integer $`i_a(V)`$ is viewed in $`\mathbb R`$ before taking the real inverse. The map $`T\mapsto\eta_a T`$ is a dimension-preserving bijection of $`\mathcal T`$ because $`\eta_a`$ is an $`E`$-linear automorphism. Summing this inequality and exchanging the sums of nonnegative terms gives

```math
\sum_{a\in \mathcal A}F(c_a)
\le \sum_{V\in\mathcal T}^{\prime}[(D_u(V)^\ell)^{-1}]
\sum_{a\in \mathcal A}[(i_a(V)^\ell)^{-1}].
```

Fix $`V\in\mathcal T`$. Apply [the inverse-index sum bound from column congruences](grh_tsum_inv_index_pow_le_of_congr.md) with the whole set $`\mathcal A`$, the row matrices $`Y_a`$, the primitive matrix $`Q_V`$, and the target module $`J`$. The output row index is a singleton. The disjoint union of the $`r`$ column indices of $`Q_V`$ and $`\{0,\ldots,s-1\}`$ has cardinality $`r+s=k`$, so it is in bijection with $`\kappa`$, as required by the lemma. The target contains $`p`$ times all integral one-row vectors by its definition. The integers used in the lemma are $`i_a(V)`$, so each required divisibility is an index dividing itself. The exponent satisfies $`\ell\ge r`$.

To verify the lemma's bound on congruence classes, let $`D'\subseteq \mathcal A`$ be nonempty and assume that every entry of $`Y_b-Y_a`$ lies in $`pR`$ whenever $`a,b\in D'`$. This is precisely the column-span condition with target $`J`$. Fix $`a\in D'`$. For each $`b\in D'`$, the $`k_0`$th row of $`y_b^{-1}y_a-I`$ is $`(Y_b-Y_a)y_a`$. Its entries lie in $`pR`$ because $`y_a`$ is integral and $`pR`$ is an ideal of $`R`$. The matrix $`y_b^{-1}y_a`$ lies in $`K_0`$. By [the lattice stabilizer criterion for the finite adelic unitary embedding](grh_incl_h_fin_mem_lat_stabilizer.md), the congruence of its $`k_0`$th row to that of the identity implies $`y_b^{-1}y_a\in H`$. Therefore $`y_b`$ and $`y_a`$ represent the same left coset of $`K_0\cap H`$, so $`b=a`$. Thus the sum of $`1`$ over $`D'`$ is at most $`1`$, which supplies the multiplicity parameter in the lemma. It follows that

```math
\sum_{a\in \mathcal A}[(i_a(V)^\ell)^{-1}]
\le [\mathrm{ind}_A(p)^{s+1}].
```

The relation $`pp^*=N`$, multiplicativity, invariance of $`\mathrm{ind}_A`$ under conjugation, and [the value of the generalized index on natural numbers](grh_gen_index_nat_cast.md) give $`\mathrm{ind}_A(p)^2=N^{2f}`$. Since $`p`$ is a unit, the positivity of the generalized index on units gives $`\mathrm{ind}_A(p)>0`$, so $`\mathrm{ind}_A(p)=N^f`$. Put $`C=200(fk)\mathrm{rd}(E)`$. [The inverse-discriminant sum bound for subspaces of fixed codimension](grh_tsum_sublattice_disc_inv_le.md) for $`u`$ gives

```math
\sum_{V\in\mathcal T}^{\prime}[(D_u(V)^\ell)^{-1}]
\le [C^{f(k+1)s}].
```

The lemma's sum over all subspaces, with the summand set to zero off the dimension condition, equals this sum over $`\mathcal T`$. Combining the estimates gives

```math
\sum_{a\in \mathcal A}F([ut_a]_{\mathcal C})
\le [N^{f(s+1)} C^{f(k+1)s}].
```

To compare constants, write $`n=\varrho+1`$. The size bounds give $`C^{1000}\le b`$, $`N\le b^{60n}`$, $`b\ge1000`$, and $`k\ge2000n`$. Since $`k\ge1`$ and $`n\ge1`$,

```math
1+60n+\frac{k+1}{1000}
\le \frac{61k}{2000}+\frac{2k}{1000}
\le \frac{k}{4}.
```

In particular $`1+60n(s+1)+(k+1)s/1000\le k(s+1)/4`$. Taking the positive thousandth root in the bound for $`C`$ and using $`b\ge1`$ gives

```math
b^f N^{f(s+1)} C^{f(k+1)s}
\le b^{f(1+60n(s+1)+(k+1)s/1000)}
\le b^{kf(s+1)/4}=\tau^{s+1}.
```

The lower bound on $`|\mathcal A|`$ implies $`|\mathcal A|B\ge \tau^{s+1}/b^f`$. We have therefore shown $`\sum_{a\in \mathcal A}F([ut_a]_{\mathcal C})\le[|\mathcal A|B]`$ for every $`u\in G_f`$.

The last bound implies that $`F(c)`$ is finite for every $`c`$. Indeed, for any fixed $`a_0\in \mathcal A`$, take $`u=g_c t_{a_0}^{-1}`$ so that $`F(c)`$ appears in this bounded sum. Write $`F_{\mathbb R}(c)`$ for its real value, and define $`\phi(g)=B-F_{\mathbb R}([g]_{\mathcal C})`$. The function $`\phi`$ is left $`\Gamma`$-invariant and right $`K_c`$-invariant. Write $`\mathcal I(\psi)=\int_{\Gamma\backslash G_f}\psi\,dg_{K_c}`$ for the [class integral](../definitions/grh_class_integral.md). Put $`P(g)=\sum_{a\in\mathcal A}\phi(gt_a)`$. The bound just proved gives $`P(g)\ge0`$ for every $`g`$.

Take $`U=\bigcap_{t\in K_0}tK_ct^{-1}`$, the normal core of $`K_c`$ in $`K_0`$. The integral subgroup $`K_0`$ is open since it contains the open subgroup $`K_c`$, and it is compact by [part 6 of the definite-level finiteness result](grh_adelic_cutoff_finite_volume_level.md) applied to the identity Hermitian form at level $`K_0`$. Thus $`K_c`$ has finite index in $`K_0`$. Its conjugate by $`t`$ depends only on $`tK_c`$, so $`U`$ is open. Since $`U\subseteq K_c`$ and $`t_a^{-1}Ut_a=U`$ for every $`a`$, both $`\phi`$ and each function $`g\mapsto\phi(gt_a)`$ are right $`U`$-invariant. Hence $`P`$ is also right $`U`$-invariant. All these functions are left $`\Gamma`$-invariant.

For $`\psi=P`$ or $`\psi=\phi`$, put $`V=K_c\cap\mathrm{Stab}_R(\psi)`$, so $`U\subseteq V\subseteq K_c`$. Both $`U`$ and $`V`$ are levels, and [a level subgroup has finitely many double cosets](../library/borel_finiteness_properties/assets/lib_finite_class_number.md). The filling datum gives $`\Gamma\cap gVg^{-1}\subseteq\Gamma\cap gK_cg^{-1}=\{1\}`$ for every $`g`$. Consequently all stabilizer weights at $`V`$ are one, and $`vU\mapsto\Gamma gvU`$ bijects $`V/U`$ with the fiber over $`\Gamma gV`$. Indeed, every class in the fiber has this form, and an equality $`\gamma gv_1u=gv_2`$ forces $`\gamma\in\Gamma\cap gVg^{-1}`$, hence $`v_1U=v_2U`$. The value of $`\psi`$ is constant on the fiber. Dividing its sum at level $`U`$ by $`[K_c:U]=[K_c:V][V:U]`$ therefore gives the sum at level $`V`$ divided by $`[K_c:V]`$, which is $`\mathcal I(\psi)`$ by definition. In particular, for both functions,

```math
\mathcal I(\psi)=\frac{1}{[K_c:U]}\sum_{\Gamma gU\in\Gamma\backslash G_f/U}\psi(g).
```

Right multiplication by $`t_a`$ permutes these $`U`$-classes, with inverse right multiplication by $`t_a^{-1}`$, since $`t_a`$ normalizes $`U`$. Thus the sum of $`\phi(gt_a)`$ over the classes equals the sum of $`\phi(g)`$ for every $`a`$. Summing over $`a`$ and using $`P\ge0`$ gives

```math
0\le \mathcal I(P)=|\mathcal A|\,\mathcal I(\phi).
```

As $`\mathcal A`$ is nonempty, $`\mathcal I(\phi)\ge0`$. By right $`K_c`$-invariance, the equality of the class integral with the class sum at a right-invariant level identifies $`\mathcal I(\phi)`$ with the class sum at $`K_c`$. The column level has trivial class stabilizers by the filling data, so [the column-level class sum is an unweighted sum](grh_class_sum_eq_sum.md), and

```math
0\le \mathcal I(\phi)=|\mathcal C_S|B-\sum_{c\in\mathcal C_S}F_{\mathbb R}(c).
```

Applying $`x\mapsto\max(x,0)`$ and using finiteness and nonnegativity of all $`F(c)`$ gives the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L21-L75)

```lean
/-- Under `Filling.IsAdmissible`, the sum of d^(−(k+1)), d = `Filling.latticeDisc` c T, over all
classes c and all subspaces T of X₀ of codimension s is at most #{c}·N^(−kf)·τ^(s+1), where k = |κ|
and f counts infinite places, τ = `Filling.tailScale`. -/
lemma sum_latticeDisc_inv_le [StablyUnram E]
    [ok : S.IsAdmissible] s : ∑ c, ∑' T : {T : Submodule E _ // finrank E
  T + s = 𝔰.k}, ENNReal.ofReal (S.latticeDisc c T.1 ^ (𝔰.k + 1))⁻¹ ≤ .ofReal
  (card S.Classes / S.N ^ (𝔰.k * numInfPlaces E) * S.tailScale ^ (s + 1)) := S.of_size_bounds (by
  intros; rw [mul_comm_div]; set b : ℝ := _ / _
  set f := fun _ ↦ _; let A := Kf .. ⧸ (S.latStabilizer.comap S.inclHFin).subgroupOf _
  have := Subgroup.fintypeOfIndexNeZero (Nat.cast_pos.1 (ok.le_relIndex.trans_lt' (by bound))).ne'
  have hB u : ∑ φ : A, f ⟦u * φ.out⟧ ≤ .ofReal (Nat.card A * b)
  choose g hη k hk h using fun φ : A ↦ mk_out_eq_mul stdRatPoints S.columnLevel (u * φ.out)
  let y (φ : A) := φ.out * ⟨_, S.hasFiniteType_columnLevel.1 (hk φ)⟩
  have hy φ : ↑(y φ) = φ := .trans (QuotientGroup.mk_mul_of_mem _
    (S.principalLevel_eq_unitaryLevel.le (ok.1.le (hk φ))).1) φ.out_eq
  let r φ := replicateRow Unit ((y φ).1⁻¹.1.1 𝔰.k₀); rw [← Finset.univ.tsum_subtype']
  refine (ENNReal.tsum_mul_left.trans_le
    ((mul_le_mul_right (tsum_sublatticeDisc_inv_le u s) _).trans ?_)).trans'
    (.trans (ENNReal.tsum_le_tsum fun φ ↦ ?_) (ENNReal.tsum_comm.trans_le (ENNReal.tsum_le_tsum
    fun T ↦ if h : _ + s = _ then ENNReal.tsum_mul_right.trans_le (mul_left_mono
    (tsum_inv_index_pow_le_of_congr S.piBar_mem r (fun φ _ _ ↦ (y φ).2.isIntMatrix_inv _)
    (sublatticeBasis u.1.3 T).2.1 (equivOfCardEq (by simpa)) (K := .comap (.proj ()) (_ ∙ _))
    (fun | _, ⟨_, h, rfl⟩ => mem_span_singleton_iff_exists_mul.2 ⟨_, h (), rfl⟩) _ (fun
    _ _ ↦ dvd_rfl) (𝔰.k + 1) (by simp; lia) fun B _ a h H ↦ (tsum_eq_single ⟨a, h⟩ fun ⟨b, k⟩ ↦
    absurd (Subtype.mk_eq_mk.2 (hy b ▸ hy a ▸ QuotientGroup.eq.2 (S.inclHFin_mem_latStabilizer.2
    ⟨(_ * y a).2, fun _ ↦ (by simpa [← mul_apply, mulVec, dotProduct, r] using H _ k _ h ⟨_,
    (y a).2.isIntMatrix.isInt_transpose ·, rfl⟩)⟩)))).le)) else by simp [h])))
  · grw [show genIndex _ = _ by simpa [genIndex_natCast, genIndex_pos,
      le_of_lt] using congr(√(genIndex $S.piBar_mul_star)), mul_one, ← ofReal_mul (by bound),
      ← Subgroup.index_eq_card, ← Subgroup.relIndex, ← ok.le_relIndex]
    apply ofReal_le_ofReal (le_of_pow_le_pow_left₀ (NeZero.ne 1000) (by bound) _)
    simp [div_pow, pow_mul, field, pow_right_comm _ _ 1000]
    grw [N_le, S.size_le, pow_mul S.tailScale 4 250, tailScale_pow_four, ← Shape.k,
      ← Nat.add_sub_of_le S.ϱ_le_k]
    simp [← pow_mul, ← pow_add]; gcongr; lia
  cases' inv_mem (hη φ) with η hη; let P := η.1.toLin.toLinearEquiv
  refine .trans (ENNReal.tsum_le_tsum fun ⟨T, b⟩ ↦ ?_) (tsum_comp_le_tsum_of_injective
    ((map_injective_of_injective P.injective).comp Subtype.val_injective) _)
  erw [latticeDisc, sublatticeDisc]; obtain ⟨q, ⟨V, -⟩, x, a, -, hx, e⟩ := sublatticeBasis _ T
  by_cases d : genIndex (qᴴ * q).det = 0; simp [d]
  erw [classCoordX₀, h] at V; simp [e, ← hη, isIntMatrix_middleBaseChange_mul] at V
  obtain ⟨w, p, z⟩ := sublatticeDisc_mul_index_sq_le u.1.3 _ (r φ) (P.finrank_map_eq T).symm
    (fun | _, ⟨v, rfl⟩ => ⟨_, hx.le ⟨v, rfl⟩, mulVec_mulVec ..⟩) a (by simp [e, ← genIndex_det_conj,
    finAdeleMat_conjTranspose, by simpa using U.gram_invariant η x x])
    d (by simpa [y] using (y φ).2.isIntMatrix.mul V.1) (K := .comap (.proj ()) (_ ∙ _)) (by
    simpa [r, y, ← Matrix.mul_assoc] using! V.2)
  grw [← Real.le_sqrt_of_sq_le w]; simp [*, mul_pow, P.finrank_map_eq]
  lift f to S.Classes → NNReal using Quot.ind (div_mul_cancel · _ ▸
    sum_ne_top.1 ((hB _).trans_lt coe_lt_top).ne ⟦1⟧ (by simp)) with f
  let φ g := b - f (⟦g⟧)
  have e γ a k h g : φ _ = φ g := congr(b - f $((eq ..).2 ⟨γ, a, k, h, rfl⟩)).symm
  have r : S.columnLevel ≤ rightStab φ := by simpa [LE.le] using e 1
  simp (disch := finiteness) only [← ofNNReal_finsetSum, le_ofReal_iff_toReal_le, coe_toReal] at *
  simpa [↓classIntegral_eq_classSum r, classSum_eq_sum, φ, NeZero.pos,
    ← sum_congr _ f (congrArg f ·.out_eq)] using (classIntegral_sum (K :=
    S.columnLevel) Finset.univ (fun _ : A ↦ .id ℝ) _ (fun _ ↦ ⟨(by simpa using e · · 1),
    Subgroup.isOpen_mono r S.hasFiniteType_columnLevel.2⟩) (congrFun rfl) :).le.trans'
    (mul_nonneg (by simp) (finsum_nonneg (mul_nonneg (by simp) <| by simpa [φ] using hB ·.out))))
```
