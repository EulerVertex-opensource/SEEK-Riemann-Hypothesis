---
type: definition
title: "Residue datum for a matrix of finite adeles"
status: draft
depends_on: [grh_vec_to_mat, grh_residue_or_zero]
uses_definitions: [grh_fin_place, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "residueDatum"
  module: "Lib.General.LinearAlgebra.BlockMatrices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/BlockMatrices.lean"
  lines: "31-32"
  statement_hash: "8004b556f658"
  proof_hash: "ea03a638192e"
---

## Statement

Let $`E`$ be a number field, and let $`n`$, $`n'`$, and $`\iota`$ be arbitrary index sets. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. For each finite place $`v\in\Sigma_f`$ of $`E`$ (the finite places), let $`E_v`$ be the completion, $`\mathcal O_v`$ its ring of integers, and $`k_v`$ its residue field. Write $`a_v`$ for the $`v`$-component of a finite adele $`a`$. Let $`\mathrm{red}_v\colon E_v\to k_v`$ be the [reduction map extended by zero](grh_residue_or_zero.md): it sends each element of $`\mathcal O_v`$ to its residue class and every other element to zero.

Given a family $`w\colon\iota\to\Sigma_f`$ and a function $`f\colon\bigl(\prod_{i\in\iota}\mathrm{Mat}_{n'\times n}(k_{w(i)})\bigr)\to\mathbb C`$, we write $`f\circ\mathrm{red}_w`$ for the residue datum of $`(w,f)`$: the function sending each $`x\colon n'\times n\to\mathbb A_{E,f}`$ to

```math
\begin{cases}
f\!\left(\left(\left[\mathrm{red}_{w(i)}\bigl(x(a,b)_{w(i)}\bigr)\right]_{a\in n',\,b\in n}\right)_{i\in\iota}\right),
& \text{if } x(a,b)_{w(i)}\in\mathcal O_{w(i)}\text{ for every }i\in\iota\text{ and }(a,b)\in n'\times n,\\
0, & \text{otherwise}.
\end{cases}
```

The matrices are indexed by $`n'`$ in the rows and $`n`$ in the columns. The integrality condition is vacuous if $`\iota`$ is empty or the matrices have no entries.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/BlockMatrices.lean#L31-L32)

```lean
/-- The function on adelic matrices x equal to f of the family of reductions modulo the places w
i if x is integral at all of them, and 0 otherwise. -/
noncomputable def residueDatum (w : ι → FinPlace E) (f : _ → ℂ) x := ite (∀ i p,
  x p (w i) ∈ LocInt _) (f fun i ↦ (@vecToMat n n' _ x).map (residueOrZero ∘ evalAt (w i))) 0
```
