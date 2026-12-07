---
type: definition
title: "Total Hodge–Tate jump multiplicity above a letter"
status: draft
depends_on: [grh_letter_teich, grh_in_class, grh_hodge_tate_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.jumpMultiplicity"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "288-288"
  statement_hash: "3c362733a6bd"
  proof_hash: "0ac8af15ab7f"
uses_definitions: []
---

## Statement

Fix a prime $`p`$, a group $`\Gamma`$ equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and a Kummer chart $`k`$ for this data. Write $`f`$ for the positive integer parameter of $`k`$ and let $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, the field of $`p^f`$ elements in the tilt. The letters of $`k`$ are the elements of $`\mathbb F_{p^f}^\times`$. For a letter $`i`$, let $`[i]`$ be its [Teichmüller lift](grh_letter_teich.md) in $`W(\mathbb F_{p^f})`$ mapped into the chart ring $`S_k\subseteq A_{\inf}=W(\mathcal O^\flat)`$. Write $`\theta\colon A_{\inf}\to\mathcal O_{\mathbb C_p}`$ for Fontaine’s map and $`\iota\colon\mathcal O_{\mathbb C_p}\hookrightarrow\mathbb C_p`$ for the inclusion.

Fix coefficient data $`(O,\zeta)`$ for $`k`$. Here $`O`$ is a characteristic-zero discrete valuation ring with a $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals, and $`\zeta\in O`$ satisfies $`\zeta^{p^f-1}=1`$. Fix a jump lattice $`L`$ over these coefficients. Its underlying Galois lattice $`Y`$ is a finite free $`O`$-module $`T`$ with its compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho_L`$ of $`\Gamma`$. The jump lattice carries finite sets $`U(i)\subseteq\mathbb Z`$ for letters and $`J(\gamma)\subseteq\mathbb Z`$ for $`\mathbb Z_p`$-algebra homomorphisms $`\gamma\colon O\to\mathbb C_p`$. The lattice $`Y`$ [lies in the class](grh_in_class.md) $`(F_{\Gamma'},\bot,J)`$, where $`F_{\Gamma'}`$ is the image of the top filter under the inclusion of the chart subgroup $`\Gamma'\hookrightarrow\Gamma`$ and $`\bot`$ is the constantly false predicate on pairs consisting of a group element and a polynomial over $`O`$. It also satisfies $`J(\gamma)\subseteq U(i)`$ whenever $`\gamma(\zeta)=\iota(\theta([i]))`$.

For every letter $`i\in \mathbb F_{p^f}^\times`$ and integer $`u\in\mathbb Z`$, we write $`m_L(i,u)`$ for the total Hodge–Tate jump multiplicity above $`i`$, the natural number

```math
m_L(i,u)=
\sum_{\substack{\gamma\in\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)\\ \gamma(\zeta)=\iota(\theta([i]))}}
\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_L,\gamma).
```

Here $`\mathrm{HT}_u(\rho_L,\gamma)`$ is the $`\overline{\mathbb Q}_p`$-space of [Hodge–Tate maps](grh_hodge_tate_maps.md) of weight $`u`$, the $`\gamma`$-semilinear maps $`h\colon T\to\mathbb C_p`$ such that for each $`x\in T`$, the identity

```math
h(\rho_L(g)x)=\chi(g)^{-u}\,j(g)\bigl(h(x)\bigr)
```

holds eventually in $`g`$ for the pullback along $`j`$ of the neighborhood filter of $`1`$ in $`G_p`$. Here $`\chi(g)`$ is the cyclotomic character evaluated through $`j`$, acting by scalar multiplication. The eventual condition is inside the quantifier over $`x`$. The dimension is taken over $`\overline{\mathbb Q}_p`$ in finite dimension and is zero in infinite dimension. The sum is finite and equals zero when there are no matching homomorphisms.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L288-L288)

```lean
/-- The total multiplicity of the Hodge–Tate jump u of L over all embeddings γ of O in ℂ_p above
the letter i, that is, with γ(ζ) = θ(ω(i)). -/
abbrev jumpMultiplicity := ∑ γ with γ O.ζ = ↑(theta (k.letterTeich i)), jump L.ρ γ u
```
