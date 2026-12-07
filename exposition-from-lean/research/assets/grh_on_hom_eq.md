---
type: lemma
title: "Archimedean and finite components of the adelic action on matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_eq"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "109-110"
  statement_hash: "d3473df37f2c"
  proof_hash: "5fc8355bd989"
---

## Statement

Let $`E`$ be a CM number field, let $`n_1`$ and $`n'`$ be finite index sets, and let $`s_1\colon n_1\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign vectors. For a matrix $`J`$ over a ring $`R`$ with involution, write $`U_R(J)`$ for the group of invertible matrices $`a`$ satisfying $`a^*Ja=J`$, where $`a^*`$ is the conjugate transpose. For a sign vector $`s`$ on $`n`$, put

```math
G(E,s)=\left(\prod_{w\in V_E^\infty}U_{\mathbb C}(\mathrm{diag}s)\right)\times U_{\mathbb A_{E,f}}(I_n),
```

where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles with the involution induced by CM conjugation. Let $`s'\otimes s_1`$ be the [product sign vector](../definitions/grh_hom_signs.md) on $`n'\times n_1`$, $`(s'\otimes s_1)(i,j)=s'(i)s_1(j)`$. Let $`\rho_{\mathrm{Hom}}\colon G(E,s_1)\times G(E,s')\to G(E,s'\otimes s_1)`$ be the homomorphism whose value at $`(g,h)`$ acts by $`X\mapsto hXg^{-1}`$ on matrices with rows indexed by $`n'`$ and columns indexed by $`n_1`$, using the underlying adelic matrices of $`g`$ and $`h`$. For every $`p=(g,h)`$, write $`g=((g_w)_w,g_f)`$ and $`h=((h_w)_w,h_f)`$. Then

```math
\rho_{\mathrm{Hom}}(p)=\left(\bigl(h_w\otimes(g_w^{-1})^{\mathsf T}\bigr)_{w\in V_E^\infty},\ h_f\otimes(g_f^{-1})^{\mathsf T}\right).
```

Here $`\otimes`$ is the Kronecker product with row and column indices in $`n'\times n_1`$.

## Proof

By the definition of $`\rho_{\mathrm{Hom}}`$ through the Kronecker product homomorphism, the underlying adelic matrix of $`\rho_{\mathrm{Hom}}(p)`$ is $`B\otimes(A^{-1})^{\mathsf T}`$, where $`A`$ and $`B`$ are the adelic matrices assembled from the components of $`g`$ and $`h`$. Each projection of $`\mathbb A_E`$ to an infinite place or to $`\mathbb A_{E,f}`$ is a ring homomorphism, so applied entrywise it commutes with inverses, transposes and Kronecker products; this gives the stated components, and a unitary group element is determined by its underlying matrix.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L109-L110)

```lean
lemma G.onHom_eq : onHom p =
    (fun w ↦ pairHom _ s₁ (p.1.1 w, p.2.1 w), U.kron (one_mul 1) (by simp) (p.1.2, p.2.2)) := rfl
```
