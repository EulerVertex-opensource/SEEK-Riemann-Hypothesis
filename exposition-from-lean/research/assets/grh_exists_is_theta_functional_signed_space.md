---
type: lemma
title: "Factorization of a theta functional's vacuum values on the standard signed space"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_theta_functional, grh_adelic_heis_beta_eq_prod, grh_vacuum_fn_eq_prod, grh_gap_has_sum_model_inner]
uses_definitions: [grh_signed_space, grh_is_vacuum_vac_elem, grh_line_theta, grh_is_theta_functional, grh_is_rat_invariant, grh_weil_data, grh_norm_neg_one_idele, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_quot_mean, grh_model_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isThetaFunctional_signedSpace"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "66-79"
  statement_hash: "4401ad3fb9d7"
  proof_hash: "ec909cf0ab1d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, possibly empty, and let $`s:n\to\mathbb Z^{\times}=\{1,-1\}`$. Write $`W=\mathbb A_E^n`$ and let $`V=I_s`$ be the [signed diagonal space](../definitions/grh_signed_space.md). The space $`V`$ has Hermitian matrix $`\mathrm{diag}(s_i)`$ and adelic frame $`D=\mathrm{diag}(d_i)`$, where $`d_i=1`$ for $`s_i=1`$ and $`d_i`$ is the [chosen idele of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$ $`\varepsilon_{\mathbb A}`$ for $`s_i=-1`$. Write $`R_V=D^{-1}\iota(E^n)\subseteq W`$, where $`\iota`$ is the coordinatewise diagonal embedding.

Let $`\mathcal S_s`$ be the vacuum reproducing model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with vacuum $`e=\varphi^\circ_{\mathbb A}`$, the [adelic vacuum function](../definitions/grh_vacuum_fn.md), and measure $`\mu=\mu_{\mathbb A}`$, the [vacuum Haar measure](../definitions/grh_vacuum_measure.md). Thus $`\mathcal S_s`$ consists of the $`\mu`$-integrable complex functions $`v`$ on $`W`$ satisfying $`v(z)=\int_W v(t)\beta(t,z)e(z-t)\,d\mu(t)`$ at every $`z\in W`$, with the $`L^1(\mu)`$ norm. Here $`\beta`$ is the bicharacter of $`\mathsf H_{\mathbb A,s}`$, and the Heisenberg operator is given by $`(\varrho(x)v)(z)=\beta(x,z)v(z-x)`$. For $`c\in\{1,-1\}`$ and $`u\in\mathbb A_E`$, let $`\theta^{\mathrm{line}}_c(u)`$ be the [value](../definitions/grh_line_theta.md) of the fixed theta functional chosen on the one-coordinate standard space of sign $`c`$, applied to its vacuum translated by $`u`$.

There exists a continuous complex-linear functional $`\theta:\mathcal S_s\to\mathbb C`$ such that $`\theta(\varrho(r)v)=\theta(v)`$ for every $`r\in R_V`$ and every $`v\in\mathcal S_s`$, the quotient mean $`\int_{W/R_V}|\theta(\varrho(\tilde q)e)|^2\,dq`$ of $`x\mapsto|\theta(\varrho(x)e)|^2`$ is $`1`$, and for every $`x=(x_i)_{i\in n}\in W`$,
```math
\theta(\varrho(x)e)=\prod_{i\in n}\theta^{\mathrm{line}}_{s_i}(x_i).
```
The [quotient mean](../definitions/grh_quot_mean.md) is the integral on $`W/R_V`$ against Haar probability measure, evaluated at the chosen coset representatives $`\tilde q`$. The empty product is $`1`$.

## Proof

By the [existence of a normalized adelic theta functional](grh_exists_is_theta_functional.md), choose a theta functional $`\theta_0`$ for $`V`$. Set $`a(x)=\theta_0(\varrho(x)e)`$. For each $`i\in n`$, write $`b_i(u)=\theta^{\mathrm{line}}_{s_i}(u)`$ and put $`b(x)=\prod_{i\in n}b_i(x_i)`$. The function $`b_i`$ uses the chosen theta functional on the line of sign $`s_i`$, so that functional has rational invariance and quotient mean $`1`$ in the defining normalization.

For $`\gamma\in E^n`$, write $`r(\gamma)=D^{-1}\iota(\gamma)`$, whose $`i`$th coordinate is $`r_i(\gamma_i)=d_i^{-1}\iota(\gamma_i)`$. Fix $`x,y\in W`$. Apply the [summation formula for the model pairing of rationally invariant functionals](grh_gap_has_sum_model_inner.md) with both functionals equal to $`\theta_0`$, with mean parameter $`1`$, and with model vectors $`f'=\varrho(y)e`$ and $`f=\varrho(x)e`$. It gives a sum over $`E^n`$ with value $`a(x)\overline{a(y)}`$ and summand
```math
K(\gamma)=\bigl\langle\varrho(y)e,\varrho(r(\gamma))\varrho(x)e\bigr\rangle_H,
```
where $`\langle\cdot,\cdot\rangle_H`$ is the [model sesquilinear form](../definitions/grh_model_inner.md). By point evaluation by Heisenberg translates of the vacuum, this is the value of $`\varrho(r(\gamma))\varrho(x)e`$ at $`y`$. The multiplication law of the Heisenberg representation and the formula for $`\varrho`$ give
```math
K(\gamma)=\beta(r(\gamma),x)\,\beta(r(\gamma)+x,y)\,e(y-r(\gamma)-x).
```
On the line of sign $`s_i`$, the same summation formula, using the chosen line functional in both slots, gives a sum over $`t\in E`$ with value $`b_i(x_i)\overline{b_i(y_i)}`$. Here the one-coordinate rational vectors are identified with $`E`$ by evaluation at the unique coordinate. Its summand is
```math
K_i(t)=\beta_i(r_i(t),x_i)\,\beta_i(r_i(t)+x_i,y_i)\,e_i(y_i-r_i(t)-x_i),
```
where $`\beta_i`$ and $`e_i`$ are the line bicharacter and vacuum. The [coordinate factorization of the adelic Heisenberg bicharacter](grh_adelic_heis_beta_eq_prod.md) and the [coordinate factorization of the adelic vacuum function](grh_vacuum_fn_eq_prod.md) apply to the three factors of $`K(\gamma)`$. Since the rational coordinate map is diagonal with the same entries as the line frames, they yield $`K(\gamma)=\prod_{i\in n}K_i(\gamma_i)`$.

Direct the families $`(F_i)_{i\in n}`$ of finite subsets of $`E`$ by coordinatewise inclusion. By finite distributivity,
```math
\sum_{\gamma\in\prod_{i\in n}F_i}K(\gamma)=\prod_{i\in n}\left(\sum_{t\in F_i}K_i(t)\right).
```
The right-hand side tends to $`\prod_{i\in n}b_i(x_i)\overline{b_i(y_i)}=b(x)\overline{b(y)}`$ by the one-coordinate sum identities and continuity of finite multiplication. The rectangle map is monotone and cofinal among finite subsets of $`E^n`$: for any finite subset, take each $`F_i`$ to be its image under the $`i`$th projection. This also works when $`n`$ is empty, since the empty product rectangle is the singleton consisting of the empty tuple. Hence the left-hand side tends to $`a(x)\overline{a(y)}`$ by the sum identity on $`V`$. Uniqueness of limits in $`\mathbb C`$ gives
```math
 b(x)\overline{b(y)}=a(x)\overline{a(y)}\qquad(x,y\in W).
```

The quotient mean of $`|a|^2`$ is $`1`$, so there is some $`y\in W`$ with $`a(y)\ne0`$. Otherwise $`|a|^2`$ would be the zero function, whose quotient mean is $`0`$. At $`(y,y)`$ the kernel identity gives $`|b(y)|^2=|a(y)|^2`$. Thus $`b(y)\ne0`$ and $`\lambda=b(y)/a(y)`$ has modulus $`1`$. Using this $`y`$ in the kernel identity and dividing by $`\overline{b(y)}`$ gives $`b(x)=a(x)/\overline\lambda=\lambda a(x)`$ for every $`x`$. The functional $`\theta=\lambda\theta_0`$ is continuous and complex-linear and retains rational invariance by scalar multiplication. Its squared vacuum values equal $`|a(x)|^2`$ pointwise, so its quotient mean remains $`1`$. Its vacuum values are $`b(x)`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L66-L79)

```lean
/-- The standard space of signs s has a theta functional θ with θ(ϱ(x)vac) = ∏_i θ_i(ϱ(x_i)vac)
for all adelic x, where θ_i is the theta functional chosen on the line of sign s_i. -/
lemma exists_isThetaFunctional_signedSpace : ∃ θ, (signedSpace E s).IsThetaFunctional θ ∧ ∀ x,
  θ (heisOp x IsVacuum.vacElem) = ∏ i,
  lineTheta (s i) (x i) := have ⟨θ, h, m⟩ := (signedSpace E s).exists_isThetaFunctional
  let a x := θ (heisOp x IsVacuum.vacElem)
  have k x y : ∏ i, lineTheta _ (x i) * star (lineTheta _ (y i)) = a x * star (a y) :=
    tendsto_nhds_unique (tendsto_finsetProd _ fun i _ ↦ (piUnique _).symm.hasSum_iff.2
    (exists_isThetaFunctional.choose_spec.elim (fun p ↦ p.hasSum_modelInner p) _ _))
    (.congr (Finset.sum_prod_piFinset · _) (((h.hasSum_modelInner h m ..).congr_fun fun _ ↦ by
    simp [adelicHeis_beta_eq_prod (s := s), vacuumFn_eq_prod (n := n), signedSpace,
      ← map_inv]; rfl).comp
    (Filter.tendsto_atTop_finset_of_monotone (by aesop_cat) (⟨Finset.univ.image ·, by simp⟩))))
  have ⟨y, _⟩ : ∃ y, a y ≠ 0 := by_contra (by aesop)
  ⟨((∏ i, lineTheta (s i) (y i)) / a y) •
    θ, by simp_all [IsThetaFunctional, Space.IsRatInvariant]; grind [map_ne_zero]⟩
```
