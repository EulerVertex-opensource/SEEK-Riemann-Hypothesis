---
type: lemma
title: "Budget bound for the logarithmically weighted allowed loss"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_pos, grh_le_of_has_log_bound, grh_has_log_upper_of_le_of_nonneg, grh_le_m, grh_has_log_bound_scales, grh_has_log_bound_index_types, grh_has_log_bound_rules, grh_card_infinite_place_e, grh_round_up_mem_icc, grh_log_level_target_mem_icc, grh_log_n_mem_window]
uses_definitions: [grh_allowed_loss, grh_budget, grh_data_x1, grh_data_n_2, grh_data_a, grh_data_f, grh_data_loss, grh_parameters_2, grh_data_2, grh_parameters_c, grh_has_log_bound, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.sum_allowedLoss_mul_log_le"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "88-103"
  statement_hash: "619b114dea43"
  proof_hash: "d08ee8a7c783"
---

## Statement

Let $`P`$ be any parameter datum and $`D`$ any admissible datum over $`P`$. Write $`x=\exp(\log x^{(D)})`$, $`x_1=\exp(\log x_1^{(D)})`$, and $`b=\exp(\log b_D)`$. Let $`m=m_D`$, let $`N=N_{\mathrm{lev}}`$ be the level prime chosen by the construction, let $`f`$ be the number of infinite places of $`E_D`$, and let $`a=a^{\mathrm{round}}_D`$ be the least natural multiple of $`N_1(s_D)`$ that is at least $`xb`$.

For $`p\in\mathbb N`$, put $`t(p)=m`$ if $`m\mid\max\{p-1,0\}`$ or $`m\mid(p+1)`$, and put $`t(p)=1`$ otherwise. Call $`p`$ a non-split prime below $`x_1`$ if $`p<x_1`$, $`p`$ is prime, and the Legendre symbol $`\chi_{d_P}(p)`$ differs from $`1`$. Here $`d_P`$ is the prime defining the imaginary quadratic field attached to $`P`$. Define

```math
\mathrm{err}(p)=
\begin{cases}
3fa(\log b)^2t(p)/p & \text{if $p$ is a non-split prime below $x_1$},\\
4mfb & \text{if the first case does not apply and $p=N$},\\
0 & \text{otherwise}.
\end{cases}
```

The arithmetic in the loss formula is real. Its only division by $`p`$ occurs in the prime case. For every finite set $`U\subseteq\mathbb N`$,

```math
\sum_{p\in U}\mathrm{err}(p)\log p\le fa(\log b)^3,
```

where $`\log`$ is the real logarithm with the convention $`\log 0=0`$.

## Proof

Write $`X=\log x`$, $`L=\log b`$, $`T=\log x_1`$, and $`C=c_{\mathrm{par}}`$. By the result “lower bound of 10,000 for the admissible parameter m” and the upper endpoint of the admissible size interval for $`m`$, $`10^4\le m\le 2e^{X/2}`$. Thus $`X>2`$, since $`X\le2`$ would give $`m\le2e<6`$. The scale inequalities give $`T\ge10^6X>2\cdot10^6`$ and $`L\ge10^6T>0`$. Set $`W=\log T`$ and $`Z=\log L`$. Since $`e^{10}<3^{10}<2\cdot10^6`$, we have $`W>10`$. The scale inequalities also give $`6W\le Z`$ and $`10^{12}C\le Z`$, so $`Z>60`$. In particular,

```math
C+2W+11<\tfrac45 Z,\qquad C+38<\tfrac45 Z.
```

Indeed, $`C\le Z/100`$, $`2W\le Z/3`$, $`11<Z/5`$, and $`38<2Z/3`$.

The [scale bounds for the stored logarithms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L86-L88) give exponents $`Z`$ for $`L`$ and $`W`$ for $`T`$ in both directions. The [scale bound for the lift count](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L131) gives $`m`$ upper exponent $`X/2+2`$. Together with the bounds for $`f`$, $`a`$, and $`\log N`$ justified below, these yield

```math
e^{11X}\le f\le e^{11X+Z/5+C},\qquad
e^{L+X}\le a\le e^{L+X+1},\qquad
m\le e^{X/2+2},\qquad |\log N|\le e^{X/2+Z+32}.
```

Put $`s=s_D`$ and $`A_s=3^{\lfloor\log_3 s\rfloor+5}`$, so [Lemma A.368](grh_card_infinite_place_e.md) gives $`f=A_s2^s\varphi(N_0)`$. The power and size conditions give $`e^{11X}\le m^{22}=2^s\le2^{22}e^{11X}`$, and $`22\le s\le32X`$ gives $`A_s\le243s\le7776X`$. Since $`\log X\le \log T\le Z/6`$, $`\log(7776)+22\log 2<25`$, and $`Z\ge10^{12}C`$ with $`C\ge2d+6\ge6`$, we have $`25\le Z/30`$ and hence $`e^{11X}\le A_s2^s\le e^{11X+Z/5}`$. Here the lower bound uses $`A_s\ge1`$. The bounds $`1\le\varphi(N_0)\le N_0\le e^C`$ give the displayed bounds for $`f`$. They also give $`N_1(s)\le e^{11X+Z/5+C}\le e^{12X}<xb`$ using $`C\le Z/100`$, $`X\ge100Z`$, and $`L\ge10^{12}X`$. The ceiling formula gives $`xb\le a<xb+N_1(s)\le2xb<e^{L+X+1}`$.

For the logarithmic level target $`\lambda_{N,D}`$, the [target estimate](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L137-L141) gives $`mL\le\lambda_{N,D}\le29mL`$. The prime window in [Lemma A.307](grh_log_n_mem_window.md) then gives $`mL\le\log N\le29mL+\sqrt L\le30mL`$, since $`m,L\ge1`$. The [logarithmic bound for the chosen prime](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L161-L165) gives the displayed upper exponent $`X/2+Z+32`$.

Put $`M=\lfloor x_1\rfloor`$ and $`S=\{1,\ldots,M\}\times\{0,1,2,3\}`$. For $`(j,r)\in S`$, let $`q(j,r)`$ be the entry indexed by $`r`$, starting at zero, in the list $`(N,mj-1,j,mj+1)`$. Each pair has weight $`w(j,r)=6faL^2T/j`$. The subtraction $`mj-1`$ agrees with ordinary subtraction since $`m\ge10^4`$ and $`j\ge1`$. The lower exponent $`W`$ gives $`T>0`$ by [Lemma A.378](grh_has_log_bound_pos.md), so the weights are nonnegative since $`j\ge1`$. For each $`p\in\mathbb N`$, write $`S_p=\{(j,r)\in S:q(j,r)=p\}`$.

Suppose $`p`$ is a non-split prime below $`x_1`$. Then $`2\le p\le M`$ and $`0\le\log p\le T`$. If $`t(p)=1`$, choose $`(j,r)=(p,2)\in S_p`$. In the short case, where $`t(p)=m`$, there is a natural number $`j`$ with $`mj=p-1`$ or $`mj=p+1`$. In either case $`j\ge1`$ because $`p\ge2`$. Also $`2j\le mj\le p+1\le2p`$, so $`j\le p\le M`$. Take $`r=3`$ when $`mj=p-1`$ and $`r=1`$ when $`mj=p+1`$, so $`(j,r)\in S_p`$. In every case the chosen pair $`(j,r)\in S_p`$ satisfies $`jt(p)\le2p`$. Since $`j\ge1`$, we obtain $`t(p)\le\lfloor 2p/j\rfloor`$, where the floor gives the natural-number quotient, and hence $`t(p)\le2p/j`$ in the reals. Consequently,

```math
\mathrm{err}(p)\log p
\le 3faL^2\frac{t(p)}pT
\le w(j,r)
\le \sum_{u\in S_p}w(u).
```

If $`p=N`$ and the non-split-prime case does not apply, then $`(1,0)\in S_N`$ because $`M\ge1`$. The logarithmic bounds and $`b=e^L`$ give

```math
4mfb\log N
\le e^{L+12X+(6/5)Z+C+38}
<e^{L+12X+2Z}
\le faL^2
\le w(1,0).
```

Multiplying the upper bounds for $`4,m,f,b`$, and $`|\log N|`$ adds their exponents, giving $`4+(X/2+2)+(11X+Z/5+C)+L+(X/2+Z+32)`$. Here $`4\le e^4`$ and $`b=e^L`$. The lower bounds for $`f`$ and $`a`$ and the identity $`L^2=e^{2Z}`$ give $`faL^2`$ lower exponent $`11X+(L+X)+2Z`$. The first exponent is smaller by $`C+38<4Z/5`$, giving the comparison of [Lemma A.343](grh_le_of_has_log_bound.md). For $`w(1,0)=6faL^2T`$, the lower bounds $`6\ge e^0`$ and $`T\ge e^W`$ give lower exponent $`L+12X+2Z+W`$. Since $`W>0`$, we have $`6T\ge1`$, which gives the last inequality. Nonnegativity of the weights bounds $`w(1,0)`$ by the sum over $`S_N`$. For every remaining $`p`$, the loss is zero, so the same bound by the sum over $`S_p`$ holds, including when that set is empty.

Summing the pointwise bounds over $`U`$ counts precisely the pairs in $`S`$ whose image under $`q`$ lies in $`U`$. This is the finite sum identity for grouping a sum into fibres of a map. Extending to all of $`S`$ can only increase the sum since the weights are nonnegative. Thus, with $`H_M=\sum_{j=1}^{M}1/j`$,

```math
\sum_{p\in U}\mathrm{err}(p)\log p
\le \sum_{u\in S}w(u)=24faL^2T H_M.
```

Since $`x_1=e^T\ge1`$ by $`T>0`$, the harmonic estimate for the sum up to an integer cutoff gives $`H_M\le1+\log x_1=1+T`$. Indeed, for each $`j\ge2`$, $`1/j\le\int_{j-1}^{j}dt/t`$, so $`H_M\le1+\log M\le1+\log x_1`$. As $`W>0`$, we have $`1+T\le2e^W\le e^{W+1}`$. Applying the [upper-bound transfer](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L96-L97) to $`0\le H_M\le1+T`$ gives $`H_M`$ upper exponent $`W+1`$. Since $`24=4\cdot3\cdot2\le e^9`$, multiplying the upper bounds for the factors of $`24faL^2T H_M`$ gives upper exponent $`9+(11X+Z/5+C)+(L+X+1)+2Z+W+(W+1)`$. Multiplying the lower bounds for $`f`$ and $`a`$ by $`L^3=e^{3Z}`$ gives the budget lower exponent $`11X+(L+X)+3Z`$. Thus

```math
24faL^2T H_M
\le e^{L+12X+(11/5)Z+C+2W+11}
<e^{L+12X+3Z}
\le faL^3.
```

The upper exponent is smaller than the lower exponent because $`C+2W+11<4Z/5`$, so [Lemma A.343](grh_le_of_has_log_bound.md) gives the required weak comparison. This proves the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L88-L103)

```lean
/-- For every finite set U of natural numbers, ∑_{p∈U} err(p) log p ≤ fa(log b)³, with
err = `Data.allowedLoss` the allowed loss; the bound is `Data.budget`. -/
lemma sum_allowedLoss_mul_log_le U : ∑ p ∈ U, D.allowedLoss p * .log p ≤ D.budget := by
  obtain := (HasLogBound.pos D : 0 < D.logX₁).le, D.hasLogUpper_of_le_of_nonneg
    (log_exp _ ▸ harmonic_eq_sum_Icc ▸ harmonic_floor_le_one_add_log D.x₁ D.le_of_hasLogBound)
  grw [sum_le_sum fun p _ ↦ ?_, (Icc 1 ⌊D.x₁⌋₊ ×ˢ range 4).sum_fiberwise_eq_sum_filter _
    (fun (c, r) ↦ [D.N, D.m * c - 1, c, D.m * c + 1][r]!)
    (3 * D.f * D.a * D.logB ^ 2 * _ * 2 / ·.1), filter_subset]
  simp_all [sum_product, division_def, ← mul_sum]; use D.le_of_hasLogBound
  simp [allowedLoss, lt_ceil]; split_ifs with h h
  · obtain := h.2.1.two_le, le_floor h.1.le
    rsuffices ⟨u, a, b⟩ : ∃ u ∈ @filter .., @ite .. ≤ 2 * p / Prod.fst u
    grw [loss, b, ← single_le_sum (by bound) a, h.1, log_exp, cast_div_le]; simp [field]
    split; obtain ⟨c, _⟩ | ⟨c, _⟩ := ‹_› <;> [use (c, 3); use (c, 1)] <;>
      grind [c.div_lt_iff_lt_mul, mul_le_mul_left c D.le_m]
    use (p, 2); grind [mul_div_left]
  grw [h, ← single_le_sum (by bound) (a := (1, 0)) (by simpa)]
  exacts [D.le_of_hasLogBound (by grind [log_nonneg, scale]), by positivity]
```
