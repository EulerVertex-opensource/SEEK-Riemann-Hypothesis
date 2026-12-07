---
type: lemma
title: "Vanishing of a translated character-weighted group algebra element along a homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsChar.groupAlgElem_eq_zero"
  module: "Lib.General.Groups.IrreducibleCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/IrreducibleCharacters.lean"
  lines: "56-61"
---

## Statement

Let $`G`$ be a finite group, let $`H`$ be a group, and let $`i\colon G\to H`$ be a group homomorphism. Let $`V`$ be a finite-dimensional complex vector space with a representation $`\rho\colon G\to\mathrm{GL}_{\mathbb C}(V)`$, character $`\chi_\rho(g)=\mathrm{tr}_{\mathbb C}(\rho(g))`$, and complex-linear extension $`\rho_{\mathrm{alg}}\colon\mathbb C[G]\to\mathrm{End}_{\mathbb C}(V)`$ to the group algebra. Let $`\chi\colon H\to\mathbb C`$ be a character of $`H`$, the character of some finite-dimensional complex representation of $`H`$, and let $`s\in H`$. If

```math
\frac{1}{|G|}\sum_{g\in G}\chi(i(g))\,\chi_\rho(g)=0,
```

then

```math
\rho_{\mathrm{alg}}\!\left(\sum_{g\in G}\chi(i(g)\,s)\,g\right)=0,
```

where the argument is the group-algebra element with coefficients $`g\mapsto\chi(i(g)s)`$.

## Proof

Let $`\tau`$ be a finite-dimensional complex representation of $`H`$ on a space $`W`$ with character $`\chi`$. Consider the representation $`g\mapsto\tau(i(g))\otimes\rho(g)`$ of $`G`$ on $`W\otimes V`$ and its averaging operator

```math
P=\frac1{|G|}\sum_{g\in G}\tau(i(g))\otimes\rho(g)\in\mathrm{End}(W\otimes V).
```

It is an idempotent, the projection onto the $`G`$-invariant vectors. Its trace is $`\frac1{|G|}\sum_g\chi(i(g))\chi_\rho(g)=0`$. Over $`\mathbb C`$ the trace of an idempotent is its rank, so $`P=0`$. Under the canonical isomorphism $`\mathrm{End}(W)\otimes\mathrm{End}(V)\cong\mathrm{End}(W\otimes V)`$, this says that $`\sum_g\tau(i(g))\otimes\rho(g)=0`$ in $`\mathrm{End}(W)\otimes\mathrm{End}(V)`$. Apply the linear map $`\mathrm{End}(W)\otimes\mathrm{End}(V)\to\mathrm{End}(V)`$ given by $`A\otimes C\mapsto\mathrm{tr}(A\,\tau(s))\,C`$. Since $`\mathrm{tr}\bigl(\tau(i(g))\tau(s)\bigr)=\chi(i(g)s)`$, we get

```math
0=\sum_{g\in G}\chi(i(g)s)\,\rho(g)=\rho_{\mathrm{alg}}\Bigl(\sum_{g\in G}\chi(i(g)s)\,g\Bigr).
```

## Formalization

```lean
lemma IsChar.groupAlgElem_eq_zero {χ} (h : IsChar χ) (i : G →* H) s (z :
  finMean (χ ∘ i * ρ.character) = 0) : ρ.asAlgebraHom (groupAlgElem (χ <| i · * s)) = 0 :=
```
