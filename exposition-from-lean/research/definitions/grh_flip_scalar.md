---
type: definition
title: "The flip scalar in the finite adelic unitary group"
status: draft
depends_on: [grh_modulus_generator, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.flipScalar"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "288-288"
  statement_hash: "729036103199"
  proof_hash: "eab3efc65beb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place, and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in(\mathbb A_{E,f})^\times`$ for the finite idele in the Weil data. Let $`\mathfrak m`$ be a modulus, a nonzero ideal of $`\mathcal O_E`$ prime to its complex conjugate. Write $`t_{\mathfrak m}`$ for its [chosen integral finite idele generator](grh_modulus_generator.md). This idele has component $`1`$ at every finite place away from $`\mathfrak m`$, and $`t_{\mathfrak m}\widehat{\mathcal O}_E`$ is the kernel of reduction modulo $`\mathfrak m`$ on the subring $`\widehat{\mathcal O}_E`$ of integral finite adeles.

For a finite index set $`n`$, taken to be a singleton when omitted, put $`u=t_{\mathfrak m}\alpha`$. We write $`\mathsf f_{\mathfrak m}`$ for the flip scalar, the element

```math
\mathsf f_{\mathfrak m}=\bigl(\bar u\,u^{-1}\bigr)I_n
\quad\text{in}\quad
G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=I_n\}.
```

Here the bar is the involution on finite adeles induced by CM conjugation, $`g^*`$ is conjugate transpose, and $`I_n`$ is the identity matrix indexed by $`n`$. The scalar is the image of $`\bar u`$ under the map $`x\mapsto x/\bar x`$, giving $`\bar u/\overline{\bar u}=\bar u/u`$, with division by an invertible finite adele. The scalar matrix $`a\,1_n`$ places this norm-one scalar $`a`$ on the diagonal and zero off the diagonal. The definition also allows the empty index set, for which it gives the unique empty matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L288-L288)

```lean
/-- The scalar matrix ū / u in the finite adelic unitary group of rank n, where u is α times the
chosen idele generating 𝔪. -/
def Modulus.flipScalar (n := Unit) [Fintype n] := scalarFin n (divStar (star (𝔪.generator * α)))
```
