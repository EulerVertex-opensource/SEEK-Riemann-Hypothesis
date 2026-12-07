---
type: lemma
title: "The CM discriminant has p-adic norm one"
status: draft
source:
  kind: note
depends_on: [grh_exists_lattice_module_eq_scaled_ideal_mul, grh_mul_mem_or_mul_sub_t_mem, grh_theta_sq, grh_phi_theta_cube_spec, lib_weierstrass_wp_prime_zeros, lib_weierstrass_second_order_equation, lib_weierstrass_discriminant_nonzero]
uses_definitions: [grh_scaled_ideal, grh_translated_wp, grh_prime_seven_mod_eight, grh_quad_field_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.norm_disc_eq_one"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "106-137"
  statement_hash: "9d360d282747"
  proof_hash: "4129188500d7"
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a CM lattice of parameter $`d`$, and let $`p\in\mathbb N`$. Assume that $`p`$ is prime and that $`d`$ is prime with $`d\equiv7\pmod 8`$. For every unital ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_p`$, the standard $`p`$-adic norm satisfies

```math
\bigl\|\iota(a_1(C))^4-64\bigr\|_p=1.
```

## Proof

Put $`K=\mathbb Q(i\sqrt d)`$, let $`\omega_d=(1+i\sqrt d)/2`$ be the quadratic generator, and let $`J=\mathcal O_K+(-\omega_d/2)\mathcal O_K`$, a fractional ideal of $`K`$. For a CM datum $`X`$, write $`\Lambda_X`$ for its period lattice, $`t_X`$ for its marked point, and $`a_1(X)`$ for its parameter. For a lattice $`\Lambda`$, let

```math
S_\Lambda(z)=\sum_{\lambda\in\Lambda}(\lambda-z)^{-4},
\qquad G_4(\Lambda)=S_\Lambda(0).
```

Here the term with $`\lambda=z`$ is zero when it occurs. The convergence of the lattice sum of inverse fourth powers justifies the lattice sum and its reindexing. In the normalization of the invariant $`g_2`$ used here, one has $`g_2=60G_4`$. Away from the lattice, twice differentiating the inverse-square terms of the Weierstrass series gives $`\wp''(z)=6S_\Lambda(z)`$. Termwise differentiation is valid locally off the lattice since the first and second derivative terms are bounded on compact subsets by constant multiples of $`|\lambda|^{-3}`$ and $`|\lambda|^{-4}`$ for large $`|\lambda|`$, and a rank-two lattice has $`O(R^2)`$ points of modulus at most $`R`$. Together with the [second derivative of the Weierstrass](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md) $`\wp`$-function, this gives

```math
S_\Lambda(z)=\wp(z)^2-g_2/12\qquad(z\notin\Lambda).
```

Set

```math
v_X=\frac{240G_4(\Lambda_X)}{S_{\Lambda_X}(t_X-\omega_d t_X)}-16,
\qquad A_X=\|\iota(v_X)\|_p,
\qquad b_X=a_1(X)^4-64,
\qquad q=\|\iota(4096)\|_p.
```

The quotient uses the field convention that division by zero gives zero. We will obtain nonzero denominators in the calculations below.

Suppose first that two CM data $`X,Y`$ satisfy $`\Lambda_Y=uJ\Lambda_X`$ for some $`u\in\mathbb C^\times`$. Write $`\Lambda=\Lambda_X`$, $`t=t_X`$, and $`T=\omega_d t`$. Since $`\omega_d`$ preserves $`\Lambda`$ and $`2t\in\Lambda`$, we have $`2T\in\Lambda`$. The CM exclusions give $`T,t-T\notin\Lambda`$, since $`t-T=\overline{\omega_d} t`$. The ideal relation gives

```math
u^{-1}\Lambda_Y=\Lambda+(-\omega_d/2)\Lambda=\Lambda\sqcup(-T+\Lambda).
```

Indeed, for $`m\in\Lambda`$, apply the [lattice membership alternative for the quadratic generator and its conjugate](grh_mul_mem_or_mul_sub_t_mem.md) to $`m/2`$ and $`\omega_d`$. It gives $`\omega_d m/2\in\Lambda`$ or $`\omega_d(m/2-t)\in\Lambda`$, so $`-\omega_d m/2`$ lies in one of the two indicated cosets. Conversely, $`-T`$ belongs to $`(-\omega_d/2)\Lambda`$ because $`2t\in\Lambda`$. The cosets are disjoint because $`T\notin\Lambda`$. Also $`u(t-T)\notin\Lambda_Y`$, since $`t-T\notin\Lambda`$ and $`(t-T)+T=t\notin\Lambda`$. On the other hand $`2ut\in\Lambda_Y`$. Apply the same membership alternative for $`Y`$ to $`ut`$ and $`\overline{\omega_d}`$. Its first alternative is excluded by $`u(t-T)\notin\Lambda_Y`$. Its second alternative gives

```math
u(t-T)\equiv t_Y-\omega_d t_Y\pmod{\Lambda_Y}.
```

For any $`y,z\in\mathbb C`$ with $`uy-z\in\Lambda_Y`$, replace $`z`$ by $`uy`$ in the sum over $`\Lambda_Y`$, rescale by $`u`$, and split into the two cosets above. This gives

```math
S_{\Lambda_Y}(z)=u^{-4}\bigl(S_\Lambda(y)+S_\Lambda(y+T)\bigr).
```

In particular, the pairs $`(y,z)=(0,0)`$ and $`(t-T,t_Y-\omega_d t_Y)`$ give

```math
G_4(\Lambda_Y)=u^{-4}\bigl(G_4(\Lambda)+S_\Lambda(T)\bigr),
\qquad
S_{\Lambda_Y}(t_Y-\omega_d t_Y)=u^{-4}\bigl(S_\Lambda(t-T)+S_\Lambda(t)\bigr).
```

Write $`\wp=\wp_\Lambda`$, $`e=\wp(t)`$, $`h=\wp(t-T)-e`$, and $`k=\wp(T)-e`$. We first show $`hk=1`$. The first of the [sigma-square and theta-cube identities](grh_phi_theta_cube_spec.md) and the formula for the [square of the normalized theta function](grh_theta_sq.md) give, wherever $`z,z+t\notin\Lambda`$,

```math
\sigma(z)^2=(\wp(z+t)-e)(\wp(z)-e)\sigma(z)^2.
```

Since the holomorphic sigma function has derivative $`1`$ at zero, its zeros are isolated. Cancel $`\sigma(z)^2`$ where it is nonzero and pass to $`z=-T`$. Both Weierstrass values are regular there because $`-T,t-T\notin\Lambda`$. Evenness of $`\wp`$ now gives $`hk=1`$.

The points $`t`$, $`T`$, and $`t-T`$ lie off $`\Lambda`$ and have doubles in $`\Lambda`$. Thus their Weierstrass derivatives vanish by the description of the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$. By the Weierstrass differential equation $`\wp'^2=4\wp^3-g_2\wp-g_3`$, their Weierstrass values are roots of $`P(W)=4W^3-g_2W-g_3`$. Using $`P(e)=0`$ and $`g_2=12e^2-4`$, we have

```math
P(e+Z)=4Z(Z^2+3eZ+1).
```

Since $`k\ne0`$ and $`P(e+k)=0`$, division of the quadratic equation by $`k`$ gives $`h+k=-3e`$. Therefore $`Z^2+3eZ+1=(Z-h)(Z-k)`$. If $`h=k`$, then $`P`$ has a repeated root $`w`$, and $`P(w)=P'(w)=0`$ give $`g_2=12w^2`$ and $`g_3=-8w^3`$. This contradicts the [nonvanishing of the Weierstrass discriminant](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_discriminant_nonzero.md). Hence $`h-k\ne0`$.

The formula for $`S_\Lambda`$ off the lattice, together with $`h+k=-3e`$ and $`hk=1`$, now gives

```math
3S_\Lambda(t)=1,\qquad 3S_\Lambda(T)=k(k-h),\qquad 3S_\Lambda(t-T)=h(h-k).
```

In particular, $`3(S_\Lambda(t-T)+S_\Lambda(t))=h^2`$. The denominators defining $`v_X`$ and $`v_Y`$ are thus nonzero. Also $`12g_2=16(h^2-hk+k^2)`$, and the requirement $`a_1(X)^2=12\wp(t)`$ on the CM datum gives $`b_X=144e^2-64=16(h-k)^2`$. Substituting in the formulas for the two sums yields

```math
v_X=\frac{16k^2}{h(h-k)},
\qquad
v_Y=\frac{256k(k-h)}{h^2}=-b_Xv_X.
```

For the second equality defining the ideal-step argument, observe that

```math
48+v_X+b_X
=16\left(h^2+hk+k^2+\frac{k^2}{h(h-k)}\right)
=\frac{16h^3}{h-k}.
```

Here $`k^2/h=k^3`$ because $`hk=1`$. Multiplication by $`-v_Y=256k(h-k)/h^2`$ gives $`(48+v_X+b_X)(-v_Y)=4096`$.

Put $`x=A_X`$, $`y=A_Y`$, $`r=\|\iota(b_X)\|_p`$, and $`M=\|\iota(48+v_X+b_X)\|_p`$. The two identities give $`y=rx`$ and $`q=My`$. The homomorphism is injective because it is unital with field domain, so $`x,y>0`$. In particular $`x=y`$ implies $`r=1`$. The nonarchimedean norm of each natural number is at most $`1`$, so both $`q`$ and $`\|\iota(48)\|_p`$ are at most $`1`$. We claim that

```math
\bigl(q\le y\ \text{and}\ x\notin(1,y)\bigr)
\quad\Longleftrightarrow\quad y\le x\le1.
```

If $`y\le x\le1`$, then $`r=y/x\le1`$ and the ultrametric inequality gives $`M\le1`$. Thus $`q\le y`$ and $`x\notin(1,y)`$. Conversely, $`q\le y`$ gives $`M\le1`$. If $`x>1`$, the ultrametric equality for a unique summand of largest norm forces $`r=x`$, since the term $`\iota(48)`$ has norm at most $`1`$. Then $`y=x^2`$ and $`1< x< y`$, a contradiction. Hence $`x\le1`$. If $`r>1`$, the term $`\iota(b_X)`$ would now be the unique summand of largest norm, again contradicting $`M\le1`$. Thus $`r\le1`$ and $`y\le x`$.

This equivalence and the implication from equality of endpoint norms persist under composition of ideal steps. To see this, the equivalence for a pair $`(x,y)`$ can be written in three cases. If $`y< q`$, it requires $`x< y`$ or $`x>1`$. If $`q\le y\le1`$, it requires $`y\le x\le1`$. If $`y>1`$, it requires $`1< x< y`$. Suppose it holds for $`(x,y)`$ and $`(y,z)`$. If $`z< q`$, then either $`y< z`$ and the first case gives $`x< z`$ or $`x>1`$, or $`y>1`$ and the third case gives $`x>1`$. If $`q\le z\le1`$, then $`z\le y\le1`$, hence $`z\le y\le x\le1`$. If $`z>1`$, then $`1< y< z`$, hence $`1< x< y< z`$. These are the required cases for $`(x,z)`$. Moreover, $`x=z`$ can occur only in the middle case and then forces $`x=y=z`$. Equality of endpoint norms therefore implies discriminant norm one at the starting datum, by applying the implication for the first part of the composition.

Consequently, for every positive integer $`m`$, the equivalence and the discriminant implication hold whenever $`\Lambda_Y=uJ^m\Lambda_X`$. The single-step calculation is the base case. For the induction step, the [realization of fractional ideal multiples of a CM lattice up to scaling](grh_exists_lattice_module_eq_scaled_ideal_mul.md) gives an intermediate CM datum $`E`$ and $`w\in\mathbb C^\times`$ with $`\Lambda_E=wJ\Lambda_X`$. Then an endpoint relation $`\Lambda_Y=uJ^{m+1}\Lambda_X`$ gives $`\Lambda_Y=(u/w)J^m\Lambda_E`$, so the composition argument applies.

Finally, take $`m`$ to be the cardinality of the ideal class group of $`\mathcal O_K`$. This is positive, and the class of $`J^m`$ is trivial by Lagrange's theorem. Since a fractional ideal with trivial class can be scaled to act as the identity, there is a nonzero complex scalar $`u`$ with $`\Lambda_C=uJ^m\Lambda_C`$. Applying the discriminant implication to this relation uses the equality $`A_C=A_C`$ and gives $`\|\iota(b_C)\|_p=1`$. Since $`\iota`$ preserves powers and integer constants, this is the displayed conclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L106-L137)

```lean
/-- For d a prime ≡ 7 mod 8, the discriminant a₁⁴ − 64 of a CM datum is a p-adic unit under
every ι : ℂ → ℂ_p; so the curve has good reduction everywhere.

Known result: Good reduction of CM curves; Weber's unit for discriminants 1 modulo 8. -/
lemma CMLattice.norm_disc_eq_one [PrimeSevenModEight d] (ι : ℂ →+* ℂ_[p]) : ‖ι
  C.a₁ ^ 4 - 64‖ = 1 := by
  let v C := (@periodPair d C).G 4 / C.sumInvPow (C.t - quadGen d * C.t) 4 * 240 - 16
  let a x := ‖ι (v x)‖
  refine (Finset.prod_induction_nonempty (fun _ : ClassGroup (𝓞 (QuadField d)) ↦ .mk0 (1 +
    .spanSingleton _ (c₀ d / -2)) (by simp [-map_div₀])) (fun 𝔠 ↦ ∀ C D,
    (∃ u, latticeModule D = scaledIdeal d (u, 𝔠) * latticeModule C) → (a C =
    a D → ‖ι C.a₁ ^ 4 - 64‖ = 1) ∧ (‖ι 4096‖ ≤ a D ∧ a C ∉ Set.Ioo 1 (a D) ↔ a C ∈ Set.Icc (a D) 1))
    (fun _ 𝔠 k _ C D ⟨v, e⟩ ↦ have ⟨E, w, _⟩ := C.exists_latticeModule_eq_scaledIdeal_mul 𝔠
    by grind [map_ofNat, norm_natCast_le_one ℂ_[p] 4096, k E D ⟨v / w, by simp [*, ← mul_assoc,
      ← map_mul]⟩]) Finset.univ_nonempty (fun _ _ C D ⟨u,
    hf⟩ ↦ ?_) C C (exists_eq_scaledIdeal_mul_of_mk_eq_one (by simp [-map_div₀]) _)).1 rfl
  let b := C.a₁ ^ 4 - 64
  suffices H : v D = b * -v C ∧ (48 + v C + b) * -v D = 4096
  simp [a, ← H.2, H, show v C ≠ 0 ∧ b ≠ 0 by grind]
  grind [map_ofNat, norm_add_le_max, norm_add_eq_max_of_norm_ne_norm, norm_natCast_le_one ℂ_[p] 48]
  rcases C.quadGen_mul_t_notMem, @conj_quadGen, C.two_t_mem, C.t_notMem,
    D.mul_mem_or_mul_sub_t_mem (.inr rfl) (u * C.t)
  set T := quadGen _ * _
  replace hf x : u.1 * x ∈ D.Λ ↔ x + T ∈ C.Λ ∨ x ∈ C.Λ := .trans (b := ∃ l ∈ C.Λ, ∃ m ∈ C.Λ,
    l + quadGen d / -2 * m = x) (by simpa [scaledIdeal, map_span, one_eq_span, Submodule.sup_mul,
    mul_assoc, mem_span_singleton_mul, -map_div₀] using! congr(u * x ∈ $hf)) ⟨fun ⟨l, hl, m, _⟩ ↦ by
    grind [→ sub_mem hl, C.mul_mem_or_mul_sub_t_mem (.inl rfl) (m / 2)], by grind [C.Λ.zero_mem]⟩
  have S y z (h : u.1 * y - z ∈ D.Λ) := have k L (y : ℂ) := (Equiv.addLeft y).hasSum_iff.2 ((
    hasSum_subtype_iff_indicator (f := ((· - y) ^ 4 :)⁻¹)).1 (hasSum_sumInvPow L y (by lia)))
    (u.mulLeft.hasSum_iff.2 (k D.1 z)).unique ((((k C.1 (T + y)).add (k C.1 y)).div_const (u ^ 4)
    ).congr_fun (by simp [Set.indicator]; grind [add_mem_cancel_left, =_ add_mem_cancel_left h]))
  simp (disch := grind) [S (C.t - T), by simpa using S 0 0, field]
  grind (ringSteps := 999999) [by simpa [θ_sq, field, *] using C.phiThetaCube_spec (-T) (by grind),
    translatedWp, g₂_eq, derivWeierstrassP_eq_zero_iff, → C.5 quadGen_mem_quadInt, a₁_sq,
    deriv_derivWeierstrassP, weierstrass_disc_ne_zero, g₂,
    → derivWeierstrassP_sq, → derivWeierstrassPExcept_of_notMem, deriv_derivWeierstrassPExcept_self]
```
