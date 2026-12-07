---
type: definition
title: "Determinant character of a pair of adelic unitary groups"
status: draft
depends_on: [grh_aut_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairChar"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "291-292"
  statement_hash: "e768b2da4161"
  proof_hash: "77820548a7ed"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions, with values in $`\{1,-1\}`$. Let $`a,b\in\widehat{[U(1)]}`$ be [automorphic characters](grh_aut_char.md) of $`E`$, that is, continuous homomorphisms from the norm-one adelic group $`U(1)(\mathbb A)=\{u\in\mathbb A_E:u\bar u=1\}`$ to the complex unit circle, each taking the value $`1`$ whenever its argument belongs to the diagonal image of $`E`$ in $`\mathbb A_E`$.

For $`G(E,s)`$, the factor at each infinite place is the complex unitary group of $`\mathrm{diag}(s)`$, and the finite adelic factor is the unitary group of the identity matrix indexed by $`n`$. Here the unitary group of a form $`J`$ consists of the invertible matrices $`g`$ satisfying $`g^*Jg=J`$, with $`g^*`$ the conjugate transpose. Define $`G(E,s')`$ using $`n'`$ and $`s'`$ in the same way. On each group, $`\det`$ is the determinant of the corresponding adelic matrix, valued in $`U(1)(\mathbb A)`$.

We write $`\chi_{a,b}`$ for the monoid homomorphism from $`G(E,s)\times G(E,s')`$ to the multiplicative monoid $`\mathbb C`$ given by

```math
\chi_{a,b}(g,h)=a(\det h)\,b(\det g)^{-1}.
```

The inverse is taken in the unit circle, and the product is included in $`\mathbb C`$. The homomorphism sends $`(1,1)`$ to $`1`$ and preserves products because the determinant and both characters preserve multiplication and inversion is multiplicative in the abelian unit circle.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L291-L292)

```lean
/-- For characters a, b of [U(1)], the complex character (g, h) ↦ a(det h) b(det g)⁻¹ of G(s) ×
G(s′). -/
def pairChar : G E s × G E s' →* ℂ :=
  Circle.coeHom.comp ((b⁻¹.1.1.comp G.det).coprod (a.1.1.comp G.det))
```
