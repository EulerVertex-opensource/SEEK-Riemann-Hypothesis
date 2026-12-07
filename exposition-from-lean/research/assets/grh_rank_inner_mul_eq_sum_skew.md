---
type: lemma
title: "Frobenius reciprocity for the Hall induction product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hall, grh_hall_skew, grh_fin_mean, grh_class_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.rankInner_mul_eq_sum_skew"
  module: "Lib.LocalGL.Green.InductionMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/InductionMean.lean"
  lines: "31-58"
  statement_hash: "4817e13cd9c1"
  proof_hash: "4feabab47e79"
---

## Statement

Let $`k`$ be a finite field, let $`n\in\mathbb N`$, and let $`X,A,B\in\mathrm{Hall}(k)`$, the [space](../definitions/grh_hall.md) of all complex-valued functions on similarity classes of square matrices over $`k`$ of every size, including size zero. Write $`[t]`$ for the similarity class of an endomorphism $`t`$, and write $`\mathbb E_{s\in S}`$ for the uniform [average](../definitions/grh_fin_mean.md) over a finite nonempty set $`S`$. Then

```math
\langle A*B,X\rangle_n
=\sum_{\substack{i,j\in\mathbb N\\i+j=n}}
\bigl\langle A,B^{\perp}_jX\bigr\rangle_i.
```

For $`F,H\in\mathrm{Hall}(k)`$, the rank-$`r`$ pairing is

```math
\langle F,H\rangle_r
=\mathbb E_{g\in\mathrm{GL}_r(k)}
\overline{F([g])}\,H([g]).
```

The induction product at an endomorphism $`t`$ of a finite-dimensional space $`E`$ is

```math
(A*B)([t])=\sum_{\substack{U\le E\\t(U)\subseteq U}}
A([t|_U])\,B([\bar t_{E/U}]),
```

where $`t|_U`$ is the restriction of $`t`$ to $`U`$ and $`\bar t_{E/U}`$ is the induced endomorphism of the quotient. For an endomorphism $`a`$ of a finite-dimensional space $`D`$, the rank-$`j`$ [skew](../definitions/grh_hall_skew.md) of $`X`$ by $`B`$ is

```math
(B^{\perp}_jX)([a])
=\mathbb E_{b\in\mathrm{GL}_j(k)}
\overline{B([b])}\,\mathbb E_{x\in\mathrm{Hom}_k(k^j,D)}
X([T_{a,b,x}]),
\qquad T_{a,b,x}(z,u)=(bz,xz+au)
```

on $`k^j\times D`$. Here $`\mathrm{GL}_0(k)`$ is the one-element group of automorphisms of the zero space.

## Proof

Put $`V=k^n`$ and $`G=\mathrm{GL}(V)`$. For $`U\le V`$, let $`G_U=\{g\in G\mid g(U)=U\}`$. If $`g\in G`$ and $`g(U)\subseteq U`$, then $`\dim g(U)=\dim U`$, so $`g(U)=U`$. Thus expanding the pairing and the product using the Hall product as a sum over invariant subspaces, distributing complex conjugation, and interchanging the finite sums gives

```math
\langle A*B,X\rangle_n
=\frac{1}{|G|}\sum_{U\le V}\sum_{g\in G_U}
\overline{A([g|_U])}\,\overline{B([\bar g_{V/U}])}\,X([g]).
```

Fix $`U`$ of dimension $`i`$, put $`j=n-i`$, and choose a complement $`Z`$ of $`U`$. Under the isomorphism $`Z\times U\to V`$ given by $`(z,u)\mapsto z+u`$, each $`g\in G_U`$ has a unique expression

```math
(z,u)\longmapsto (bz,xz+au),
\qquad a\in\mathrm{GL}(U),\quad b\in\mathrm{GL}(Z),\quad x\in\mathrm{Hom}_k(Z,U).
```

Indeed, $`a`$ is the restriction to $`U`$. The identification $`Z\simeq V/U`$ carries the quotient automorphism to $`b`$, and the $`U`$-component of $`g`$ on $`Z`$ gives $`x`$. Conversely, for every such triple the displayed map preserves $`U`$ and is invertible. Given an output $`(z',u')`$, its input is recovered by $`z=b^{-1}z'`$ and $`u=a^{-1}(u'-xz)`$. This gives a bijection from the product of the three indexing sets onto $`G_U`$. Under it, the restriction, the quotient automorphism, and the full automorphism have classes $`[a]`$, $`[b]`$, and $`[T_{a,b,x}]`$, respectively. Each identification comes from an intertwining linear isomorphism, so it preserves the similarity class by equality of similarity classes under an intertwining isomorphism.

The bijection converts the uniform mean over $`G_U`$ into successive uniform means over $`a`$, $`b`$, and $`x`$, as in the invariance of the finite mean under a bijection and the iterated mean on a product. Pulling the factors independent of the inner summation variables outside their averages gives

```math
\begin{aligned}
&\mathbb E_{g\in G_U}
\overline{A([g|_U])}\,\overline{B([\bar g_{V/U}])}\,X([g])\\
&\qquad=\mathbb E_{a\in\mathrm{GL}(U)}
\overline{A([a])}\,
\mathbb E_{b\in\mathrm{GL}(Z)}
\overline{B([b])}\,
\mathbb E_{x\in\mathrm{Hom}_k(Z,U)} X([T_{a,b,x}])\\
&\qquad=\bigl\langle A,B^{\perp}_jX\bigr\rangle_i.
\end{aligned}
```

For the last equality, the computation of block averages from arbitrary representatives identifies the innermost average with the block average of $`X`$ at $`([a],[b])`$. Expanding the definition of the skew then identifies the $`b`$-average with $`(B^{\perp}_jX)([a])`$, since $`\dim Z=j`$. The $`a`$-average gives the rank-$`i`$ pairing since $`\dim U=i`$. These two identifications of rank pairings with averages on the corresponding spaces use the expression of the rank pairing as an average over the general linear group.

For every $`0\le i\le n`$, let $`N_i`$ be the number of $`i`$-dimensional subspaces of $`V`$. There is at least one such subspace, obtained by spanning the first $`i`$ vectors of a basis. The action of $`G`$ on these subspaces is transitive because a basis of any such subspace extends to a basis of $`V`$, and the automorphism carrying one extended basis to another carries the corresponding subspaces to one another. Orbit–stabilizer therefore gives $`|G|=N_i|G_U|`$ for each $`i`$-dimensional $`U`$. The contribution of $`U`$ to the first displayed sum is its stabilizer average multiplied by $`|G_U|/|G|=1/N_i`$. Since the average depends only on $`i`$ and $`j=n-i`$, summing over the $`N_i`$ subspaces of dimension $`i`$ gives one copy of the rank-$`i`$ pairing. Finally, $`i\mapsto(i,n-i)`$ indexes exactly the antidiagonal $`i+j=n`$ as $`i`$ ranges from $`0`$ to $`n`$. The argument includes the zero-dimensional cases because each automorphism group contains the identity and each space of linear maps contains the zero map.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/InductionMean.lean#L31-L58)

```lean
/-- Frobenius reciprocity for the induction product over a finite field k: the rank n pairing
⟨A∗B, X⟩ equals the sum over i + j = n of the rank i pairings of A with `Hall.skew` j B
X. -/
lemma Hall.rankInner_mul_eq_sum_skew (X A B : Hall k) :
    rankInner n (A * B) X = ∑ p ∈ antidiagonal n, rankInner p.1 A (skew p.2 B X) := by
  let d (U : Submodule k (Fin n → k)) := finrank k U
  have S g {U y} h (H : d y = _) := eq_of_le_of_finrank_eq (map_le_iff_le_comap.2 h)
    (((toLinearEquiv g).finrank_map_eq U).trans H.symm)
  rw [Nat.antidiagonal_eq_map, sum_map, rankInner, finMean, ← fun M ↦ (sum_comp (M · / (#_ : ℂ))
    d).trans (.symm (sum_congr (f := M) (Subset.antisymm (fun _ _ ↦ mem_image.2 ⟨_, mem_univ _,
    (finrank_range_of_inj (finrank_le_iff_exists_linearMap.1 (by aesop)).choose_spec).trans
    (finrank_fin_fun k)⟩) (by simp [subset_iff, (finrank_le _).trans, d])) (by simp [field])))]
  simp [mul_simClassOf, sum_mul, sum_sigma']
  rw [← Equiv.sum_comp (ι := Σ U, stabilizer _ U) (.mk (⟨_, _, map_le_iff_le_comap.1 ·.2.2.le⟩)
    fun ⟨g, U, h⟩ ↦ ⟨U, g, S _ h rfl⟩), Fintype.sum_sigma, sum_div]; congr with U
  have ⟨Z, h⟩ := U.exists_isCompl; let e := Z.prodEquivOfIsCompl U h.symm
  rw [← card_orbit_mul_card_stabilizer_eq_card_group _ U, Nat.cast_mul, div_mul_eq_div_div_swap,
    ← finMean_eq, finMean_equiv ⟨fun t ↦ (⟨congrLinearEquiv e (ofLinearEquiv (.skewProd
    t.2.1.toLinearEquiv t.1.toLinearEquiv t.2.2)), S (congrLinearEquiv e _) (Subtype.forall'.2
    (by simp [e])) rfl⟩ : stabilizer _ U), fun ⟨g, H⟩ ↦ (ofLinearEquiv (g.toLinearEquiv.ofSubmodules
    _ _ (id H)), congrLinearEquiv (U.quotientEquivOfIsCompl Z h) (ofLinearEquiv (Quotient.equiv U U
    g.toLinearEquiv (id H))), U.projectionOnto Z h ∘ₗ domRestrict g Z), by aesop_cat, fun _ ↦ by
    ext : 2; simp [e]; grind [projection_add_projection_eq_self]⟩ fun _ ↦ rfl]
  simp [↓Equiv.coe_fn_mk, d, finMean_prod, rankInner_eq_classInner_simClassOf,
    blockAverage_simClassOf, skew, classInner, mul_assoc, ← finMean_const_mul,
    by simpa using e.finrank_eq.symm]
  congr! <;> [skip; apply simClassOf_endOnQuot (s :=
    projectionOnto_surjective h.symm); apply simClassOf_eq_of_equiv
    e.symm _; use fun ⟨g, h⟩ ↦ h ▸ (toLinearEquiv g).finrank_map_eq U, fun H ↦
    (exists_linearEquiv_restrict_eq (.ofFinrankEq _ _ H.symm)).rec fun g e ↦ ⟨_, S (ofLinearEquiv g)
    (by simp [← e ⟨·, ·⟩]) H⟩] <;> simp [e, StableSubspace.endOnSub, restrict_apply, add_comm]
```
