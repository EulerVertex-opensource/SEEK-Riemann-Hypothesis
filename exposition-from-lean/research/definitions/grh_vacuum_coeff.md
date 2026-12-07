---
type: definition
title: "Vacuum coefficient at a finite adelic unitary element"
status: draft
depends_on: [grh_aut_char, lib_unitary_group_hermitian_adelic, grh_fin_multiplier, grh_weil_data, grh_gl_multiplier, grh_chi_fin, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumCoeff"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "47-47"
  statement_hash: "80d5176848a5"
  proof_hash: "4c34224f3b3e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`M\in\mathbb N`$, and $`b\in\widehat{[U(1)]}`$ a [continuous circle-valued character of the norm-one adeles](grh_aut_char.md) of $`E`$ that is trivial on diagonally embedded elements of $`E`$. Take $`g\in G_f(E,n)`$, the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`g^{*}g=I`$, where $`g^{*}`$ is the conjugate transpose for the CM involution.

Write $`\det_f(g)`$ for the determinant of the adelic unitary element $`(1,g)`$ in the all-positive sign model. Thus $`\det_f(g)`$ is a norm-one adele with archimedean components all equal to $`1`$ and finite component $`\det g`$. Write $`\Delta_f(g)`$ for the [finite multiplier](grh_fin_multiplier.md) of $`g`$, which applies the [multiplier](grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ to the underlying invertible matrix of $`g`$. By definition, this is the [normalized finite idele character](grh_chi_fin.md) $`\chi_f`$ evaluated at the determinant of the chosen [saturating matrix](grh_saturating_elem.md) $`u_g`$ for that underlying matrix.

We write $`c^{\mathrm{vac}}_{M,b}(g)`$ for the vacuum coefficient, the complex number

```math
c^{\mathrm{vac}}_{M,b}(g)=\bigl(b(\det_f(g))\,\Delta_f(g)^M\bigr)^{-1}.
```

The character value is viewed as a complex number. The power is a natural-number power with zeroth power equal to $`1`$, and complex inversion sends $`0`$ to $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L47-L47)

```lean
/-- The coefficient ρ(g) = b(det g)⁻¹·conj(Δ_f(g⁻¹))^{−M} of a finite point g; for M = rk T it
is the matrix coefficient of the vacuum. -/
def vacuumCoeff M (b : AutChar E) (g : Gf E n) := (b.1 (detFin 1 g) * finMultiplier g ^ M)⁻¹
```
