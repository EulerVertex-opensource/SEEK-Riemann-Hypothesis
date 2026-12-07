---
type: definition
title: "Adelic radical element for the stabilizer of an isotropic line"
status: draft
depends_on: [grh_a, grh_to_adele_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineRadical"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "179-180"
  statement_hash: "598169a8f601"
  proof_hash: "e1c37685c136"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`A=\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ (the [ring](grh_a.md) attached to $`E`$) and let $`\iota:E\to A`$ be the [diagonal embedding](grh_to_adele_2.md) given by the chosen embeddings at infinity and the canonical map at the finite places. Write $`j\in E`$ for the element specified by the Weil data and $`H`$ for conjugate transpose when used as a superscript.

Let $`n,m`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign functions. Write $`\varepsilon_s`$ and $`\varepsilon_t`$ for the standard adelic forms, diagonal with the indicated signs at each infinite place and equal to the identity at the finite places. Take spaces $`V'`$ and $`V`$ of signs $`t`$ and $`s`$, respectively, with Gram matrices $`J'`$ and $`J`$ over $`E`$ and invertible adelic frames $`x'`$ and $`x`$. Their frame identities are $`(x')^H\iota(J')x'=\varepsilon_t`$ and $`x^H\iota(J)x=\varepsilon_s`$, where $`\iota`$ acts entrywise on matrices.

Let $`P=\{\ast\}`$ be a one-element index set. Fix a splitting $`D`$ of $`V'`$ with smaller space $`V`$ and isotropic frames indexed by $`P`$. Its data are $`k,l\in\mathrm{Mat}_{m\times P}(E)`$ and $`i\in\mathrm{Mat}_{m\times n}(E)`$, with $`k^HJ'k=l^HJ'l=0`$, $`l^HJ'k=I_P`$, $`i^HJ'i=J`$, $`i^HJ'k=i^HJ'l=0`$, and $`|m|=|n|+2|P|`$.

For every pair $`q=(c,b)`$ in $`\mathrm{Mat}_{n\times P}(A)\times\mathrm{Mat}_{P\times P}(A)`$, set $`C=x^{-1}c`$ and $`B=\iota(2)b`$. Define the adelic frame matrices and coordinate maps by $`K=(x')^{-1}\iota(k)`$, $`U=(x')^{-1}\iota(i)x`$, $`L=K^H\varepsilon_t`$, and $`R=\varepsilon_s U^H\varepsilon_t`$. We write $`\mathsf n_D(c,b)`$ for the radical element of the splitting $`D`$ at $`(C,B)`$: it is the element of $`G(E,t)`$ represented by the adelic matrix

```math
I_m-UCL+K(C^H\varepsilon_s)R-K\Bigl[\iota(2^{-1})\bigl(\iota(j^{-1})(B+B^H)+C^H\varepsilon_s C\bigr)\Bigr]L.
```

Here scalars from $`A`$ act entrywise, and $`G(E,t)`$ is the product of the complex unitary groups for $`\mathrm{diag}(t)`$ at the infinite places and the unitary group for the identity form over $`\mathbb A_{E,f}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L179-L180)

```lean
/-- The element n(x⁻¹c, b + b*) of the radical of the stabiliser of the line, for q = (c,b) and
x the adelic frame of V. -/
abbrev lineRadical (q : Matrix n _ (𝔸 E) × _) :=
  D.radicalElt (V.x⁻¹.1 * q.1) (toAdele (2 : E) • q.2)
```
