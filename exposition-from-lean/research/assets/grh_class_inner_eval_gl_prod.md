---
type: lemma
title: "Frobenius reciprocity for Hall products and parabolic block averages"
status: draft
source:
  kind: note
depends_on: [lib_parabolic_induction_class_functions_gl, grh_rank_inner_mul_eq_rank_inner_skew]
uses_definitions: [grh_class_inner, grh_hall_skew, grh_hall]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "classInner_evalGL_prod"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "182-204"
  statement_hash: "d8525e3e7820"
  proof_hash: "29d47c9c09dd"
---

## Statement

Let $`k`$ be a finite field, let $`N`$ be a finite set, and let $`I`$ be a linearly ordered set. Fix a map $`b:N\to I`$ and a family $`(F_a)_{a\in I}`$ in $`\mathrm{Hall}(k)`$, the [algebra](../definitions/grh_hall.md) of complex-valued functions on similarity classes of finite-dimensional $`k`$-linear endomorphisms, with multiplication given by the Hall product. Let $`S\subseteq I`$ be finite and assume $`b(i)\in S`$ for every $`i\in N`$. Put $`N_a=\{i\in N:b(i)=a\}`$ and $`d_a=|N_a|`$. Let $`P_b\subseteq\mathrm{GL}_N(k)`$ be the block upper triangular subgroup for the levels $`b`$, so that the $`(i,j)`$ entry of $`g\in P_b`$ vanishes when $`b(i)>b(j)`$. For $`g\in P_b`$, let $`g_{aa}\in\mathrm{GL}_{N_a}(k)`$ be its diagonal block at level $`a`$. Write $`[T]`$ for the similarity class of an endomorphism $`T`$, and let $`[F_a]_{d_a}`$ be the dimension-$`d_a`$ part of $`F_a`$, which agrees with $`F_a`$ on classes of dimension $`d_a`$ and vanishes on all other classes.

For every function $`Y:\mathrm{GL}_N(k)\to\mathbb C`$ satisfying $`Y(xgx^{-1})=Y(g)`$ for all $`g,x\in\mathrm{GL}_N(k)`$, one has

```math
\frac{1}{|\mathrm{GL}_N(k)|}\sum_{g\in\mathrm{GL}_N(k)}
\overline{\left(\mathop{\prod}\limits_{a\in S}^{\mathrm{Hall}} [F_a]_{d_a}\right)([g])}\,Y(g)
=
\frac{1}{|P_b|}\sum_{g\in P_b}
\overline{\prod_{a\in S}F_a([g_{aa}])}\,Y(g).
```

A level with $`N_a=\varnothing`$ contributes the value of $`F_a`$ at the unique zero-dimensional class. The general linear group on the zero-dimensional space is trivial, and empty products use the identity of their respective rings.

## Proof

By [Parabolic induction product of class functions on finite general linear groups](../library/macdonald_symmetric_functions/assets/lib_parabolic_induction_class_functions_gl.md), the Hall product of dimension parts, restricted to invertible classes, is parabolic induction. The identity then follows from Frobenius reciprocity after a permutation of the index set.

**Hall product and induction.** For an endomorphism $`g`$ of a finite-dimensional space $`V`$, the Hall product is $`(F*H)([g])=\sum_WF([g|_W])\,H([g|_{V/W}])`$, the sum over the $`g`$-stable subspaces $`W`$ of $`V`$. If $`g`$ is invertible, so are $`g|_W`$ and $`g|_{V/W}`$. Hence $`[F]_m*[H]_{m'}`$ vanishes off dimension $`m+m'`$, and on $`\mathrm{GL}_{m+m'}(k)`$ it is the product $`u\circ u'`$ of the cited result, where $`u`$ and $`u'`$ are the restrictions of $`F`$ and $`H`$ to $`\mathrm{GL}_m(k)`$ and $`\mathrm{GL}_{m'}(k)`$. For $`m=0`$ only $`W=0`$ contributes, and $`[F]_0`$ acts as multiplication by the scalar value of $`F`$ at the zero-dimensional class. Write $`S=\{a_1<\dots< a_r\}`$ and let $`u_a`$ be the restriction of $`F_a`$ to $`\mathrm{GL}_{d_a}(k)`$. By induction on $`r`$, the Hall product of the $`[F_a]_{d_a}`$ agrees on $`\mathrm{GL}_N(k)`$ with $`u_{a_1}\circ\dots\circ u_{a_r}`$; the order is irrelevant since the cited algebra is commutative. By the cited result this is $`\mathrm{Ind}_P^{\mathrm{GL}_N(k)}\varphi`$, where $`P`$ is the group of block upper triangular matrices with diagonal block sizes $`d_{a_1},\dots,d_{a_r}`$, and $`\varphi(p)=\prod_iu_{a_i}(p_{ii})`$. Blocks of size $`0`$ are omitted and contribute the scalar $`F_a`$ of the zero-dimensional class on both sides of the claim.

**Reindexing.** Choose a bijection of $`N`$ with $`\{1,\dots,|N|\}`$ that lists the elements of $`N_{a_1}`$ first, then those of $`N_{a_2}`$, and so on, and let $`w`$ be the corresponding permutation matrix. Then $`wP_bw^{-1}=P`$. The diagonal block of $`wpw^{-1}`$ in position $`i`$ is $`p_{a_ia_i}`$ written in the transported basis, so $`\varphi(wpw^{-1})=\prod_{a\in S}F_a([p_{aa}])`$ for $`p\in P_b`$.

**Reciprocity.** Frobenius reciprocity, stated in the cited result for two factors, holds for induction from any subgroup. With the cited inner product $`\langle\alpha,\beta\rangle_H=\frac1{|H|}\sum_{h\in H}\alpha(h)\overline{\beta(h)}`$ it gives $`\langle\mathrm{Ind}_P\varphi,Y\rangle_{\mathrm{GL}_N(k)}=\langle\varphi,\mathrm{Res}_PY\rangle_P`$. Taking complex conjugates,
```math
\frac1{|\mathrm{GL}_N(k)|}\sum_{g\in\mathrm{GL}_N(k)}\overline{(\mathrm{Ind}_P\varphi)(g)}\,Y(g)=\frac1{|P|}\sum_{p\in P}\overline{\varphi(p)}\,Y(p).
```
The left side is the left side of the claim. On the right, substitute $`p=wp'w^{-1}`$ with $`p'\in P_b`$, use $`|P|=|P_b|`$ and $`Y(wp'w^{-1})=Y(p')`$, and obtain the right side of the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L182-L204)

```lean
/-- Frobenius reciprocity: if each F_a is concentrated in the dimension of block a and Y is a
class function on GL_n(k), the inner product of ∏F_a with Y is the mean over block upper
triangular g of conj(∏F_a(g_a))·Y(g), g_a the diagonal blocks. -/
lemma classInner_evalGL_prod [Finite k] {s} (hs : ∀ i, b i ∈ s) Y : IsClassFunction Y →
  classInner (∏ a ∈ s, (F a).rankPart (Fintype.card {i // b i = a})).evalGL Y =
  classInner (∏ a ∈ s, (F a).evalGL ∘ blockHom b a) (Y ·.1) := (by
  rintro ⟨X, rfl⟩
  induction' s using induction_on_max with m s hm ih generalizing n X
  simp_all [← isEmpty_iff, classInner, Hall.evalGL, simClassOf_eq_of_dim_zero]
  let e := sumCompl (b · = m)
  have h (g : parabolic (R := k) b) := (Matrix.ext fun _ _ ↦ g.2 (by simp [e]; grind) :
    toBlocks₁₂ (g.1.1.submatrix e e) = 0) ▸ fromBlocks_toBlocks _
  have u g := isUnit_fromBlocks_zero₁₂'.1 ((h g).substr (by simp))
  rw [classInner_evalGL, prod_insert, ← card_congr e, card_sum, rankInner_mul_eq_rankInner_skew,
    ← classInner_evalGL, s.prod_congr rfl fun a h ↦ by rw [← card_congr
    (subtypeSubtypeEquivSubtype (· ▸ (hm a h).ne))], ih] <;> try grind [rankPart]
  simp [skew, ← classInner_evalGL, classInner, blockAverage_simClassOf, ← finMean_const_mul,
    ← finMean_prod (Prod.rec _), Hall.evalGL]
  apply finMean_equiv ⟨fun g ↦ (⟨(u g).2.unit, g.2.submatrix⟩, (u g).1.unit,
    (submatrix g.1 e e).toBlocks₂₁.toLin'), fun t ↦ ⟨(by simp : IsUnit (reindex e e (fromBlocks
    t.2.1 0 t.2.2.toMatrix' t.1.1))).unit, blockTriangular_reindex_iff.2 (by
    simp [e, BlockTriangular]; grind [t.1.2 _])⟩, by aesop_cat, by aesop_cat⟩
  simp_intro _ [mul_left_comm, ← mul_assoc, mt (hm m)]; symm; congr!
  exact (simClassOf_submatrix (subtypeSubtypeEquivSubtype (by grind)) _).symm
  rw [← simClassOf_submatrix e, ← h, simClassOf_eq_iff]
  use .sumArrowLequivProdArrow .., by simp [fromBlocks_mulVec]; tauto) ∘ exists_eq_evalGL
```
