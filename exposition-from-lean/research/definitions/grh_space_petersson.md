---
type: definition
title: "Petersson product for a pointed adelic unitary space"
status: draft
depends_on: [grh_space_quot_measure, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.petersson"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "168-168"
  statement_hash: "a5c3198c6016"
  proof_hash: "ae18ab8c0578"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$ of $`E`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ be a sign function. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring. For a matrix $`H`$ over a ring with involution, write $`U(H)`$ for the group of invertible matrices $`g`$ satisfying $`g^*Hg=H`$, where $`g^*`$ is the conjugate transpose. Set

```math
G(E,s)=\left(\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)\right)\times U(I_n)(\mathbb A_{E,f}).
```

Fix a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ with matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$, point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the defining equality $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is obtained by applying the adelic embedding entrywise, using $`\Phi_w`$ at each infinite place and the canonical embedding into the finite adeles. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and $`I_n`$ in the finite adele component.

Let $`\Gamma_V=x^{-1}U(J)(E)x\subseteq G(E,s)`$, with the rational unitary group embedded adelically. Let $`\mu_V`$ be the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G(E,s)`$, obtained by weighting its Haar measure by the chosen cutoff for counting measure on $`\Gamma_V`$. For arbitrary functions $`F,F'\colon G(E,s)\to\mathbb C`$, we write $`\langle F,F'\rangle`$ for the Petersson product, the complex number

```math
\langle F,F'\rangle=\int_{G(E,s)}\overline{F(g)}\,F'(g)\,d\mu_V(g).
```

The integral is the Bochner integral and equals zero when $`g\mapsto\overline{F(g)}F'(g)`$ is nonintegrable with respect to $`\mu_V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L168-L168)

```lean
/-- The Petersson product ⟨F, F'⟩ = ∫_{Γ\G} conj(F) F', taken with the measure
`Space.quotMeasure`. -/
def petersson (F F' : G E s → ℂ) := ∫ g, starRingEnd ℂ (F g) * F' g ∂V.quotMeasure
```
