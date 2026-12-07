---
type: lemma
title: "Upper bound for the height per row"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_pos, grh_nat_le_of_has_log_bound, grh_log_n_mem_window, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_index_types, grh_round_up_mem_icc, grh_card_infinite_place_e, grh_root_discr_pos, grh_weyl_norm_sq_bmu_le]
uses_definitions: [grh_height_per_row, grh_main_height, grh_remainder, grh_budget, grh_g_prod, grh_data_a, grh_log_level_target, grh_data_n_2, grh_tops, grh_nominal_weight, grh_data_f, grh_jet_size, grh_main_ask, grh_big_omega, grh_parameters_2, grh_data_2, grh_chowla_selberg_const, grh_data_prime_sum, grh_parameters_c, grh_data_n1, grh_dir_cost, grh_data_root_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.heightPerRow_le"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "48-70"
  statement_hash: "09eea8670937"
  proof_hash: "4ffa0aab0a4b"
---

## Statement

For every parameter record $`P`$ and every admissible data record $`D`$ for $`P`$, let $`m=m_D`$ and $`a=a^{\mathrm{round}}_D`$ be natural numbers, let $`f=f_D`$ be the number of infinite places of the number field $`E_D`$, and put $`b=\exp(\log b_D)`$. Then, with the natural numbers viewed as real numbers in the inequality,

```math
h_{0,D}\le h_{\mathrm{main}}(D)-m\,\mathrm{remainder}(D)+fa(\log b)^3.
```

## Proof

Fix $`P`$ and $`D`$ as in the statement. Put $`B=\log b_D=\log b`$, $`X=\log x^{(D)}`$, $`X_1=\log x_1^{(D)}`$, $`x=e^X`$, $`x_1=e^{X_1}`$, and $`c=c_{\mathrm{par}}`$. Admissibility gives $`m=2^{q+1}`$ and $`32X\ge s_D=22(q+1)\ge22`$ for some $`q\in\mathbb N`$. Since $`X_1\ge10^6X`$ and $`B\ge10^6X_1`$, we have $`B\ge10^{12}X\ge10`$. The modulus $`N_0`$ divides the positive integer $`2(d_P+1)`$ and is divisible by $`18480`$. Thus $`N_0\ge18480`$, and the formula for $`c`$ gives $`c\ge N_0`$. Admissibility also gives $`10^{12}c\le\log B\le X/100`$.

Set $`T=\mathrm{tower\,degree}(s_D)`$ and $`N_1=N_0T`$. The [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) give $`e^{11X}\le T\le e^{11X+(\log B)/5}`$. Using $`\log N_0\le c\le X/10^{14}`$ gives

```math
\log N_1\le c+11X+\tfrac15\log B<12X\le B.
```

Hence $`N_1\le b\le xb`$. By [Definition A.362](../definitions/grh_budget.md), $`a=\mathrm{round\,up}_D(xb)`$. The closed interval bound for rounding up to a multiple of $`N_1`$ [↗](grh_round_up_mem_icc.md) applies with $`F=xb=e^{X+B}`$ and lower exponent $`X+B`$. It gives $`xb\le a\le xb+N_1\le2xb\le e\,xb`$. Thus $`a\ge1`$ and $`a`$ has lower exponent $`B+X`$ and upper exponent $`B+X+1`$. Also $`\log a\le B+X+1\le2B`$, and $`m\le2e^{X/2}\le e^{X/2+2}`$.

Let $`\Phi`$ be the set of infinite places of $`E_D`$, let $`\mathcal T=\mathrm{Tops}`$, and put $`t=|\mathcal T|\le f=|\Phi|`$. Applying [Lemma A.368](grh_card_infinite_place_e.md) to $`E_D=E(P,s_D)`$ gives $`f=T\varphi(N_0)`$. The units modulo $`N_0`$ include $`1`$ and form a subset of the $`N_0`$ residue classes, so $`1\le\varphi(N_0)\le N_0\le e^c`$. Thus $`f\ge e^{11X}>0`$ and $`t\le e^{11X+(\log B)/5+c}`$. Write $`g=g_{\mathrm{lev}}(D)`$ and $`\rho=\mathrm{rd}_{E_D}`$. The two prime intervals give $`e^{20B}\le g\le e^{22B}`$. Part 2 of the [root-discriminant bound](grh_has_log_bound_index_types.md) gives $`0<e^{10X}\le\rho\le e^{12X}`$. Define

```math
\overline w=\frac{1}{f}\sum_{v\in\Phi}\log(w^{\mathrm{nom}}(v)),
\qquad G=\log\frac{g\rho}{2\pi}.
```

The nominal weights are positive because $`a\ge1`$ and $`x,x_1>0`$. With $`\ell=C_{\mathrm{CS}}(d_P)`$ and $`\Omega=e^\ell 2\pi/\rho`$, we have $`\log(\Omega/g)=\ell-G`$. Put $`J=\mathrm{jet\,size}_D(a)`$ and $`A=\mathrm{Ask}_{\mathrm{main}}`$. The jet size in [Definition A.707](../definitions/grh_main_height.md) gives $`J=\log(a!)-a(\ell-G)`$, and the main ask is $`A=a(\log a-1-\ell-\overline w)`$. Hence

```math
J-A=\log(a!)-a\log a+a+a(\overline w+G).
```

For each integer $`1\le j<a`$, concavity of $`\log`$ gives $`\int_j^{j+1}\log u\,du\ge(\log j+\log(j+1))/2`$. Summing, with an empty sum when $`a=1`$, yields

```math
a\log a-a+1=\int_1^a\log u\,du\ge\log(a!)-\tfrac12\log a.
```

Consequently $`J-A\le a(\overline w+G)+1+\tfrac12\log a`$.

Let $`N=N_{\mathrm{lev}}`$. The lower endpoint of the prime window in [Lemma A.307](grh_log_n_mem_window.md) and the formula for the level target in [Definition A.304](../definitions/grh_log_level_target.md) give

```math
\log N\ge m\overline w+(m-1)G-\tfrac{15}{2}B
=m(\overline w+G)-\bigl(G+\tfrac{15}{2}B\bigr).
```

For $`\tau\in\mathcal T`$, put $`A_\tau=\mathrm{prime\,sum}_D(a,\tau)`$. [Definition A.710](../definitions/grh_remainder.md) gives $`R=\mathrm{remainder}(D)=\sum_{\tau\in\mathcal T}(A_\tau-A)`$, so $`\sum_{\tau\in\mathcal T}(J-A_\tau)=t(J-A)-R`$. The column rank is $`k_D^{\mathrm{col}}=\max\{r_D+1-m_D,0\}`$, and the defining sum for $`\mathcal U(D)`$ in the main height is the directional cost of [Definition A.379](../definitions/grh_dir_cost.md). Thus $`H=h_{\mathrm{main}}(D)=m k_D^{\mathrm{col}}\mathrm{cost}_{\mathrm{dir}}(D)`$. The height-per-row formula in [Definition A.380](../definitions/grh_height_per_row.md) and the notation of [Lemma A.395](grh_weyl_norm_sq_bmu_le.md) give

```math
h_{0,D}=h_{0,\mathrm{row}}(D)=H-mR+t\bigl(m(J-A)-a\log N\bigr).
```

Multiply the upper bound for $`J-A`$ by $`m\ge0`$ and the lower bound for $`\log N`$ by $`-a`$. Adding gives

```math
m(J-A)-a\log N
\le m\bigl(1+\tfrac12\log a\bigr)+a\bigl(G+\tfrac{15}{2}B\bigr).
```

Put $`Q=g\rho/(2\pi)`$. Since $`1\le2\pi\le e^6`$, the bounds on $`g`$ and $`\rho`$ give $`Q`$ lower exponent $`20B+10X-6`$ and upper exponent $`22B+12X`$. For both $`Q`$ and $`a`$, the upper exponent and the negative of the lower exponent are at most $`23B`$, since $`12X\le B`$ and $`B\ge10`$. As $`23B-99B<99+\log B`$, the logarithm rule in part 18 of the [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md) gives upper exponent $`100+\log B`$ for both $`G`$ and $`\log a`$.

Dividing by $`2`$ preserves an upper exponent, and $`15B/2\le e^{15+\log B}`$. The addition rule gives upper exponent $`101+\log B`$ for both $`1+\tfrac12\log a`$ and $`G+\tfrac{15}{2}B`$. Since $`X/2+2\le B+X+1`$, the product and addition rules give

```math
11X+\tfrac15\log B+c+(B+X+1)+(102+\log B)
```

as an upper exponent for $`t\bigl[m(1+\tfrac12\log a)+a(G+\tfrac{15}{2}B)\bigr]`$. This is an absolute-value upper bound and also holds when $`t=0`$. The lower bounds for $`f`$ and $`a`$, and $`B>0`$, give lower exponent $`11X+(B+X)+3\log B`$ for $`faB^3`$. The latter exponent exceeds the former by $`\tfrac95\log B-c-103>0`$, because $`\log B\ge10^{12}c`$ and $`c\ge18480`$. [Lemma A.343](grh_le_of_has_log_bound.md) bounds the residual term by $`faB^3`$. The height identity and $`t\ge0`$ now give $`h_{0,D}\le H-mR+fa(\log b)^3`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L48-L70)

```lean
/-- The height per row h₀ = `Data.heightPerRow` is at most h_main − m·rem + fa log³ b, with
h_main = `Data.mainHeight` and rem = `Data.remainder`.

Choice of the level prime. -/
lemma Data.heightPerRow_le : D.heightPerRow ≤ D.mainHeight - D.m * D.remainder + D.budget := by
  set w := (∑ τ, (D.nominalWeight τ).log) / D.f
  set G := (D.gProd * D.rootDisc / (2 * π)).log with hG
  have stirling : log D.a.factorial ≤ D.a * log D.a - D.a + (1 + log D.a / 2) := by
    have S := log_stirlingSeq'_antitone D.a.pred.zero_le
    simp [log_stirlingSeq_formula, log_div, log_mul, log_sqrt, (HasLogBound.pos D).ne',
      (D.nat_le_of_hasLogBound : 1 ≤ D.a)] at S
    bound
  have excess : D.jetSize D.a - D.mainAsk ≤ D.a * (w + G) + (1 + log D.a / 2) := by
    simp [jetSize, mainAsk, hG, bigOmega, log_div, log_mul, (HasLogBound.pos D).ne']
    bound
  -- the left side is `logLevelTarget`
  have level : D.m * (w + G) - (G + 15 / 2 * D.logB) ≤
    log D.N := by grind [D.log_N_mem_window.1, logLevelTarget]
  calc D.heightPerRow = D.mainHeight - D.m * D.remainder + #_ *
      (D.m * (D.jetSize D.a - D.mainAsk) - D.a * log D.N) := by
        simp [heightPerRow, mainHeight, remainder]
        ring
    _ ≤ D.mainHeight - D.m * D.remainder + #D.tops * (D.m * (_ + (1 + log D.a / 2)) -
        D.a * (_ - (G + _))) := by bound
    -- `m a (w + G)` cancels
    _ = _ + #D.tops * (D.m * (1 + log D.a / 2) + D.a * (G + 15 / 2 * D.logB)) := by ring
    _ ≤ _ := add_le_add_right D.le_of_hasLogBound _
```
