---
type: definition
title: "Evaluation of de Rham functionals on a chosen lattice basis"
status: draft
depends_on: [grh_functional, lib_bdr, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.basisValues"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "99-100"
  statement_hash: "5f0086e3701d"
  proof_hash: "5a03d08b9537"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Let $`O`$ be [coefficient data](grh_kummer_chart_coeffs.md) for $`k`$ and let $`L`$ be a [jump lattice](grh_jump_lattice.md) over $`O`$ for this chart. Write $`T`$ for its underlying module, viewed over $`\mathbb Z_p`$ by restriction of scalars. Since $`T`$ is finite and free over the coefficient ring of $`O`$, and that coefficient ring is finite and free over $`\mathbb Z_p`$, the module $`T`$ is finite and free over $`\mathbb Z_p`$. Put $`r=\mathrm{rank}_{\mathbb Z_p}T`$ and let $`(e_\ell)_{0\le\ell< r}`$ be a fixed chosen $`\mathbb Z_p`$-basis of $`T`$, indexed by $`\{0,\ldots,r-1\}`$, which is empty when $`r=0`$.

Set $`A_{\inf}=W(\mathcal O_C^\flat)`$, with $`W`$ denoting $`p`$-typical Witt vectors and $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$. The ambient module is $`W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}`$ acting through the first tensor factor. The space of [de Rham-valued functionals](grh_functional.md) is

```math
\mathcal F_L=\mathrm{Hom}_{A_{\inf}}\!\left(W(C^\flat)\otimes_{\mathbb Z_p}T,B_{\mathrm{dR}}\right),
```

where $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ has its supplied $`A_{\inf}`$-algebra structure. The $`B_{\mathrm{dR}}`$-action on $`\mathcal F_L`$ is pointwise multiplication on the values of the functional. With pointwise module operations also on the target, we write $`\mathrm{ev}_{1\otimes e}`$ for the $`B_{\mathrm{dR}}`$-linear map

```math
\begin{aligned}
\mathrm{ev}_{1\otimes e}&\colon \mathcal F_L\longrightarrow B_{\mathrm{dR}}^{\{0,\ldots,r-1\}},\\
\mathrm{ev}_{1\otimes e}(\mu)&=\bigl(\mu(1\otimes e_\ell)\bigr)_{0\le\ell< r},
\end{aligned}
```

where $`1`$ is the unit of $`W(C^\flat)`$. Each coordinate is evaluation at a fixed tensor, so it respects addition and $`B_{\mathrm{dR}}`$-scalar multiplication. For $`r=0`$ the output is the unique function on the empty index set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L99-L100)

```lean
/-- The B_dR-linear map sending μ: W(C^♭) ⊗ L → B_dR to the vector of its values μ(1 ⊗ e_l) on a
chosen Z_p-basis (e_l) of L. -/
noncomputable def basisValues : L.Functional →ₗ[BdR] Fin (finrank ℤ_[p] L.Carrier) → BdR :=
  .pi fun l ↦ .applyₗ' _ (.mk 1 (finBasis _ _ l))
```
