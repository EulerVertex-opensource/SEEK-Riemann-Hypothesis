---
type: definition
title: "Global extensions of local crystalline cocycle relations"
status: draft
depends_on: [grh_relations_on, grh_zf_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "crysRels"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "43-43"
  statement_hash: "ec814a160c4c"
  proof_hash: "de3212d22f34"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime, let $`n`$ be a finite index set, and fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, and assume that $`E`$ contains a primitive root of unity of order $`5040`$. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ and let $`u\colon G\to\mathrm{Mat}_{n\times n}(O)`$ be a monoid homomorphism, with matrix multiplication in the codomain.

For each finite place $`v`$ of $`E`$ whose prime ideal contains $`\ell`$, let $`D_v`$ be the subgroup of $`G`$ stabilizing the chosen valuation subring of $`\Omega`$ above $`v`$. Let $`\rho_v`$ be the representation of $`D_v`$ on $`O^n`$ given by $`\rho_v(d)x=u(d)x`$. Write $`j_v\colon D_v\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ for the structure homomorphism supplied by the chosen local chart at $`v`$. The submodule $`Z^1_f(D_v,u)`$ of [crystalline cocycles](grh_zf_at.md) at $`v`$ consists of the maps $`c\colon D_v\to O^n`$ for which there exists $`y\in B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}O^n`$ such that for every $`d\in D_v`$,

```math
1\otimes c(d)=\bigl(j_v(d)\otimes\rho_v(d)\bigr)(y)-y.
```

For a finitely supported function $`a\colon D_v\to\mathrm{Mat}_{n\times n}(O)`$, write $`\widetilde a`$ for its extension to $`G`$ by the zero matrix outside $`D_v`$. Here $`j_v(d)\otimes\rho_v(d)`$ is the tensor product of the action of $`j_v(d)`$ on $`B_{\mathrm{cris}}`$ and the endomorphism $`\rho_v(d)`$ of $`O^n`$. We write $`\mathrm{Rel}_f(u)`$ for the following set of finitely supported functions from $`G`$ to $`\mathrm{Mat}_{n\times n}(O)`$, the zero extensions of the [relations on](grh_relations_on.md) the modules $`Z^1_f(D_v,u)`$.

```math
\mathrm{Rel}_f(u)=
\bigcup_{v\mid\ell}
\left\{\widetilde a\;\middle|\;
 a\colon D_v\to\mathrm{Mat}_{n\times n}(O)\text{ is finitely supported},\quad
 \forall c\in Z^1_f(D_v,u),\quad
 \sum_{d\in\mathrm{supp}(a)} a(d)c(d)=0\text{ in }O^n
\right\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L43-L43)

```lean
/-- The linear relations holding on the crystalline cocycles Z_f of u on the chosen
decomposition group at some v above ℓ, read as relations on functions on Gal(Ω/E). -/
def crysRels := ⋃ v, Finsupp.mapDomain Subtype.val '' relationsOn (ZfAt v u)
```
