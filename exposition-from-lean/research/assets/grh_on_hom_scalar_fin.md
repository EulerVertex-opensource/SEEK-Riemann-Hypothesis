---
type: lemma
title: "The adelic Hom action of finite scalar matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_scalarFin"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "59-60"
  statement_hash: "75ec2f7ea629"
  proof_hash: "f6004efc71a4"
---

## Statement

Let $`E`$ be a CM number field. Let $`n,n'`$ be finite index types and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions. Write $`\mathbb A_{E,f}`$ for the finite adele ring, with involution induced by CM conjugation, and let $`U(\mathbb A_{E,f})=\{u\in\mathbb A_{E,f}:u^*u=1\}`$. For any finite index type $`I`$, let $`u\,1_I`$ denote the scalar matrix $`uI_I`$ in $`G_f(E,I)`$, the finite adelic unitary group of the identity form. The group $`G(E,s)`$ is the product of the archimedean unitary groups of $`\mathrm{diag}(s)`$ and the finite adelic group $`G_f(E,n)`$, with the same convention for other sign functions.

For every $`\nu,\nu'\in U(\mathbb A_{E,f})`$, the Hom-action homomorphism $`\rho_{\mathrm{Hom}}`$, induced by $`\rho_{\mathrm{Hom}}(g,h)\colon X\mapsto hXg^{-1}`$ on $`n'\times n`$ adelic matrices, satisfies
```math
\rho_{\mathrm{Hom}}\bigl((1,\nu\,1_n),(1,\nu'\,1_{n'})\bigr)
=\bigl(1,(\nu'/\nu)\,1_{n'\times n}\bigr)
\quad\text{in }G(E,s'\otimes s).
```
Here $`s'\otimes s`$ is the [product sign vector](../definitions/grh_hom_signs.md), $`(s'\otimes s)(i,j)=s'(i)s(j)`$, each $`1`$ in a pair denotes the corresponding archimedean group identity, and $`\nu'/\nu`$ is group division $`\nu'\nu^{-1}`$.

## Proof

The two inputs have adelic matrices $`aI_n`$ and $`bI_{n'}`$ with $`a=(1,\nu)`$ and $`b=(1,\nu')`$ in $`\mathbb A_E`$, so the adelic matrix of the image is the Kronecker product $`(bI_{n'})\otimes(a^{-1}I_n)^{\mathsf T}=(ba^{-1})I_{n'\times n}`$, using that $`\nu`$ is a unit with inverse $`\nu^*`$. Since $`ba^{-1}=(1,\nu'\nu^{-1})`$ and an element of the adelic unitary group is determined by its matrix, the two sides agree.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L59-L60)

```lean
lemma G.onHom_scalarFin ν ν' : (onHom ((1, scalarFin n ν), 1, scalarFin _ ν') : G E (homSigns s
  s')) = (1, scalarFin _ (ν' / ν)) := ext_mat (by simp [← map_inv, ↓mat_scalarFin]; aesop)
```
