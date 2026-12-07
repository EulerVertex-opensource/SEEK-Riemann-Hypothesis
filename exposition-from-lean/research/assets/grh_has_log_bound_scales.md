---
type: lemma
title: "Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_le_m, grh_card_infinite_place_e, grh_has_log_upper_of_le, grh_round_up_mem_icc]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_x_2, grh_data_x1, grh_data_b, grh_parameters_c, grh_data_k, grh_data_t, grh_tower_deg, grh_data_f, grh_data_phi, grh_data_e, grh_data_n, grh_g_prod, grh_data_h2, grh_data_h, grh_round_up, grh_data_n1, grh_data_a, grh_data_b1, grh_data_b2]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "HasLogBound instances"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "86-182"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Write $`\xi=\log x`$, $`\xi_1=\log x_1`$ and $`\beta=\log b`$ for the logarithms of the [first scale](../definitions/grh_data_x_2.md), [second scale](../definitions/grh_data_x1.md) and [weight scale](../definitions/grh_data_b.md). Write $`c`$ for the [parameter constant](../definitions/grh_parameters_c.md), $`s`$ for the tower exponent, $`m`$ for the number of lifts, and $`r`$ for the rank of $`D`$. In a bound of type $`u`$, $`[a,b]_u`$ selects $`a`$ in the upper case and $`b`$ in the lower case. All integer quantities in bounds are viewed as real numbers.

1. The logarithm $`\beta`$ has exponent $`\log\beta`$ in either direction.

2. The logarithm $`\xi_1`$ has exponent $`\log\xi_1`$ in either direction.

3. The natural number $`s`$ has upper exponent $`\log\xi_1`$.

4. The number of lifts $`m`$ has exponent $`\xi/2+[2,0]_u`$.

5. The rank $`r`$ has exponent $`5\xi+[3,0]_u`$.

6. The parameter constant $`c`$ has upper exponent $`\log\beta`$.

7. The [rank](../definitions/grh_data_k.md) $`k=(r+1)-m`$, with natural subtraction, has exponent $`5\xi+[3,-2]_u`$.

8. The [block size](../definitions/grh_data_t.md) $`t=5r`$ has exponent $`5\xi+[8,0]_u`$.

9. If $`m^{22}`$ has a bound of type $`u`$ with exponent $`\ell`$, then $`2^s`$ has the same bound.

10. The [tower degree](../definitions/grh_tower_deg.md) $`T=3^{\lfloor\log_3 s\rfloor+5}2^s`$ has exponent $`11\xi+[(\log\beta)/5,0]_u`$.

11. The [number](../definitions/grh_data_f.md) $`f`$ of [infinite places](../definitions/grh_data_phi.md) of the [field](../definitions/grh_data_e.md) $`E`$ of $`D`$ has exponent $`11\xi+[(\log\beta)/5+c,0]_u`$.

12. For any finite subset $`S`$ of the infinite places of $`E`$, every upper exponent $`\ell`$ of $`f`$ is an upper exponent of $`|S|`$.

13. The [rank at the last lift](../definitions/grh_data_n.md) $`n_m=k+m(t+1)`$ has exponent $`5.5\xi+[12,0]_u`$.

14. For $`i\in\{0,1\}`$ the prime $`g_i`$ of $`D`$ has exponent $`[11,10]_u\,\beta`$.

15. The [product of the two primes](../definitions/grh_g_prod.md) $`g=g_0g_1`$ has exponent $`[22,20]_u\,\beta`$.

16. The [half-gap](../definitions/grh_data_h2.md) $`h_2=r^8`$ has exponent $`40\xi+[25,0]_u`$.

17. The [gap](../definitions/grh_data_h.md) $`h=2h_2`$ has exponent $`40\xi+[27,0]_u`$.

18. Let $`R(y)`$ be [rounding up](../definitions/grh_round_up.md) to a multiple of the [conductor parameter](../definitions/grh_data_n1.md) $`N_1=N_0T`$. The [rounded parameter](../definitions/grh_data_a.md) $`a=R(xb)`$ has exponent $`\beta+\xi+[1,0]_u`$.

19. The [first rounded weight](../definitions/grh_data_b1.md) $`b_1=R(a/x)`$ has exponent $`\beta+[2,-2]_u`$.

20. The [second rounded weight](../definitions/grh_data_b2.md) $`b_2=R(a/x_1)`$ has exponent $`\beta-\xi_1+\xi+[2,0]_u`$.

## Proof

1. Admissibility gives $`\beta>0`$, hence $`|\beta|=\beta=e^{\log\beta}`$.

2. Likewise $`\xi_1>0`$, so $`|\xi_1|=\xi_1=e^{\log\xi_1}`$.

3. By admissibility $`0\le s\le32\xi\le\xi_1=e^{\log\xi_1}`$.

4. The datum places $`m`$ in $`[e^{\xi/2},2e^{\xi/2}]`$. Use $`2\le e^2`$ at the upper endpoint.

5. The datum places $`r`$ in $`[e^{5\xi},3e^{5\xi}]`$. Use $`3\le e^3`$ at the upper endpoint.

6. The parameter inequalities give $`64\le c`$ and $`10^{12}c\le\log\beta`$. Thus $`|c|=c\le\beta=e^{\log\beta}`$.

7. For $`m\le r/2`$, the upper exponent $`\xi/2+2`$ from part 4 is smaller than the lower exponent $`5\xi-2`$ for $`r/2`$ from part 5 and the [quotient and reciprocal rules](grh_has_log_bound_rules.md). Apply [comparison of the two bounds](grh_le_of_has_log_bound.md). Since [at least](grh_le_m.md) $`10000`$ lifts occur, the natural subtraction is exact and $`r/2\le k=r+1-m\le r`$. The two endpoint exponents give the claim.

8. Use $`t=5r`$. The numeral $`5`$ has upper exponent $`5`$ and lower exponent zero. Adding these to the exponents of $`r`$ by the [product rule](grh_has_log_bound_rules.md) gives the asserted pair.

9. The datum supplies $`\nu\in\mathbb N`$ with $`m=2^{\nu+1}`$ and $`s=22(\nu+1)`$. Thus $`m^{22}=2^s`$ and the bound transfers by equality.

10. Write $`q=\lfloor\log_3 s\rfloor`$. The integer logarithm gives $`3^q\le s+1`$. The factor $`2^s=m^{22}`$ has exponents $`11\xi+44`$ and $`11\xi`$ by parts 4 and 9. The other factor $`3^5\,3^q`$ is at least one and at most $`243(s+1)`$. Since $`s\le32\xi`$ and $`10^6\xi\le\xi_1`$, we have $`s+1\le\xi_1`$. The scale inequalities $`6\log\xi_1\le\log\beta`$ and $`10^{12}c\le\log\beta`$ give $`44+\log243+\log\xi_1\le(\log\beta)/5`$. Multiplication gives both endpoint bounds.

11. The [count of infinite places](grh_card_infinite_place_e.md) gives $`f=T\varphi(N_0)`$. The parameter inequalities imply $`1\le\varphi(N_0)\le c\le e^c`$. Multiply the bounds from part 10 by these endpoints.

12. The cardinality of a subset is at most $`f`$. Apply [upper-bound transfer for natural numbers](grh_has_log_upper_of_le.md).

13. Expand $`n_m=k+m(t+1)`$. Its lower bound follows from $`n_m\ge mt\ge e^{\xi/2+5\xi}`$. For the upper bound the [sum and product rules](grh_has_log_bound_rules.md) first give $`t+1`$ exponent $`5\xi+9`$, then $`m(t+1)`$ exponent $`5.5\xi+11`$. Adding $`k`$ increases this last exponent by one.

14. The datum requires $`g_i\in[b^{10},b^{11}]`$. Substitute $`b=e^\beta`$.

15. Multiply the two pairs of endpoints from part 14.

16. Raise the bounds for $`r`$ to the eighth power. The lower exponent is $`40\xi`$ and the upper exponent $`40\xi+24`$ is at most the stated $`40\xi+25`$.

17. Multiply the preceding bounds by $`2`$, whose lower and upper exponents are zero and two.

18. The [rounding interval](grh_round_up_mem_icc.md) puts $`R(y)`$ between $`y`$ and $`y+N_1`$ for these positive inputs. In particular $`N_1=N_0T`$ has upper exponent at most $`c+11\xi+(\log\beta)/5`$ by part 10 and $`N_0\le c`$. The scale inequalities give $`N_1\le xb`$, hence $`xb\le a\le2xb\le e\,xb`$.

19. Apply the same rounding interval at $`a/x`$. Part 18 gives $`b\le a/x\le eb`$ and the bound for $`N_1`$ gives $`N_1\le b`$. Thus $`e^{-2}b\le b_1\le(e+1)b\le e^2b`$.

20. For $`y=a/x_1`$, part 18 gives $`xb/x_1\le y\le e\,xb/x_1`$. In the bound for $`N_1`$ from part 18, $`c+11\xi+(\log\beta)/5\le\beta-\xi_1+\xi`$ by the scale inequalities. Hence $`N_1\le xb/x_1`$. Rounding adds at most $`N_1`$, giving $`xb/x_1\le b_2\le e^2xb/x_1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L86-L90)

```lean
instance : HasLogBound D u D.logB D.logB.log := by grind [D.scale]

instance : HasLogBound D u D.logX₁ D.logX₁.log := by grind [D.scale]

instance : D.HasLogUpper D.s D.logX₁.log := by grind [D.scale]
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L131-L135)

```lean
instance : HasLogBound D u D.m (D.logX / 2 + ite u 2 0) := .of_mem_Icc _ _ D.m_mem

instance : HasLogBound D u D.r (5 * D.logX + ite u 3 0) := .of_mem_Icc _ _ D.r_mem

instance : D.HasLogUpper P.c D.logB.log := by grind [scale]
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L143-L152)

```lean
instance : HasLogBound D u D.k (5 * D.logX + ite u 3 (-2)) := .of_mem_Icc (D.r / 2) D.r
  (by grind [le_m, k, cast_sub, (D.le_of_hasLogBound : D.m ≤ (D.r / 2 : ℝ))])

instance : HasLogBound D u D.t (5 * D.logX + ite u 8 0) := t.eq_1 D ▸ .of_mem_Icc

instance [HasLogBound D u (D.m ^ 22) l] :
  HasLogBound D u (ofNat(2) ^ D.s) l := by cases D.m_pow; simp_all [pow_mul]

instance : HasLogBound D u (towerDeg D.s) (11 * D.logX + ite u (D.logB.log / 5) 0) := by
  have := D.hasLogUpper_of_le (pow_log_le_add_one 3 D.s); rw [towerDeg, pow_add]; exact .of_mem_Icc
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L155-L165)

```lean
instance hasLogBound_f : HasLogBound D u D.f (11 * D.logX + ite u (D.logB.log / 5 + P.c) 0) :=
  f.eq_1 D ▸ P.card_infinitePlace_E _ ▸ .of_mem_Icc

instance {S : Finset D.Φ} [D.HasLogUpper D.f l] : D.HasLogUpper #S l :=
  D.hasLogUpper_of_le (card_le_univ _)

instance : HasLogBound D u (D.n D.m) (5.5 * D.logX + ite u 12 0) := n.eq_1 .. ▸ .of_mem_Icc

instance (i) : HasLogBound D u (D.g i) (ite u 11 10 * D.logB) := .of_mem_Icc _ _ (g_mem ..)

instance : HasLogBound D u D.gProd (ite u 22 20 * D.logB) := gProd.eq_1 D ▸ .of_mem_Icc
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L173-L182)

```lean
instance : HasLogBound D u D.h₂ (40 * D.logX + ite u 25 0) := h₂.eq_1 D ▸ .of_mem_Icc

instance : HasLogBound D u D.h (40 * D.logX + ite u 27 0) := h.eq_1 D ▸ .of_mem_Icc

instance : HasLogBound D u D.a (D.logB + D.logX + ite u 1 0) := .of_mem_Icc _ _ D.roundUp_mem_Icc

instance : HasLogBound D u D.b₁ (D.logB + ite u 2 (-2)) := .of_mem_Icc _ _ D.roundUp_mem_Icc

instance : HasLogBound D u D.b₂ (D.logB - D.logX₁ + D.logX + ite u 2 0) :=
  .of_mem_Icc _ _ D.roundUp_mem_Icc
```
