---
type: lemma
title: "Spacing of thick infinite places on a short arc"
status: draft
source:
  kind: note
depends_on: [grh_place_class_ratio, grh_two_pow_dvd_n1, grh_nat_le_of_has_log_bound, grh_two_pow_le_of_pow_eq_one]
uses_definitions: [grh_data_k, grh_data_t, grh_complex_emb_of, grh_data_e, grh_parameters_place_class, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "not_thick_of_short_arc"
  module: "New.Selmer.ThickSpacing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ThickSpacing.lean"
  lines: "45-57"
  statement_hash: "c2f264a0eb8f"
  proof_hash: "38a1609b654b"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible datum for $`P`$. Let $`s`$ be the tower exponent of $`D`$, $`E`$ its [CM field](../definitions/grh_data_e.md), $`T=\mathrm{Thick}`$ its set of thick places, $`k=\max(r+1-m,0)`$ the [rank](../definitions/grh_data_k.md) $`k`$, and $`t=5r`$ (the [parameter](../definitions/grh_data_t.md) $`t`$), where $`r`$ and $`m`$ are the parameters of $`D`$. Let $`\ell`$ be a prime natural number, let $`e\colon E\to\overline{\mathbb Q}_\ell`$ be a ring homomorphism, and let $`g,g',g_1\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. For a Galois element $`u`$, let $`v_u`$ be the infinite place of $`E`$ induced by the [complex embedding](../definitions/grh_complex_emb_of.md) $`\iota_\ell^{-1}\circ u^{-1}\circ e`$.

Let $`a,i,n\in\mathbb N`$ and put $`z=e(\zeta)^{\ell^a}`$, where $`\zeta`$ is the chosen cyclotomic root in $`E`$. Assume $`v_g,v_{g'}\in T`$ and

```math
(g'g^{-1})(z)=z^{\ell^n},\qquad (g'g_1^{-1})(z)=z^{\ell^i}.
```

If $`\ell\le kt`$ and $`0< i< n\le 27s`$, then $`v_{g_1}\notin T`$.

## Proof

Suppose $`v_{g_1}\in T`$. Write $`\sigma=v_{g'}`$, $`\tau=v_{g_1}`$, and $`\rho=v_g`$. For a positive divisor $`M`$ of $`N_1(s)`$, let $`\mathrm{cyc}_M`$ denote the [reduction modulo](../definitions/grh_parameters_place_class.md) $`M`$ of the cyclotomic class, the homomorphism from the group of infinite places of $`E`$ to $`(\mathbb Z/M\mathbb Z)^\times`$. For $`M`$ coprime to $`\ell^a`$, apply [the residue class of a ratio of infinite places](grh_place_class_ratio.md) to $`(g_1,g')`$ and $`(g,g')`$ with place ratios $`\tau/\sigma`$ and $`\rho/\sigma`$. These ratios satisfy $`\sigma(\tau/\sigma)=\tau`$ and $`\sigma(\rho/\sigma)=\rho`$ in the commutative group of places. That result expresses the residue of each ratio as the corresponding power of $`\ell`$ times a product of two CM signs. Each sign is $`1`$ or $`-1`$, so squaring gives, in $`\mathbb Z/M\mathbb Z`$,

```math
\mathrm{cyc}_M(\tau/\sigma)^2=\ell^{2i},\qquad \mathrm{cyc}_M(\rho/\sigma)^2=\ell^{2n}.
```

First suppose $`\ell=2`$. The power condition on $`m`$ gives $`s\ge22`$. Put $`L=\lfloor\log_3 s\rfloor`$ and take $`M=3^{L+5}`$. By the formula for the [tower degree](../definitions/grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$, $`N_1(s)=N_0\,3^{L+5}2^s`$. Thus $`M`$ divides $`N_1(s)`$ and $`N_0\,3^{L+5}`$, and it is coprime to $`2^a`$. By the thick-place condition in the definition of admissible data, both $`\mathrm{cyc}_M(\tau)`$ and $`\mathrm{cyc}_M(\sigma)`$ are $`-1`$. The homomorphism property gives $`\mathrm{cyc}_M(\tau/\sigma)=1`$, so the first squared identity gives $`4^i\equiv1\pmod{3^{L+5}}`$.

Write $`i=3^b j`$ with $`3\nmid j`$. In the factorization of $`4^j-1`$ by $`4-1`$, the geometric sum is congruent to $`j`$ modulo $`3`$. Hence $`4^j-1`$ has $`3`$-adic valuation $`1`$. For every integer $`y=1+3c>1`$, the factor $`y^2+y+1=3(1+3c+3c^2)`$ has valuation $`1`$, so passing from $`y-1`$ to $`y^3-1`$ increases the valuation by exactly one. Iterating gives $`v_3(4^i-1)=1+b`$. The congruence therefore forces $`b\ge L+4`$ and $`i\ge3^{L+4}>27s`$, where the last inequality follows from $`s<3^{L+1}`$. This contradicts $`i< n\le27s`$.

Now suppose $`\ell`$ is odd. Take $`M=2^{s+1}`$, which divides $`N_1(s)`$ by [the divisibility](grh_two_pow_dvd_n1.md) $`2^{s+1}\mid N_1`$ and is coprime to $`\ell^a`$. With $`\varphi=\mathrm{cyc}_M`$, the squared identities give

```math
\varphi(\tau/\sigma)^{2n}=\ell^{2in}=\varphi(\rho/\sigma)^{2i}.
```

The equality holds in the unit group because its map into the residue ring is injective. All three places lie in $`T`$, and $`0<2i<2n\le54s\le324s`$. Applying the three-place condition in the definition of admissible data with places $`(\sigma,\tau,\rho)`$ and indices $`(2i,2n)`$ gives $`\varphi(\tau/\sigma)=1`$. Consequently $`\ell^{2i}\equiv1\pmod{2^{s+1}}`$.

To extract a size bound from this congruence, put $`y=\ell^2\equiv1\pmod 8`$ and write $`i=2^\beta j`$ with $`j`$ odd. The geometric sum in $`(y^j-1)/(y-1)`$ is odd. In each subsequent doubling the factor $`y^{2^h j}+1`$ is $`2`$ modulo $`4`$. Thus

```math
v_2(\ell^{2i}-1)=v_2(\ell-1)+v_2(\ell+1)+\beta.
```

Exactly one of $`\ell-1`$ and $`\ell+1`$ has valuation $`1`$. The largest power of two dividing the other is at most $`\ell+1`$, and $`2^\beta\le i`$. The congruence therefore gives $`2^{s+1}\le 2(\ell+1)i`$. In particular, $`2^s\le (kt+1)54s`$ by the bounds on $`\ell`$ and $`i`$.

To verify the opposite inequality directly, put $`X=\log x`$, $`Y=\log x_1`$, and $`B=\log b`$ for the logarithmic scales of $`D`$. Since $`s\ge22`$ and $`s\le32X`$, we have $`X\ge22/32`$. The scale conditions give $`Y\ge10^6X`$ and $`X\ge100\log B\ge600\log Y`$. Since $`Y\ge10^6(22/32)>\exp(1)`$, this implies $`X>600`$. The conditions on $`m`$ give $`2^s=m^{22}\ge\exp(11X)`$. Also $`1\le r\le3\exp(5X)`$, $`k\le r+1\le2r`$, and $`t=5r`$. Hence

```math
(kt+1)54s\le 11r^2\cdot1728X\le171072X\exp(10X).
```

The exponential series gives $`\exp(X)\ge X^4/24>171072X`$, since $`X>600`$ and $`600^3>24\cdot171072`$. It follows that $`(kt+1)54s<\exp(11X)\le2^s`$, contradicting the bound from the congruence. Both prime cases contradict $`v_{g_1}\in T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ThickSpacing.lean#L45-L57)

```lean
/-- Spacing: let ℓ ≤ kt, 0 < i < n ≤ 27s, and g'g⁻¹, g'g₁⁻¹ raise e(ζ)^{ℓ^a} to the powers ℓ^n,
ℓ^i. If the embeddings read by g and g' are thick, that read by g₁ is not. -/
lemma not_thick_of_short_arc (h₁ : (g' * g₁⁻¹) (e (P.ζ _) ^ ℓ ^ a) =
  (e (P.ζ _) ^ ℓ ^ a) ^ ℓ ^ i) (hk : ℓ ≤ D.k * D.t) (hi : 0 < i) (hn : i < n) (hL : n ≤ 27 * D.s) :
  .mk (complexEmbOf e g₁) ∉ D.thick := fun u ↦ by
  have A {g n m} h d c := congr($(placeClass_ratio e g g' a n h m d c) ^ 2)
  simp [mul_pow, ← Int.cast_pow, isUnit_sq, -map_pow] at A
  obtain rfl | o := hp.1.eq_two_or_odd'
  · grind [@orderOf_one_add_prime 3 out nofun _ ▸ orderOf_le_of_pow_eq_one hi (.trans (by norm_num
      [← mul_pow, sq]) ((A h₁ ⟨_, mul_left_comm ..⟩ (.pow _ _ rfl)).symm.trans
      (by simp [D.thick_eq_neg_one_mod, *]))), @Nat.lt_pow_succ_log_self 3 out D.s]
  exact (@two_pow_le_of_pow_eq_one ℓ hp.1.one_lt (i * 2) _ (by lia) (by rw [Int.cast_natCast,
    pow_mul, ← A h₁ two_pow_dvd_N₁, ← map_div, D.three_term (2 * i) (2 * n) _ _ _ _ t'
    _ u _ t] <;> first | lia | simp [Units.ext_iff, pow_mul, A h, A h₁, o.pow] <;> ring)).not_gt
    (by grw [natAbs_natCast, hk, hn, hL]; use D.nat_le_of_hasLogBound)
```
