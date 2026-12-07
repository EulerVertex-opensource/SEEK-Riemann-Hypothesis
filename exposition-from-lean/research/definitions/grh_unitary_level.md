---
type: definition
title: "Principal congruence subgroup of the unitary group U(J) modulo g"
status: draft
source:
  kind: note
  location: "Appendix A, item A.50 of the paper"
depends_on: [grh_congruence_gl, grh_is_int_matrix]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "unitaryLevel"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "104-106"
---

## Statement

$`{\Gamma_{\bullet}}(g,J)`$ is the subgroup of $`U(J)`$ consisting of elements that lie in $`\mathrm{GL}_n(R')`$ and are congruent to $`1`$ modulo $`g`$.

**Scope and conventions.** $`A`$ is a commutative ring with a star-ring structure. $`R'\subseteq A`$ is a subring. $`n`$ is a finite index type. $`g\in A^\times`$ is a unit of $`A`$. $`J\in \mathrm{Mat}_{n\times n}(A)`$. $`U(J)\le \mathrm{GL}_n(A)`$ is the subgroup

```math
U(J)=\{\gamma\in \mathrm{GL}_n(A)\;:\; \gamma^{*}\,J\,\gamma=J\},
```

where $`\gamma^*`$ is the conjugate transpose of the matrix $`\gamma`$ (see the note on conjugate transpose). For $`\gamma\in \mathrm{GL}_n(A)`$, write $`M_\gamma\in\mathrm{Mat}_{n\times n}(A)`$ for the underlying matrix. Let $`\mathrm{GL}_n(R')`$ be the image of $`\mathrm{GL}_n(R')\to \mathrm{GL}_n(A)`$. By the result “entrywise characterization of the image of a general linear group over a subring”, $`\gamma\in\mathrm{GL}_n(R')`$ iff all entries of $`\gamma`$ and of $`\gamma^{-1}`$ lie in $`R'`$.

**Definition.** $`{\Gamma_{\bullet}}(g,J)`$ is a subgroup of $`U(J)`$, so its elements are elements of $`U(J)`$. It is given by

```math
{\Gamma_{\bullet}}(g,J)=\Bigl\{\gamma\in U(J)\;:\; \gamma\in \mathrm{GL}_n(R')\ \text{and}\ g^{-1}(M_\gamma-1)\in \mathrm{Mat}_{n\times n}(R')\Bigr\}.
```

The second condition means $`g^{-1}\bigl((M_\gamma)_{ij}-\delta_{ij}\bigr)\in R'`$ for all $`i,j\in n`$. Equivalently, $`(M_\gamma)_{ij}-\delta_{ij}\in R'g`$, as the following calculation shows.
Fix the entry difference $`x=(M_\gamma)_{ij}-\delta_{ij}\in A`$ as in the [definition of the principal congruence subgroup](#statement). Write $`R'g=\{rg:r\in R'\}`$. This set also consists of the finite sums of products $`r_k g`$, since $`\sum_k r_k g=(\sum_k r_k)g`$ and $`R'`$ is closed under finite sums.
If $`x\in R'g`$, take $`r\in R'`$ with $`x=rg`$. Commutativity and associativity in $`A`$ give

```math
g^{-1}x=g^{-1}(rg)=(g^{-1}g)r=r\in R'.
```

Conversely, if $`g^{-1}x\in R'`$, set $`r=g^{-1}x`$. Then in $`A`$,

```math
rg=(g^{-1}x)g=(gg^{-1})x=x.
```

Thus $`x=rg\in R'g`$, proving the equivalence for the given entry difference.

This is the intersection of $`U(J)`$ with the row-wise congruence subgroup of $`\mathrm{GL}_n(R')`$ modulo $`R'\cdot g`$, with all rows selected. That group consists of $`\gamma\in U(J)`$ with $`\gamma\in\mathrm{GL}_n(R')`$ and $`(M_\gamma-1)_{ij}\in R'\cdot g`$ for all $`i,j`$. The explicit set above gives the carrier of that same subgroup. The proof of equality of carriers follows from the equivalence of the two membership conditions.

The proof in the formalization also uses the following results.

- Row-wise congruence subgroup of $`\mathrm{GL}_n(O)`$ modulo an $`O`$-submodule $`M`$ [↗](grh_congruence_gl.md)
- [Matrices with entries in a subring](grh_is_int_matrix.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L104-L106)

```lean
noncomputable def unitaryLevel (g : Aˣ) J :=
  ((congruenceGL (R' ∙ ↑g) id).subgroupOf (U J)).copy {k | k.1 ∈ intGL n R' ∧
  IsIntMatrix R' (g⁻¹ • (k.1.1 - 1))} (by simp [congruenceGL, ↓Filling.mem_span_unit_iff]; rfl)
```
