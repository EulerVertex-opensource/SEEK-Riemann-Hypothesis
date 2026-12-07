---
type: lemma
title: "The auxiliary pair satisfies the row-type conditions"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_k_le_r, grh_nat_lt_of_has_log_bound, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_has_log_bound_weights]
uses_definitions: [grh_lift_index, grh_is_row_type, grh_data_t, grh_cm_sign, grh_row_parameter, grh_data_w, grh_data_k, grh_data_h, grh_data_h2, grh_parameters_2, grh_data_2, grh_data_b1, grh_data_b2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isRowType_auxPair"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "35-41"
  statement_hash: "459f723a6745"
  proof_hash: "e269f729edb2"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for its field, $`r`$ for its row rank, $`m`$ for its number of theta lifts, $`t=5r`$ (the [parameter](../definitions/grh_data_t.md) $`t`$), $`k=(r+1)\mathbin{\dot{-}}m`$ (the [rank](../definitions/grh_data_k.md) $`k`$), $`h_2=r^8`$ (the [quantity](../definitions/grh_data_h2.md) $`h_2`$), and $`h=2h_2`$ (the [gap](../definitions/grh_data_h.md)), where $`\mathbin{\dot{-}}`$ denotes truncated subtraction on natural numbers. Let $`j\in J_{\mathrm{lift}}`$ be a [lift index](../definitions/grh_lift_index.md), that is, $`j\in\mathbb N`$ with $`1\le j\le m`$.

For an embedding $`\sigma\colon E\hookrightarrow\mathbb C`$, let $`v_\sigma`$ be its infinite place and let $`\varepsilon_\sigma=\mathrm{sgn}_\Phi(\sigma)`$ be its [sign](../definitions/grh_cm_sign.md): $`1`$ if $`\sigma`$ is the embedding chosen at $`v_\sigma`$ by the specified CM type, and $`-1`$ otherwise. At each infinite place $`v`$, write $`w_a(v)=b(v)+ah+h_2`$ for $`a\in\mathbb N`$ (the [weight](../definitions/grh_data_w.md)), where $`b(v)=b_1`$ at thick places and $`b(v)=b_2`$ elsewhere, with $`b_1`$ the [thick-place base weight](../definitions/grh_data_b1.md) and $`b_2`$ the [base weight at the other places](../definitions/grh_data_b2.md). For $`q\in\mathbb N`$, the [row parameter](../definitions/grh_row_parameter.md) is the integer

```math
l^{\mathrm{row}}_v(q)=
\begin{cases}
\lfloor k/2\rfloor-1-q,&q+1< k,\\
h_2-w_{(q+2)\mathbin{\dot{-}}k}(v),&q+1\ge k.
\end{cases}
```

Let $`J_\sigma`$ be the multiset with one entry $`\lfloor t/2\rfloor-\varepsilon_\sigma(l^{\mathrm{row}}_{v_\sigma}(q)+w_j(v_\sigma))`$ for each $`q=0,\ldots,r-1`$. Then $`J`$ [has row type](../definitions/grh_is_row_type.md) $`(\varrho,t_0)=(r,t)`$. Explicitly, $`1\le \varrho\le r`$ and $`t_0\le t`$, and there exists a natural number $`a\le m`$ such that for every embedding $`\sigma`$ and every entry $`u\in J_\sigma`$, either $`h_2\le 2|u|`$ and $`|u|\le h_2^2`$, or $`|\varepsilon_\sigma u+w_a(v_\sigma)|\le t`$. For every $`\sigma`$, the count of entries of $`J_\sigma`$ with $`|u|\le 2h_2^2`$, multiplied by $`k`$, is at most $`rm`$. The sum of the counts of strictly negative entries of $`J_\sigma`$ and $`J_{\bar\sigma}`$ is at most $`r`$, where $`\bar\sigma`$ is the complex conjugate embedding. All counts include multiplicity.

## Proof

Set $`A=\lfloor t/2\rfloor`$, $`L=\log x`$, $`L_1=\log x_1`$ and $`\beta=\log b`$ for the scales of $`D`$. The tower exponent satisfies $`22\le s\le32L`$, so $`L\ge11/16`$. The scale inequalities give $`\beta\ge10^6L_1\ge10^{12}L>\exp(1)`$ and hence $`L\ge100\log\beta>100`$. The upper exponent of $`1`$ is $`0`$ by [arithmetic rule 3](grh_has_log_bound_rules.md), and the lower exponent of $`r`$ is $`5L`$ by [scale bound 5](grh_has_log_bound_scales.md). Since $`0<5L`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le r`$. The other rank inequality and the condition on $`t`$ hold by equality. The size conditions give $`m\le2\exp(L/2)\le2\exp(5L)\le2r`$. Also $`r\ge3`$ by the power condition on $`r`$, so $`2t=10r\le r^8=h_2`$ and $`A\le h_2/2`$.

By [scale bounds 8, 16 and 17](grh_has_log_bound_scales.md), $`t`$ and $`h`$ have upper exponents $`5L+8`$ and $`40L+27`$, and $`h_2`$ has lower exponent $`40L`$. The [product and power rules, parts 5 and 10, with natural casts in parts 12 and 14](grh_has_log_bound_rules.md), give upper exponent $`45L+35`$ for $`th`$ and lower exponent $`80L`$ for $`h_2^2`$. Since $`L>1`$, we have $`45L+35<80L`$, so the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`th\le h_2^2`$.

Fix an embedding $`\sigma`$, put $`v=v_\sigma`$ and $`\varepsilon=\varepsilon_\sigma`$, and write $`u_q`$ for the entry indexed by $`q`$. Choose $`a=j`$ for the existential row-type condition. If $`q+1< k`$, set $`B=\lfloor k/2\rfloor-1-q`$. Both $`\lfloor k/2\rfloor`$ and $`q+1`$ lie in $`[0,k]`$, so $`|B|\le k`$. Since $`\varepsilon^2=1`$,

```math
|\varepsilon u_q+w_j(v)|=|\varepsilon A-B|\le A+k\le t,
```

where the last inequality uses [the bound](grh_k_le_r.md) $`k\le r`$ and $`t=5r`$.

If $`q+1\ge k`$, put $`i=(q+2)\mathbin{\dot{-}}k=q+2-k`$. Then $`1\le i\le r+1-k=\min(r+1,m)\le m`$. The common base term in the two weights cancels, giving

```math
l^{\mathrm{row}}_v(q)+w_j(v)=h_2+(j-i)h=\bigl(1+2(j-i)\bigr)h_2.
```

The coefficient is an odd integer, so the reverse triangle inequality gives $`|u_q|\ge h_2-A\ge h_2/2`$. Since $`i,j`$ both lie in $`[1,m]`$, the triangle inequality gives

```math
|u_q|\le A+h_2+mh\le (m+1)h\le th\le h_2^2.
```

Here $`A\le h_2`$ and $`m+1\le2r+1\le t`$. This proves the required alternative for every entry.

For the count of entries of small absolute value, put $`H=40L+25`$, the upper exponent of $`h_2`$ from [scale bound 16](grh_has_log_bound_scales.md). By the [arithmetic rules, parts 2, 5, 6 and 10, with natural casts in parts 12–14](grh_has_log_bound_rules.md), $`2`$ has upper exponent $`2`$, $`h_2^2`$ has upper exponent $`2H`$, and their product has upper exponent $`2+2H`$. Thus $`2h_2^2+h_2`$ has upper exponent $`\max(2+2H,H)+1=80L+53`$. By [weight bounds 1 and 3](grh_has_log_bound_weights.md), the nominal weight at $`v`$ has lower exponent $`\beta-L_1`$, which transfers to $`w_j(v)`$ for every natural index $`j`$. Since $`\beta\ge10^6L_1`$, $`L_1\ge10^6L`$ and $`L>1`$, we have $`\beta-L_1\ge(10^6-1)10^6L>80L+53`$. The [strict comparison from logarithmic bounds](grh_nat_lt_of_has_log_bound.md) therefore gives $`2h_2^2+h_2< w_j(v)`$. If $`q+1< k`$, the expression $`u_q=A-\varepsilon(B+w_j(v))`$ therefore satisfies

```math
|u_q|\ge w_j(v)-A-|B|>2h_2^2,
```

because $`A+|B|\le t\le h_2`$. Thus every counted entry comes from an index with $`q+1\ge k`$. On these indices, $`q\mapsto q+2-k`$ is injective with values in $`[1,r+1-k]`$. The count is at most $`r+1-k\le m`$. Multiplying by $`k`$ and using $`k\le r`$ gives the bound $`rm`$.

Finally, $`\sigma`$ and $`\bar\sigma`$ induce the same infinite place, and the sign of the conjugate embedding is the negative of the sign, $`\varepsilon_{\bar\sigma}=-\varepsilon_\sigma`$. The two entries indexed by any given $`q`$ therefore sum to $`2A\ge0`$. At most one of them is strictly negative. Summing over the $`r`$ indices gives the required bound on the two negative counts.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L35-L41)

```lean
/-- For 1 ≤ j ≤ m, the multisets of the r integers ⌊t/2⌋ − sgn(σ)(ς_q + w_j), 0 ≤ q < r, at the
embeddings σ satisfy the jump conditions `IsRowType` for (r, t); sgn is 1 on the CM
type, else −1. -/
lemma isRowType_auxPair {j} (hj : j ∈ D.LiftIndex) : IsRowType D D.r D.t fun σ ↦ (Multiset.range
  D.r).map fun q ↦ D.t / 2 - cmSign σ * (D.rowParameter (.mk σ) q + D.w j (.mk σ)) := by
  use ⟨D.nat_le_of_hasLogBound, .refl⟩, .refl, ⟨j, hj.2, by simpa using fun σ p _ ↦ by grind
    [rowParameter, units_natAbs, (mul_le_mul_left (by grind : p + 2 - D.k + j < D.t) D.h).trans
    (D.nat_le_of_hasLogBound (B := D.h₂ ^ 2))]⟩, fun σ ↦ (mul_le_mul' (?_ : _ ≤ D.r + 1 - D.k)
    D.k_le_r).trans (by grind), fun σ ↦ ?_ <;> induction D.r <;> simp_all [countP_cons] <;> grind
    [rowParameter, units_natAbs, !(D.nat_lt_of_hasLogBound : 2 * D.h₂ ^ 2 + D.h₂ < D.w _ _)]
```
