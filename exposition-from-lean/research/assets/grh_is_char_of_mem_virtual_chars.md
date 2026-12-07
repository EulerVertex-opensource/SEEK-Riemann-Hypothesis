---
type: lemma
title: "Natural linear combinations of characters are characters"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_char_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isChar_of_mem_virtualChars"
  module: "Lib.General.Groups.VirtualCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/VirtualCharacters.lean"
  lines: "23-25"
---

## Statement

Let $`G`$ be a group and $`f : G \to \mathbb{C}`$ a function lying in the $`\mathbb{N}`$-linear span of the [characters](../definitions/grh_is_char_2.md) of $`G`$. Then $`f`$ is itself a [character](../definitions/grh_is_char_2.md) of $`G`$.

## Proof

The set of characters of $`G`$ forms an additive submonoid of $`G \to \mathbb{C}`$: the zero function is the character of the zero-dimensional representation, and the sum of the characters of two finite-dimensional representations $`\rho`$ and $`\sigma`$ is the character of their direct sum $`\rho \oplus \sigma`$, since the trace of a block diagonal map is the sum of the traces of its diagonal blocks. Since the $`\mathbb{N}`$-span of an additive submonoid equals the submonoid itself, $`f`$ belongs to this submonoid and hence is a character.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/VirtualCharacters.lean#L23-L25)

```lean
lemma isChar_of_mem_virtualChars (h : f ∈ virtualChars ℕ G) : IsChar f := (span_nat_eq ⟨⟨IsChar,
  fun ⟨ρ, a⟩ ⟨σ, b⟩ ↦ ⟨.of (.prod ρ.ρ σ.ρ), a ▸ b ▸ by ext; apply trace_prodMap'⟩⟩,
  ⟨default, 1⟩, by ext; apply map_zero⟩).le h
```
