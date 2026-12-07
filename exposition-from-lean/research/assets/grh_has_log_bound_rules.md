---
type: lemma
title: "Arithmetic rules and constants for logarithmic bounds"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_pos, grh_has_log_upper_of_abs_le, grh_has_log_upper_of_le_of_nonneg]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_b]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Data.hasLogBound_natCast"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "53-193"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Write $`B_u(F,\ell)`$ for the bound of type $`u`$, and $`U(F,\ell)`$ and $`L(F,\ell)`$ for its upper and lower cases. In an exponent, $`[a,b]_u`$ means $`a`$ for the upper case and $`b`$ for the lower case. Let $`F,G,c,\ell,\ell'`$ be real and $`A,B`$ natural. Write $`\iota`$ for the inclusion of the natural numbers into the reals. The real logarithm here has $`\log 0=0`$ and $`\log x=\log|x|`$ for $`x\ne0`$. Put $`\beta=\log b`$, where $`b`$ is the [scale of the datum](../definitions/grh_data_b.md).

1. For $`A\ne0`$, $`B_u(\iota A,[\iota A,0]_u)`$.

2. For a real numeral $`A`$ with natural value at least two, $`B_u(A,[A,0]_u)`$.

3. $`B_u(1,0)`$.

4. $`B_u(e^c,c)`$ for every real $`c`$.

5. If $`B_u(F,\ell)`$ and $`B_u(G,\ell')`$, then $`B_u(FG,\ell+\ell')`$.

6. If $`B_u(F,\ell)`$ and $`B_u(G,\ell')`$, then $`B_u(F+G,\max(\ell,\ell')+[1,0]_u)`$.

7. If $`L(F,\ell)`$, then $`U(F^{-1},-\ell)`$.

8. If $`U(F,\ell)`$ and $`L(F,\ell')`$, then $`L(F^{-1},-\ell)`$.

9. If $`B_u(F,\ell)`$ and $`B_u(G^{-1},\ell')`$, then $`B_u(F/G,\ell+\ell')`$.

10. If $`B_u(F,\ell)`$, then $`B_u(F^A,A\ell)`$.

11. If $`B_u(F,\ell)`$, then $`B_u(\sqrt F,\ell/2)`$, with the real square root taken as zero on negative inputs.

12. A bound $`B_u((\iota A)(\iota B),\ell)`$ gives $`B_u(\iota(AB),\ell)`$.

13. A bound $`B_u(\iota A+\iota B,\ell)`$ gives $`B_u(\iota(A+B),\ell)`$.

14. A bound $`B_u((\iota A)^B,\ell)`$ gives $`B_u(\iota(A^B),\ell)`$.

15. If $`B_u(F,\ell)`$ and $`U(|F|+1,c)`$, then $`B_u(\lceil F\rceil_+,[c,\ell]_u)`$, where $`\lceil F\rceil_+`$ is the least natural number at least $`F`$, viewed in $`\mathbb R`$.

16. If $`U(F,\ell)`$, then $`U(|F|,\ell)`$.

17. If $`U(F,\ell)`$ and $`U(G,\ell')`$, then $`U(F-G,\max(\ell,\ell')+1)`$.

18. If $`U(F,\ell)`$ and $`L(F,\ell')`$, then $`U(\log F,\max(99+\log\beta,\max(\ell,-\ell')-99\beta)+1)`$.

19. $`B_u(\pi,[4,0]_u)`$.

20. For a finite subset $`S`$ of any index type and a real function $`v`$ on that type, if $`U(|S|,\ell)`$ and $`U(v(y),\ell')`$ for every index $`y`$, then $`U(\sum_{y\in S}v(y),\ell+\ell')`$. Here $`|S|`$ denotes cardinality.

21. If $`U(|\log F|+|\log G|,\ell)`$, then $`U(\log(FG),\ell)`$.

22. If $`U(A\log F,\ell)`$, then $`U(\log(F^A),\ell)`$.

23. If $`U(A\log A,\ell)`$, then $`U(\log(A!),\ell)`$.

## Proof

1. A nonzero natural number satisfies $`1\le A\le e^A`$, by $`1+A\le e^A`$. Its real cast is nonnegative and $`e^0=1`$.

2. The numeral is the real cast of a nonzero natural number, so part 1 applies.

3. Both comparisons are equalities because $`e^0=1`$.

4. The exponential is positive, so $`|e^c|=e^c`$ and both inequalities hold with equality.

5. For the upper bound multiply $`|F|\le e^\ell`$ by the corresponding inequality for $`G`$ and use $`|FG|=|F||G|`$. For the lower bound both factors are positive, so multiplication gives $`e^\ell e^{\ell'}\le FG`$. In each case $`e^\ell e^{\ell'}=e^{\ell+\ell'}`$.

6. Put $`M=\max(\ell,\ell')`$. For the upper bound, $`|F+G|\le e^\ell+e^{\ell'}\le2e^M\le e^{M+1}`$. For the lower bound both summands are positive, so $`F+G\ge\max(e^\ell,e^{\ell'})=e^M`$.

7. A [logarithmic lower bound gives positivity](grh_has_log_bound_pos.md). Inverting $`0< e^\ell\le F`$ gives $`|F^{-1}|=F^{-1}\le e^{-\ell}`$.

8. The lower bound gives $`F>0`$. Invert $`F=|F|\le e^\ell`$ to obtain $`e^{-\ell}\le F^{-1}`$. The exponent $`\ell'`$ supplies positivity.

9. Write $`F/G=FG^{-1}`$ and apply part 5 to the two stated bounds.

10. For the upper case raise $`|F|\le e^\ell`$ to the natural power $`A`$ and use $`|F^A|=|F|^A`$. For the lower case raise $`e^\ell\le F`$ to the same power on the nonnegative reals. In both cases $`(e^\ell)^A=e^{A\ell}`$, including $`A=0`$.

11. In the upper case $`|\sqrt F|=\sqrt F\le\sqrt{e^\ell}`$ by $`F\le|F|\le e^\ell`$ and monotonicity of the real square root. In the lower case take square roots of $`e^\ell\le F`$. Use $`\sqrt{e^\ell}=e^{\ell/2}`$.

12. Casting a natural product gives the product of the two real casts. Substitute this equality.

13. Casting a natural sum gives the sum of the real casts. Substitute this equality.

14. Casting a natural power gives the same power of the real cast of the base. Substitute this equality.

15. The natural ceiling is nonnegative and at most $`|F|+1`$ (it is zero for $`F\le0`$ and less than $`F+1`$ for $`F>0`$). This gives the upper bound. In the lower case $`e^\ell\le F\le\lceil F\rceil_+`$.

16. Apply $`\bigl|\,|F|\,\bigr|=|F|`$.

17. The triangle inequality gives $`|F-G|\le|F|+|G|`$. Part 16 and part 6 bound the right side, so [domination in absolute value](grh_has_log_upper_of_abs_le.md) gives the claim.

18. The lower bound makes $`F`$ positive. Taking logs gives $`\ell'\le\log F\le\ell`$, hence $`|\log F|\le M=\max(\ell,-\ell')`$. Put $`a=99\beta`$. Since $`t\le e^t`$ for $`t=M-a`$, one has $`M\le a+e^{M-a}`$. The positive scale $`\beta`$ equals $`e^{\log\beta}`$ and $`99\le e^{99}`$, so $`a`$ has upper exponent $`99+\log\beta`$. The second summand has exponent $`M-a`$ by part 4. Apply part 6 and domination in absolute value.

19. Use $`1\le2\le\pi\le4\le e^4`$.

20. The triangle inequality bounds the absolute sum by $`\sum_{y\in S}|v(y)|\le|S|e^{\ell'}`$. The cardinality bound makes this at most $`e^{\ell+\ell'}`$.

21. If both factors are nonzero, $`\log(FG)=\log F+\log G`$ and the triangle inequality applies. If either factor is zero, the logarithm of the product is zero, which satisfies the upper bound.

22. For the total real logarithm, $`\log(F^A)=A\log F`$ for natural $`A`$. Substitute in the hypothesis.

23. The factorial is at least one, so $`\log(A!)\ge0`$. For $`A\ge1`$, $`A!\le A^A`$ gives $`\log(A!)\le A\log A`$. Apply [upper-bound transfer for nonnegative reals](grh_has_log_upper_of_le_of_nonneg.md). For $`A=0`$ both expressions are zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L53-L84)

```lean
instance (priority := low) hasLogBound_natCast [NeZero A] :
  HasLogBound D u A (ite u A 0) := by grind

instance (priority := low) [A.AtLeastTwo] : HasLogBound D u ofNat(A) (ite u ofNat(A) 0) :=
  hasLogBound_natCast

instance : HasLogBound D u 1 0 := by grind

instance : HasLogBound D u c.exp c := by grind

instance hasLogBound_mul : HasLogBound D u (F * G) (l + l') := by grind [exp_add, mul_le_mul]

instance hasLogBound_add : HasLogBound D u (F + G) (max l l' + ite u 1 0) := ⟨by
  split; grw [exp_add, ← exp_one_gt_two, exp_monotone.map_max]; repeat grind⟩

instance [D.HasLogLower F l] : D.HasLogUpper F⁻¹ (-l) := by grind [exp_neg]

instance [D.HasLogUpper F l] [D.HasLogLower F l'] : D.HasLogLower F⁻¹ (-l) := by grind [exp_neg]

instance [HasLogBound D u G⁻¹ l'] : HasLogBound D u (F / G) (l + l') := hasLogBound_mul

instance : HasLogBound D u (F ^ A) (A * l) := by grind [exp_nat_mul, pow_le_pow_left₀]

instance : HasLogBound D u √F (l / 2) := by grind [exp_half, abs_le_sqrt, Real.le_sqrt]

instance [HasLogBound D u (A * B) l] : HasLogBound D u ↑(A * B) l := by simpa

instance [HasLogBound D u (A + B) l] : HasLogBound D u ↑(A + B) l := by simpa

instance [HasLogBound D u (A ^ B) l] : HasLogBound D u ↑(A ^ B) l := by simpa

instance [D.HasLogUpper (|F| + 1) c] : HasLogBound D u ⌈F⌉₊ (ite u c l) := by grind
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L99-L106)

```lean
instance : D.HasLogUpper |F| l := by grind

instance [D.HasLogUpper G l'] : D.HasLogUpper (F - G) (max l l' + 1) :=
  hasLogUpper_of_abs_le (abs_sub ..)

instance (priority := low) [D.HasLogLower F l'] :
  D.HasLogUpper F.log (max (99 + D.logB.log) (max l (-l') - 99 *
  D.logB) + 1) := hasLogUpper_of_abs_le (F := 99 * D.logB + exp _) (by grind [exp_le_exp])
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L129-L129)

```lean
instance : HasLogBound D u π (ite u 4 0) := by grind [two_le_pi, pi_le_four]
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L184-L193)

```lean
instance {κ S} {v : κ → ℝ} [D.HasLogUpper #S l] [g : ∀ y, D.HasLogUpper (v y) l'] :
  D.HasLogUpper (∑ y ∈ S, v y) (l + l') :=
  hasLogUpper_of_abs_le (by simpa using norm_sum_le_of_le S (f := v) fun y _ ↦ (g y).1)

instance [D.HasLogUpper (|log F| + |log G|) l] : D.HasLogUpper (F * G).log l := by grind

instance [D.HasLogUpper (A * log F) l] : D.HasLogUpper (F ^ A).log l := by simpa

instance [D.HasLogUpper (A * .log A) l] : D.HasLogUpper (log A !) l :=
  hasLogUpper_of_le_of_nonneg (by grw [factorial_le_pow, cast_pow])
```
