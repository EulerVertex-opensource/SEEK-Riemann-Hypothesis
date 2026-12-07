---
type: definition
title: "Space of adelic Gram points for the standard form over a CM field"
status: draft
depends_on: [grh_a, grh_to_adele_2, grh_std_form_2, grh_cm_type_2, grh_place_embedding]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Space"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "268-271"
  statement_hash: "a17fdba55c57"
  proof_hash: "97f38376e260"
uses_definitions: [grh_af]
---

## Statement

**Description.** For a CM field $`E`$, a finite index set $`n`$ and a sign vector $`s`$, a Hermitian space with a chosen adelic point, denoted $`V`$, is a pair consisting of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that the conjugate transpose of $`x`$, the image of $`J`$ and $`x`$ multiply to the standard form.

**Scope and conventions.** $`E`$ is a field equipped with [a CM type](grh_cm_type_2.md). It is used as a number field through $`\mathbb{A}_E`$. $`n`$ is a finite index set, and $`s : n \to \mathbb{Z}^\times`$, so each $`s_i\in\{\pm1\}`$. The adele ring is $`\mathbb{A}_E=\mathbb{C}^{V_E^\infty}\times\mathbb{A}_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. The map $`\iota:E\to\mathbb{A}_E`$ is the [diagonal embedding](grh_to_adele_2.md), the ring homomorphism built from the [place embeddings](grh_place_embedding.md) and the structure map to the finite adeles. It is applied entrywise to $`J`$. The [standard form](grh_std_form_2.md) is
```math
J_{s,\mathbb{A}}=\mathrm{diag}_{i\in n}\big((v\mapsto s_i),\,1\big)\in M_n(\mathbb{A}_E).
```
The diagonal entry $`i`$ has infinite component the constant function $`s_i`$ and finite component $`1`$. The conjugate transpose $`x^{\mathrm H}`$ is obtained by transposing $`x`$ and applying the adelic involution entrywise. This involution applies complex conjugation at each infinite coordinate. For a [finite adele](grh_af.md) $`a`$, its image has $`w`$-component $`c_{\bar w,w}(a_{\bar w})`$, where $`\bar w`$ is the conjugate finite place and $`c_{\bar w,w}:E_{\bar w}\to E_w`$ is the map of completions induced by the CM involution of $`E`$. In the Gram condition, $`x`$ also denotes the underlying matrix of the unit $`x\in \mathrm{GL}_n(\mathbb{A}_E)`$.

**Definition.** A Hermitian space with a chosen adelic point $`V`$, depending on $`E`$, $`n`$ and $`s`$, consists of
- a matrix $`J \in M_n(E)`$,
- an invertible matrix $`x \in \mathrm{GL}_n(\mathbb{A}_E)`$,
- the Gram condition $`x^{\mathrm H}\cdot \iota(J)\cdot x=J_{s,\mathbb{A}}`$.

Equivalently, such spaces are the elements of
```math
\Big\{(J,x)\;:\;J\in M_n(E),\ x\in \mathrm{GL}_n(\mathbb{A}_E),\ x^{\mathrm H}\,\iota(J)\,x=J_{s,\mathbb{A}}\Big\}.
```
The definition imposes no further conditions on $`J`$, such as Hermitian or invertible.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L268-L271)

```lean
structure Space n [Fintype n] s where
  J : Matrix n n E
  x : GL n (𝔸 E)
  gram_point : x.1ᴴ * J.map toAdele * x.1 = stdForm E s
```
