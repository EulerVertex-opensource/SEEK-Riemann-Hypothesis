---
type: definition
title: "Row-wise congruence subgroup of GL_n(O) modulo an O-submodule M"
status: draft
depends_on: []
uses_definitions: [grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "congruenceGL"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "168-171"
  statement_hash: "63c6e4a07c1e"
  proof_hash: "e7d0f9a4ab73"
---

## Statement

Setting: $`n`$ is a finite index set, $`m`$ is an arbitrary index set, $`R`$ is a commutative ring, $`O`$ is a subring of $`R`$, and $`M`$ is an $`O`$-submodule of $`R`$ (with $`R`$ viewed as an $`O`$-module). Let $`e\colon m\to n`$ be a function selecting rows. We write $`\Gamma_e(M)`$ for the subgroup of the group $`\mathrm{GL}_n(R)`$ of invertible $`n\times n`$ matrices over $`R`$ defined by $`\Gamma_e(M)=\{g\in\mathrm{GL}_n(R) : g\in\mathrm{GL}_n(O)\text{, and } (g-1)_{e(i),j}\in M\text{ for every } i\in m \text{ and every } j\in n\}`$.

Here $`\mathrm{GL}_n(O)`$ is the integral general linear group, the subgroup of $`\mathrm{GL}_n(R)`$ consisting of the $`g`$ such that all entries of $`g`$ and of $`g^{-1}`$ lie in $`O`$. The matrix $`g-1`$ is the underlying $`R`$-matrix of $`g`$ minus the identity matrix, and $`(g-1)_{e(i),j}`$ is its entry in row $`e(i)`$ and column $`j`$. The condition says that row $`e(i)`$ of $`g`$ is congruent to row $`e(i)`$ of the identity matrix modulo $`M`$, entry by entry, for each $`i`$. The set is a subgroup because it contains $`1`$ and is closed under division: if $`g,k`$ lie in the set, then so does $`gk^{-1}`$. The closure under division uses that $`k^{-1}`$ has entries in $`O`$ and that $`M`$ is closed under $`O`$-linear combinations. Only the rows $`e(i)`$ are constrained, so rows of $`g`$ outside the range of $`e`$ are unconstrained apart from $`g\in\mathrm{GL}_n(O)`$. If $`m=n`$ and $`e=\mathrm{id}`$, this is the principal congruence subgroup $`\Gamma(M)=\Gamma_{\mathrm{id}}(M)`$ of level $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L168-L171)

```lean
/-- The group of matrices in GL_n(O) whose rows e(i) are congruent to those of 1 modulo M; for e
the identity, the principal congruence subgroup of level M. -/
def congruenceGL (M : Submodule O R) (e : m → n) := Subgroup.ofDiv
  {g ∈ intGL n O | ∀ i j, (g.1 - 1) (e i) j ∈ M} ⟨1, by simp⟩ fun g ⟨a, b⟩ k ⟨c, d⟩ ↦ ⟨div_mem a c,
  fun i j ↦ (congrFun₂ (by simp [sub_mul] : (k.2ᵀ * (_ - _)ᵀ)ᵀ = _) ..).subst
  (M.sum_smul_mem (⟨_, (mem_intGL.1 c).2 · j⟩) fun l _ ↦ sub_mem (b ..) (d ..))⟩
```
