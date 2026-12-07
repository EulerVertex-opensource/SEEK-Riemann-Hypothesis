---
type: lemma
title: "Mean-square bound for Gaussian theta series twisted by Jacobi symbols"
status: draft
source:
  kind: note
depends_on: [grh_norm_sum_jacobi_sym_le]
uses_definitions: [grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_sq_gaussianTheta_jacobiSym_le"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "91-127"
  statement_hash: "10dcde86d2f7"
  proof_hash: "60bfe02b5ab4"
---

## Statement

For each $`j\in\{0,1\}`$ and each real $`\eta>0`$, there exists $`C\in\mathbb R`$ such that, for every real $`T>0`$, every real $`t\ge T^{-1}`$, every $`X\in\mathbb N`$ with $`X\le T^2`$, and every $`c\colon\mathbb N\to\mathbb C`$ satisfying $`|c(n)|\le1`$ for all $`n\in\mathbb N`$, one has

```math
\sum_{v=1}^{X}\left|\sum_{n=1}^{\infty} c(n)\left(\frac{-v}{n}\right)(nt)^j e^{-\pi(nt)^2}\right|^2
\le C T^2 t^{-1-2\eta}.
```

Here $`\left(\frac{a}{n}\right)`$ denotes the integer-valued Jacobi symbol with integer numerator $`a`$ and natural denominator $`n`$, and the inner sum, the [Gaussian theta series](../definitions/grh_gaussian_theta.md) $`\theta_{j,c'}(t)`$ with coefficients $`c'(n)=c(n)\left(\frac{-v}{n}\right)`$, runs over all positive integers, including even denominators. The bound $`X\le T^2`$ uses the real value of $`X`$. For $`X=0`$, the outer sum is empty.

## Proof

Fix $`j`$ and $`\eta`$, and let $`g_j(x)=x^j e^{-\pi x^2}`$ be the Gaussian monomial. By the exponential bound for Gaussian monomials, $`|g_j(x)|\le 3e^{-2x}`$ for $`x\ge0`$. For any real $`\ell>0`$ and $`x>0`$, the inequality $`\log(x/\ell)\le x/\ell`$ gives $`(x/\ell)^\ell\le e^x`$. Consequently,

```math
|g_j(x)|\le 3\ell^\ell x^{-\ell}.
```

Set $`s=\tfrac12+\eta`$, $`r=\tfrac32+\eta`$, $`A=3s^s`$, and $`B=3r^r`$. Also set $`P=\sum_{n\ge1}n^{-2s}`$ and $`Q=\sum_{n\ge1}n^{-1-\eta/2}`$. Both sums are finite by the $`p`$-series test, since $`2s=1+2\eta>1`$ and $`1+\eta/2>1`$.

Now take $`T,t,X,c`$ satisfying the hypotheses. Since $`t\ge T^{-1}>0`$ and $`\left|\left(\frac{a}{n}\right)\right|\le1`$, each inner series is absolutely convergent by comparison with $`\sum_{n\ge1}3e^{-2nt}`$. The product of each series with its complex conjugate is therefore an absolutely convergent double series. Summing over the finitely many $`v`$ and using multiplicativity of the Jacobi symbol in the denominator, the left-hand side is

```math
\sum_{n,m\ge1} c(n)\overline{c(m)}g_j(nt)g_j(mt)\,S_X(nm),
\qquad S_X(d)=\sum_{v=1}^{X}\left(\frac{-v}{d}\right).
```

Here the Gaussian factors and Jacobi symbols are real, so conjugation only affects the coefficient. The triangle inequality and $`|c(n)|\le1`$ bound this expression by $`\sum_{n,m\ge1}|g_j(nt)g_j(mt)|\,|S_X(nm)|`$.

First consider pairs $`(n,m)`$ for which $`knm`$ is a square for some $`k\in\{1,2\}`$. We have $`|S_X(nm)|\le X\le T^2`$, so each such pair contributes at most $`A^2T^2t^{-2s}(nm)^{-s}`$. For a fixed $`k`$, suppose $`knm=w^2`$ with $`w\ge1`$. Put $`d=\gcd(kn,w)`$ and write $`kn=db`$, $`w=du`$, with $`b,u`$ positive and coprime. The equality $`knm=w^2`$ gives $`bm=du^2`$. Since $`b`$ is coprime to $`u^2`$, Euclid’s lemma gives $`b\mid d`$. Writing $`d=ab`$ yields $`kn=ab^2`$ and $`m=au^2`$. Thus every pair for this $`k`$ is represented by a positive triple $`(a,b,u)`$ with $`k\mid ab^2`$, via $`(n,m)=(ab^2/k,au^2)`$. On such a triple, $`(nm)^{-s}=k^s(abu)^{-2s}`$. Each triple determines a single pair, so counting all representing triples bounds the sum over pairs from above. Dropping the divisibility restriction and summing over both $`k`$ gives a bound for the total contribution of these pairs of

```math
A^2T^2t^{-2s}\sum_{k\in\{1,2\}} k^s\sum_{a,b,u\ge1}(abu)^{-2s}
= A^2(1+2^s)P^3 T^2 t^{-1-2\eta}.
```

For the remaining pairs, $`nm>0`$ and both $`nm`$ and $`2nm`$ are nonsquares. The [Pólya–Vinogradov bound for Jacobi sums with negative numerators](grh_norm_sum_jacobi_sym_le.md) gives $`|S_X(nm)|\le 2\sqrt{nm}\,(1+\log(nm))`$. Applying the Gaussian bound with exponent $`r`$ gives

```math
|g_j(nt)g_j(mt)|\,|S_X(nm)|
\le 2B^2 t^{-3-2\eta}(nm)^{-1-\eta}\log(e\,nm).
```

Applying $`\log y\le y`$ at $`y=(e\,nm)^{\eta/2}`$ gives $`\log(e\,nm)\le (2/\eta)e^{\eta/2}(nm)^{\eta/2}`$. Also, $`t\ge T^{-1}`$ implies $`t^{-2}\le T^2`$. Substituting these bounds, using $`e^{\eta/2}\le e^\eta`$, and summing over all positive $`n,m`$ bounds the contribution of the remaining pairs by

```math
\frac{4B^2 e^\eta}{\eta}\,Q^2 T^2 t^{-1-2\eta}.
```

Adding the two estimates proves the claim with $`C=A^2(1+2^s)P^3+4B^2e^\eta Q^2/\eta`$, chosen independently of $`T,t,X,c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L91-L127)

```lean
/-- Mean value estimate. For j ≤ 1, η > 0, t ≥ 1/T > 0, X ≤ T² and |c| ≤ 1: ∑_{1 ≤ v ≤ X} |∑_{n
≥ 1} c(n) (−v/n) g(nt)|² ≤ C T² t^{−1−2η}, with g = `gaussianMonomial` j and C = C(j, η). -/
lemma sum_sq_gaussianTheta_jacobiSym_le (hη : 0 < η) : ∃ C, ∀ T > (0 : ℝ), ∀ t ≥ T⁻¹,
    ∀ X : ℕ, X ≤ T ^ 2 → ∀ c : ℕ → ℂ, (∀ n, ‖c n‖ ≤ 1) → ∑ v ∈ Ioc 0 X,
    ‖gaussianTheta j (fun n ↦ c n * J(-v | n)) t‖ ^ 2 ≤ C * (T ^ 2 * t ^ (-1 - 2 * η)) := by
  have b v m : ‖(J(v | m) : ℂ)‖ ≤ 1 := mod_cast by grind [trichotomy]
  have R l (hl : 0 < l) : ∃ C > 0, ∀ x > 0, |gaussianMonomial j x| ≤ C * x ^ (-l : ℝ) :=
    ⟨3 * l ^ l, by bound, fun x hx ↦ (norm_gaussianMonomial_le hx.le).trans (by
    have := log_le_self (div_pos hx hl).le
    simp (disch := positivity) [← log_le_log_iff, le_div_iff₀] at *; linarith)⟩
  obtain ⟨⟨A, _, hA⟩, ⟨B, _, hB⟩, Z, w⟩ := R (1 / 2 + η) (by bound), R (3 / 2 + η) (by bound),
    summable_pnat_iff_summable_nat.2 (summable_nat_rpow.2 (by bound : -1 - η / 2 < _)).norm,
    (fun v ↦ v.mul_norm (v.mul_norm v)) (summable_nat_rpow.2 (by bound : 2 * -(1 / 2 + η) < _)).norm
  -- the majorant: a sum over the triples `(a, b, u)` with `k n = a b²`, `m = a u²`, and a product
  refine ((summable_sum (s := {1, 2}) fun (k : ℕ+) _ ↦ ((w.hasSum.tsum_fiberwise fun (a, b, u) ↦
    ((b * (b * a) / k).toPNat', (a * u ^ 2).toPNat')).summable.mul_left (A ^ 2 * k ^ (1 / 2 + η))
    ).norm).add ((Z.mul_norm Z).mul_left ((2 * B) ^ 2 * rexp η / η))).imp
    fun K L T hT t h X hX c hc ↦ ?_
  have ht : 0 < t := by grw [h]; bound
  -- expand the square
  refine .trans (by simpa [mul_conj'] using mod_cast le_norm_self _) ((hasSum_sum
    (s := Ioc 0 X) fun v _ ↦ (fun s ↦ s.hasSum.mul s.hasSum.star (s.norm.mul_norm s.star.norm
    ).of_norm) (@summable_and_norm_gaussianTheta_le j _ t (fun n ↦ mul_one (1 : ℝ) ▸
    norm_mul_le_of_le (hc n) (b (-v) n)) ht).1).norm_le_of_bounded (L.mul_right _) fun (n, m) ↦ ?_)
  conv_lhs => simp [mul_right_comm _ _ (ofReal _), mul_mul_mul_comm _ (Int.cast _), ← Int.cast_mul,
    ← mul_right, ← mul_sum]
  -- if `k n m` is a square, `k = 1` or `2`, the trivial bound; else Pólya–Vinogradov
  obtain ⟨k, i, r, e⟩ | k := em (∃ k ∈ ({1, 2} : Finset ℕ+), IsSquare (k * (n * m) : ℕ))
  obtain ⟨g, p, u, o, s, f, rfl⟩ := exists_coprime' (by simp : 0 < gcd (k * n) r)
  obtain ⟨a, rfl⟩ : p ∣ g := (s.pow_right 2).dvd_mul_left.1 ⟨m, Nat.mul_left_cancel o (by grind)⟩
  map_tacs [grw +useKAbstract [hc, hc, hA, hA, norm_sum_le_of_le _ fun _ _ ↦ b .., show ∑ _ ∈ _, _ ≤
    T ^ 2 by simpa, ← norm_nonneg, ← single_le_sum _ i, ← le_norm_self, ← Summable.le_tsum (by apply
    w.subtype) ⟨(a, p, u), by simp [← f, show a * u ^ 2 = m from Nat.mul_left_cancel (mul_pos o o)
    (by grind)]⟩, ← mul_rpow, ← mul_rpow, rpow_mul, show _ ^ (2 : ℝ) = (k * (n * m) : ℝ) by
    rify at e; simp; grind]; (simp at k; grw +useKAbstract [hc, hc, hB, hB,
    norm_sum_jacobiSym_le _ k.1
    k.2, show 1 + _ = (rexp 1 * (n * m)).log by simp, log_le_rpow_div (ε := η / 2), ← sum_nonneg])]
  all_goals simp (disch := positivity) [← log_le_log_iff, mul_nonneg] <;>
    linarith [T.log_inv, log_le_log (by bound) h]
```
