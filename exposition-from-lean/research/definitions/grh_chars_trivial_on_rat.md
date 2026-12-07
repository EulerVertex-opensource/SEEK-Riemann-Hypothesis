---
type: definition
title: "Subgroup of continuous characters trivial on the preimage of the diagonal copy of $E$"
status: draft
depends_on: [grh_a, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "charsTrivialOnRat"
  module: "Lib.ClassField.HeckeCharacter.CharacterDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterDefs.lean"
  lines: "18-19"
  statement_hash: "8dd12d6b256b"
  proof_hash: "f843011cfd37"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing $`w`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring formed from the ring of integers of $`E`$, and set $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ (see [the ring](grh_a.md) $`\mathbb A_E`$). The [diagonal map](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ sends $`a`$ to $`((\Phi_w(a))_{w\mid\infty},a)`$, where the second component is the image of $`a`$ under the canonical map to the finite adeles.

Let $`G`$ be a monoid equipped with a topology and let $`f\colon G\to\mathbb A_E`$ be any function. The ambient group consists of continuous monoid homomorphisms $`\chi\colon G\to S^1`$, where $`S^1`$ is the complex unit circle under multiplication. We write $`f^{-1}(E)^\perp`$ for the subgroup with carrier

```math
\left\{\chi\colon G\to S^1\ \middle|\ \chi\text{ is a continuous monoid homomorphism and }\forall x\in G,\ \bigl(f(x)\in \iota(E)\bigr)\Longrightarrow\chi(x)=1\right\}.
```

Here $`\iota(E)=\{\iota(a):a\in E\}`$ includes $`\iota(0)`$. The subgroup contains the constant character $`1`$. It is closed under the pointwise operations: at every $`x`$ with $`f(x)\in \iota(E)`$, the product of two characters in the carrier has value $`1\cdot 1=1`$, and the inverse of a character in the carrier has value $`1^{-1}=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterDefs.lean#L18-L19)

```lean
/-- For a map f from a topological monoid G to the adeles of E, the group of continuous
circle-valued characters of G trivial wherever f(x) lies in E. -/
def charsTrivialOnRat (f : G → 𝔸 E) : Subgroup (G →ₜ* Circle) :=
  ⟨⟨⟨{χ | ∀ x, f x ∈ toAdele.range → χ x = 1}, by simp; grind⟩, by simp⟩, by simp⟩
```
