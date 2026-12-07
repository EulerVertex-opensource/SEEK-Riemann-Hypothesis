---
type: lemma
title: "A factorial bound for the hook number"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hook_number, grh_highest_poly, grh_tableau_poly, grh_minor_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hookNumber_le"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "112-119"
  statement_hash: "680e08efbd16"
  proof_hash: "6642b84ae514"
---

## Statement

Let $`\Phi`$ be a finite set, let $`\kappa:\Phi\to\mathbb N\to\mathbb N`$ and $`N:\Phi\to\mathbb N`$, and let $`L\in\mathbb N`$. Use polynomial variables $`x_{(\tau,r),c}`$ indexed by $`\tau\in\Phi`$, $`0\le r< N(\tau)`$, and $`c\in\mathbb N`$. Over $`\mathbb Z`$, let $`F=f^+_{\kappa,N}`$ be the [highest polynomial](../definitions/grh_highest_poly.md),
```math
F=\prod_{\tau\in\Phi}\prod_{0\le h< N(\tau)}
\left(\det\bigl(x_{(\tau,r),c}\bigr)_{0\le r,c< h}\right)^{\kappa(\tau,h)}.
```
The determinant of a $`0\times0`$ matrix and all empty products are $`1`$. The [hook number](../definitions/grh_hook_number.md) $`H_{\kappa,N}`$ is the integer $`\langle F,F\rangle_F=F(\partial)F(0)`$, the Fock self-pairing of $`F`$. If
```math
\sum_{\tau\in\Phi}\sum_{0\le h< N(\tau)}h\,\kappa(\tau,h)\le L,
```
then
```math
H_{\kappa,N}\le\left(L^L\right)^3,
```
with $`L^L`$ computed in $`\mathbb Z`$. The powers have natural-number exponents, so the right-hand side is $`1`$ when $`L=0`$.

## Proof

Write $`D=\sum_{\tau\in\Phi}\sum_{0\le h< N(\tau)}h\,\kappa(\tau,h)`$. Label the $`\kappa(\tau,h)`$ copies of each determinant separately. In the Leibniz expansion of $`F`$, an index $`p`$ consists of one permutation of $`\{0,\ldots,h-1\}`$ for each copy of a determinant of size $`h`$. There are
```math
M=\prod_{\tau\in\Phi}\prod_{0\le h< N(\tau)}(h!)^{\kappa(\tau,h)}
```
such indices, since the permutations are chosen independently. A size-zero determinant has one permutation of the empty set. The term indexed by $`p`$ is $`\varepsilon_p x^{\alpha_p}`$, where $`\varepsilon_p\in\{-1,1\}`$ is the product of the permutation signs. Each selected term from a determinant of size $`h`$ contributes exactly $`h`$ variable factors, counted with multiplicity. Thus every $`\alpha_p`$ has total degree $`D`$. This expansion keeps distinct indices even when they give the same monomial.

For a finitely supported exponent vector $`\alpha`$, put $`\alpha!=\prod_v\alpha(v)!`$, where the product is over its support. By the Fock pairing of a monomial with a polynomial, the pairing of $`x^\alpha`$ with $`x^\beta`$ is $`\alpha!`$ if $`\alpha=\beta`$ and is $`0`$ otherwise. Applying bilinearity to the two copies of the determinant expansion gives
```math
H_{\kappa,N}
=\sum_{\substack{(p,q)\\\alpha_p=\alpha_q}}
\varepsilon_p\varepsilon_q\,\alpha_p!.
```

For any finite list of block sizes $`b_i`$ with sum $`D`$, independently permuting the points of each block gives an injection into the permutations of their disjoint union. Hence $`\prod_i b_i!\le D!`$. Applying this to the nonzero entries of $`\alpha_p`$ gives $`\alpha_p!\le D!`$. Applying it to the list containing one block of size $`h`$ for each labelled determinant copy gives $`M\le D!`$. The argument also covers empty blocks and $`D=0`$. Each summand in the pairing is at most $`D!`$, and there are at most $`M^2`$ ordered pairs. Therefore
```math
H_{\kappa,N}\le M^2 D!\le (D!)^3.
```

Since $`D\le L`$, extending the factorial product by the factors from $`D+1`$ through $`L`$ gives $`D!\le L!`$. For $`L\ge1`$, each of the $`L`$ factors in $`L!`$ is at most $`L`$, so $`L!\le L^L`$. For $`L=0`$ this inequality is $`1\le1`$. Viewing the bounds in $`\mathbb Z`$ and cubing the nonnegative quantities gives the claimed result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L112-L119)

```lean
/-- If Σ_τ Σ_{h<N_τ} h·κ_τ(h) ≤ L, then the hook number attached to κ and N is at most L^{3L}. -/
lemma hookNumber_le (h : ∑ τ, ∑ h ∈ range (N τ), h * κ τ h ≤ L) : hookNumber κ N ≤ (L ^ L) ^ 3 := by
  have k := (le_of_dvd (by grind) <| @prod_factorial_dvd_factorial_sum · · ·)
  simp_rw [hookNumber, highestPoly, tableauPoly, minor, det_apply, prod_univ_sum, prod_smul,
    of_apply, X, ← monomial_sum_one, LinearMap.map_sum₂, map_sum, smul_monomial,
    fockPairing_monomial, coeff_monomial, prod, mul_ite_zero]
  grw [ite_le_sup, le_abs_self (_ • _ * _), k]; simp [↓← degree_apply, -prod_const, -cast_prod,
    Fintype.card_perm, Units.smul_def, abs_prod]; repeat grw [k]
  grw [← cast_pow, ← factorial_le_pow, ← h]; simp [sum_range, pow_succ, mul_comm]
```
