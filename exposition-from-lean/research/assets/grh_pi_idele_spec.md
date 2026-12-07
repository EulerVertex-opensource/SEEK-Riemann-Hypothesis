---
type: lemma
title: "Split squarefree property of the principal finite idele"
status: draft
source:
  kind: note
depends_on: [grh_pi_mul_star, grh_int_valuation_pi, grh_is_split_level_pi_places]
uses_definitions: [grh_is_split_squarefree, grh_pi_places, grh_data_n_2, grh_pi_idele, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piIdele_spec"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "64-66"
  statement_hash: "c07055995590"
  proof_hash: "971699e46cda"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ for $`P`$, let $`E`$ be the CM field of $`D`$, $`N\in\mathbb N`$ its [chosen prime level](../definitions/grh_data_n_2.md), and $`\pi\in\mathcal O_E`$ the [chosen algebraic integer](../definitions/grh_data_pi.md) with $`\pi\bar\pi=N`$. Let $`S=\mathcal P_\pi`$ be the finite set of [finite places whose prime ideals divide](../definitions/grh_pi_places.md) $`(\pi)`$, and let $`a\in\mathbb A_{E,f}^{\times}`$ be the [principal finite idele](../definitions/grh_pi_idele.md) of $`\pi`$. Write $`\iota:E\to\mathbb A_{E,f}`$ for the diagonal embedding and use a bar for CM conjugation on adeles and finite places. Then, viewing $`N`$ in $`E`$ and $`a`$ in the finite adele ring,

```math
\iota(N)=a\overline a.
```

For every finite place $`w`$ of $`E`$, let $`a_w\in E_w`$ be the $`w`$-component of $`a`$ and let $`v_w`$ be the normalized multiplicative valuation, with a uniformizer having value $`\mathrm{exp}(-1)`$ in the multiplicatively written value group $`\exp(\mathbb Z)\cup\{0\}`$. Then

```math
v_w(a_w)=\begin{cases}
\mathrm{exp}(-1),&w\in S,\\
1,&w\notin S,
\end{cases}
\qquad\text{and}\qquad
w\in S\ \Longrightarrow\ \overline w\notin S.
```

## Proof

The element $`\pi`$ is nonzero, so it defines a principal idele. Its underlying adele is $`\iota(\pi)`$ by the definition of the diagonal embedding into the finite ideles. Conjugation commutes with the inclusion $`\mathcal O_E\hookrightarrow E`$ by the compatibility of complex conjugation with the inclusion of the ring of integers, and with $`\iota`$. Thus multiplicativity of $`\iota`$ and the identity $`\pi\bar\pi=N`$ [↗](grh_pi_mul_star.md) in $`\mathcal O_E`$ give

```math
a\overline a=\iota(\pi)\iota(\overline\pi)=\iota(\pi\overline\pi)=\iota(N).
```

Fix a finite place $`w`$ and write $`\mathfrak p_w`$ for its nonzero prime ideal. The component $`a_w`$ is the image of $`\pi`$ in $`E_w`$, so the completion valuation on algebraic integers identifies $`v_w(a_w)`$ with the integral valuation of $`\pi`$ at $`w`$. If $`w\in S`$, then $`\mathfrak p_w`$ divides $`(\pi)`$, so $`(\pi)\subseteq\mathfrak p_w`$ and $`\pi\in\mathfrak p_w`$. [The valuation of the chosen level element at a finite place containing it](grh_int_valuation_pi.md) gives the value $`\mathrm{exp}(-1)`$. If $`w\notin S`$, then the exponent of $`\mathfrak p_w`$ in the prime factorization of the nonzero ideal $`(\pi)`$ is zero. The integral valuation is the multiplicative encoding of the negative of this exponent, so its value is $`\mathrm{exp}(0)=1`$.

Finally, since [the set of primes dividing](grh_is_split_level_pi_places.md) $`\pi`$ is a split level at $`N`$, the defining property of a split level gives $`\overline w\notin S`$ whenever $`w\in S`$. The adelic identity and the two assertions at each finite place are exactly the conditions saying that $`a`$ is [split squarefree](../definitions/grh_is_split_squarefree.md) for $`S`$ and $`N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L64-L66)

```lean
lemma piIdele_spec : IsSplitSquarefree D.piPlaces D.N D.piIdele := ⟨by simp [piIdele, ← map_mul,
  ← coe_star_ringOfIntegers, π_mul_star], (⟨by split <;> erw [v_algebraMap_eq_intValuation] <;>
  simp_all [piPlaces, intValuation_pi], D.isSplitLevel_piPlaces.star_notMem ·⟩)⟩
```
