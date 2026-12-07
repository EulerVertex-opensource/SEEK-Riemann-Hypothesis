---
type: definition
title: "The isotropic frame k in standard adelic coordinates"
status: draft
depends_on: [grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.kAdelic"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "85-85"
  statement_hash: "0310e8b3abec"
  proof_hash: "f8edd542a76c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`n,n_0,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$. Take Hermitian spaces with chosen adelic points $`V`$ for $`(E,n,s)`$ and $`V_0`$ for $`(E,n_0,s_0)`$. Each space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ on its index set, satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$ for $`V`$ and the corresponding identity with $`s_0`$ for $`V_0`$. Here $`*`$ is conjugate transpose, the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is diagonal with entries $`s`$ at every infinite place and is the identity at the finite places, and $`\iota`$ is the [diagonal ring embedding](grh_to_adele_2.md) $`t\mapsto((\Phi_w(t))_{w\mid\infty},t)`$, applied entrywise to matrices.

Let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a splitting with matrices $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$. With $`J`$ the Gram matrix of $`V`$ and $`J_0`$ that of $`V_0`$, its defining identities and cardinality condition are

```math
k^*Jk=0,\qquad l^*Jl=0,\qquad l^*Jk=I_p,\qquad i^*Ji=J_0,\qquad i^*Jk=0,\qquad i^*Jl=0,\qquad |n|=|n_0|+2|p|.
```

We write $`\tilde k\in\mathrm{Mat}_{n\times p}(\mathbb A_E)`$ for the isotropic frame $`k`$ in standard adelic coordinates, defined by

```math
\tilde k=x_V^{-1}\,\iota(k),
```

where $`x_V`$ is the frame of $`V`$. The left factor is the underlying matrix of the inverse in $`\mathrm{GL}_n(\mathbb A_E)`$, and the right factor is the matrix obtained by applying $`\iota`$ to each entry of $`k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L85-L85)

```lean
/-- For a splitting of V, the adelic n×p matrix x⁻¹k, x the adelic frame of V: the isotropic
frame k in standard coordinates. -/
def kAdelic := V.x⁻¹.1 * D.k.map toAdele
```
