---
type: lemma
title: "Descent from the level-one lift ideal to the level-zero lift ideal"
status: draft
source:
  kind: note
depends_on: [grh_p_pow_mul_z_pow_mem_lift_ideal_iff, grh_mem_lift_ideal_of_derivation, grh_gap_exists_tau_mul_e_eq_mul_eps_tilt_pow_sub]
uses_definitions: [grh_lift_ideal, grh_letter_frob, grh_with_exponents, grh_eps_tilt, grh_eps_root, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.mem_liftIdeal_zero_of_mem_one"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "149-157"
  statement_hash: "a05baeec7b04"
  proof_hash: "183f345d4a32"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`z\in A_{\inf}=W(O^\flat)`$ for the image of its chart coordinate, where $`O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$. Let $`O`$ be a coefficient datum for $`k`$, let $`S`$ be a pairing side over $`O`$, let $`r\in\mathbb N`$, and let $`i`$ be a letter of $`k`$.

Write $`I_{r,\ell}(j_0)`$ for the [lifting ideal](../definitions/grh_lift_ideal.md) of $`A_{\inf}`$ attached to the level $`\ell`$ and letter $`j_0`$. It is the sum of $`(r)`$ and the colon ideal $`(\pi(M_{\ell,j_0}):P_{j_0})`$. Here $`M_{\ell,j_0}`$ is the extension lattice's [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) at $`j_0`$, with exponent $`0`$ at $`(b,u)`$ for $`b<\ell`$ and $`-u`$ for $`b\ge\ell`$. The map $`\pi`$ is the scalar-extended projection onto the trivial lattice $`C`$, and $`P_{j_0}`$ is the image of the $`A_{\inf}`$-span of $`1\otimes C`$ under the letter projection on that lattice. The colon consists of the scalars carrying $`P_{j_0}`$ into $`\pi(M_{\ell,j_0})`$. Write $`i\mapsto i^p`$ for the [Frobenius permutation of the letters](../definitions/grh_letter_frob.md).

For $`a,n,c,\kappa\in\mathbb N`$, suppose that
```math
pa\le n,\qquad p^c z^n\in I_{r,1}(i^p),\qquad c+v_p(n!)\le\kappa+v_p((pa)!).
```
Then $`p^\kappa z^a\in I_{r,0}(i)`$. All ideal memberships are in $`A_{\inf}`$, with natural-number scalars mapped into that ring. Here $`v_p`$ is the exponent of $`p`$ in a positive integer, and $`0!=1`$.

## Proof

Fix the chart, pairing side, $`r`$, $`i`$, $`a`$, and $`\kappa`$. Induct on $`n`$ starting at $`pa`$, allowing $`c`$ to vary in the induction hypothesis.

For $`n=pa`$, cancellation of the common factorial valuation gives $`c\le\kappa`$. The forward implication of [the Frobenius transport of lift-ideal membership](grh_p_pow_mul_z_pow_mem_lift_ideal_iff.md) for $`p^cz^a`$ sends $`p^c z^{pa}\in I_{r,1}(i^p)`$ to $`p^c z^a\in I_{r,0}(i)`$. Multiplying by $`p^{\kappa-c}`$ gives the desired membership because $`I_{r,0}(i)`$ is an ideal.

For the induction step, suppose the result holds at $`m\ge pa`$ for every $`c`$, and take the hypotheses at $`n=m+1`$. Put $`d=v_p(m+1)`$, $`f=p^c z^{m+1}`$, and $`s=p^{c+d}z^m`$. The element $`f`$ comes from the chart subalgebra of $`k`$ since it is a product of powers of its coordinate and a natural-number scalar.

Let $`[\varepsilon]`$ be the Teichmüller lift of the [element](../definitions/grh_eps_tilt.md) $`\varepsilon`$ of the tilt, let $`\tau=[\varepsilon^{1/p}]-1`$ using the [chosen](../definitions/grh_eps_root.md) $`p`$-th root $`\varepsilon^{1/p}`$, and let $`E`$ be the chart element of $`k`$. By the Kummer chart property at $`1`$, choose $`t\in\Gamma'`$ with $`j(t)\cdot z=[\varepsilon]z`$. Then $`g=(\varphi^0,t)`$ belongs to the chart's [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ and acts on $`A_{\inf}`$ through $`j(t)`$. The action is by ring automorphisms, so it fixes the natural-number scalar $`p^c`$ and gives
```math
g\cdot f-f=p^c z^{m+1}\bigl([\varepsilon]^{m+1}-1\bigr).
```
Since $`m+1>0`$, [there](grh_gap_exists_tau_mul_e_eq_mul_eps_tilt_pow_sub.md) are $`\alpha,\beta\in A_{\inf}`$ with
```math
\tau E(p^d+\beta z)=\alpha\bigl([\varepsilon]^{m+1}-1\bigr).
```
Multiplying by $`p^c z^{m+1}`$ and using $`s+\beta f=p^c z^m(p^d+\beta z)`$ yields
```math
(z\tau)E(s+\beta f)=\alpha(g\cdot f-f).
```
Thus [level-one lift-ideal membership from a Galois difference](grh_mem_lift_ideal_of_derivation.md), applied at the letter $`i^p`$ to $`f\in I_{r,1}(i^p)`$ and this identity, gives $`p^{c+d}z^m\in I_{r,1}(i^p)`$.

Both factors of $`(m+1)!=(m+1)m!`$ are positive. Additivity of $`v_p`$ on their product rewrites the assumed inequality as
```math
(c+d)+v_p(m!)\le\kappa+v_p((pa)!).
```
The induction hypothesis at $`m`$ with exponent $`c+d`$ now gives $`p^\kappa z^a\in I_{r,0}(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L149-L157)

```lean
/-- For the ideals J_l = `Lift.KummerChart.PairingSide.liftIdeal` with one modulus r: if p^c z^n
lies in J_1 at the letter i^p, pa ≤ n and c + v_p(n!) ≤ κ + v_p((pa)!), then p^κ z^a lies in J_0 at
i. -/
lemma mem_liftIdeal_zero_of_mem_one c κ (hm : p * a ≤ n) (H :
  ↑(p ^ c * k.z ^ n) ∈ S.liftIdeal r 1 (k.letterFrob i)) (e : c + padicValNat p
  n.factorial ≤ κ + padicValNat p (p * a).factorial) : p ^ κ * k.z.1 ^ a ∈ S.liftIdeal r 0 i := by
  induction' hm with n _ ih generalizing c
  exact mem_of_dvd _ (by simp_all) (p_pow_mul_z_pow_mem_liftIdeal_iff.1 H)
  obtain ⟨⟨t, _⟩, α, β, E⟩ := exists_smul_z 1,
    k.exists_tau_mul_E_eq_mul_epsTilt_pow_sub n.succ_ne_zero
  erw [padicValNat.mul (by simp) (by positivity), ← add_assoc] at e
  exact ih _ (mem_liftIdeal_of_derivation α β ⟨_, t, rfl⟩ H (by simp_all; grobner)) e
```
