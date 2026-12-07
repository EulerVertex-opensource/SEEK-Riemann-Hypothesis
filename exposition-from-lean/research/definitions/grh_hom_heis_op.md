---
type: definition
title: "The Heisenberg operator of an adelic matrix in Hom-space frame coordinates"
status: draft
depends_on: [grh_space_hom, grh_hom_at_point, grh_to_adele_2, grh_std_form_2, grh_weil_data, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.homHeisOp"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "43-43"
  statement_hash: "3cb7200aa472"
  proof_hash: "2a00a683b76c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring. Let $`N,N'`$ be finite index sets, and let $`\varepsilon:N\to\mathbb Z^\times`$ and $`\varepsilon':N'\to\mathbb Z^\times`$ be sign functions. Take framed spaces $`V=(J,g)`$ and $`V'=(J',g')`$ of those respective signs. Each consists of a square matrix over $`E`$ and an invertible adelic frame on its index set, with the frame identity $`g^*J_{\mathbb A}g=J_{\varepsilon,\mathbb A}`$ for $`V`$ and the corresponding identity for $`V'`$. Here $`J_{\mathbb A}=\iota(J)`$ is the entrywise adelic image of $`J`$ under the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$, $`*`$ denotes conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is diagonal with the given signs at each infinite place and is the identity at the finite places. Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$.

Put $`H=\mathrm{Hom}(V,V')`$, the [Hermitian Hom space](grh_space_hom.md). Its index set is $`I=N'\times N`$, its sign at $`(i',i)`$ is $`s(i',i)=\varepsilon'(i')\varepsilon(i)`$, its Gram matrix is $`J'\otimes (J^{-1})^{\mathsf T}`$, and its adelic frame is $`g'\otimes(g^{-1})^{\mathsf T}`$. For each matrix $`x\in\mathrm{Mat}_{N'\times N}(\mathbb A_E)`$ given in rational coordinates, define $`y_x=\mathrm{vec}_{V,V'}(x)\in\mathbb A_E^I`$, its [frame coordinates](grh_hom_at_point.md), by

```math
y_x(i',i)=(g'^{-1}xg)_{i',i}.
```

We write $`\varrho_{V\to V'}(x)`$ for the [adelic Heisenberg operator](grh_space_u3f1.md) $`\varrho_H(y_x)`$, a continuous $`\mathbb C`$-linear endomorphism of $`\mathcal S(H)`$. The space $`\mathcal S(H)`$ is the complex Banach space of integrable functions $`c`$ on $`\mathbb A_E^I`$ satisfying $`c(z)=\int c(u)\beta_s(u,z)\varphi^\circ_{\mathbb A}(z-u)\,d\mu_{\mathbb A}(u)`$, with the $`L^1(\mu_{\mathbb A})`$ norm, where $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md) and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md) for the given data. Writing $`j`$ for the element of $`E`$ in $`\mathcal W_E`$ and $`\psi_E`$ for the standard adelic additive character, the bicharacter is

```math
\beta_s(u,z)=\psi_E\!\left(\iota(j/2)\,\overline z^{\mathsf T}J_{s,\mathbb A}u\right).
```

Thus for every $`c\in\mathcal S(H)`$ and $`z\in\mathbb A_E^I`$, the operator is given by

```math
\bigl(\varrho_{V\to V'}(x)c\bigr)(z)=\beta_s(y_x,z)c(z-y_x).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L43-L43)

```lean
/-- The Heisenberg operator ϱ on 𝒮(Hom(V, V′)) at the frame coordinates `Space.homAtPoint` of an
adelic matrix x : V → V′ given in rational coordinates. -/
noncomputable abbrev Space.homHeisOp := (V.hom V').ϱ (V.homAtPoint V' x)
```
