---
type: lemma
title: "Tate integral of a finite Hecke character of given type"
status: draft
source:
  kind: note
depends_on: [lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal]
uses_definitions: [grh_euler_prod_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsHeckeOfType.tate_integral"
  module: "Lib.ClassField.HeckeL.HeckeContinuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/HeckeContinuation.lean"
  lines: "59-97"
---

## Statement

Let $`K`$ be a number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, let $`n`$ assign an integer $`n_w`$ to each infinite place, and let $`\psi\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ be a group homomorphism that is the finite part of a Hecke character of type $`n`$: $`\ker\psi`$ is open, and for every $`x\in K^\times`$, with $`x_f`$ its diagonal finite idele,

```math
\psi(x_f)\prod_w\Bigl(\frac{\Phi_w(x)}{|\Phi_w(x)|}\Bigr)^{n_w}=1 .
```

Write $`v_w`$ for the valuation at a finite place $`w`$, $`\widehat{\mathcal O}_K`$ for the integral finite adeles, and $`U=(\mathbb A_{K,f}^{\mathrm{int},\varnothing})^\times`$ for the group of finite ideles that are units at every finite place. Let $`S`$ be a set of finite places, let $`f\colon\mathbb A_{K,f}^\times\to\mathbb C`$, let $`V\subseteq\mathbb A_{K,f}^\times`$ be open with $`1\in V`$, and let $`\mu`$ be a Haar measure on $`\mathbb A_{K,f}^\times`$. Assume:

1. if $`f(x)\ne0`$, then $`v_w(x_w)\le1`$ for every $`w\notin S`$ and $`v_w(x_w)=1`$ for every $`w\in S`$;
2. $`f(u)\psi(u)=\mathbf 1_V(u)`$ for every $`u\in U`$;
3. if $`x,y\in\mathbb A_{K,f}^\times`$ both lie in $`\widehat{\mathcal O}_K`$ and $`y_w=x_w`$ for every $`w\in S`$, then $`f(y)=f(x)`$.

Then $`\kappa=\mu(U\cap V)`$, taken as a real number, is nonzero, and for every real $`s>1`$ the function $`Z(x)=f(x)\psi(x)|x|_{\mathbb A_f}^s`$, with $`|\cdot|_{\mathbb A_f}`$ the finite idele absolute value, is $`\mu`$-integrable with

```math
\int Z\,d\mu=L(\psi^S,s)\,\kappa,
```

where $`\psi^S`$ is the [Hecke coefficient function](../definitions/grh_hecke_coeff.md) of $`\psi`$ away from $`S`$, and $`L(\psi^S,s)`$ is its [Euler product](../definitions/grh_euler_prod_2.md).

## Proof

We split the integral according to the ideal of the integrand's argument. Each piece is a translate of $`\mathbf 1_{U\cap V}`$, weighted by the Dirichlet coefficient of that ideal, and summing them gives the Euler product.

**Notation.** For $`x\in\mathbb A_{K,f}^\times`$ let $`d(x)=\prod_w w^{\mathrm{ord}_w(x_w)}`$ be its fractional ideal, where $`\mathrm{ord}_w`$ is the normalized additive valuation, so that $`v_w(x_w)\le1`$ means $`\mathrm{ord}_w(x_w)\ge0`$. Then $`|x|_{\mathbb A_f}=N(d(x))^{-1}`$, and $`x\in U`$ exactly when $`d(x)=\mathcal O_K`$. For each finite place $`w`$ let $`\varpi_w`$ be the chosen uniformizer of $`K_w`$ and $`[\varpi_w]`$ the finite idele with component $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere. The Hecke coefficients are $`a(w)=\psi([\varpi_w])`$ for $`w\notin S`$ and $`a(w)=0`$ for $`w\in S`$. For a nonzero integral ideal $`I`$ put

```math
\chi(I)=\prod_w a(w)^{\mathrm{ord}_w I},\qquad t_I=\prod_w[\varpi_w]^{-\mathrm{ord}_w I}\in\mathbb A_{K,f}^\times .
```

**Claim 1.** $`|\psi(x)|=1`$ for every $`x\in\mathbb A_{K,f}^\times`$; in particular $`|a(w)|\le1`$ and $`|\chi(I)|\le1`$.

*Proof.* Let $`W=\{x:|\psi(x)|=1\}`$, a subgroup containing the open subgroup $`\ker\psi`$, hence open. For $`x\in K^\times`$, taking absolute values in the type condition gives $`|\psi(x_f)|=1`$, so $`W`$ contains the diagonal image of $`K^\times`$. Such a subgroup has finite index. It contains a subgroup $`\prod_{w\in T}(1+w^{k}\mathcal O_w)\times\prod_{w\notin T}\mathcal O_w^\times`$ with $`T`$ finite and $`k`$ a positive integer. The index of $`K^\times U`$ in $`\mathbb A_{K,f}^\times`$ is the class number, finite by [Ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md) and [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md). The index of $`K^\times\prod_{w\in T}(1+w^{k}\mathcal O_w)\prod_{w\notin T}\mathcal O_w^\times`$ in $`K^\times U`$ is at most $`\prod_{w\in T}\#(\mathcal O_w/w^k)^\times`$. If $`N=[\mathbb A_{K,f}^\times:W]`$, then $`|\psi(x)|^N=|\psi(x^N)|=1`$, so $`|\psi(x)|=1`$. $`\square`$

**$`\kappa\ne0`$.** The set $`U\cap V`$ is open and contains $`1`$, and $`U`$ is compact. Hence $`0<\mu(U\cap V)\le\mu(U)<\infty`$, since a Haar measure is positive on nonempty open sets and finite on compact sets.

**Claim 2.** For every $`x\in\mathbb A_{K,f}^\times`$ and every nonzero integral ideal $`I`$,

```math
\mathbf 1_{d(x)=I}\,Z(x)=\chi(I)\,N(I)^{-s}\,\mathbf 1_{U\cap V}(t_Ix).
```

*Proof.* Since $`d(t_Ix)=d(x)I^{-1}`$, we have $`t_Ix\in U`$ exactly when $`d(x)=I`$. If $`d(x)\ne I`$, both sides vanish. Let $`d(x)=I`$. If $`I`$ is divisible by some $`w\in S`$, then $`v_w(x_w)\ne1`$, so $`f(x)=0`$ by hypothesis 1, and $`\chi(I)=0`$; both sides vanish. Otherwise $`I`$ is prime to $`S`$. Put $`u=t_Ix\in U`$. Then $`|x|_{\mathbb A_f}=N(I)^{-1}`$, and $`\psi(x)=\psi(t_I^{-1})\psi(u)=\chi(I)\psi(u)`$, because $`t_I^{-1}=\prod_{w\mid I}[\varpi_w]^{\mathrm{ord}_wI}`$ involves only places outside $`S`$. Both $`x`$ and $`u`$ lie in $`\widehat{\mathcal O}_K`$, since $`I`$ is integral, and they agree at every $`w\in S`$, since $`t_I`$ has component $`1`$ there. So $`f(x)=f(u)`$ by hypothesis 3. By hypothesis 2,

```math
Z(x)=f(u)\psi(u)\,\chi(I)\,N(I)^{-s}=\mathbf 1_V(u)\,\chi(I)\,N(I)^{-s}=\mathbf 1_{U\cap V}(t_Ix)\,\chi(I)\,N(I)^{-s}. \qquad\square
```

**Decomposition of $`Z`$.** If $`d(x)`$ is not integral, then $`v_w(x_w)>1`$ for some $`w`$, and hypothesis 1 gives $`f(x)=0`$. Hence, for every $`x`$,

```math
Z(x)=\sum_{I}\chi(I)\,N(I)^{-s}\,\mathbf 1_{U\cap V}(t_Ix),
```

the sum running over the nonzero integral ideals of $`\mathcal O_K`$, with at most one nonzero term. By translation invariance of $`\mu`$, the term for $`I`$ is integrable with integral $`\chi(I)N(I)^{-s}\kappa`$. The integrals of the absolute values of the terms are at most $`N(I)^{-s}\kappa`$ by Claim 1, and $`\sum_IN(I)^{-s}`$ converges for $`s>1`$; it is the Dedekind zeta function. Hence the series converges in $`L^1(\mu)`$, its sum $`Z`$ is integrable, and

```math
\int Z\,d\mu=\kappa\sum_I\chi(I)\,N(I)^{-s}.
```

**The Euler product.** The function $`\chi`$ is completely multiplicative on nonzero integral ideals and $`|\chi|\le1`$. Unique factorization of ideals and absolute convergence give, for $`s>1`$,

```math
\sum_I\chi(I)N(I)^{-s}=\prod_w\bigl(1-a(w)q_w^{-s}\bigr)^{-1}=\exp\Bigl(-\sum_w\log\bigl(1-a(w)q_w^{-s}\bigr)\Bigr),
```

where $`|a(w)q_w^{-s}|<1`$, so each logarithm is the principal one, and the series of logarithms converges absolutely and locally uniformly on $`(1,\infty)`$. The right-hand side is therefore a continuous function of $`s`$ on $`(1,\infty)`$, and it agrees there with its extension by continuity, which is the [Euler product](../definitions/grh_euler_prod_2.md) $`L(\psi^S,s)`$ attached to the coefficients $`a`$. This proves $`\int Z\,d\mu=L(\psi^S,s)\,\kappa`$.

## Formalization

```lean
lemma tate_integral S (f : _ → ℂ) V μ [Measure.IsHaarMeasure μ] (hV : IsOpen V) (h₂ : 1 ∈ V)
  (h₀ : ∀ x, f x ≠ 0 → (∀ w ∉ S, v (x.1 w) ≤ 1) ∧ ∀ w ∈ S, v (x.1 w) = 1) (h₁ :
  ∀ u ∈ idelesUnitOff ∅, f u * ψ u = if u ∈ V then 1 else 0) (h₃ : ∀ x y, ↑x ∈ Ô K → ↑y ∈ Ô K →
  (∀ w ∈ S, y.1 w = x.1 w) → f y = f x) : μ.real (SetLike.coe (idelesUnitOff ∅) ∩ V) ≠ 0 ∧
  ∀ s > 1, let Z x := f x * ψ x * (finIdeleAbs x ^ s : ℝ)
  Integrable Z μ ∧ ∫ x, Z x ∂μ =
    eulerProd (heckeCoeff ψ S) s * μ.real (SetLike.coe (idelesUnitOff ∅) ∩ V) :=
```
