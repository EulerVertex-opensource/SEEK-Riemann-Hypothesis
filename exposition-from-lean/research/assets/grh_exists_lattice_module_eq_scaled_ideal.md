---
type: lemma
title: "Every invertible fractional ideal has a scaling that is the lattice of a CM datum"
status: draft
source:
  kind: note
depends_on: [lib_weierstrass_discriminant_nonzero, lib_weierstrass_wp_prime_zeros, grh_exists_is_isogeny_of_mul_mem_lattice, lib_weierstrass_differential_equation]
uses_definitions: [grh_scaled_ideal, grh_cm_lattice, grh_is_isogeny]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QuadField.exists_latticeModule_eq_scaledIdeal"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "198-222"
  statement_hash: "92955d41abc2"
  proof_hash: "01907e39afb0"
---

## Statement

Let $`d\in\mathbb N`$ be prime with $`d\equiv 7\pmod 8`$, and put $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$ and let $`\omega_d=(1+i\sqrt d)/2`$ be the complex quadratic generator. For every unit $`\mathfrak c`$ of the fractional-ideal monoid of $`\mathcal O_K`$ in $`K`$, there exist a [CM lattice](../definitions/grh_cm_lattice.md) $`C`$ for $`d`$ and a scalar $`u\in\mathbb C^\times`$ such that, as $`\mathcal O_K`$-submodules of $`\mathbb C`$, with $`\Lambda_C`$ regarded as an $`\mathcal O_K`$-module and $`u\,\mathfrak c`$ the [scaled ideal](../definitions/grh_scaled_ideal.md),

```math
\Lambda_C=u\,\mathfrak c=\{ux:x\in\mathfrak c\}.
```

Here $`C`$ consists of an ordered pair of real-linearly independent complex periods and two numbers $`t,a_1\in\mathbb C`$. Its period lattice $`\Lambda_C`$ is stable under multiplication by the image of $`\mathcal O_K`$ in $`\mathbb C`$. Writing $`\wp_{\Lambda_C}`$ and $`g_2(\Lambda_C)`$ for the associated Weierstrass function and invariant, the remaining conditions are

```math
2t\in\Lambda_C,\qquad t\notin\Lambda_C,\qquad \omega_d t\notin\Lambda_C,\qquad \overline{\omega_d} t\notin\Lambda_C,
```

```math
g_2(\Lambda_C)=12\wp_{\Lambda_C}(t)^2-4,\qquad a_1^2=12\wp_{\Lambda_C}(t).
```

## Proof

Since $`d\equiv3\pmod4`$, the [algebraic integer](../definitions/grh_quad_field_c0.md) $`c_0`$ is defined and has image $`\omega_d`$ in $`\mathbb C`$. A nonzero fractional ideal has the same $`\mathbb Z`$-rank as $`\mathcal O_K`$, which equals $`[K:\mathbb Q]`$, and $`[K:\mathbb Q]=2`$; so $`\mathfrak c`$ has rank two over $`\mathbb Z`$. Choose a $`\mathbb Z`$-basis $`b_0,b_1`$ of $`\mathfrak c`$. These basis elements, viewed in $`\mathbb C`$, are real-linearly independent. Indeed, $`b_1\ne0`$ and $`\omega_d b_1\in\mathfrak c`$, so $`\omega_d b_1=n_0b_0+n_1b_1`$ for some $`n_0,n_1\in\mathbb Z`$. If $`b_0/b_1`$ were real, the resulting identity $`\omega_d=n_0b_0/b_1+n_1`$ would make $`\omega_d`$ real, contrary to $`\mathrm{Im}\omega_d=\sqrt d/2>0`$.

For each $`v\in\mathbb C^\times`$, let $`L_v`$ be the period pair $`(vb_0,vb_1)`$, and write $`\Lambda_v`$ for its lattice. The integer span of $`vb_0,vb_1`$ is exactly $`v\,\mathfrak c`$, which is the membership characterization of a scaled fractional ideal for $`(v,\mathfrak c)`$. In particular, every $`\Lambda_v`$ is stable under multiplication by $`\mathcal O_K`$. Put $`\Lambda=\Lambda_1`$.

If multiplication by $`s\in\mathbb C`$ carries $`\Lambda`$ into itself, then the integral area ratio for multiplication between period lattices gives $`N\in\mathbb N`$ such that multiplication by $`s`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`L_1\to L_1`$ of degree $`N`$, that is, $`|s|^2\mathrm{area}(L_1)=N\mathrm{area}(L_1)`$. The area is positive, so $`|s|^2=N`$. Multiplication by $`s+1`$ also carries $`\Lambda`$ into itself, since $`(s+1)x=sx+x`$ for $`x\in\Lambda`$. Thus $`|s+1|^2`$ is likewise an integer. For either $`a=\omega_d`$ or $`a=\overline{\omega_d}`$, taking $`s=a/2`$ would then yield the impossible integer difference

```math
|s+1|^2-|s|^2=1+2\mathrm{Re}(s)=\frac32.
```

Consequently, each of the additive subgroups $`H_a=\{x\in\Lambda:(a/2)x\in\Lambda\}`$, for $`a=\omega_d,\overline{\omega_d}`$, is proper. Their union cannot cover $`\Lambda`$. If one contains the other, their union is the larger proper subgroup. Otherwise, choose one element from each subgroup outside the other. Their sum lies in neither subgroup, since membership in either would put the other summand in that subgroup by subtraction. Choose $`\ell\in\Lambda`$ outside both subgroups and put $`t_0=\ell/2`$. Then $`2t_0\in\Lambda`$ and both $`\omega_d t_0`$ and $`\overline{\omega_d} t_0`$ lie outside $`\Lambda`$. Also $`t_0\notin\Lambda`$, since $`\omega_d`$ preserves $`\Lambda`$.

Set $`p=\wp_\Lambda(t_0)`$ and $`g_j=g_j(\Lambda)`$ for $`j=2,3`$. Since $`t_0\notin\Lambda`$ and $`2t_0\in\Lambda`$, the description of the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ gives $`\wp_\Lambda'(t_0)=0`$. Since $`t_0\notin\Lambda`$, the [Weierstrass differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) gives $`\wp_\Lambda'(t_0)^2=4p^3-g_2p-g_3`$, and hence $`4p^3-g_2p-g_3=0`$. Put $`B=3p^2-g_2/4`$. If $`B=0`$, then $`g_2=12p^2`$ and the differential equation gives $`g_3=-8p^3`$. This would give $`g_2^3-27g_3^2=0`$, contradicting the [nonvanishing of the Weierstrass discriminant](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_discriminant_nonzero.md). Since $`\mathbb C`$ is algebraically closed, choose $`u`$ with $`u^4=B`$. Since $`B\ne0`$, we have $`u\in\mathbb C^\times`$.

Put $`t=ut_0`$. Under the bijection $`\lambda\mapsto u\lambda`$ from $`\Lambda`$ to $`\Lambda_u`$, every inverse fourth-power term in the series for $`g_2`$ acquires the factor $`u^{-4}`$. In the defining series for $`\wp`$ at $`t`$, the leading term $`t^{-2}`$ and each difference $`(t-u\lambda)^{-2}-(u\lambda)^{-2}`$ for $`\lambda\in\Lambda\setminus\{0\}`$ acquire the factor $`u^{-2}`$ relative to the corresponding terms at $`t_0`$. Reindexing the sums and taking out these common factors gives

```math
g_2(\Lambda_u)=u^{-4}g_2,\qquad \wp_{\Lambda_u}(t)=u^{-2}p.
```

It follows that

```math
12\wp_{\Lambda_u}(t)^2-g_2(\Lambda_u)=u^{-4}(12p^2-g_2)=4u^{-4}B=4.
```

Choose a complex square root $`a_1`$ of $`12\wp_{\Lambda_u}(t)`$, using zero if this value is zero. Multiplication by $`u`$ carries $`2t_0`$ into $`\Lambda_u`$ and, being bijective and commuting with multiplication by $`\omega_d`$ and $`\overline{\omega_d}`$, preserves all three nonmembership conditions. Thus $`L_u,t,a_1`$ satisfy every requirement of a CM lattice. The lattice submodule of the resulting datum $`C`$ has the same elements as the scaled ideal $`u\,\mathfrak c`$, so the submodules are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L198-L222)

```lean
/-- For d a prime ≡ 7 mod 8, every nonzero fractional ideal 𝔠 of K has a multiple u𝔠, u ∈ ℂ^×,
that is the lattice of a CM datum. -/
lemma QuadField.exists_latticeModule_eq_scaledIdeal 𝔠 : ∃ C u, CMLattice.latticeModule C =
  scaledIdeal d (u, 𝔠) := by
  have b := finBasisOfFinrankEq ℤ 𝔠 (by rw [fractionalIdeal_rank, RingOfIntegers.rank, finrank_K])
  let L (c : ℂˣ) := PeriodPair.mk (c * b 0) (c * b 1) (by
    simp [linearIndependent_fin2, b.ne_zero, field]; intro a h
    simpa [← h, add_div, quadGen, ← mul_div, b.ne_zero, ne, -sum_repr] using
      (congr(Complex.im ($(b.sum_repr (c₀ d • b 1)) / b 1)) : _ = (quadGen _ * _ / _).im).symm)
  have m c z : z ∈ (L c).lattice ↔ z ∈ scaledIdeal d (c, 𝔠) := by
    erw [mem_scaledIdeal, ← bex_def, Subtype.exists', (reindex_equiv b.equivFun.symm).2.1]
    simp [mem_lattice, field, Fin.exists_fin_succ_pi]
  obtain ⟨k, l, h⟩ := fun c a x ↦ (m c _).2 ∘ smul_mem _ a ∘ (m c x).1, by
    have key {a} (e : a.re = (quadGen d).re) : ¬_ ≤ comap (.mulLeft ℤ (a / 2)) (L 1).lattice :=
      fun h ↦ not_and.1 (by simp +contextual [mul_conj, e, quadGen, normSq_add,
      -map_add, ne_of_gt, field]; exact mod_cast by omega) (exists_isIsogeny_of_mul_mem_lattice h)
      (exists_isIsogeny_of_mul_mem_lattice fun _ x ↦ (add_one_mul ..).substr (add_mem (h x) x))
    simpa [not_subset, mul_comm_div] using
      mt AddSubgroupClass.subset_union.1 (·.rec (key rfl) (key (conj_re _)))
  obtain ⟨_, ⟨c⟩⟩ := mt (k 1 (c₀ d) _) h.2.1,
    IsSepClosed.exists_pow_nat_eq (3 * ℘[L 1] (l / 2) ^ 2 - (L 1).g₂ / 4) 4
  lift c to ℂˣ using .mk0 _ (by grind [weierstrass_disc_ne_zero, derivWeierstrassP_eq_zero_iff,
    → derivWeierstrassP_sq])
  refine ⟨⟨L c, c * (l / 2), _, ?_, (·.choose_spec ▸ k c _), ?_, ?_, ?_, cpow_ofNat_inv_pow ..⟩, _,
    Submodule.ext (m c)⟩ <;> simp [↓m, mem_scaledIdeal, weierstrassP, g₂, L, G,
    latticeEquiv_symm_apply, ← (latticeEquivProd _).symm.tsum_eq, ← mul_add,
    mul_left_comm _ c.1, ← mul_sub, mul_pow, ← sub_mul, tsum_mul_right] at * <;> grind [c.ne_zero]
```
