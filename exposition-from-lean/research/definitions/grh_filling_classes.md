---
type: definition
title: "Double coset space of the standard unitary lattice class set"
status: draft
depends_on: [grh_std_space_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.Classes"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "99-99"
  statement_hash: "153b0a0314bc"
  proof_hash: "0d5b4a34c8a3"
uses_definitions: []
---

## Statement

Fix a CM number field $`E`$ with a chosen CM type (a complex embedding $`\Phi_w`$ inducing each infinite place $`w`$), a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$ where $`\kappa`$ is a finite index set, and a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$. Let $`V_0=I_\kappa`$ be the [standard pointed definite space](grh_std_space_2.md) on the index set $`\kappa`$, with Gram matrix $`J=1`$ and basis matrix $`x=1`$, i.e. the sum of $`|\kappa|`$ norms with its standard lattice; its sign vector is $`s=1`$. Let $`G_f=G_f(E,\kappa)`$ be the finite adelic unitary group $`\{g\in\mathrm{GL}_\kappa(\mathbb A_{E,f}) : g^{\mathrm H}g=1\}`$. Let $`\Gamma_f\le G_f`$ be the subgroup of $`V_0`$: the image of $`U(J)(E)=U(1)(E)`$ under the map sending $`\gamma`$ to the finite part of $`x^{-1}\gamma x`$. Since $`J=1`$ and $`x=1`$, this is the group of finite parts of elements of the unitary group of the standard form over $`E`$. Let $`K_c\le G_f`$ be the column level of $`S`$, the free level subgroup in the filling datum, which is open, contained in $`K_0=G_f\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$, and satisfies $`\Gamma_f\cap gK_cg^{-1}=\{1\}`$ for all $`g\in G_f`$. We write $`\mathcal C_S`$ for the double coset space

```math
\mathcal C_S=\Gamma_f\backslash G_f/K_c,
```

the quotient of $`G_f`$ by the double coset relation.

Its elements are the double cosets $`\Gamma_f gK_c`$ with $`g\in G_f`$. The set $`\mathcal C_S`$ is nonempty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L99-L99)

```lean
/-- The set of double cosets U(X₀)(E⁺) \ U(X₀)(𝔸_f) / Kc, for the unitary group of the standard
form on κ. -/
def Classes := DoubleCosets (stdSpace ..).Γf S.columnLevel deriving Nonempty
```
