---
type: definition
title: "The module of crystalline cocycles at a place above ℓ"
status: draft
depends_on: [grh_crys_cocycles, grh_place_over]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ZfAt"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "39-39"
  statement_hash: "c6e981764e6e"
  proof_hash: "69e19586d236"
---

## Statement

Let $`\ell`$ be prime and let $`n`$ be a finite index set. Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a CM number field with a specified embedding into $`\Omega`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`v`$ be a finite place of $`E`$ whose prime ideal contains $`\ell`$. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$, and let $`u\colon\mathrm{Gal}(\Omega/E)\to\mathrm{Mat}_{n\times n}(O)`$ be a unital monoid homomorphism, with matrix multiplication in the codomain.

Write $`A_v`$ for the [chosen valuation subring](grh_place_over.md) of $`\Omega`$ above $`v`$, and let $`D_v=D_{A_v}=\{\sigma\in\mathrm{Gal}(\Omega/E):\sigma(A_v)=A_v\}`$ be its decomposition group. Use the map $`j_v\colon D_v\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ supplied by the chosen local embedding $`\iota_{\ell,v}`$ at $`v`$. This is the open embedding compatible with the chosen embedding $`\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$ inducing $`A_v`$. Put $`T=O^n`$, with $`g\in D_v`$ acting by the matrix $`u(g)`$ via the subgroup inclusion. Let $`B=B_{\mathrm{cris}}`$ denote the period ring used here, Colmez’s $`B_{\max}=B^+[1/\mu]`$, with its $`G_\ell`$-action. On $`B\otimes_{\mathbb Z_\ell}T`$, write $`g\cdot y`$ for the diagonal action given on pure tensors by $`g\cdot(b\otimes t)=(j_v(g)\cdot b)\otimes(u(g)t)`$.

We write $`Z^1_f(D_v,u)`$ for the following $`O`$-submodule of the space of all functions $`D_v\to T`$, with pointwise addition, zero and scalar multiplication.

```math
Z^1_f(D_v,u)=\left\{c\colon D_v\to T\ \middle|\ \exists y\in B\otimes_{\mathbb Z_\ell}T,\ \forall g\in D_v,\quad 1\otimes c(g)=g\cdot y-y\right\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L39-L39)

```lean
/-- The O-module Z_f at v: crystalline cocycles (`crysCocycles`) of the decomposition group of the
chosen place above v, with values in O^n acted on through u. -/
def ZfAt := crysCocycles (actionRep O (n → ↑O) (u.comp (decompGroup _ (placeOver v.1)).subtype))
```
