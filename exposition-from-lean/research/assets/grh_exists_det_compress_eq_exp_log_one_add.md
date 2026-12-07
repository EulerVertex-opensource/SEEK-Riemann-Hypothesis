---
type: lemma
title: "Determinant expansion for an orthogonal compression"
status: draft
source:
  kind: note
depends_on: [grh_det_one_add_eq_exp_trace_log_one_add, grh_inv_one_add_bounds, grh_norm_smul_le_of_le_one, grh_norm_trace_mul_le]
uses_definitions: [grh_log_one_add]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_det_compress_eq_exp_logOneAdd"
  module: "New.DiscreteSeries.MinorExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/MinorExpansion.lean"
  lines: "18-44"
---

## Statement

Let $`n`$ be a finite index set, and equip $`\mathrm{Mat}_{n\times n}(\mathbb C)`$ with the Frobenius (Hilbert–Schmidt) norm $`\|\cdot\|`$. Let $`P, Q, X, Y\in\mathrm{Mat}_{n\times n}(\mathbb C)`$ and $`\delta, c\in\mathbb R`$ satisfy:

1. $`P`$ and $`Q`$ are orthogonal projections ($`P^2=P=P^*`$, $`Q^2=Q=Q^*`$);
2. $`\delta \le \tfrac12`$ and $`\|X\|\le \delta`$;
3. $`\mathrm{tr}([P,Q]Y) = 0`$;
4. $`\|[P,X] - Y\| \le \delta c`$, $`\|Y\|\le c`$, and $`\|Q - P\|\le c`$.

Then there exists $`r\in\mathbb C`$ with $`\|r\| \le 100\,\delta c^2`$ such that
```math
\det(I + PX) = \exp\!\left(\mathrm{tr}\bigl(Q\,\log(I+X)\bigr) - \tfrac14\mathrm{tr}(Y^2) + r\right),
```
where $`I`$ is the identity matrix and $`\log(I+X)`$ denotes the [matrix logarithm integral](../definitions/grh_log_one_add.md) $`\int_0^1 (I+sX)^{-1}X\,ds`$. Under the stated norm bound, the integral agrees with the convergent matrix logarithm power series.

## Proof

For $`0\le s\le 1`$, we have $`\|sX\|\le \|X\|\le \tfrac12`$, so the Neumann series for $`(I+sX)^{-1}`$ gives
```math
(I+sX)^{-1}X=\sum_{k=0}^{\infty}(-s)^k X^{k+1}.
```
By submultiplicativity, the Frobenius norm of the $`k`$th term is at most $`2^{-k}\|X\|`$ uniformly in $`s`$. The series thus converges absolutely and uniformly on $`[0,1]`$. Integrating term by term and using $`\int_0^1 s^k\,ds=1/(k+1)`$ gives
```math
\log(I+X)=\sum_{k=0}^{\infty}\frac{(-1)^k}{k+1}X^{k+1}.
```

By projection contractivity, $`\|PX\|\le \|X\|\le \delta\le \tfrac12`$. The [determinant–trace identity](../assets/grh_det_one_add_eq_exp_trace_log_one_add.md) gives $`\det(I+PX) = \exp(\mathrm{tr}\log(I+PX))`$. Taking the trace inside the logarithm integrals for $`PX`$ and $`X`$, with the latter multiplied by $`Q`$, and writing $`\tfrac14\mathrm{tr}(Y^2) = \int_0^1 \tfrac{s}{2}\mathrm{tr}(Y^2)\,ds`$, gives the remainder
```math
r = \int_0^1 \Bigl(\mathrm{tr}\bigl((I+sPX)^{-1}PX\bigr) - \mathrm{tr}\bigl(Q(I+sX)^{-1}X\bigr) + \tfrac{s}{2}\mathrm{tr}(Y^2)\Bigr)\,ds.
```
For $`s\in[0,1]`$, the [scalar multiplication bound](../assets/grh_norm_smul_le_of_le_one.md) gives $`\|sX\|,\|sPX\|\le \delta`$. Set $`W=(I+sX)^{-1}`$, $`V=(I+sPX)^{-1}`$, $`A=[P,X]`$, $`D=Q-P`$, $`Z=W-I`$, and $`N = Z(AZ+A)+AZ`$. The [inverse bound](../assets/grh_inv_one_add_bounds.md) gives $`\|W-I\|,\|V-I\|\le 2\delta`$ and the two-sided inverse identities for $`W`$ and $`V`$. Set $`B=WX`$ and $`C=[P,B]`$. The inverse equations give $`XW=WX`$ and $`B(I+sX)=(I+sX)B=X`$. Thus $`(I+sX)C(I+sX)=A`$, so $`C=WAW=A+N`$ and $`C=WA-sCX=A+ZA-sCX`$.

For the compression term, $`PX-(I+sPX)PB=sPX(I-P)B=sPAB`$, hence $`VPX-PB=sVPAB`$. Since $`(I-P)(I+sPX)=I-P`$, we have $`(I-P)V=I-P`$ and therefore $`PVP=VP`$. Also $`PA=PA(I-P)`$, so $`PAC=-PABP`$. Cyclicity now gives
```math
\mathrm{tr}(VPX-PB)=s\mathrm{tr}(VPABP)=-s\mathrm{tr}(PACV).
```

For the term involving $`D`$, expanding $`(P+D)^2=P+D`$ gives $`DP+PD+D^2=D`$. Multiplication on the left by $`P`$ gives $`PD^2=-PDP`$. Hence $`H=[P,D]=PD+QD-D`$. Cyclicity gives $`\mathrm{tr}(HC)=\mathrm{tr}((HP-PH)B)`$, where $`HP-PH=2PDP-DP-PD`$. Subtracting $`(D-2PD)D`$ from this last matrix gives $`-D`$, so
```math
-\mathrm{tr}(DB)=\mathrm{tr}(HC)-\mathrm{tr}((D-2PD)DB).
```

The integrand is $`\mathrm{tr}(VPX-PB)-\mathrm{tr}(DB)+\tfrac{s}{2}\mathrm{tr}(Y^2)`$. In $`\mathrm{tr}(HC)`$, use $`C=A+ZA-sCX`$ and $`\mathrm{tr}(HY)=0`$, since $`H=[P,Q]`$. In $`\mathrm{tr}(PACV)`$, write $`CV=C(V-I)+N+A`$. The identity $`PA+AP=A`$, multiplied by $`A`$ and traced, gives $`2\mathrm{tr}(PA^2)=\mathrm{tr}(A^2)`$ by cyclicity. Thus the contribution $`-s\mathrm{tr}(PA^2)+\tfrac{s}{2}\mathrm{tr}(Y^2)`$ equals $`-\tfrac{s}{2}\mathrm{tr}((A-Y)(A+Y))`$, since the mixed terms have equal traces. Substituting $`C=N+A`$ and $`B=X+ZX`$ gives the integrand in the form
```math
\mathrm{tr}\bigl((PD+QD-D)(A-Y+ZA-s(N+A)X)\bigr) - \mathrm{tr}\bigl(s(PA)((N+A)(V-I)+N)\bigr) - \mathrm{tr}\bigl((D-2PD)D(X+ZX)\bigr) - \mathrm{tr}\bigl(\tfrac{s}{2}(A-Y)(A+Y)\bigr).
```
By the triangle inequality, $`\|A\|\le \|Y\|+\|A-Y\|\le (1+\delta)c\le \tfrac32 c`$. Use projection contractivity for $`PA`$, $`PD`$, and $`QD`$, along with $`\|D\|\le c`$ and the bounds on $`Z`$ and $`V-I`$. Applying the [trace product bound](../assets/grh_norm_trace_mul_le.md), the triangle inequality, and submultiplicativity to the four trace terms bounds the absolute value of the integrand by $`100\,\delta c^2`$ throughout $`[0,1]`$. The same bound holds for $`\|r\|`$ by integration over this interval.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/MinorExpansion.lean#L18-L44)

```lean
lemma exists_det_compress_eq_exp_logOneAdd (hP : IsStarProjection P) (hQ : IsStarProjection Q) (hδ :
  δ ≤ 2⁻¹) (hX : ‖X‖ ≤ δ) (h0 : (⁅P, Q⁆ * Y).trace = 0) (h1 : ‖⁅P, X⁆ - Y‖ ≤ δ * c) (hY : ‖Y‖ ≤
  c) (hD : ‖Q - P‖ ≤ c) : ∃ r, (1 + P * X).det = cexp
  ((Q * logOneAdd X).trace - 4⁻¹ * (Y * Y).trace + r) ∧ ‖r‖ ≤ 100 * δ * c ^ 2 := by
  obtain ⟨p, ⟨δ0, _⟩ : 0 ≤ δ ∧ 0 ≤ c⟩ := norm_proj_mul_le hP hX, by grind [norm_nonneg]
  obtain ⟨a, ⟨i, d⟩, j, k⟩ := (norm_le_insert' _ Y).trans (by grw [hY, h1, hδ]),
    trace_mul_logOneAdd (p.trans hδ) 1, trace_mul_logOneAdd (hX.trans hδ) Q
  refine ⟨_, ?_, congr(‖$(integral_add (i.sub j) (.mul_const (continuous_ofReal.intervalIntegrable
    ..) (2⁻¹ * (Y * Y).trace)))‖).ge.trans
    ((norm_integral_le_of_norm_le_const fun s h ↦ ?_).trans (by aesop))⟩
  simp_all [det_one_add_eq_exp_trace_logOneAdd (p.trans hδ), integral_ofReal]; ring
  obtain ⟨⟨⟨_, f, F⟩, w⟩, ⟨_, e, E⟩, v⟩ := inv_one_add_bounds (norm_smul_le_of_le_one s hX),
    inv_one_add_bounds (norm_smul_le_of_le_one s p)
  set W := (1 + s • X)⁻¹; set V := (1 + s • (P * X))⁻¹; set A := ⁅P, X⁆; set D := Q - P
  let Z := W - 1; let N := Z * (A * Z + A) + A * Z
  rw [show _ + _ = trace ((P * D + Q * D - D) * (A - Y + Z * A - s • (N + A) * X)) - trace (s • (P *
    A) * ((N + A) * (V - 1) + N)) - trace ((D - P * D - P * D) * D * (X + Z * X)) - trace ((s / 2) •
    (A - Y) * (A + Y)) by
      linear_combination (norm := (
      simp +zetaDelta [hP, hQ, trace_mul_comm P, trace_mul_comm V, trace_mul_comm Y (_ * _),
        trace_mul_comm X (P * X), mul_sub, sub_mul]; ring))
        h0 + congr(($E * P * W * X * P + V * P * (A * ($F * P * (1 - W) + W * P *
      $f) - $f * X * P) + (1 - P) * $e * P * X - ⁅P, D⁆ * ($F * P * W - W * P * $f) * X).trace)]
  apply le_trans; apply_rules (transparency :=
    .reducible) (maxDepth := 99) [@norm_smul_le_of_le_one, norm_proj_mul_le hP, norm_proj_mul_le hQ,
    @norm_trace_mul_le, norm_sub_le_of_le, norm_add_le_of_le, norm_mul_le_of_le] <;> grind
  nlinarith [mul_nonneg δ0 (sq_nonneg c), sq_nonneg (δ * c)]
```
