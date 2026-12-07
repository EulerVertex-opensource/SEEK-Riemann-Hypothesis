---
type: definition
title: "Discriminant of the adelic sublattice made integral by H"
status: draft
depends_on: [grh_gen_index_2, grh_sublattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sublatticeDisc"
  module: "New.Filling.GramLiouville"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GramLiouville.lean"
  lines: "58-59"
  statement_hash: "71fa05773bc1"
  proof_hash: "b0b6e102b52b"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, and let $`P`$ and $`\sigma`$ be finite index sets. Write $`R=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`L\in\mathrm{Mat}_{\sigma\times P}(R)`$ and $`H\in\mathrm{Mat}_{P\times\sigma}(R)`$ with $`LH=I_\sigma`$. Let $`V\subseteq E^\sigma`$ be an $`E`$-linear subspace and put $`s=\dim_E V`$.

Let $`m=B_H(V)\in\mathrm{Mat}_{\sigma\times\{0,\ldots,s-1\}}(R)`$ be the [chosen adelic basis matrix](grh_sublattice_basis.md) of $`V`$ at this rank. Its defining properties are that $`Hm`$ has entries in $`\widehat{\mathcal O}_E`$ and admits a left inverse with entries in $`\widehat{\mathcal O}_E`$, and that there exist a matrix $`y`$ over $`E`$ with the same row and column indices as $`m`$ and an element $`a\in\mathrm{GL}_s(R)`$ such that $`y`$ has a left inverse over $`E`$, the columns of $`y`$ span $`V`$, and $`m=\iota(y)a`$. Here $`\iota(y)`$ is obtained by embedding each entry of $`y`$ into $`R`$.

Let $`\iota:E\hookrightarrow R`$ be the diagonal embedding, applied coordinatewise to vectors. Define
```math
L_H=\{v\in E^\sigma\mid H\iota(v)\in\widehat{\mathcal O}_E^{\,P}\}.
```
In $`V_R=\mathrm{span}_R\iota(V)`$, the corresponding adelic lattice is $`\{x\in V_R\mid Hx\in\widehat{\mathcal O}_E^{\,P}\}`$. Its $`\widehat{\mathcal O}_E`$-basis consists of the columns of $`m`$, and its points in $`\iota(V)`$ are exactly $`\iota(L_H\cap V)`$. We write $`\mathrm{disc}(L_H\cap V)`$ for its discriminant, the real number

```math
\mathrm{disc}(L_H\cap V)=\sqrt{\mathrm{ind}_R\!\left(\det(m^{\mathrm H}m)\right)}.
```

Here $`m^{\mathrm H}`$ is the transpose with the involution induced by CM conjugation applied to its entries, and the determinant is taken in $`R`$. For a unit $`t\in R`$, the [generalized index](grh_gen_index_2.md) $`\mathrm{ind}_R(t)`$ is the reciprocal of the factor by which multiplication by $`t`$ scales additive Haar measure on $`R`$. It is zero for a nonunit. The square root is the real square root, taken to be zero on negative inputs. At $`s=0`$ the column index set is empty and the empty determinant is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GramLiouville.lean#L58-L59)

```lean
/-- The discriminant √[det mᴴm] of the lattice of adelic points of V that H makes integral, for
its basis m = `Filling.sublatticeBasis`, with [·] the generalised index `genIndex`. -/
noncomputable def sublatticeDisc := √(genIndex
  ((sublatticeBasis u V (s := finrank E V)).1ᴴ * (sublatticeBasis u V).1).det)
```
