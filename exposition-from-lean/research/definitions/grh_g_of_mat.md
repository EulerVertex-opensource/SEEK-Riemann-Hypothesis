---
type: definition
title: "Element of the adelic unitary group from an adelic matrix preserving the standard form"
status: draft
depends_on: [grh_to_unitary, grh_u_of, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.ofMat"
  module: "Lib.General.LinearAlgebra.ElementOfMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ElementOfMatrix.lean"
  lines: "15-15"
  statement_hash: "efe9d93de893"
  proof_hash: "b4faac1782a0"
uses_definitions: []
---

## Statement

**Setting.** $`E`$ is a CM number field, $`n`$ is a finite index set, and $`s\colon n\to\mathbb Z^\times`$ is a sign vector. The ring $`\mathbb A_E=\bigl(\prod_{v\in V_E^\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ is the adele ring of $`E`$, which is the full adele ring only when $`E`$ is totally complex. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is the diagonal $`n\times n`$ matrix over $`\mathbb A_E`$ whose $`i`$-th diagonal entry is $`s_i`$ at every infinite place and $`1`$ at the finite part. Let $`G(E,s)=G_\infty(E,s)\times G_f(E,n)`$, where $`G_\infty(E,s)`$ is the product over the infinite places of the complex unitary groups $`U(\mathrm{diag}(s))`$, and $`G_f(E,n)`$ is the group of $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ with $`g^{\mathrm H}g=1`$. We use the [identification](grh_to_unitary.md) $`G(E,s)\xrightarrow{\sim}U(J_{s,\mathbb A})`$ with the unitary group of $`J_{s,\mathbb A}`$ over $`\mathbb A_E`$, where $`U(J)=\{g\in\mathrm{GL}_n(\mathbb A_E)\mid g^{\mathrm H}Jg=J\}`$. The conjugate transpose $`g^{\mathrm H}`$ uses the involution on $`\mathbb A_E`$ that is complex conjugation at the infinite components and the involution induced by CM conjugation on $`\mathbb A_{E,f}`$.

**Definition.** Let $`m\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$ satisfy $`m^{\mathrm H}J_{s,\mathbb A}m=J_{s,\mathbb A}`$. Then $`m`$ defines an [element](grh_u_of.md) of $`U(J_{s,\mathbb A})`$ whose underlying element of $`\mathrm{GL}_n(\mathbb A_E)`$ is the unit with matrix $`m`$; its invertibility follows from the invertibility of $`J_{s,\mathbb A}`$ and the identity $`m^{\mathrm H}J_{s,\mathbb A}m=J_{s,\mathbb A}`$. We regard $`m`$ as an element of $`G(E,s)`$ through the inverse of the identification $`G(E,s)\xrightarrow{\sim}U(J_{s,\mathbb A})`$ and denote it again by $`m`$. Concretely, it is the pair $`\bigl((m_v)_{v\in V_E^\infty},m_f\bigr)\in G_\infty(E,s)\times G_f(E,n)`$ obtained by taking the component $`m_v`$ at each infinite place entrywise and the finite part $`m_f`$ by the second projection.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ElementOfMatrix.lean#L15-L15)

```lean
/-- The element of the adelic unitary group of signs s given by an adelic matrix m with m*εm =
ε, ε the standard form. -/
noncomputable def G.ofMat m h := (toUnitary.symm (U.of isUnit_stdForm m h) : G E s)
```
