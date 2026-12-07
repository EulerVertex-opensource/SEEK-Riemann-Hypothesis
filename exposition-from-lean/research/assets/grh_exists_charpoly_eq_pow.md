---
type: lemma
title: "Characteristic polynomials on the support of cuspidal Hall functions"
status: draft
source:
  kind: note
depends_on: [lib_cuspidal_class_functions_primary_support]
uses_definitions: [grh_hall_is_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.IsCuspidal.exists_charpoly_eq_pow"
  module: "Lib.LocalGL.Green.CuspidalSupport"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalSupport.lean"
  lines: "26-45"
  statement_hash: "72c8bb3a1a8d"
  proof_hash: "15dc97766f27"
---

## Statement

Let $`k`$ be a finite field, let $`V`$ be a finite-dimensional $`k`$-vector space, and let $`g\in\mathrm{End}_k(V)`$. Write $`[g]`$ for the similarity class of $`g`$ and $`\chi_g`$ for its characteristic polynomial. Let $`F`$ be a complex-valued function on the similarity classes of endomorphisms of finite-dimensional $`k`$-vector spaces of all dimensions, including dimension zero. Assume $`F`$ is [cuspidal](../definitions/grh_hall_is_cuspidal.md). This means that for every pair of endomorphisms $`a\in\mathrm{End}_k(E)`$ and $`b\in\mathrm{End}_k(W)`$ of nonzero finite-dimensional spaces, the average of $`F([L_x])`$ over $`x\in\mathrm{Hom}_k(W,E)`$ is zero, where $`L_x=\begin{pmatrix}b&0\\x&a\end{pmatrix}`$ is the block triangular endomorphism $`L_x(w,e)=(bw,xw+ae)`$ of $`W\oplus E`$. If $`F([g])\ne 0`$, then there exist an irreducible polynomial $`P\in k[X]`$ and an exponent $`j\in\mathbb N`$ (possibly zero) such that

```math
\chi_g=P^j.
```

## Proof

By [Cuspidal class functions on matrices](../library/zelevinsky_representations_finite_classical/assets/lib_cuspidal_class_functions_primary_support.md) over $`\mathbb F_q`$ are supported on primary classes, applied in dimension $`n=\dim_kV`$ to the restriction of $`F`$, it suffices to check that this restriction satisfies the hypotheses used there. If $`n=0`$, then $`\chi_g=1=P^0`$ for any irreducible $`P`$, for instance $`P=X`$. Suppose $`n\ge1`$ and fix a basis of $`V`$, identifying $`\mathrm{End}_k(V)`$ with $`M_n(k)`$. The function $`F_n(h)=F([h])`$ on $`M_n(k)`$ is invariant under conjugation by $`\mathrm{GL}_n(k)`$, because conjugate matrices have the same similarity class.

It is cuspidal in the sense of the cited result. Let $`n=m+m'`$ with $`m,m'\ge1`$, let $`A\in M_m(k)`$ and $`B\in M_{m'}(k)`$, and take $`E=k^m`$, $`W=k^{m'}`$ with the endomorphisms $`a=A`$ and $`b=B`$. For $`Y\in M_{m\times m'}(k)=\mathrm{Hom}_k(W,E)`$, the block matrix $`\begin{pmatrix}B&0\\Y&A\end{pmatrix}`$ is the matrix of the block triangular endomorphism $`L_Y(w,e)=(Bw,Yw+Ae)`$ of $`W\oplus E`$ in the concatenated standard basis, which identifies $`W\oplus E`$ with $`k^n`$. So the sum in the cited definition is $`|k|^{mm'}`$ times the average of $`F([L_Y])`$ over $`Y`$, which vanishes by cuspidality of $`F`$.

Since $`F_n(g)=F([g])\ne0`$, the cited result gives a monic irreducible $`P\in k[X]`$ and $`j\ge1`$ with $`\chi_g=\det(X-g)=P^j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalSupport.lean#L26-L45)

```lean
/-- Over a finite field k, if F is cuspidal (`Hall.IsCuspidal`) and does not vanish at the class
of an endomorphism g, then the characteristic polynomial of g is a power of an irreducible
polynomial. -/
lemma Hall.IsCuspidal.exists_charpoly_eq_pow {F} (h : IsCuspidal F) (hF : F (simClassOf g) ≠ 0) :
  ∃ P j, Irreducible P ∧ charpoly g =
  P ^ j := by_cases (⟨X, 0, irreducible_X, g.charpoly_monic.eq_one_of_isUnit ·⟩) fun u ↦ by
  have ⟨P, m, i, d⟩ := (g.toMatrixAlgEquiv _).charpoly.exists_monic_irreducible_factor u
  have ⟨N, I, n⟩ := ((aeval g P).eventually_isCompl_ker_pow_range_pow.and Nat.eventually_pos).exists
  have c Y h := DFunLike.congr_fun (Algebra.commute_of_mem_adjoin_singleton_of_commute
    ((P ^ N).aeval_mem_adjoin_singleton k g) ((Y * g).ext h))
  simp_all [aeval_algHom_apply, i.dvd_iff_not_isCoprime,
    ← isUnit_aeval_iff_isCoprime.trans isCoprime_comm]
  let C : StableSubspace g := ⟨ker (aeval g P ^ N), by simp_all [← c]⟩
  have E : ∀ x, simClassOf (blockTriangularEnd C.endOnSub C.endOnQuot x) = simClassOf g :=
    (surjective_of_injective (.of_ker (C.endOnSub.compRight k - C.endOnQuot.lcomp ..) fun y e ↦
    y.ext ((reindex_equiv (quotientEquivOfIsCompl _ _ I).symm).1.2 fun ⟨_, v, rfl⟩ ↦ Subtype.ext
    ((c (C.1.subtype ∘ₗ y ∘ₗ mkQ _) (congr($(sub_eq_zero.1 e) ⟦·⟧ |>.1).symm) v).trans
    (y _).2)))).forall.2 fun y ↦ simClassOf_eq_of_equiv (.skewProd (quotKerEquivRange _) 1 y ≪≫ₗ
    prodEquivOfIsCompl _ _ I.symm)
    (by simp [Submodule.Quotient.forall, endOnSub, endOnQuot, C]; grind)
  exact ⟨P, i, _, charpoly_eq_pow_of_isNilpotent i m
    ⟨N, by simpa [*, C, blockAverage_simClassOf, n.ne', ← isUnit_iff_ker_eq_bot,
    finrank_zero_iff, ↓finrank_eq_zero] using h (simClassOf C.endOnSub) (simClassOf C.endOnQuot)⟩⟩
```
