---
type: lemma
title: "Hermitian pairing of finite adelic frame vectors"
status: draft
source:
  kind: note
depends_on: [grh_adjoint_mul_vec_fin_frame_vector]
uses_definitions: [grh_splitting, grh_frame_at, grh_fin_frame_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.star_dot_finFrameVector"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "452-454"
  statement_hash: "efd86b6ac7b2"
  proof_hash: "aae4ad22a1cd"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place. Let $`n`$, $`n_0`$, and $`p`$ be finite index sets. Choose signs $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$, Hermitian spaces with a chosen adelic point $`V`$ for $`(E,n,s)`$ and $`V_0`$ for $`(E,n_0,s_0)`$, and a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$. Write $`R=\mathbb A_{E,f}`$ for the finite adele ring, with the involution $`r\mapsto\star r`$ induced by CM conjugation, and write $`\mathbb A_E`$ for the full adele ring. Let $`\star`$ act entrywise on vectors, and for vectors indexed by a finite set $`I`$ write $`x\cdot y=\sum_{j\in I}x_jy_j`$.

For every $`g\in G(E,s)`$, the adelic unitary group with form $`\mathrm{diag}(s)`$ at the infinite places and the identity form at the finite places, and every $`t\in\mathrm{GL}_p(\mathbb A_E)`$, let $`B`$ be the finite component of the [frame matrix](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$, whose column index set is $`(p\sqcup p)\sqcup n_0`$. Write $`F(a,w,b)=B((a\oplus b)\oplus w)\in R^n`$ for the [finite frame vector](../definitions/grh_fin_frame_vector.md) $`\mathrm{fr}_{D,f}(g,t)(a,w,b)`$, where $`\oplus`$ denotes concatenation on disjoint index sets. Then for all $`a\in R^p`$, $`w\in R^{n_0}`$, $`b\in R^p`$, $`a'\in R^p`$, $`w'\in R^{n_0}`$, and $`b'\in R^p`$, in that order,

```math
\star F(a,w,b)\cdot F(a',w',b')
=\star a\cdot b'+\star b\cdot a'+\star w\cdot w'.
```

## Proof

For the conjugate transpose $`B^{\mathrm H}`$ one has $`\star(Bx)\cdot y=\star x\cdot(B^{\mathrm H}y)`$, and $`B^{\mathrm H}`$ sends $`F(a',w',b')`$ to $`(b'\oplus a')\oplus w'`$ because the adjoint of the finite frame swaps the two hyperbolic coordinates. Hence the pairing is $`\star((a\oplus b)\oplus w)\cdot((b'\oplus a')\oplus w')`$, which splits over the three blocks.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L452-L454)

```lean
@[local simp] lemma star_dot_finFrameVector a' w' b' :
  star (D.finFrameVector g t a w b) ⬝ᵥ D.finFrameVector g t a' w' b' = star a ⬝ᵥ b' + star b ⬝ᵥ a' +
  star w ⬝ᵥ w' := by erw [star_mulVec_dotProduct, adjoint_mulVec_finFrameVector]; simp [dotProduct]
```
