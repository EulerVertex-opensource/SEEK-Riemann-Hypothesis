---
type: definition
title: "The Weil representation of a signature unitary group on Fock space"
status: draft
depends_on: [grh_fock_space, grh_real_action, grh_weil_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realWeil"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "23-23"
  statement_hash: "700c98a8796d"
  proof_hash: "5f1db7b9ba8d"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$. Put $`W=\mathbb C^\iota`$, $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$, and let $`U(J_\varepsilon)=\{u\in\mathrm{GL}_{\iota}(\mathbb C):u^*J_\varepsilon u=J_\varepsilon\}`$ be the indefinite unitary group, where $`u^*`$ denotes conjugate transpose. The group acts on $`W`$ by matrix multiplication. Write $`\mu_\iota=\pi^{-\lvert\iota\rvert}\mathrm{vol}`$ for normalized Lebesgue measure on $`W`$ and set

```math
\varphi^\circ_\infty(x)=\exp\!\left(-\tfrac12\sum_{i\in\iota}|x_i|^2\right),\qquad
\beta(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right).
```

Here $`\varphi^\circ_\infty`$ is the Gaussian vacuum. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable functions $`c\colon W\to\mathbb C`$ satisfying the following identity at every $`x\in W`$, and carries the $`L^1(\mu_\iota)`$ norm.

```math
c(x)=\int_W c(y)\,\beta(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y).
```

Let $`\varrho_\varepsilon`$ be the Heisenberg representation on this model and regard the Gaussian $`\varphi^\circ_\infty`$ as its vacuum vector $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$. For $`u\in U(J_\varepsilon)`$, let $`d_u`$ be the submatrix of $`u`$ with both rows and columns indexed by $`\{i\in\iota:\varepsilon_i=-1\}`$. The determinant of the empty submatrix is $`1`$.

We write $`\omega^\infty_\varepsilon=\omega_{\mathcal A^\infty_\varepsilon}`$ for the monoid homomorphism obtained by applying the [Weil representation construction](grh_weil_rep.md) $`\omega_A`$ to the [Gaussian multiplier action](grh_real_action.md) $`A=\mathcal A^\infty_\varepsilon`$, whose multiplier is $`\overline{\det d_u}`$ and whose cocycle is identically $`1`$. Its codomain is the monoid of continuous complex-linear endomorphisms of $`\mathcal F_\varepsilon`$, with composition as multiplication. For every $`u\in U(J_\varepsilon)`$ and $`c\in\mathcal F_\varepsilon`$, its operator is given by the integrated Heisenberg action

```math
\omega^\infty_\varepsilon(u)c=\overline{\det d_u}\int_W c(y)\,\varrho_\varepsilon(uy)\varphi^\circ_\varepsilon\,d\mu_\iota(y).
```

As a monoid homomorphism it satisfies $`\omega^\infty_\varepsilon(1)=\mathrm{id}_{\mathcal F_\varepsilon}`$ and $`\omega^\infty_\varepsilon(uv)=\omega^\infty_\varepsilon(u)\circ\omega^\infty_\varepsilon(v)`$ for all $`u,v\in U(J_\varepsilon)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L23-L23)

```lean
/-- The Weil representation of U(ε) on the Fock space 𝓕: ω₀(u)c = conj(det d) ∫ c(y) ϱ(uy)e dy,
d the negative block of u, e the Gaussian. -/
abbrev realWeil : USign ε →* fockSpace ε →L[ℂ] fockSpace ε := weilRep (realAction ε)
```
