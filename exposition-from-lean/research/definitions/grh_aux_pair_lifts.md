---
type: definition
title: "Prescribed spherical Hecke polynomial for an auxiliary pair"
status: draft
depends_on: [grh_form_v, grh_is_spherical_with, grh_rank_diff, grh_aux_pair_a, grh_hecke_poly_eval, grh_trivial_hecke, grh_aux_pair_b, grh_cm_type_2, grh_weil_data, grh_aux_pair_2, grh_level_form, grh_aux_level_char, grh_frob_value, grh_space_char, grh_at_unif, grh_hecke_poly_op, grh_hecke_split, grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.Lifts"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "186-188"
  statement_hash: "4ea2f22648b5"
  proof_hash: "53b22d0c07e3"
uses_definitions: []
---

## Statement

This predicate requires the underlying function of a form to be spherical with a specified Hecke polynomial at every split finite place outside the conjugation closure of the auxiliary level places.

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md) and [Weil data](grh_weil_data.md) $`\mathcal W_E`$, let $`r,n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Let $`y\in\mathcal F_V`$ be an [algebraic form at auxiliary level](grh_form_v.md), that is, an element of the space $`\mathcal A_{\kappa_O,e_O}`$ of [algebraic forms of weight](grh_level_form.md) $`(\kappa_O,e_O)`$ with the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$, and let $`z\colon\Sigma_f(E)\to(\mathbb N\to\mathbb C)`$ be a family indexed by the finite places of $`E`$. Let $`f`$ be the underlying function of $`y`$, and let $`\rho=\rho_{\mathrm{reg}}`$ be the right regular representation on its function space, with $`(\rho(g)f)(h)=f(hg)`$. Write $`R=|r|`$, $`N=|n|`$, $`d=\Delta_O=N-R`$ for the [rank difference](grh_rank_diff.md), and $`S`$ for the set of level places of $`O`$. Here subtraction is truncated subtraction of natural numbers; since it is required of $`O`$ that $`R< N`$, $`d`$ is the ordinary positive difference.

Set $`a=\upsilon_{U(1)}^{\#\{i\in r:\varepsilon_O(i)=-1\}}`$, the [auxiliary character determined by the negative signs](grh_aux_pair_a.md), and $`b=\mu_O\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$, the [rank twist of the character](grh_aux_pair_b.md) of $`O`$. For each finite place $`w`$, let $`q_w`$ be its absolute norm, $`\nu_w=q_w^{R/2}\chi_{a,R}(\varpi_w)`$, and $`\nu'_w=q_w^{N/2}\chi_{b,N}(\varpi_w)`$, using the [Frobenius value](grh_frob_value.md) of a character $`c`$, with the normalization
```math
q_w^{k/2}\,\chi_{c,k}(\varpi_w)=\chi_{c,k}(\varpi_w)\,(\sqrt{q_w})^{k}\qquad(k\in\mathbb N),
```
where $`\chi_{c,k}`$ is the [twisted base change](grh_space_char.md) of $`c`$ and $`\chi_{c,k}(\varpi_w)`$ its [value at the chosen uniformizer](grh_at_unif.md).
Then we say that $`y`$ lifts $`z`$, written $`\mathrm{Lifts}(y,z)`$, if
```math
\begin{aligned}
\mathrm{Lifts}(y,z)\quad\Longleftrightarrow\quad
&\forall w\in\Sigma_f(E)\text{ with }\bar w\ne w,\\
&w\notin S\cup\{v:\bar v\in S\}\ \Longrightarrow\\
&\left[f\in W^{K_w}\ \land\ \forall X\in\mathbb C,\right.\\
&\left.\mathcal H_{\rho,w}(X)f=
\left(\prod_{\ell=0}^{d-1}(1-q_w^\ell\nu_w X)\right)
\left(\sum_{i=0}^{R}\left(-\frac{q_w^d\nu_w}{\nu'_w}X\right)^i q_w^{\binom{i}{2}}z(w)(i)\right)f\right].
\end{aligned}
```
Here $`\bar w`$ denotes the conjugate place, and $`\bar w\ne w`$ is the split-place condition; that is, $`f`$ is [spherical](grh_is_spherical_with.md) at $`w`$ with the prescribed Hecke polynomial. The first factor is the [trivial Hecke polynomial](grh_trivial_hecke.md) $`\prod_{\ell=0}^{d-1}(1-q_w^{\ell}Y)`$ at $`Y=\nu_wX`$, and the second is the [Hecke polynomial with coefficients](grh_hecke_poly_eval.md) $`z(w)`$ evaluated at $`q_w^d\nu_wX/\nu'_w`$. The spherical subspace $`W^{K_w}`$ is the level space of $`\rho`$ for the integral subgroup $`K_w`$ supported at $`w`$ and $`\bar w`$, and the [Hecke polynomial operator](grh_hecke_poly_op.md) appearing above is precisely
```math
\mathcal H_{\rho,w}(X)
=\sum_{j=0}^{N}(-X)^j q_w^{\binom{j}{2}}\,T^{\rho}_{w,j},
```
where $`T^{\rho}_{w,j}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`w`$.
All scalar arithmetic is in $`\mathbb C`$, with natural numbers viewed as complex numbers. Division by zero is zero. No nonzero condition on $`y`$ and no further condition on the family $`z`$ is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L186-L188)

```lean
def Lifts (y : O.FormV) (z : _ → _) := ∀ w (hw : _ ≠ w), w ∉ O.places.conjClosure →
  IsSphericalWith (rightRegular ..) hw (fun T ↦ trivialHecke w.q O.rankDiff (O.a.frobValue r w *
  T) * heckePolyEval r w (z w) (w.q ^ O.rankDiff * O.a.frobValue r w / O.b.frobValue n w * T)) y.1.1
```
