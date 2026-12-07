---
type: definition
title: "Highest weight coordinate vector"
status: draft
depends_on: [grh_weyl_index, grh_weyl_eval, grh_perm_array, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "highestVector"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "33-33"
  statement_hash: "828690b6e95d"
  proof_hash: "047d972288d6"
uses_definitions: []
---

## Statement

**Description.** We write $`v^+_{\kappa,l}`$ for the complex coordinate vector, indexed by Weyl indices of shape $`\kappa`$, obtained by evaluating the Weyl basis polynomials at the 0/1 array recording, at each $`\tau`$, the decreasing-rank position of each entry of $`l_\tau`$.

**Scope and conventions.** $`\Phi,n`$ are finite sets, $`\kappa:\Phi\to\mathbb N\to\mathbb N`$, $`l:\Phi\to n\to\mathbb Z`$, and $`l_\tau:=l(\tau)`$. The ring is $`R=\mathbb C`$, as forced by the codomain.

Rank function (the decreasing position):

```math
\mathrm{pos}^{\downarrow}_{l_\tau}(i)=\#\{\,j\in n \mid l_\tau(i)< l_\tau(j)\,\}.
```

For a family $`f=(f_\tau)_\tau`$ of maps $`f_\tau\colon n_\tau\to\mathbb N`$ and $`x=((\tau,i),m)\in\bigl(\bigsqcup_\tau n_\tau\bigr)\times\mathbb N`$, the [indicator array](grh_perm_array.md) is

```math
\delta_f(x)=\begin{cases}1 & f_\tau(i)=m\\ 0&\text{otherwise.}\end{cases}
```

Put $`y:=\delta_f`$ for $`f_\tau(i)=\mathrm{pos}^{\downarrow}_{l_\tau}(i)`$. Then, with $`I_{n,\kappa}`$ the [Weyl index set](grh_weyl_index.md) and $`b_j^{\mathbb C,n,\kappa}`$ the [Weyl basis polynomials](grh_nabla_basis.md),

```math
v^+_{\kappa,l}:\ I_{n,\kappa}\to\mathbb C,\qquad v^+_{\kappa,l}(j)=b_j^{\mathbb C,n,\kappa}(y),
```

so $`v^+_{\kappa,l}`$ is the [Weyl evaluation vector](grh_weyl_eval.md) $`b^{n,\kappa}(y)`$. Thus $`y_{(\tau,i),m}=1`$ exactly when $`m=\mathrm{pos}^{\downarrow}_{l_\tau}(i)`$. Ties in $`l_\tau`$ are allowed by the definition. When $`l_\tau`$ is injective, the restriction of $`y_\tau`$ to columns $`0,\dots,|n|-1`$ is a permutation matrix, and all other columns are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L33-L33)

```lean
def highestVector : WeylIndex n κ → ℂ := weylEval _ κ (_root_.permArray (l · |> decrPosition <| ·))
```
