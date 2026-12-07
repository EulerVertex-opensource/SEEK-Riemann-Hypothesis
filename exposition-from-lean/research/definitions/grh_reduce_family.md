---
type: definition
title: "Simultaneous reduction at a family of finite places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.145 of the paper"
depends_on: [grh_res_field]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Kf.reduceFamily"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "113-113"
---

## Statement

For a CM number field $`E`$, a finite index type $`n`$, an arbitrary index type $`\iota`$, and a family $`w:\iota\to\Sigma_f(E)`$, this is the homomorphism that reduces an element of $`K_f(E,n)`$ at each place $`w(i)`$.

Write $`\widehat{\mathcal O}_E`$ for the ring of integral finite adeles and put

```math
k_v=\mathcal O_{\bullet}(v)/\mathfrak m_v,
\qquad
K_f(E,n)=U(1)(\mathbb A_{E,f})\cap\mathrm{im}\bigl(\mathrm{GL}_n(\widehat{\mathcal O}_E)\to\mathrm{GL}_n(\mathbb A_{E,f})\bigr),
```

where $`\mathcal O_{\bullet}(v)`$ is the ring of integers of the completion at $`v`$, $`\mathfrak m_v`$ is its maximal ideal, and matrices have rows and columns indexed by $`n`$. Write $`R_w`$ for simultaneous reduction along $`w`$ and $`\mathrm{red}_v`$ for entrywise reduction at $`v`$. The definition is

```math
R_w:K_f(E,n)\longrightarrow\prod_{i\in\iota}\mathrm{GL}_n(k_{w(i)}),
\qquad
R_w(g)(i)=\mathrm{red}_{w(i)}(g).
```

Explicitly, for every $`g\in K_f(E,n)`$, $`i\in\iota`$, and $`a,b\in n`$,

```math
\bigl(R_w(g)(i)\bigr)_{ab}
=\mathrm{res}_{w(i)}\bigl(g_{ab}(w(i))\bigr),
```

where $`\mathrm{res}_v:\mathcal O_{\bullet}(v)\to k_v`$ is the residue map. The target is the full dependent product with pointwise multiplication. The map preserves identity and multiplication. No finiteness or nonemptiness assumption on $`\iota`$, injectivity of $`w`$, or condition concerning conjugate places is imposed.

The following definition is used in the codomain of the formalized map.

- [Residue field at a finite place of a number field](grh_res_field.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L113-L113)

```lean
def Kf.reduceFamily : Kf E n →* ∀ i, GL n (ResField (w i)) := .pi (reduceAt <| w ·)
```
