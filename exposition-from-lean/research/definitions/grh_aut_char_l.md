---
type: definition
title: "Partial Euler product of the base change of a norm-one adelic character"
status: draft
depends_on: [grh_euler_prod_2, lib_base_change_u1_gl1, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.L"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "51-51"
  statement_hash: "7ce59634ec3e"
  proof_hash: "9dadf35ff372"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\nu`$ be a continuous circle-valued character of the norm-one adelic group $`\{u\in\mathbb A_E^\times\mid u\bar u=1\}`$, trivial on the diagonally embedded elements of $`E`$ that lie in this group. Let $`S`$ be any subset of the finite places of $`E`$, and put $`T=S\cup\{v\mid\bar v\in S\}`$, where the bar denotes CM conjugation.

For each finite place $`v`$, let $`q_v`$ be the cardinality of its residue field, and let $`x_v\in\mathbb A_E^\times`$ have the chosen uniformizer of $`E_v`$ as its component at $`v`$ and component $`1`$ at every other place, including every infinite place. The [base-change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) Hecke character $`\mathrm{BC}(\nu)`$ on $`\mathbb A_E^\times`$ is $`x\mapsto\nu(x/\bar x)`$. Its finite part is the restriction along the inclusion that assigns component $`1`$ at every infinite place. Define the complex coefficients by

```math
a_v=\begin{cases}
0,&v\in T,\\
\nu(x_v/\overline{x_v}),&v\notin T.
\end{cases}
```

If the local component of $`\mathrm{BC}(\nu)`$ is trivial on $`\mathcal O_{E_v}^{\times}`$ at every $`v\notin T`$, these coefficients give the standard partial Hecke L-function with the factors at $`T`$ omitted. At a ramified $`v\notin T`$, the product retains the factor $`(1-a_v q_v^{-s})^{-1}`$, which depends on the chosen uniformizer. For arbitrary $`S`$, write $`L^S(\nu,\cdot)\colon\mathbb R\to\mathbb C`$ for the [Euler product](grh_euler_prod_2.md) $`L(a,\cdot)`$ defined by

```math
L^S(\nu,\cdot)=\mathrm{ext}_{(1,\infty)}F,\qquad
F(s)=\exp\!\left(-\sum_{v}'\log\left(1-a_v\,q_v^{-s}\right)\right).
```

The logarithm is the principal complex logarithm, and the power and exponential are complex, with $`q_v`$ and $`-s`$ viewed in $`\mathbb C`$. The logarithm and the sum over all finite places use items 4 and 17, respectively, of the [total-function conventions](grh_formalization_conventions.md). Each place in $`T`$ contributes $`\log 1=0`$. For $`s>1`$, the extension equals $`F(s)`$, since $`|a_v|\leq 1`$ for every $`v`$ and the logarithmic sum is continuous there. At each $`s`$, the extension uses item 21 of the [total-function conventions](grh_formalization_conventions.md) with the predicate that $`F(t)`$ tends to $`z\in\mathbb C`$ as $`t`$ tends to $`s`$ within $`(1,\infty)`$. At $`s=1`$, this selects the unique finite right-hand limit if it exists. If there is no such limit, the predicate has no witness and the convention supplies a fixed, unspecified complex value. For $`s<1`$, some neighborhood of $`s`$ misses $`(1,\infty)`$, so every $`z\in\mathbb C`$ satisfies the predicate vacuously and the choice rule selects one of them.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L51-L51)

```lean
/-- The partial Hecke L-function of the character x ↦ ν(x/x̄) of E, without the Euler factors at
S ∪ S̄. -/
def AutChar.L S := eulerProd (heckeCoeff ν.baseChange.finPart (.conjClosure S))
```
