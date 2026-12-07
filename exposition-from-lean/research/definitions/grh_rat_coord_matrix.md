---
type: definition
title: "Adelic matrix in rational coordinates"
status: draft
depends_on: [grh_a, grh_to_rat_coords, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratCoordMatrix"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "28-28"
  statement_hash: "b952d049ebd7"
  proof_hash: "b7b224b9d3ce"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$. Let $`J_{\mathbb A}`$ denote the image of a matrix $`J`$ over $`E`$ under the entrywise diagonal map to $`\mathbb A_E`$, using $`\Phi_w`$ at each infinite place and the canonical map to the finite adeles.

Let $`V=(J,x)`$ be a [space](grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$. It consists of a matrix $`J\in\mathrm{Mat}_{\iota\times\iota}(E)`$ and an invertible matrix $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$, and it is required that $`x^*J_{\mathbb A}x=S`$, where $`S`$ has component $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity matrix at the finite component. Here $`*`$ denotes conjugate transpose, using complex conjugation at the infinite places and, on the finite adeles, the involution $`c_{\mathbb A_f}`$ that the conjugation $`c\colon z\mapsto\bar z`$ of $`E`$ induces on finite adeles.

For a matrix $`H`$ over a ring $`R`$ with the indicated involution, write $`U_R(H)=\{h\in\mathrm{GL}_\iota(R):h^*Hh=H\}`$. The domain is

```math
G(E,\varepsilon)=\left(\prod_{w\mid\infty} U_{\mathbb C}(\mathrm{diag}(\varepsilon))\right)\times U_{\mathbb A_{E,f}}(I).
```

For $`g=((g_w)_w,g_f)`$ in this group, let $`\widetilde g`$ be the adelic matrix with components $`g_w`$ and $`g_f`$. We write $`M_V`$ for the matrix in rational coordinates attached to $`V`$: the monoid homomorphism

```math
M_V\colon G(E,\varepsilon)\longrightarrow\mathrm{Mat}_{\iota\times\iota}(\mathbb A_E),\qquad M_V(g)=x\widetilde g x^{-1}.
```

This is the underlying matrix of the element $`x_Vgx_V^{-1}`$ of $`U_{\mathbb A_E}(J_{\mathbb A})`$ given by the [change to rational coordinates](grh_to_rat_coords.md). As a monoid homomorphism, $`M_V`$ satisfies $`M_V(1)=I`$ and $`M_V(gh)=M_V(g)M_V(h)`$ for every $`g,h\in G(E,\varepsilon)`$, with ordinary matrix multiplication in the codomain.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L28-L28)

```lean
/-- For a space (J, x) and g in G, the adelic matrix x g x⁻¹ of g in rational coordinates, an
element of U(J)(𝔸). -/
def Space.ratCoordMatrix : G E ε →* Matrix ι ι (𝔸 E) := by use! (V.toRatCoords ·) <;> simp
```
