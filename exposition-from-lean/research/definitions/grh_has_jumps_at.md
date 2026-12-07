---
type: definition
title: "Prescribed Hodge–Tate jump multiplicities at a valuation subring"
status: draft
depends_on: [grh_jumps_rel_at, grh_over_gp, grh_induces_place, grh_hodge_tate_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasJumpsAt"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "52-52"
  statement_hash: "ac2cddb84eb1"
  proof_hash: "57a0c6db294d"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime, let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a field equipped with an $`E`$-algebra structure on $`\Omega`$ with structure map $`a:E\to\Omega`$. Let $`m`$ be a finite index type and put $`K=\overline{\mathbb Q}_\ell`$. Fix a group homomorphism $`r:\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_m(K)`$, a valuation subring $`A\subseteq\Omega`$ (allowing $`A=\Omega`$), and a ring isomorphism $`\iota_\ell:\mathbb C\to K`$. Let $`J`$ assign a multiset of integers to each unital ring homomorphism $`E\to\mathbb C`$.

Write $`D_A`$ for the stabilizer of $`A`$ in $`\mathrm{Gal}(\Omega/E)`$ and $`\rho=r|_{D_A}`$ for the restriction of $`r`$ to $`D_A`$, acting on column vectors in $`K^m`$. Write $`G_\ell=\mathrm{Gal}(K/\mathbb Q_\ell)`$ and let $`c:K\to\mathbb C_\ell`$ be the canonical inclusion into the field of $`\ell`$-adic complex numbers. An $`\ell`$-adic embedding inducing $`A`$, $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(A)`$, consists of a ring embedding $`e_L:\Omega\to K`$ and a structure of [group](grh_over_gp.md) over $`G_\ell`$ on $`D_A`$, given by an open group embedding $`j_L:D_A\to G_\ell`$, such that $`(e_L,j_L)`$ [induces](grh_induces_place.md) $`A`$ and identifies $`D_A`$ with a decomposition group in $`G_\ell`$.

We say that $`r`$ has Hodge–Tate jumps $`J`$ at $`A`$ if for every $`L\in\mathrm{Emb}_\ell(A)`$, every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma:K\to\mathbb C_\ell`$, and every $`g\in G_\ell`$, the condition $`\gamma(x)=c(g(x))`$ for all $`x\in K`$ implies that for every $`u\in\mathbb Z`$,

```math
\mathrm{count}_u\!\left(J\!\left(\iota_\ell^{-1}\circ g^{-1}\circ e_L\circ a\right)\right)
=\mathrm{jump}_L(\rho,\gamma,u).
```

Here $`\mathrm{count}_u`$ is the multiplicity of $`u`$ in the multiset. The jump on the right is the dimension over $`K`$ of the [space of Hodge–Tate maps](grh_hodge_tate_maps.md) $`\mathrm{HT}_u(\rho,\gamma)`$, formed using the map $`j_L`$ of $`L`$, with the value set to zero if that space is infinite-dimensional. The universal condition is vacuous if there is no datum $`L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L52-L52)

```lean
/-- For each embedding inducing A above ℓ and each compatible τ: E → Q̄_ℓ, the Hodge–Tate jumps
of r, with multiplicity, are J(τ). -/
abbrev HasJumpsAt := JumpsRelAt r A Eq J
```
