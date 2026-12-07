---
type: definition
title: "Algebraic forms on the definite unitary space at auxiliary level"
status: draft
depends_on: [grh_aux_pair_det_exp, grh_aux_level_char, grh_aux_pair_kappa, grh_aux_pair_2, grh_weyl_index, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.FormV"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "102-102"
  statement_hash: "fa89efe2f5cb"
  proof_hash: "248fa3847837"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`N=|n|`$, let $`u\colon r\hookrightarrow n`$ be the embedding in $`O`$, and let $`M`$ and $`Q`$ index its chosen and twist places, respectively. Write $`w_i`$ for the place at index $`i`$ and $`k_{w_i}`$ for its residue field. The space $`V=I_n`$ is the standard definite Hermitian space with identity Gram matrix and standard lattice.

Write $`k^+_O`$ and $`k^-_O`$ for the two column-multiplicity functions in $`O`$. For every infinite place $`\tau`$ of $`E`$ and every $`a\in\mathbb N`$, the weight is given by the [mixed weight](grh_aux_pair_kappa.md) $`\kappa_O`$ and the [determinant exponent](grh_aux_pair_det_exp.md) $`e_O`$:

```math
\kappa_O(\tau,a)=k^+_O(\tau,a)+k^-_O(\tau,\max(N-a,0)),
\qquad
 e_O(\tau)=-\left(\sum_{1\le b< N} k^-_O(\tau,b)\right)\in\mathbb Z.
```

The sum is viewed as an integer before negation. Let $`H`$ be the subgroup of $`\prod_{i\in M\sqcup Q}\mathrm{GL}_n(k_{w_i})`$ consisting of families $`h=(h_i)`$ such that, for each $`i\in M`$, $`h_i`$ fixes every standard basis vector indexed by $`u(r)`$, and, for each $`i\in Q`$, $`h_i`$ preserves the span of the standard basis vectors indexed by $`n\setminus u(r)`$. With $`\psi_w`$ the tame residue character in $`O`$ at $`w`$, the [auxiliary level character](grh_aux_level_char.md) is

```math
\bar\chi_O(h)=\prod_{i\in Q}\psi_{w_i}\!\left(\det h_i[u,u]\right)^{-1},
```

where $`h_i[u,u]`$ is the submatrix obtained by selecting both rows and columns through $`u`$. At a twist place this block acts on the quotient by the preserved complementary span, so its determinant is nonzero. The determinant of an empty block and the empty product are both $`1`$.

Let $`G_f=U(I_n)(\mathbb A_{E,f})`$ be the finite adelic unitary group and let $`K_0`$ be its standard integral subgroup. The level $`K`$ consists of the elements of $`K_0`$ whose family of reductions belongs to $`H`$. Write $`\mathrm{red}\colon K\to H`$ for this family of reductions. Let $`C_{\kappa_O}`$ be the space of complex-valued functions on $`I_{n,\kappa_O}`$, the [set of families of chosen standard fillings](grh_weyl_index.md) at the infinite places. Let $`\rho^{I_n}_{\kappa_O,e_O}`$ be the action of $`U(I_n)(E)`$ on $`C_{\kappa_O}`$ obtained by applying the archimedean [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa_O,e_O}`$ of weight $`(\kappa_O,e_O)`$ to the infinite components of a rational unitary element.

Then we write $`\mathcal F_V`$ for the complex vector space, with pointwise operations, of functions $`F\colon G_f\to C_{\kappa_O}`$ whose stabilizer under right translation is open and which satisfy

```math
F(\gamma_f g)=\rho^{I_n}_{\kappa_O,e_O}(\gamma)F(g)
\qquad\text{for every }\gamma\in U(I_n)(E)\text{ and }g\in G_f,
```

where $`\gamma_f`$ is the finite adelic image of $`\gamma`$, and

```math
F(gk)=\bar\chi_O(\mathrm{red}(k))F(g)
\qquad\text{for every }k\in K\text{ and }g\in G_f.
```

These are the algebraic forms on the definite unitary space at auxiliary level.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L102-L102)

```lean
/-- Algebraic forms on V = I_n of weight (κ, e), with level fixing the `O.incl`-basis vectors mod M
and the span of the others mod Q, and character `AuxPair.auxLevelChar`. -/
abbrev FormV := O.LevelForm _ O.auxLevelChar O.κ O.detExp
```
