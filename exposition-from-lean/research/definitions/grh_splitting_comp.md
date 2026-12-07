---
type: definition
title: "Composition of Hermitian Space Splittings"
status: draft
depends_on: [grh_splitting, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.comp"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "194-196"
  statement_hash: "df1c673301ec"
  proof_hash: "f8909b1bb643"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`n,n_1,n_0,p`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$, $`s_1\colon n_1\to\mathbb Z^\times`$, and $`s_0\colon n_0\to\mathbb Z^\times`$, and let $`V,V_1,V_0`$ be spaces with those respective indices and sign functions. For a space $`W`$ with index set $`m`$ and sign function $`t`$, the data are a matrix $`J_W`$ over $`E`$ and an invertible adelic matrix $`x_W`$, both indexed by $`m\times m`$. They satisfy $`x_W^{\mathrm H}(J_W)_{\mathbb A}x_W=J_{t,\mathbb A}`$, where $`(J_W)_{\mathbb A}`$ is the entrywise diagonal embedding into the adeles using the chosen embeddings at infinity. The [standard form](grh_std_form_2.md) $`J_{t,\mathbb A}`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity on the finite adelic factor. The superscript $`\mathrm H`$ denotes conjugate transpose.

Given a [splitting](grh_splitting.md) $`D=(k,l,i)\in\mathrm{Spl}_p(V,V_0)`$ of $`V`$ over $`V_0`$ indexed by $`p`$, let $`q`$ be a finite index set and let $`D'=(k',l',i')\in\mathrm{Spl}_q(V_0,V_1)`$ be a splitting of $`V_0`$ over $`V_1`$ indexed by $`q`$. Write $`\mathrm{Mat}_{a,b}(E)`$ for matrices with row set $`a`$ and column set $`b`$. The composition, denoted $`D\circ D'\in\mathrm{Spl}_{p\sqcup q}(V,V_1)`$, is the splitting of $`V`$ over $`V_1`$ indexed by the disjoint union $`p\sqcup q`$ whose matrices are

```math
K=[\,k\mid ik'\,],\qquad L=[\,l\mid il'\,],\qquad I=ii'.
```

Here brackets denote column concatenation, with the first block on the $`p`$ summand and the second on the $`q`$ summand. In particular, $`K,L\in\mathrm{Mat}_{n,p\sqcup q}(E)`$ and $`I\in\mathrm{Mat}_{n,n_1}(E)`$. The required conditions are the two isotropy identities, the pairing of the two frames, preservation of the form on $`V_1`$, orthogonality to both frames, and the cardinality identity, respectively:

```math
K^{\mathrm H}J_VK=0,\qquad L^{\mathrm H}J_VL=0,\qquad L^{\mathrm H}J_VK=\mathrm{Id}_{p\sqcup q},
```

```math
I^{\mathrm H}J_VI=J_{V_1},\qquad I^{\mathrm H}J_VK=0,\qquad I^{\mathrm H}J_VL=0,\qquad |n|=|n_1|+2|p\sqcup q|.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L194-L196)

```lean
/-- From splittings of V over V₀ (rank p) and V₀ over V₁ (rank q), the splitting of V over V₁
with frames (k, ik'), (l, il') and embedding ii'. -/
def comp [Fintype q] (D' : V₀.Splitting V₁ q) : V.Splitting V₁ (p ⊕ q) := by
  use D.k.fromCols (D.i * D'.k), D.l.fromCols (D.i * D'.l), D.i * D'.i <;>
  simp +arith [D.card_eq, D'.card_eq, ← Matrix.mul_assoc] <;> simp
```
