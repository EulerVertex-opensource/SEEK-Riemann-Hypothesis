---
type: lemma
title: "Injectivity of the polynomial-to-Fock-space map"
status: draft
source:
  kind: note
depends_on: [grh_hol_coord_eq]
uses_definitions: [grh_poly_vector, grh_hol_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "polyVector_injective"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "101-102"
  statement_hash: "47ca287a6fdb"
  proof_hash: "88a7c76e8b34"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$. Set $`W=\mathbb C^\iota`$ and let $`\zeta_\varepsilon\colon W\to W`$ be the [holomorphic coordinate map](../definitions/grh_hol_coord.md), $`\zeta_\varepsilon(x)_i=\overline{x_i}`$ if $`\varepsilon_i=1`$ and $`\zeta_\varepsilon(x)_i=x_i`$ otherwise. Write $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_{i\in\iota}|x_i|^2)`$ for the Gaussian vacuum.

The complex-linear [polynomial vector map](../definitions/grh_poly_vector.md)

```math
v\colon\mathbb C[X_i\mid i\in\iota]\longrightarrow\mathcal F_\varepsilon,\qquad P\longmapsto v_P=\bigl(x\mapsto P(\zeta_\varepsilon(x))\varphi^\circ_\infty(x)\bigr)
```

is injective. Here $`\mathcal F_\varepsilon`$ is the space of $`\mu_\iota`$-integrable functions $`u\colon W\to\mathbb C`$ satisfying $`u(x)=\int_W u(y)\beta_\varepsilon(y,x)\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)`$ for every $`x\in W`$. The measure $`\mu_\iota`$ is $`\pi^{-|\iota|}`$ times Lebesgue measure, and $`\beta_\varepsilon(x,y)=\exp\bigl((y^*J_\varepsilon x-x^*J_\varepsilon y)/2\bigr)`$, where $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$.

## Proof

If $`v_P=v_Q`$, evaluating at $`\zeta_\varepsilon(z)`$ and using that $`\zeta_\varepsilon`$ is an involution and that $`\varphi^\circ_\infty`$ never vanishes gives $`P(z)=Q(z)`$ for all $`z\in\mathbb C^\iota`$. A polynomial over the infinite field $`\mathbb C`$ that vanishes on all of $`\mathbb C^\iota`$ is the zero polynomial, so $`P=Q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L101-L102)

```lean
@[simp] lemma polyVector_injective : (⇑(polyVector ε)).Injective :=
  fun _ _ h ↦ funext (by simpa +contextual [realVac, holCoord_eq] using congr($h <| holCoord ε ·))
```
