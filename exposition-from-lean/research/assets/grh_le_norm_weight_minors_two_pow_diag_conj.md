---
type: lemma
title: "Lower bound for weighted principal minors of a unitary conjugate"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_neg, grh_weight_minors_eq_det_zpow_mul_prod, lib_jacobi_complementary_minor, grh_fischer_inequality]
uses_definitions: [grh_weight_minors, grh_two_pow_diag_conj, grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "le_norm_weightMinors_twoPowDiagConj"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "144-170"
  statement_hash: "3547218e9355"
  proof_hash: "13d1ea2d43ad"
---

## Statement

Let $`N`$ be a finite index set, $`h\in\mathbb N`$, $`U\in\mathrm{GL}_N(\mathbb C)`$, $`l,f\colon N\to\mathbb Z`$, $`i,j\in N`$, and $`m\in\mathbb Z`$. Assume $`U^*=U^{-1}`$, that $`f(a)+|m|\le f(c)`$ for every $`a,c\in N`$ with $`l(c)< l(a)`$, and that $`h\le |l(i)-l(j)|`$.

For an invertible matrix $`X`$ on $`N`$, let $`m_l`$ be the [weight-minor function](../definitions/grh_weight_minors.md),

```math
m_l(X)=\prod_{t\in\mathbb Z}\frac{\det X[S_t]}{\begin{cases}\det X,&t\le 0,\\1,&t>0,\end{cases}}\qquad S_t=\{a\in N:t\le l(a)\},
```

where $`X[S_t]`$ is the principal submatrix on $`S_t`$ and the empty principal minor is $`1`$. Only finitely many factors differ from $`1`$. For $`D=\mathrm{diag}(2^{f(a)})_{a\in N}`$, one has

```math
|m_l(D)|\bigl(|U_{ij}|^2 2^m\bigr)^h\le |m_l(U^*DU)|.
```

The powers of $`2`$ use integer exponents, and the outer natural power is $`1`$ when $`h=0`$, including for a zero base.

## Proof

For an integer vector $`g`$ on $`N`$, write $`D_g=\mathrm{diag}(2^{g(a)})_{a\in N}`$ and $`A_g=U^*D_gU`$. For a subset $`S\subseteq N`$, write $`M_X(S)=|\det X[S]|`$. Each $`D_g`$ and $`A_g`$ is positive definite. If $`g\le g'`$ pointwise, then $`D_{g'}-D_g`$ is positive semidefinite, so $`A_{g'}-A_g=U^*(D_{g'}-D_g)U`$ is positive semidefinite. The same order holds after restriction to any principal submatrix. Thus monotonicity of the determinant modulus under positive semidefinite increments gives $`M_{A_g}(S)\le M_{A_{g'}}(S)`$ for every $`S`$. Unitarity also gives $`\det A_g=\det D_g`$ and $`A_g^{-1}=A_{-g}`$.

It suffices to prove the inequality when $`l(j)\le l(i)`$. If $`l(j)>l(i)`$, replace $`(l,f)`$ by $`(-l,-f)`$. Indeed, if $`(-l)(c)<(-l)(a)`$, then $`l(a)< l(c)`$, so the original separation condition gives $`f(c)+|m|\le f(a)`$, or $`(-f)(a)+|m|\le(-f)(c)`$. The absolute gap and the factor $`\beta=|U_{ij}|^2 2^m`$ are unchanged. By [negation of the weight in the weight minors](grh_weight_minors_neg.md), $`m_{-l}(X)=m_l(X^{-1})`$ for invertible $`X`$. Applying this with $`D_{-f}`$ and $`A_{-f}`$ shows that the inequality for the negated vectors is the original one.

Now assume $`l(j)\le l(i)`$. Let $`L=\min_{a\in N}l(a)`$ and $`B=\max_{a\in N}l(a)`$, which exist since $`i\in N`$. By the [finite product formula for weight minors](grh_weight_minors_eq_det_zpow_mul_prod.md), for $`X=D_f`$ or $`X=A_f`$,

```math
|m_l(X)|=|\det X|^L\prod_{L< t\le B}M_X(S_t),
```

with $`t`$ ranging over integers. The determinant prefactors agree. Set $`T=\{t\in\mathbb Z:l(i)-h< t\le l(i)\}`$. Since $`l(i)-h\ge l(j)\ge L`$, this set is contained in the product range and has exactly $`h`$ elements. For each integer $`t`$ with $`L< t\le B`$, define $`\gamma_t=\beta`$ if $`t\in T`$ and $`\gamma_t=1`$ otherwise. To prove the desired inequality, it suffices to prove $`\gamma_t M_{D_f}(S_t)\le M_{A_f}(S_t)`$ at each such $`t`$.

Fix $`t`$ and write $`S=S_t`$ and $`R=N\setminus S`$. The set $`R`$ is nonempty because an index attaining $`L`$ belongs to it. Choose $`c\in R`$ minimizing $`f`$ on $`R`$, put $`d=2^{f(c)}`$, and define $`g(a)=\min\{f(a),f(c)\}`$. For $`a\in R`$, minimality gives $`g(a)=f(c)`$. For $`a\in S`$, we have $`l(c)< t\le l(a)`$, so $`f(a)+|m|\le f(c)`$ and $`g(a)=f(a)`$. It follows that

```math
|\det A_g|=\det D_g=d^{|R|}M_{D_f}(S).
```

Let $`Q=\{j\}`$ when $`t\in T`$ and $`Q=\varnothing`$ otherwise. Then $`Q\subseteq R`$, since $`t\in T`$ implies $`l(j)\le l(i)-h< t`$. [Jacobi's complementary minor identity](../library/horn_matrix_analysis/assets/lib_jacobi_complementary_minor.md) gives $`M_{A_g^{-1}}(Q)=M_{A_g}(N\setminus Q)/|\det A_g|`$. [Fischer's inequality](grh_fischer_inequality.md) for the disjoint sets $`S`$ and $`R\setminus Q`$ bounds the numerator by $`M_{A_g}(S)M_{A_g}(R\setminus Q)`$. Since $`g\le f`$ and $`g\le f(c)`$ pointwise, determinant monotonicity bounds the first factor by $`M_{A_f}(S)`$ and the second by $`d^{|R\setminus Q|}`$: the conjugate of the constant diagonal $`dI`$ is $`dI`$. Consequently,

```math
d^{|Q|} M_{A_g^{-1}}(Q)
\le \frac{d^{|Q|}M_{A_f}(S)d^{|R\setminus Q|}}{d^{|R|}M_{D_f}(S)}
=\frac{M_{A_f}(S)}{M_{D_f}(S)}.
```

When $`Q=\varnothing`$, the left side is $`1=\gamma_t`$. When $`Q=\{j\}`$, the diagonal entry $`(A_g^{-1})_{jj}`$ is a nonnegative real number. Using $`A_g^{-1}=U^*D_{-g}U`$ and keeping the summand with index $`i`$ gives

```math
d M_{A_g^{-1}}(\{j\})
=\sum_{a\in N}|U_{aj}|^2 2^{f(c)-g(a)}
\ge |U_{ij}|^2 2^{f(c)-g(i)}
\ge |U_{ij}|^2 2^m.
```

For the last step, $`t\le l(i)`$ puts $`i`$ in $`S`$, so $`g(i)=f(i)`$ and $`f(c)-g(i)\ge |m|\ge m`$. This proves the desired factor inequality in both cases. Multiplying the nonnegative factor inequalities and using $`\prod_{L< t\le B}\gamma_t=\beta^h`$ proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L144-L170)

```lean
/-- Let u be unitary, l, f integer vectors, m an integer, f_a+|m| ≤ f_c whenever l_c < l_a, and
h ≤ |l_i−l_j|, h natural. Then (|u_ij|² 2^m)^h·|m_l(D)| ≤ |m_l(u*Du)|, where D =
diag(2^{f_a}). -/
lemma le_norm_weightMinors_twoPowDiagConj i j m (hu : uᴴ = u.1⁻¹) (k : ∀ a c, l c < l a →
  f a + |m| ≤ f c) (H : h ≤ |l i - l j|) : ‖weightMinors l (twoPowDiagConj 1 f)‖ *
  (‖u i j‖ ^ 2 * 2 ^ m) ^ h ≤ ‖weightMinors l (twoPowDiagConj u f)‖ := by
  have P {f g p} [DecidablePred p] (h : f ≤
    g) : ‖principalMinor (twoPowDiagConj u f) p‖ ≤ ‖principalMinor (twoPowDiagConj u g) p‖ :=
    norm_det_le_norm_det_of_posSemidef (.submatrix (by simp) _) (.submatrix (M :=
    twoPowDiagConj u g - twoPowDiagConj u f) (by simp [← sub_mul, ← mul_sub, h _]) _)
  have V f : (twoPowDiagConj u f)⁻¹ = twoPowDiagConj u (-f) :=
    inv_eq_left_inv (by simp [mul_assoc, hu, ← mul_assoc (diagonal _)])
  wlog H : l j ≤ l i generalizing l f; convert V f ▸ this (-l) _
  simp +contextual [↓← weightMinors_neg, add_comm, k]; grind
  obtain ⟨⟨a, A⟩, b, B⟩ := @Finite.exists_min _ _ _ ⟨i⟩ _ l, Finite.exists_le l
  rw [show h = #(Ioc (l a) b ∩ Ioc (l i - h) (l i)) by simp [Ioc_inter_Ioc]; grind, ← prod_const]
  simp [weightMinors_eq_det_zpow_mul_prod _ (l a) b, ↓← prod_ite_mem, ← prod_mul_distrib, *,
    mul_zpow, field, -mul_ite]
  gcongr with t; have ⟨c, _⟩ := exists_min_image {k | l k < t} f ⟨a, by grind⟩
  let q k := t ∈ Ioc (l i - h) (l i) ∧ k = j; have := (k · c)
  grw [(?_ : ite .. ≤ ‖principalMinor (twoPowDiagConj 1 (f c)) q‖ * ‖principalMinor (twoPowDiagConj
    u (f ⊓ f c))⁻¹ q‖), jacobi_complementary_minor (by simp), norm_div, fischer_inequality (r :=
    (¬q ·)) (by simp) (fun i ↦ l i < t ∧ ¬q i) (t ≤ l ·), P inf_le_right, P inf_le_left]
  simp [principalMinor_eq_det, ← diagonal_one, ← smul_eq_mul_diagonal, hu, ← diagonal_smul, field,
    sub_ite, ← prod_mul_distrib, apply_ite norm]
  rw [mul_comm, prod_congr rfl]; any_goals grind
  nth_grw 3 [← re_le_norm]; split <;> simp [↓V, q, ‹_›, principalMinor.eq_1, diagonal, mul_apply,
    default, toSquareBlockProp, mul_right_comm _ _⁻¹, conj_mul', ↓re_eq_norm.2, sq]
  grw [← single_le_sum (by bound) (mem_univ i)]; simp [field, mul_assoc, ← zpow_add₀]
  gcongr <;> grind
```
