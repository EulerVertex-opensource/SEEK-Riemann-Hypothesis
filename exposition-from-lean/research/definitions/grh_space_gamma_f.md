---
type: definition
title: "Finite adelic image of the rational unitary group"
status: draft
depends_on: [grh_emb_fin, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Γf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "294-294"
  statement_hash: "90840dbac3fd"
  proof_hash: "ff2e229e7487"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adele ring. The map $`\iota\colon E\to\mathbb A_E`$ uses the chosen embeddings at the infinite places and the canonical embedding into the finite adeles. Write $`\mathrm{pr}_f`$ for the finite projection, applied entrywise to matrices, and $`M^*`$ for conjugate transpose with respect to the relevant involution.

Let $`V`$ be a [space](grh_space_2.md) with matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$, point $`x=x_V\in\mathrm{GL}_n(\mathbb A_E)`$, and Gram identity $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`\iota`$ is applied entrywise to $`J`$ and $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md). The standard form is $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix on the finite adeles.

We write $`\Gamma_{V,f}`$ for the subgroup of $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=I_n\}`$ given by the image of the [finite adelic component](grh_emb_fin.md) $`\gamma\mapsto(x_V^{-1}\gamma x_V)_f=\mathrm{pr}_f(x^{-1}\iota(\gamma)x)`$ of the rational unitary homomorphism, from the rational unitary group $`U(J)(E)`$. Thus its underlying set is
```math
\Gamma_{V,f}=\bigl\{\mathrm{pr}_f(x^{-1}\iota(\gamma)x)\mid \gamma\in\mathrm{GL}_n(E),\ \gamma^*J\gamma=J\bigr\},
```
with subgroup operations inherited from $`G_f(E,n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L294-L294)

```lean
/-- For a space (J, x), the subgroup of G_f formed by the finite parts of the elements x^{-1} γ
x, γ in U(J)(E). -/
abbrev Γf := V.embFin.range
```
