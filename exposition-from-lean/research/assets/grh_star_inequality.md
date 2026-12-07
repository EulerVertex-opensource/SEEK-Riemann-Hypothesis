---
type: lemma
title: "The star inequality for the weighted prime-sum remainder"
status: draft
source:
  kind: note
depends_on: [grh_exists_family_covolume_sq_le, grh_finrank_rows_ne_zero, grh_abs_main_height_add_remainder_le, grh_has_log_bound_pos, grh_integral_forms_long, grh_le_of_has_log_bound, grh_card_infinite_place_e, grh_round_up_mem_icc, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_gap_signs_y_param_w, grh_principal_forms_finite_dim, grh_lt_d]
uses_definitions: [grh_data_2, grh_remainder, grh_budget, grh_row_dim, grh_main_height, grh_data_b, grh_data_x_2, grh_parameters_2, grh_tops, grh_data_prime_sum, grh_main_ask, grh_data_rows, grh_space_y, grh_index_le, grh_data_theta, grh_parameters_c]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "star_inequality"
  module: "New.Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Main.lean"
  lines: "121-145"
  statement_hash: "b88cfcff4ea3"
  proof_hash: "945d1e63e03f"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ over $`P`$, set $`x=\exp(\log x^{(D)})`$ and $`b=\exp(\log b_D)`$. Let $`a`$ be the least natural multiple of $`N_1(s_D)`$ at least $`xb`$, and let $`f`$ be the number of infinite places of the number field $`E_D`$. Write $`\mathcal B=fa(\log b)^3`$ for the budget and

```math
R=\sum_{\tau\in \mathrm{Tops}}\bigl(\mathrm{prime\,sum}_D(a,\tau)-\mathrm{Ask}_{\mathrm{main}}\bigr)
```

for the remainder, where the sum is over the infinite places whose class is $`1`$ modulo $`N_0`$. Then, with the natural number $`m=m_D`$ viewed as a real number,

```math
mR\le (\log b)^2\mathcal B.
```

## Proof

Fix $`P`$ and $`D`$. Put $`\xi=\log x^{(D)}`$, $`\beta=\log b_D=\log b`$, $`H=h_{\mathrm{main}}`$, $`L=\beta\mathcal B`$, and $`h_{\mathrm{cov}}=H-mR+L`$. The power condition on $`m`$ in the definition of admissible data (Definition 2.11 of the paper) gives $`s_D=22(e+1)`$ for some $`e\in\mathbb N`$, and the exponent condition gives $`s_D\le 32\xi`$. Hence $`\xi\ge 11/16`$. The two successive factors of $`10^6`$ in the scale conditions give $`\beta\ge 10^{12}\xi>25`$.

By [Lemma A.368](grh_card_infinite_place_e.md) at $`s=s_D>0`$,

```math
f=3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}\varphi(N_0)\ge 2^{s_D}.
```

Indeed, $`N_0`$ divides $`2(d_P+1)>0`$, where $`d_P`$ is the prime of $`P`$, so $`N_0>0`$ and $`\varphi(N_0)\ge1`$. Admissibility gives $`2^{s_D}=m^{22}`$ and $`m\ge\exp(\xi/2)`$, hence $`f\ge\exp(11\xi)`$. Rounding up gives $`a\ge xb=\exp(\beta+\xi)`$.

Put $`\eta=\log\beta`$. Since $`\beta>0`$, $`\beta^3=\exp(3\eta)`$. Multiplying the lower bounds for $`f`$, $`a`$, and $`\beta^3`$ gives logarithmic lower exponent $`\beta+12\xi+3\eta`$ for $`\mathcal B`$. Multiplication by $`\beta=\exp(\eta)`$ gives lower exponent $`\beta+12\xi+4\eta`$ for $`L`$, so [Lemma A.378](grh_has_log_bound_pos.md) gives $`L>0`$. Since $`m\ge 0`$, [Lemma A.711](grh_abs_main_height_add_remainder_le.md) yields

```math
-h_{\mathrm{cov}}=-H+mR-L\le |H|+m|R|\le b^2x^{99}.
```

Let $`d=\dim_{\mathbb C}(\mathcal R_D)`$. The gap lemma for the initial row signs gives the required weight gap for the doubled row parameter at every infinite place. The finite-dimensionality theorem for principal forms therefore applies on the framed space $`Y^{(D)}(0)`$, and its subspace $`\mathcal R_D`$ is finite-dimensional. By [Lemma A.692](grh_finrank_rows_ne_zero.md), $`d>0`$. Apply [Lemma A.719](grh_exists_family_covolume_sq_le.md) to obtain a natural number $`n`$, a complex linearly independent family $`y`$ of rows indexed by $`\{0,\ldots,n-1\}`$, and a real number $`\delta`$ such that $`y`$ has integrality index at most $`\delta`$, with

```math
(1-4/b^2)d\le n,\qquad \delta\le 5d\log(1+b^2)\mathcal B.
```

For every field automorphism $`\sigma`$ of $`\mathbb C`$, the squared covolume of $`\Theta_1\circ y`$ at $`\sigma`$ is at most $`\exp(nh_{\mathrm{cov}})`$, where $`\Theta_1`$ is the lift associated with $`D`$ for the trivial twist. Linear independence gives $`n\le d`$, so $`0\le d-n\le 4d/b^2`$.

Apply [Lemma A.709](grh_integral_forms_long.md) with this family, the index condition, and the covolume exponent $`V=nh_{\mathrm{cov}}`$. This gives $`d(H-3L)\le nh_{\mathrm{cov}}+2\delta`$. Rewrite $`nh_{\mathrm{cov}}=dh_{\mathrm{cov}}+(d-n)(-h_{\mathrm{cov}})`$. Because $`d-n\ge 0`$, the bound on $`-h_{\mathrm{cov}}`$ gives $`(d-n)(-h_{\mathrm{cov}})\le (d-n)b^2x^{99}`$. The factor $`b^2x^{99}`$ is nonnegative, so the upper bound on $`d-n`$ gives $`(d-n)b^2x^{99}\le 4dx^{99}`$, using $`b>0`$ to cancel $`b^2`$. Together with the bound on $`\delta`$, this gives

```math
d(H-3L)\le d\bigl(h_{\mathrm{cov}}+4x^{99}+10\log(1+b^2)\mathcal B\bigr).
```

Divide by $`d>0`$, substitute $`h_{\mathrm{cov}}=H-mR+L`$, and cancel $`H`$ to get

```math
mR\le 4L+4x^{99}+10\log(1+b^2)\mathcal B.
```

Let $`c`$ be the fixed real parameter constant of Definition 2.2 of the paper. The parameter conditions give $`d_P>64`$, and $`c\ge2d_P+6`$ since the other summands are nonnegative. Thus $`c\ge64`$, and the first scale inequality gives $`\eta\ge10^{12}c>0`$.

The scale bounds give logarithmic upper exponents $`11\xi+\eta/5+c`$ for $`f`$ and $`\beta+\xi+1`$ for $`a`$. Adding these and the upper exponent $`3\eta`$ for $`\beta^3`$ gives the upper exponent

```math
U=\beta+12\xi+\tfrac{16}{5}\eta+c+1
```

for $`\mathcal B`$. The lower exponent for $`\beta^2\mathcal B`$ is $`\beta+12\xi+5\eta`$.

Since $`b=\exp(\beta)`$ and $`\beta>25`$, the sum rule gives upper exponent $`2\beta+1`$ and lower exponent $`2\beta`$ for $`1+b^2`$. The logarithm rule gives upper exponent

```math
\max\bigl\{99+\eta,\ \max\{2\beta+1,-2\beta\}-99\beta\bigr\}+1=100+\eta
```

for $`\log(1+b^2)`$, since $`1-97\beta<0`$. The three terms in the bound for $`mR`$ then have upper exponents $`4+\eta+U`$, $`4+99\xi`$, and $`110+\eta+U`$, respectively. As $`99\xi\le\beta+12\xi\le U+\eta`$, the sum rule gives upper exponent $`5+\eta+U`$ for the first two terms together and $`111+\eta+U`$ for the full sum.

The lower exponent for $`\beta^2\mathcal B`$ exceeds this last upper exponent by $`\tfrac45\eta-c-112>0`$, using $`\eta\ge10^{12}c`$ and $`c\ge64`$. By [Lemma A.343](grh_le_of_has_log_bound.md), the sum is at most $`\beta^2\mathcal B`$, proving $`mR\le\beta^2\mathcal B`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L121-L145)

```lean
/-- The main inequality for admissible data D: m·rem ≤ (log b)²·𝓑, where rem is the remainder
`Data.remainder` and 𝓑 = f·a·(log b)³ is `Data.budget`.

The inequality (⋆): upper bound for weighted non-split primes. -/
lemma star_inequality {P} {D : Data P} : D.m * D.remainder ≤ D.logB ^ 2 * D.budget :=
  D.exists_family_covolumeSq_le.elim fun n ⟨y, i, big, ⟨δ, index, I⟩, short⟩ ↦ by
  have d0 : (0 : ℝ) < D.rowDim := mod_cast D.finrank_rows_ne_zero.pos
  -- `d` is the dimension, `L = f a log⁴ b` the unit of error, `exp h` the bound per form
  set d := (D.rowDim : ℝ)
  set L := D.logB * D.budget
  set h := D.mainHeight - D.m * D.remainder + L with def_h
  have crude : -h ≤ D.b ^ 2 * D.x ^ 99 := by
    grw [def_h, ← abs_mainHeight_add_remainder_le, ← neg_le_abs, ← le_abs_self,
      ← (HasLogBound.pos D : 0 < L)]
    simp
  have both : d * (D.mainHeight - 3 * L) ≤ d * (D.mainHeight - D.m * D.remainder + L + 4 *
    D.x ^ 99 + 10 * log (1 + D.b ^ 2) * D.budget) := calc
    _ ≤ d * h + (d - n) * -h + 2 * δ := (integral_forms_long i big I short).trans_eq (by ring)
                    -- the missing dimensions are a share `4 / b²`, and the index is small
    _ ≤ d * h + 4 / D.b ^ 2 * d * (D.b ^ 2 * D.x ^ 99) + 2 *
      (5 * d * log (1 + D.b ^ 2) * D.budget) := by
      grw [crude, index, show d - n ≤ 4 / D.b ^ 2 * d by linarith]
      exact sub_nonneg.2 (mod_cast Fintype.card_fin n ▸ i.fintype_card_le_finrank : (n : ℝ) ≤
        D.rowDim)
    _ = _ := by rw [def_h]; field [exp_ne_zero]
  -- divide by `d`; `h_main` cancels
  calc D.m * D.remainder ≤ 4 * L + 4 * D.x ^ 99 + 10 * log (1 + D.b ^ 2) * D.budget := by
        linarith [le_of_mul_le_mul_left both d0]
    _ ≤ _ := D.le_of_hasLogBound
```
