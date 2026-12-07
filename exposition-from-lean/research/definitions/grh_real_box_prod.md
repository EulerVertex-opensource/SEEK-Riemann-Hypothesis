---
type: definition
title: "External product of Fock vectors under a sign-compatible coordinate split"
status: draft
depends_on: [grh_fock_space, grh_real_coord_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realBoxProd"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "155-155"
  statement_hash: "fe33d4002100"
  proof_hash: "1d298354614c"
---

## Statement

Let $`\iota,\iota_1,\iota_2`$ be finite index sets with sign functions $`\varepsilon:\iota\to\mathbb Z^\times`$, $`\varepsilon_1:\iota_1\to\mathbb Z^\times`$, and $`\varepsilon_2:\iota_2\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. Let $`e:\iota_1\sqcup\iota_2\to\iota`$ be a bijection satisfying $`\varepsilon\circ e=\varepsilon_1\sqcup\varepsilon_2`$, where the function on the right restricts to $`\varepsilon_1`$ and $`\varepsilon_2`$ on the respective summands. The associated coordinate isomorphism is $`\phi(x,y)=(x\sqcup y)\circ e^{-1}`$ from $`\mathbb C^{\iota_1}\times\mathbb C^{\iota_2}`$ to $`\mathbb C^\iota`$.

For a finite index set $`N`$ with signs $`\eta`$, write $`J_\eta=\mathrm{diag}(\eta)`$ with the signs viewed as complex numbers. Put $`\mu_N=\pi^{-|N|}\mathrm{vol}_{\mathbb C^N}`$, let $`\varphi^\circ_\infty(z)=\exp(-\sum_{j\in N}|z_j|^2/2)`$ be the Gaussian vacuum on $`\mathbb C^N`$, and put $`\beta_\eta(a,z)=\exp((z^*J_\eta a-a^*J_\eta z)/2)`$, where $`*`$ denotes conjugate transpose. The [Fock space](grh_fock_space.md) $`\mathcal F_\eta`$ consists of the $`\mu_N`$-integrable functions $`f:\mathbb C^N\to\mathbb C`$ satisfying

```math
f(z)=\int_{\mathbb C^N} f(a)\,\beta_\eta(a,z)\,\varphi^\circ_\infty(z-a)\,d\mu_N(a)\qquad(z\in\mathbb C^N),
```

with the $`L^1(\mu_N)`$ norm. On $`\mathcal F_\varepsilon`$, write $`\varrho_\varepsilon(a)f(z)=\beta_\varepsilon(a,z)f(z-a)`$ for the Heisenberg action and regard the Gaussian vacuum $`\varphi^\circ_\infty`$ on $`\mathbb C^\iota`$ as the vacuum vector.

We write $`(v_1,v_2)\mapsto v_1\boxtimes_\infty v_2`$ for the bounded complex-bilinear map $`\mathcal F_{\varepsilon_1}\times\mathcal F_{\varepsilon_2}\to\mathcal F_\varepsilon`$, bundled as a continuous complex-linear map from $`\mathcal F_{\varepsilon_1}`$ to the space of continuous complex-linear maps $`\mathcal F_{\varepsilon_2}\to\mathcal F_\varepsilon`$ with its operator norm. For $`v_1\in\mathcal F_{\varepsilon_1}`$ and $`v_2\in\mathcal F_{\varepsilon_2}`$ its defining formula is

```math
v_1\boxtimes_\infty v_2
=\int_{\mathbb C^{\iota_1}} v_1(x)\,\varrho_\varepsilon(\phi(x,0))
\left(\int_{\mathbb C^{\iota_2}} v_2(y)\,\varrho_\varepsilon(\phi(0,y))\varphi^\circ_\infty\,d\mu_{\iota_2}(y)\right)\,d\mu_{\iota_1}(x).
```

Both integrals are Bochner integrals in the target Fock space. This is the external product $`v_1\boxtimes_S v_2`$ for the [orthogonal sum](grh_real_coord_sum.md) $`S=\Sigma^\infty_e`$ determined by the sign-compatibility equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L155-L155)

```lean
/-- For coordinates split by e with signs ε₁ and ε₂, the bounded bilinear map sending two Fock
vectors to their external product in the Fock space of ε. -/
def realBoxProd : fockSpace ε₁ →L[ℂ] fockSpace ε₂ →L[ℂ] fockSpace ε := (realCoordSum he).tmul
```
