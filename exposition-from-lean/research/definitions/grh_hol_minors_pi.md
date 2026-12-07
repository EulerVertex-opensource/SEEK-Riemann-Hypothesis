---
type: definition
title: "Product of holomorphic minor quotients"
status: draft
depends_on: [grh_u_sign, grh_principal_minor, grh_weight_minors]
uses_definitions: [grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "holMinorsPi"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "183-183"
  statement_hash: "60709152a5de"
  proof_hash: "dfc22fd20cc5"
---

## Statement

For finite index sets $`n`$ and $`\Phi`$, signs $`\varepsilon:n\to\mathbb Z^\times`$, integer weights $`u:\Phi\to(n\to\mathbb Z)`$, and a tuple $`h:\Phi\to U(\mathrm{diag}(\varepsilon))`$, this definition assigns the complex product of the minor quotients of weight $`u(\tau)`$ evaluated at the underlying matrix of $`h(\tau)`$.

Here $`U(\mathrm{diag}(\varepsilon))`$ is the [subgroup preserving the diagonal sign form](grh_u_sign.md) in $`\mathrm{GL}_n(\mathbb C)`$, with the integer units $`\varepsilon(i)\in\{1,-1\}`$ viewed in $`\mathbb C`$. Write $`H_\tau`$ for the underlying complex matrix of $`h(\tau)`$ and set
```math
c_\tau(i)=
\begin{cases}
2\displaystyle\sum_{j\in n}|u(\tau)(j)|,&\varepsilon(i)=1,\\
0,&\varepsilon(i)\ne1.
\end{cases}
```

Write $`W`$ for the [determinant-normalized weighted product of principal minors](grh_weight_minors.md) defined below. The complex-valued definition is
```math
m^{\mathrm{hol}}(\varepsilon,u,h)
=\prod_{\tau\in\Phi}m^{\mathrm{hol}}_{\mathrm{loc}}(\varepsilon,u(\tau),H_\tau)
=\prod_{\tau\in\Phi}
\frac{W(u(\tau)+c_\tau,H_\tau)}
{W(c_\tau,H_\tau)}.
```
Here $`m^{\mathrm{hol}}_{\mathrm{loc}}(\varepsilon,u(\tau),H_\tau)`$ is the quotient in the corresponding factor, and addition of weights is pointwise. The weighted product is given by
```math
W(l,B)
=\prod_{t\in\mathbb Z}^{\mathrm{fin}}
\frac{\det\bigl(B|_{\{i\in n:t\le l(i)\}\times\{i\in n:t\le l(i)\}}\bigr)}
{\begin{cases}\det B,&t\le0,\\1,&t>0\end{cases}}
```
The numerator is the [principal minor](grh_principal_minor.md) of $`B`$ on the threshold set $`\{i\in n:t\le l(i)\}`$. The symbol $`\prod^{\mathrm{fin}}`$ denotes the product over indices whose factors differ from $`1`$ when that set is finite, and $`1`$ otherwise. Complex division is defined for all denominators, with $`z/0=0`$. All products over $`\Phi`$ are finite, and the empty product is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L183-L183)

```lean
def holMinorsPi (u : Φ → _) (h : Φ → USign ε) := ∏ τ, holMinors ε (u τ) (h τ)
```
