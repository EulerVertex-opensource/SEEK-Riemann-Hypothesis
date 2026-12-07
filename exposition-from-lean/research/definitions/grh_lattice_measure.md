---
type: definition
title: "Additive Haar measure normalized by the standard finite adelic lattice"
status: draft
depends_on: [grh_std_lattice_2]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "latticeMeasure"
  module: "Lib.Weil.Construction.FiniteVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteVacuum.lean"
  lines: "30-32"
  statement_hash: "c29a24071f1b"
  proof_hash: "77ea2b0707d4"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$, of a complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`n`$ be a finite index set, possibly empty. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, equipped with its Borel measurable structure, and give $`\mathbb A_{E,f}^{n}`$ the product measurable structure. Let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. The [standard lattice](grh_std_lattice_2.md) $`L=\widehat{\mathcal O}_E^{n}`$ is the additive subgroup of tuples whose every coordinate belongs to $`\widehat{\mathcal O}_E`$.

We write $`\mu_f`$ for the additive Haar measure on $`\mathbb A_{E,f}^{n}`$ normalized on $`L`$, which is admissible because $`L`$ is compact and has nonempty interior. Since $`L`$ is open, its interior is $`L`$ itself and contains the zero tuple. Thus the defining normalization is

```math
\mu_f(L)=1.
```

The measure $`\mu_f`$ is an additive Haar measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteVacuum.lean#L30-L32)

```lean
/-- The Haar measure on n-tuples of finite adeles of E that gives the lattice Ô^n mass one. -/
noncomputable def _root_.latticeMeasure n [Fintype n] : Measure (n → 𝔸f E) := addHaarMeasure
  ⟨⟨stdLattice E n, isCompact_stdLattice⟩, by simp [isOpen_stdLattice.interior_eq]⟩ deriving
  IsAddHaarMeasure
```
