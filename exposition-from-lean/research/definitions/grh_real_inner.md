---
type: definition
title: "Bounded sesquilinear form on the Fock space"
status: draft
depends_on: [grh_fock_space, lib_fock_space_heisenberg_weyl_operators]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realInner"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "33-33"
  statement_hash: "2783ebaed8b9"
  proof_hash: "389f99798bdc"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$ be a choice of signs. Put $`W=\mathbb C^\iota`$ and let $`\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure on $`W`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in\iota}`$ and let $`x^*`$ denote conjugate transpose. Define

```math
\beta_\varepsilon(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right),
\qquad \varphi^\circ_\infty(x)=\exp\!\left(-\frac{\sum_{i\in\iota}|x_i|^2}{2}\right).
```

Here $`\varphi^\circ_\infty`$ is the Gaussian vacuum. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable functions $`c\colon W\to\mathbb C`$ satisfying the pointwise identity

```math
c(x)=\int_W c(y)\,\beta_\varepsilon(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)\qquad(x\in W),
```

and carries the $`L^1(\mu_\iota)`$ norm. We write $`\langle c,c'\rangle_{\mathcal F}`$ for the bounded sesquilinear form on $`\mathcal F_\varepsilon`$ given by the continuous conjugate-linear map $`c\mapsto\langle c,\cdot\rangle_{\mathcal F}`$ from $`\mathcal F_\varepsilon`$ to the space of continuous complex-linear maps $`\mathcal F_\varepsilon\to\mathbb C`$ with the operator norm, defined by

```math
\langle c,c'\rangle_{\mathcal F}=\int_W\overline{c(x)}\,c'(x)\,d\mu_\iota(x)
\qquad(c,c'\in\mathcal F_\varepsilon).
```

The integrand is integrable since the model functions are continuous and $`|c'(x)|\leq\|c'\|_{L^1(\mu_\iota)}`$ for every $`x\in W`$. In particular, the absolute value of the form is bounded by $`\|c\|_{L^1(\mu_\iota)}\|c'\|_{L^1(\mu_\iota)}`$.

## Relation to the standard definition

The formula for $`\langle c,c'\rangle_{\mathcal F}`$ is the inner product $`\int_W\overline{c(w)}\,c'(w)\,\pi^{-n}dw`$ of the Gaussian-weighted Fock model in [Fock space, its inner product, and the Heisenberg (Weyl) operators](../library/bargmann_hilbert_space_analytic/definitions/lib_fock_space_heisenberg_weyl_operators.md), in its variant where the coordinates $`j`$ with $`\varepsilon_j=1`$ are conjugated, which does not change this formula. Here it is taken on the space $`\mathcal F_\varepsilon`$ of $`\mu_\iota`$-integrable solutions of the reproducing identity, where it is bounded by the product of the $`L^1`$ norms, instead of on the Hilbert space of square-integrable solutions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L33-L33)

```lean
/-- The bounded sesquilinear form on 𝓕, conjugate-linear in the first variable, (c, c′) ↦ ∫ c̄
c′. -/
abbrev realInner : fockSpace ε →L⋆[ℂ] fockSpace ε →L[ℂ] ℂ := modelInner
```
