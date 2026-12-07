---
type: definition
title: "Adelic matrix of the splitting inclusion in standard coordinates"
status: draft
depends_on: [grh_rat_map, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.iAdelic"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "93-93"
  statement_hash: "b0b0ff3bac5c"
  proof_hash: "a57c8ebde53b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles. Let $`\jmath:E\to\mathbb A_E`$ be the diagonal map given by $`\Phi_w`$ at each infinite place and by the canonical map to $`\mathbb A_{E,f}`$ in the finite component. Write $`M_{I,J}(R)`$ for matrices over $`R`$ with rows indexed by $`I`$ and columns indexed by $`J`$, and write $`H`$ for conjugate transpose in a superscript.

Let $`n,n_0,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$. Take spaces $`V`$ and $`V_0`$ with these respective index sets and sign functions. Their data are matrices $`J_V\in M_{n,n}(E)`$ and $`J_{V_0}\in M_{n_0,n_0}(E)`$ and invertible adelic frames $`x\in\mathrm{GL}_n(\mathbb A_E)`$ and $`x_0\in\mathrm{GL}_{n_0}(\mathbb A_E)`$. The frame identities are
```math
x^H\jmath(J_V)x=J_{s,\mathbb A},\qquad x_0^H\jmath(J_{V_0})x_0=J_{s_0,\mathbb A},
```
where $`\jmath`$ acts entrywise and each [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}`$ is the diagonal matrix of the given signs at every infinite place and the identity in the finite component.

Let $`D`$ be a splitting of $`V`$ over $`V_0`$ indexed by $`p`$. Its matrices are $`k,l\in M_{n,p}(E)`$ and $`i\in M_{n,n_0}(E)`$, and it is required that
```math
k^H J_V k=0,\qquad l^H J_V l=0,\qquad l^H J_V k=I_p,\qquad i^H J_V i=J_{V_0},\qquad i^H J_V k=0,\qquad i^H J_V l=0,\qquad |n|=|n_0|+2|p|.
```
We write $`\tilde\iota\in M_{n,n_0}(\mathbb A_E)`$ for the adelic matrix of the inclusion $`i`$ of $`D`$ in the [chosen frames](grh_rat_map.md), given by
```math
\tilde\iota=x^{-1}\,\jmath(i)\,x_0.
```
Here $`\jmath(i)`$ is obtained by applying $`\jmath`$ to every entry of the matrix $`i`$ of $`D`$, and $`x^{-1}`$ is the matrix of the inverse of the frame $`x`$ in $`\mathrm{GL}_n(\mathbb A_E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L93-L93)

```lean
/-- For a splitting of V over V₀, the adelic matrix ι = x⁻¹ i x₀, with x, x₀ the adelic frames:
the embedding i in standard coordinates. -/
def iAdelic := V.ratMap V₀ D.i
```
