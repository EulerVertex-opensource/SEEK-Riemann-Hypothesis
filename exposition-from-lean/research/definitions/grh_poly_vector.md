---
type: definition
title: "Polynomial vector map into the Fock space"
status: draft
depends_on: [grh_fock_space, grh_hol_coord, grh_vac_vector, grh_model_submodule, grh_heis_deriv, grh_raise_op, grh_lower_op, grh_real_heis, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "polyVector"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "77-85"
  statement_hash: "a6390e49de11"
  proof_hash: "a4126450357d"
uses_definitions: [grh_real_heis_op, grh_real_measure, grh_model_eval]
---

## Statement

We write $`v\colon P\mapsto v_P`$ for the linear map that sends a complex polynomial $`P`$ in the variables indexed by $`\iota`$ to the vector $`v_P`$ in the [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ given by the function $`x\mapsto P(\zeta_\varepsilon(x))\,\varphi^\circ_\infty(x)`$.

**Setting.** $`\iota`$ is a finite set and $`\varepsilon:\iota\to\mathbb Z^\times`$ (signs $`\pm1`$). Let $`W`$ be the underlying space of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$. By the [coordinate formula for the holomorphic coordinate map](../assets/grh_hol_coord_eq.md), $`W=\mathbb C^\iota`$. The space $`\mathcal F_\varepsilon`$, the [vacuum model](grh_is_vacuum_model.md) of $`\mathrm{Heis}_\varepsilon`$, is a complex subspace of the space of functions $`W\to\mathbb C`$.

**Definition.** For $`x\in W`$, with the [holomorphic coordinates](grh_hol_coord.md) $`\zeta_\varepsilon`$ and the Gaussian vacuum $`\varphi^\circ_\infty`$:

```math
(\zeta_\varepsilon(x))_i=\begin{cases}\overline{x_i}& \varepsilon_i=1\\ x_i&\text{otherwise,}\end{cases}\qquad \varphi^\circ_\infty(x)=\exp\!\Big(-\tfrac12\,\overline{x}\cdot x\Big).
```

First define the $`\mathbb C`$-linear map

```math
\widetilde v:\mathbb C[X_i : i\in\iota]\to (W\to\mathbb C),\qquad \widetilde v(P)(x)=P(\zeta_\varepsilon(x))\cdot \varphi^\circ_\infty(x).
```

Then

```math
v:\mathbb C[X_i : i\in\iota]\to \mathcal F_\varepsilon,\qquad P\mapsto v_P,
```

is the corestriction of $`\widetilde v`$ to $`\mathcal F_\varepsilon`$. It is required that every $`\widetilde v(P)`$ lies in $`\mathcal F_\varepsilon`$. This is proved by induction on $`P`$. For a constant polynomial $`a`$, the function $`\widetilde v(a)`$ is $`a`$ times the [Fock vacuum vector](grh_vac_vector.md). The addition step follows from linearity of $`\widetilde v`$ and closure of the [vacuum subspace](grh_model_submodule.md) under addition.

For the multiplication step, assume $`\widetilde v(P)\in\mathcal F_\varepsilon`$ and fix a variable $`X_j`$. Let $`e_j`$ be the $`j`$th coordinate vector and put $`w_c=\zeta_\varepsilon(c e_j)`$ for $`c\in\mathbb C`$. Write $`\zeta=\zeta_\varepsilon`$ and $`u_t=\varrho_\varepsilon(tw_c)\widetilde v(P)`$ for real $`t`$. Since $`\zeta(w_c)=c e_j`$, the [Heisenberg translation formula](grh_real_heis_op.md) gives

```math
u_t(z)=P(\zeta(z)-tc e_j)\exp\!\left(t\overline c\,\zeta(z)_j-\tfrac12 t^2|c|^2\right)\varphi^\circ_\infty(z).
```

Denote the right-hand side by $`F_t(z)`$, which is entire in $`t`$ for each $`z`$. For real $`t`$, $`u_t`$ belongs to the model because $`\widetilde v(P)`$ does and translation preserves the model. Apply the [vacuum integral formula](../assets/grh_map_eq_integral.md) to $`u_t`$ with the identity map on the Gaussian vacuum model, which is [complete](../assets/grh_weil_model_complete_schwartz_bruhat.md) in its $`L^1`$ norm, part 1. With $`\mu`$ the [normalized Lebesgue measure](grh_real_measure.md) on $`W`$, this gives

```math
u_t=\int_W F_t(z)\,\varrho_\varepsilon(z)\varphi^\circ_\infty\,d\mu(z).
```

For $`P\ne0`$ put $`d=\deg P`$ (total degree) and $`r=(\sum_k|z_k|^2)^{1/2}`$. On $`|t|\le1`$, differentiating the shifted polynomial and the exponential bounds $`|F_t(z)|+|\partial_t F_t(z)|`$ by $`C(1+r)^{d+1}\exp(-r^2/2+|c|r)`$ for a constant $`C`$ depending on $`P,c`$. This bound is integrable, and $`P=0`$ gives the zero orbit. The translated vacua all have the same $`L^1`$ norm, so the bound also dominates the difference quotients of the vector integrand up to that fixed norm. Differentiation under the integral therefore gives a derivative in $`\mathcal F_\varepsilon`$ at zero.

Applying [continuous point evaluation](grh_model_eval.md) at $`z`$ identifies the derivative there with $`\partial_t F_t(z)|_{t=0}`$. Differentiating the exponential contributes $`\overline c\,\zeta(z)_jP(\zeta(z))`$ and differentiating the polynomial contributes $`-c\,(\partial_jP)(\zeta(z))`$, both times $`\varphi^\circ_\infty(z)`$. Thus the derivative represents $`\widetilde v(\overline c X_jP-c\,\partial_jP)`$, as given by the [derived Heisenberg action](grh_heis_deriv.md) for either sign at $`j`$. Multiplying the derivative by $`c/2`$ therefore gives a vector $`D(c)\in\mathcal F_\varepsilon`$ with underlying function

```math
D(c)=\widetilde v\!\left(\tfrac12|c|^2 X_jP-\tfrac12 c^2\partial_jP\right).
```

For $`c=1`$ and $`c=i`$, the two coefficients of $`X_jP`$ are both $`1/2`$, while those of $`\partial_jP`$ are $`-1/2`$ and $`1/2`$. Thus $`D(1)+D(i)=\widetilde v(X_jP)`$ belongs to $`\mathcal F_\varepsilon`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L77-L85)

```lean
def polyVector ε : MvPolynomial ι ℂ →ₗ[ℂ] @fockSpace ι _ ε := .codRestrict _ (.pi fun x ↦
    (aeval (holCoord ε x)).toLinearMap.smulRight (realVac x)) (by
  induction · using induction_on
  convert (‹_› • vacVector).2; ext; simp; aesop
  convert have D c := (IsVacuum.modelSubmodule _).smul_mem (c / 2) (exists_hasDerivAt_realHeisOp
      (holCoord ε (Pi.single ‹_› c)) ‹_›).1
    add_mem (D 1) (D I)
  ext; simp_all [heisDeriv, holCoord_eq, Finset.sum_eq_single ‹ι›]
  split <;> simp_all [units_ne_iff_eq_neg, raiseOp, lowerOp] <;> grind [I_sq])
```
