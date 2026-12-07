---
type: lemma
title: "Bounding matrix norm balls by the squared discrete series coefficient"
status: draft
source:
  kind: note
depends_on: [grh_measure_ball_le_covering]
uses_definitions: [grh_u_sign, grh_ds_coeff, grh_has_large_gap]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "measure_ball_le_integral_dsCoeff"
  module: "Lib.DiscreteSeries.FlenstedJensen.TailBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean"
  lines: "49-55"
  statement_hash: "41e52134afbe"
  proof_hash: "53f66e653289"
---

## Statement

Let $`n`$ be a nonempty finite index set of cardinality $`m`$, let $`\varepsilon\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`\ell\colon n\to\mathbb Z`$. Assume that for a natural number $`B`$, the function $`\ell`$ is injective, $`\ell(a)+m-1`$ is even for every $`a\in n`$, and $`|\ell(a)-\ell(b)|\ge 2(500m^3+B)`$ whenever $`\varepsilon(a)\ne\varepsilon(b)`$. Let $`L`$ be a natural number such that $`|\ell(a)|\le L`$ for every $`a\in n`$.

Write $`J=\mathrm{diag}(\varepsilon)`$, let $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$ be the [indefinite unitary group](../definitions/grh_u_sign.md), where $`g^*`$ denotes conjugate transpose. Write $`\psi_\ell`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) of $`\ell`$ on complex matrices indexed by $`n`$. For $`g\in U(J)`$, use its underlying matrix in $`\psi_\ell(g)`$ and in the matrix operator norm $`\|g\|_{\mathrm{op}}`$ induced by the Euclidean norm.

Let $`S`$ be a group equipped with a measurable space structure for which multiplication is measurable. Let $`\nu`$ be a right-invariant measure on $`S`$, let $`j\colon S\to U(J)`$ be a group homomorphism, and assume $`s\mapsto |\psi_\ell(j(s))|^2`$ is $`\nu`$-integrable. For every real $`r\ge 1`$,

```math
\nu\bigl(\{s\in S:\|j(s)\|_{\mathrm{op}}\le r\}\bigr)
\le
\max\!\left\{0,\bigl(2000(m+L+1)^6r^2\bigr)^{2m^2}\right\}
\max\!\left\{0,\int_S4|\psi_\ell(j(s))|^2\,d\nu(s)\right\}.
```

Here each maximum with zero is viewed as an element of $`[0,\infty]`$, and $`\nu`$ is evaluated on subsets using its outer-measure extension.

## Proof

Set $`\beta=m+L+1`$, $`D=200\beta^5`$, and $`K=2000\beta^6r^2`$. Define

```math
A=\{s\in S:\|j(s)-I\|_{\mathrm{op}}\le D^{-1}\},
\qquad f(s)=4|\psi_\ell(j(s))|^2.
```

For each $`s\in A`$, apply [the lower bound for the discrete-series coefficient near the identity](grh_half_le_norm_ds_coeff.md) to $`j(s)`$ with parameter $`\beta`$. Its lower bound on $`\beta`$ holds with equality, and its norm hypothesis is the defining inequality of $`A`$. It follows that $`|\psi_\ell(j(s))|\ge \tfrac12`$, so $`f(s)\ge 1`$. The function $`f`$ is nonnegative and is integrable by constant multiplication. Since $`f\ge 1`$ on $`A`$, integrating $`f`$ gives the outer-measure bound

```math
\nu(A)\le \max\!\left\{0,\int_S f\,d\nu\right\}.
```

In detail, a nonnegative measurable representative $`F`$ of $`f`$ equals $`f`$ outside a set of outer measure zero. Thus $`A`$ is contained in $`\{F\ge 1\}`$ together with that null set. The indicator of $`\{F\ge 1\}`$ is bounded by $`F`$, and the integral of $`F`$ equals that of $`f`$. This gives the estimate for $`A`$ without a measurability hypothesis on $`j`$.

The diagonal entries of $`J`$ are real and square to $`1`$, so $`J^*=J`$ and $`J^2=I`$, making $`J`$ a Hermitian involution. Apply [the covering bound for the measure of an operator-norm ball](grh_measure_ball_le_covering.md) with group element $`y=1`$ and parameters $`D`$, $`R=r`$, and $`K`$. Since $`\beta\ge1`$, we have $`D\ge1`$ and

```math
3Dr^2=600\beta^5r^2\le 2000\beta^6r^2=K.
```

Together with $`r\ge1`$, these are the numerical hypotheses of the covering estimate. Right multiplication by $`y=1`$ leaves $`j(s)`$ unchanged, and the set on the right of that estimate is $`A`$. Consequently,

```math
\nu\bigl(\{s\in S:\|j(s)\|_{\mathrm{op}}\le r\}\bigr)
\le \max\{0,K^{2m^2}\}\,\nu(A).
```

Multiplication by $`\max\{0,K^{2m^2}\}`$ preserves order in $`[0,\infty]`$. Substituting the bound for $`\nu(A)`$ and the definitions of $`K`$ and $`f`$ gives the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean#L49-L55)

```lean
lemma measure_ball_le_integral_dsCoeff {S} [Group.{0} S] [MeasurableSpace S] [MeasurableMul S] (ν :
  Measure S) [ν.IsMulRightInvariant] (j : S →* USign ε) (i : Integrable (‖l.dsCoeff <| j ·‖ ^ 2) ν)
  r (hr : r ≥ 1) : ν {s | ‖(j s).1.1‖ ≤ r} ≤ .ofReal ((2000 * (card n + L + 1) ^ 6 * r ^ 2) ^
  (2 * card n ^ 2)) * .ofReal (∫ s, 4 * ‖l.dsCoeff (j s)‖ ^ 2 ∂ν) := by
  grw [← (i.const_mul _).measure_le_integral (.of_forall (by simp)) fun _ ↦
    (by grw [← half_le_norm_dsCoeff hL le_rfl ·]; grind)]
  apply (measure_ball_le_covering ν j 1 (by bound) hr _).trans' <;> simp [field]; grind
```
