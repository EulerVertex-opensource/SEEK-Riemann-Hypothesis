---
type: definition
title: "Standard pointed definite space"
status: draft
depends_on: [grh_space_2, grh_std_form_2, grh_cm_type_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "stdSpace"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "310-310"
  statement_hash: "5966bf5c3f6d"
  proof_hash: "59c58309aee0"
uses_definitions: []
---

## Statement

Let $`E`$ be a field equipped with [a CM type](grh_cm_type_2.md), and let $`n`$ be a finite index set. We write $`I_n`$ for the [Hermitian space with a chosen adelic point](grh_space_2.md) with index set $`n`$ and all signs $`+1`$ whose matrix and distinguished adelic point are both identities; the space is named after its Gram matrix.

Here $`\mathbf 1:n\to\mathbb Z^\times`$ is the constant function with value $`1`$, $`V_E^\infty`$ is the set of infinite places of $`E`$, and
```math
\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}.
```
The defining data and compatibility condition are
```math
J=I_n\in\mathrm{Mat}_{n\times n}(E),\qquad
x=1\in\mathrm{GL}_n(\mathbb A_E),
```
```math
x^{H}\,\iota(J)\,x
=J_{\mathbf 1,\mathbb A}
=\mathrm{diag}_{i\in n}\bigl((v\mapsto 1),1\bigr)
=I_n.
```
In this formula, $`x`$ denotes its underlying matrix, $`H`$ denotes conjugate transpose using the adelic involution, $`J_{\mathbf 1,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md) for the signs $`\mathbf 1`$, and $`\iota(J)`$ applies the [diagonal embedding](grh_to_adele_2.md) $`\iota:E\to\mathbb A_E`$ entrywise, with the place embeddings supplied by the CM type. Identity matrices have diagonal entries $`1`$ and off-diagonal entries $`0`$. The index set $`n`$ may be empty; no nonemptiness hypothesis is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L310-L310)

```lean
@[simps] def stdSpace : Space E n 1 := ⟨1, 1, by simp [stdForm]; rfl⟩
```
