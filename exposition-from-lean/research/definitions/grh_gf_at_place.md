---
type: definition
title: "Component at a finite place of an element of the finite-adelic group G_f"
status: draft
depends_on: [grh_fin_place]
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Gf.atPlace"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "147-148"
  statement_hash: "8e9e0a8c9c85"
  proof_hash: "a77817917004"
---

## Statement

The map $`{r^{G_f}}_w`$ sends an element of $`G_f`$, viewed as an invertible matrix over the finite adeles, to its component at the finite place $`w`$, an invertible matrix over $`E_w`$.

**Scope and conventions.** Let $`E`$ be a CM number field, and let $`I`$ be a finite set (possibly empty) indexing the rows and columns, with $`n=|I|`$. The ring $`\mathbb{A}_f^E`$ is the finite adele ring of $`E`$. Let $`w`$ be any [finite place](./grh_fin_place.md) of $`E`$, that is, a nonzero prime ideal of $`\mathcal{O}_E`$, and let $`E_w`$ be the $`w`$-adic completion of $`E`$. The unital ring homomorphism $`\mathrm{ev}_w\colon\mathbb{A}_f^E\to E_w`$ is projection to the $`w`$-coordinate.

Write $`x\mapsto \bar{x}`$ for the ring involution on $`\mathbb{A}_f^E`$ induced by CM conjugation on $`E`$ (the unique nontrivial automorphism of $`E`$ fixing its maximal totally real subfield, extended continuously to $`\mathbb{A}_f^E`$). For an $`I\times I`$ matrix $`g=(g_{ij})_{i,j\in I}`$ over $`\mathbb{A}_f^E`$, write $`g^*`$ for its conjugate transpose, obtained by transposing $`g`$ and applying the adelic involution entrywise, so $`(g^*)_{ij}=\overline{g_{ji}}`$. Let $`I_n\in M_n(\mathbb{A}_f^E)`$ be the identity matrix, and define the finite adelic unitary group
```math
G_f = U(I_n) = \{g\in\mathrm{GL}_n(\mathbb{A}_f^E) : g^*g = I_n\}.
```
Because $`g\mapsto g^*`$ is an involutive anti-automorphism of $`M_n(\mathbb{A}_f^E)`$ fixing $`I_n`$, the set $`G_f`$ contains $`I_n`$ and is closed under products and inverses (if $`g^*g=I_n`$, then $`g^{-1}=g^*`$ and $`(g^{-1})^*g^{-1}=gg^{-1}=I_n`$), so $`G_f`$ is a subgroup of $`\mathrm{GL}_n(\mathbb{A}_f^E)`$ with the induced group law.

**Definition.** Define
```math
{r^{G_f}}_w\colon G_f \to \mathrm{GL}_n(E_w),
```
```math
{r^{G_f}}_w = \mathrm{GL}_n(\mathrm{ev}_w)\circ \iota,
```
where $`\iota\colon G_f=U(I_n)\hookrightarrow \mathrm{GL}_n(\mathbb{A}_f^E)`$ is the subgroup inclusion. Because $`\mathrm{ev}_w`$ is a unital ring homomorphism, applying it entrywise defines a unital ring homomorphism $`M_n(\mathbb{A}_f^E)\to M_n(E_w)`$ and hence an induced group homomorphism $`\mathrm{GL}_n(\mathrm{ev}_w)\colon\mathrm{GL}_n(\mathbb{A}_f^E)\to \mathrm{GL}_n(E_w)`$, so the underlying matrix of the image of $`g`$ is $`(\mathrm{ev}_w(g_{ij}))_{i,j\in I}`$. The component map $`{r^{G_f}}_w`$ is a group homomorphism (in particular, a monoid homomorphism) because it is the composite of two group homomorphisms.

The construction uses the following definitions.

- The finite adelic unitary group of a CM field
- Completion of a number field at a finite place
- Evaluation of a finite adele at a finite place


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L147-L148)

```lean
def Gf.atPlace (w : FinPlace E) : Gf E n →* GL n (LocField w) :=
  .comp (map (evalAt w)) (U 1).subtype
```
