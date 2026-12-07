---
type: definition
definition_kind: convention
title: "Total-function conventions inherited from Lean and Mathlib"
status: draft
source:
  kind: note
depends_on: []
tags: [lean, grh-lean, convention]
---

## Definition

These conventions specify notation and make no mathematical claims. A statement that depends on a convention identifies the item it uses.

1. **Field inverse.** In a field, $`0^{-1}=0`$.
2. **Field division.** For any field $`K`$ and any $`x\in K`$, $`x/0=0`$. This includes $`K=\mathbb R`$ and $`K=\mathbb C`$.
3. **Real logarithm.** The real logarithm has $`\log 0=0`$ and $`\log x=\log|x|`$ for $`x<0`$.
4. **Complex logarithm.** The principal complex logarithm has value $`0`$ at $`0`$.
5. **Real square root.** For every real $`x\leq 0`$, $`\sqrt{x}=0`$.
6. **Real powers.** For a negative real base $`x`$ and real exponent $`y`$, $`x^y=\exp(y\log|x|)\cos(\pi y)`$. At base zero, $`0^0=1`$ and $`0^y=0`$ for every nonzero real $`y`$.
7. **Natural-number subtraction.** For $`a,b\in\mathbb N`$, the natural-number difference $`a-b`$ is the ordinary integer difference when $`b\leq a`$ and is $`0`$ when $`a< b`$.
8. **Natural-number division.** For $`a,b\in\mathbb N`$ with $`b>0`$, the natural-number quotient is $`\lfloor a/b\rfloor`$, with the fraction inside the floor taken in $`\mathbb Q`$. For $`b=0`$ the quotient is $`0`$.
9. **Natural-number floor.** For $`x\in\mathbb R`$, $`\lfloor x\rfloor_{\mathbb N}=\max\{\lfloor x\rfloor,0\}`$, where $`\lfloor x\rfloor`$ is the integer floor.
10. **Natural-number logarithm.** For $`b,n\in\mathbb N`$ with $`b\geq2`$ and $`n>0`$, the natural-number logarithm to base $`b`$ is the largest $`k\in\mathbb N`$ with $`b^k\leq n`$. Its value is $`0`$ if $`n=0`$ or $`b\leq1`$.
11. **Divisibility exponent.** For $`p,n\in\mathbb N`$ with $`p\geq2`$ and $`n>0`$, $`v_p(n)`$ is the largest $`k\in\mathbb N`$ with $`p^k\mid n`$. Its value is $`0`$ if $`n=0`$ or $`p\leq1`$.
12. **Residues at modulus zero.** For $`N>0`$, the natural-number value of a class in $`\mathbb Z/N\mathbb Z`$ is its least nonnegative representative. At $`N=0`$ the residue ring is $`\mathbb Z`$, and the natural-number value of an integer $`z`$ is $`|z|`$.
13. **Natural-number cardinality.** The cardinality recorded in $`\mathbb N`$ for an infinite set is $`0`$.
14. **Natural-number dimension.** The dimension recorded in $`\mathbb N`$ for an infinite-dimensional vector space is $`0`$.
15. **Determinant.** The determinant of every linear endomorphism of an infinite-dimensional vector space over a field is $`1`$.
16. **Bochner integral.** If $`f`$ is not integrable with respect to the measure $`\mu`$, its Bochner integral $`\int f\,d\mu`$ is $`0`$.
17. **Unconditional sum.** The sum of an indexed family is $`0`$ if the net of its finite partial sums, ordered by inclusion of finite index sets, has no limit.
18. **Conversion to a real number.** The conversion from $`[0,+\infty]`$ to $`\mathbb R`$ sends each finite value to itself and $`+\infty`$ to $`0`$.
19. **Natural-number polynomial degree.** The degree recorded in $`\mathbb N`$ for the zero polynomial is $`0`$.
20. **Polynomial roots with multiplicity.** Over an integral domain, the multiset of roots assigned to the zero polynomial is empty.
21. **Choice by a predicate.** In a nonempty set, an element selected by a predicate satisfies it if a witness exists. If there is no witness, the selection denotes an unspecified element of the set.

## Formalization

The identifiers below refer to Lean 4.35.0 and Mathlib revision `56a005855ea17e0b0958f73ec801ae140b0a1679` used by grh-lean revision `72fead102f663d5c7a407964a13dc0cf9d977207`.

| Items | Lean or Mathlib identifiers, in item order | Examples of the operations in grh-lean |
| --- | --- | --- |
| 1–2 | `inv_zero`, `div_zero` | `Space.height`, `residueOverN` |
| 3–4 | `Real.log_zero` and `Real.log_neg_eq_log`, `Complex.log_zero` | `primeError` in `New/Endgame/PrimeError.lean`, `eulerProd` in `Lib/ClassField/HeckeL/EulerProduct.lean` |
| 5–6 | `Real.sqrt_eq_zero_of_nonpos`, `Real.rpow_def_of_neg` and `Real.zero_rpow` and `Real.rpow_zero` | `locallyIntegrable_sqrt_inv_norm`, the two-sided neighborhood estimate in `eventually_mul_norm_deriv_entireL_lt` |
| 7–9 | `Nat.sub`, `Nat.div`, `Nat.floor` | `rankDiff`, `rankTwist`, `lambdaSum` |
| 10–12 | `Nat.log`, `padicValNat`, `ZMod` and `ZMod.val` | `towerDeg`, `lambdaLoss` and `loss`, `residueOverN` |
| 13–15 | `Nat.card_eq_zero_of_infinite`, `Module.finrank_of_infinite_dimensional`, `LinearMap.det_eq_one_of_not_module_finite` | `length_le_of_card_dvd_or_le`, `finrank_rows_eq_finrank_goodForms`, `IsTriangle.inner_weightedChain_eq` |
| 16–18 | `MeasureTheory.integral_undef`, `tsum_eq_zero_of_not_summable`, `ENNReal.toReal_top` | `amplitude` and `amplitudeSum` in `New/Filling/Setup.lean`, `Level.floorForm` |
| 19–21 | `Polynomial.natDegree_zero`, `Polynomial.roots_zero`, `Classical.epsilon` | `twistedLabel` via `Polynomial.scaleRoots`, `numberedRoots` for both roots and choice |
