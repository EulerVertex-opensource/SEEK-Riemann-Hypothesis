---
type: lemma
title: "Explicit class-number bound for the standard definite Hermitian space"
status: draft
source:
  kind: note
depends_on: [grh_exists_short_basis_std_space, grh_exists_rat_near_of_mem_different_ideal, grh_std_space_emb_fin, grh_mem_kf, lib_product_formula]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_short_basis_const, grh_kf, grh_num_inf_places, grh_std_classes, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.card_classes_le"
  module: "New.Core.ClassCountBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Core/ClassCountBound.lean"
  lines: "14-37"
  statement_hash: "605176035195"
  proof_hash: "02ef57acd988"
---

## Statement

Let $`E`$ be a CM number field equipped with a [choice of complex embedding](../definitions/grh_cm_type_2.md) $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`N`$ be a nonzero natural number whose image in $`\mathcal O_E`$ lies in the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$. For any finite indexing set $`J`$, put $`m=|J|`$, let $`f=\#\mathrm{Inf}(E)`$ be the number of infinite places of $`E`$, and set $`C=c_{E,J}(N)=6N(fm)^2`$, the [short-basis constant](../definitions/grh_short_basis_const.md).

Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. With $`*`$ denoting conjugate transpose for the CM involution, let $`G_f`$ be the group of matrices $`g\in\mathrm{GL}_J(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$. Let $`\Gamma_{I_J,f}`$ be the diagonal image in $`G_f`$ of the unitary group of the identity Hermitian form over $`E`$, and let $`K_0=G_f\cap\mathrm{GL}_J(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the stabilizer of the standard lattice. Then the set of standard classes at level $`K_0`$ satisfies

```math
\#(\Gamma_{I_J,f}\backslash G_f/K_0)\le (1+2C^3)^{4fm^2}.
```

Here $`\#`$ denotes natural-number cardinality as in item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The proof also gives finiteness of the double-coset set.

## Proof

For each double coset $`c`$, choose a representative $`g_c\in G_f`$. By the [existence of a short basis for the standard space with a finite adelic translate](grh_exists_short_basis_std_space.md), choose $`Y_c\in\mathrm{GL}_J(E)`$ such that $`A_c=g_c^{-1}\overline{Y_c}`$ has entries in $`\widehat{\mathcal O}_E`$ and every entry of $`\phi(Y_c)`$ has absolute value at most $`C`$ for every embedding $`\phi:E\hookrightarrow\mathbb C`$. Here and below an overline on a matrix over $`E`$ denotes its entrywise diagonal image in the finite adeles. Put $`G_c=Y_c^*Y_c`$. Compatibility of the diagonal embedding with the involution and unitarity of $`g_c`$ give $`\overline{G_c}=A_c^*A_c`$.

Apply the [simultaneous archimedean approximation with an integral finite adelic remainder](grh_exists_rat_near_of_mem_different_ideal.md) with the different element $`N`$ and archimedean target zero. For each $`y\in\mathbb A_{E,f}`$, choose $`r(y)\in E`$ such that $`y-r(y)`$, with $`r(y)`$ embedded diagonally, lies in $`\widehat{\mathcal O}_E`$ and $`|\Phi_w(r(y))|\le 4f^2N`$ at every infinite place $`w`$. This is the bound of that lemma because $`\Phi_w`$ sends the image of $`N`$ to $`N`$. Apply $`r`$ entrywise to $`A_c^{-1}`$ to obtain the matrix $`X_c`$ over $`E`$. For any double cosets $`c,d`$, the matrix

```math
D_{c,d}=A_d(A_c^{-1}-\overline{X_c})
```

has entries in $`\widehat{\mathcal O}_E`$, since both factors do. In particular $`A_c\overline{X_c}=1-D_{c,c}`$ has integral adelic entries. The integral adelic subring is stable under the involution, so both $`\overline{G_c}=A_c^*A_c`$ and $`\overline{G_cX_c}=A_c^*(1-D_{c,c})`$ have integral adelic entries. Since an element of $`E`$ whose diagonal image is integral lies in $`\mathcal O_E`$, every entry of $`G_c`$ and $`G_cX_c`$ belongs to $`\mathcal O_E`$.

Fix an infinite place $`w`$ and indices $`i,j\in J`$. Since complex embeddings preserve CM conjugation, we may use complex conjugate transpose after applying $`\Phi_w`$. The triangle inequality in the matrix products gives

```math
|\Phi_w((G_c)_{ij})|\le mC^2,
\qquad
|\Phi_w((G_cX_c)_{ij})|\le m^2 C^2\,4f^2N.
```

For these coordinates $`m\ge 1`$ and $`f\ge 1`$. Thus $`m\le C`$, and $`4f^2m^2N\le C`$ by the definition of $`C`$. Both bounds are at most $`C^3`$. When $`J`$ is empty, the coordinate bounds are vacuous.

The ordered pair $`(G_c,G_cX_c)`$ determines the double coset. Indeed, suppose it agrees with $`(G_d,G_dX_d)`$. The matrices $`G_c,G_d`$ are invertible because $`Y_c,Y_d`$ are invertible. Hence $`G_c=G_d`$ and $`X_c=X_d`$. Put $`\gamma=Y_dY_c^{-1}`$. Then $`\gamma^*\gamma=(Y_c^{-1})^*G_dY_c^{-1}=1`$, so $`\overline\gamma\in\Gamma_{I_J,f}`$, since [the finite-adelic embedding for the standard space is entrywise base change](grh_std_space_emb_fin.md). The matrix $`k=g_d^{-1}\overline\gamma g_c`$ belongs to $`G_f`$, and direct multiplication gives

```math
k=A_dA_c^{-1}=1+D_{c,d}-D_{d,d}.
```

The last equality uses $`X_c=X_d`$. It shows that $`k`$ has integral adelic entries, so $`k\in K_0`$, by the [entrywise criterion for membership](grh_mem_kf.md) in $`K_0`$. Thus $`g_d=\overline\gamma g_ck^{-1}`$, proving $`c=d`$.

Use the entries of the two matrices as one tuple indexed by $`\{0,1\}\times J\times J`$. The tuple map is injective, each coordinate is an algebraic integer, and its absolute value under each chosen embedding is at most $`C^3`$. Put $`M=2m^2`$. If $`M=0`$, there is only one empty tuple, so injectivity gives the bound $`1`$. For $`M>0`$, apply the $`f`$ chosen embeddings to each of the $`M`$ coordinates. Two distinct classes differ in some tuple coordinate by a nonzero $`a\in\mathcal O_E`$. All finite-place absolute values of $`a`$ are at most $`1`$, so the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) gives $`\prod_w |\Phi_w(a)|^2\ge 1`$, since all infinite places of $`E`$ are complex. Thus $`|\Phi_w(a)|\ge 1`$ for some $`w`$, and the embedded tuples have pairwise sup-norm distance at least $`1`$.

The open polydiscs of radius $`1/2`$ about these tuples are therefore disjoint. They lie in the polydisc of radius $`C^3+1/2`$ about zero because each center has sup norm at most $`C^3`$. Volume in $`\mathbb C^{fM}`$ scales with the $`2fM`$-th power of the radius, so every finite collection of classes has size at most $`((C^3+1/2)/(1/2))^{2fM}=(1+2C^3)^{4fm^2}`$. An infinite set would have finite subsets exceeding this bound. Hence the double-coset set is finite and satisfies the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Core/ClassCountBound.lean#L14-L37)

```lean
/-- If N is a nonzero natural number in the different of E and f is the number of infinite
places, then the standard definite hermitian space of rank n has at most (1 + 2(6N(fn)²)³)^{4fn²}
classes Γ\G_f/K, K = `Kf` the stabiliser of the standard lattice. -/
lemma Space.card_classes_le {E} [Field E] [CMType E] {N}
    [NeZero N] (h : ↑N ∈ differentIdeal ℤ (𝓞 E)) {n} [Fintype n] : .card (StdClasses
    (Kf E n)) ≤ (1 + 2 * shortBasisConst E n N ^ 3) ^ (4 * numInfPlaces E * card n ^ 2) := by
  choose Y l hY using fun g : StdClasses (Kf E n) ↦ exists_short_basis_stdSpace h g.out
  let A g := g.out⁻¹.1 * (Y g).map (algebraMap ..); let G g := star (Y g) * 1 * Y g
  choose r o hr using exists_rat_near_of_mem_differentIdeal NeZero.out h 0
  let X g := (A g).inv.map r
  replace o g g' := mul_sub (A _).1 _ ((X g).map (↑)) ▸ (l g').mul (by tauto)
  refine Set.ncard_univ _ ▸ .trans_eq (ENat.toNat_le_of_le_natCast
    (mod_cast Filling.encard_integral_le (fun g (k, i, j) ↦
    (G g * cond k (X g) 1) i j) (shortBasisConst E n N ^ 3).cast_nonneg (fun g _ (k, i, j)
    ↦ ⟨?_, fun _ ↦ ?_⟩) fun g' _ g _ e ↦ Quotient.out_equiv_out.1 (rel_iff.2 ?_))) (by simp; ring)
  simp [G, mul_assoc]
  have b {B} := (U.gram_invariant g.out⁻¹ _ B ▸ ((l _).isInt_conjTranspose.mul .one).mul · i j)
  obtain ⟨⟨⟩⟩ := k, b (l _), b (by simpa [A, mul_assoc, ↓val_inv] using IsIntMatrix.one.sub (o g
    g)) <;> simp_all [mul_apply, ← algebraMap_mem_Ô]
  obtain ⟨⟨⟩⟩ := k, Inhabited.mk i <;> simp_all [mul_apply, X, G] <;>
  · repeat grw [norm_sum_le] <;> simp
    grw [hY, hY]; try grw [hr]
    simp; ring_nf; gcongr <;> norm_num [NeZero.one_le]
  simp [funext_iff, ext_iff] at e
  exact ⟨_, ⟨⟨_, gram_mul_of_gram_eq rfl (gram_inv_of_gram_eq e.1)⟩, rfl⟩, _, by
    simpa [mem_Kf, A, ↓val_inv, mul_assoc, (G _).mul_right_inj.1 (e.1 ▸ e.2)]
      using! IsIntMatrix.one.add ((o g g').sub (o g' g')), eq_mul_of_inv_mul_eq rfl⟩
```
