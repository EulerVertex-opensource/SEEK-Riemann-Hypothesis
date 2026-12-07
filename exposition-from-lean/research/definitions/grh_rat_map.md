---
type: definition
title: "Adelic matrix of a rational linear map in the chosen frames"
status: draft
depends_on: [grh_space_2, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratMap"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "152-152"
  statement_hash: "923566459853"
  proof_hash: "cc85c1f5f3a6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`\mathbb A_E`$ for the product of one copy of $`\mathbb C`$ for each infinite place and the finite adele ring of $`E`$. Let $`\iota:E\to\mathbb A_E`$ be the [diagonal map](grh_to_adele_2.md) with components $`\Phi_w`$ at the infinite places and the canonical map into the finite adeles. For a matrix $`M`$ over $`E`$, write $`\iota(M)`$ for entrywise application of $`\iota`$.

Let $`n,n'`$ be finite index sets, with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. A [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ with indices $`n`$ and signs $`s`$ has a matrix $`J\in\mathrm{Mat}_{n,n}(E)`$, a frame $`X\in\mathrm{GL}_n(\mathbb A_E)`$, and a Gram condition

```math
X^{\mathrm H}\iota(J)X=J_{s,\mathbb A}.
```

Here $`X^{\mathrm H}`$ is the adelic conjugate transpose, and $`J_{s,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md), the diagonal adelic matrix with entries $`s(a)`$ on the diagonal at every infinite place and the identity matrix at the finite places. Let $`V'`$ have the corresponding data $`J',X'`$ and Gram condition for $`n',s'`$.

For any $`i\in\mathrm{Mat}_{n,n'}(E)`$, we write $`\tilde\imath\in\mathrm{Mat}_{n,n'}(\mathbb A_E)`$ for the adelic matrix of $`i`$ in the chosen frames of $`V`$ and $`V'`$, defined by

```math
\tilde\imath=X^{-1}\,\iota(i)\,X'.
```

The outer factors are the underlying matrices of the inverse frame of $`V`$ and the frame of $`V'`$, respectively.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L152-L152)

```lean
/-- For a matrix i over E and spaces V, V' with adelic frames x, x', the adelic matrix x⁻¹ i x'. -/
def ratMap (V' : Space E _ s') (i : Matrix n n' _) := V.x⁻¹.1 * i.map (toAdele (E := E)) * V'.x.1
```
