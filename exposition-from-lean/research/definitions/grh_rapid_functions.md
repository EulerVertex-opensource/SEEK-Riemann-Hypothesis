---
type: definition
title: "Subrepresentation of rapidly decreasing automorphic functions"
status: draft
depends_on: [grh_space_is_rapid, grh_space_2, grh_std_form_2, grh_space_height, grh_space_move]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rapidFunctions"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "59-63"
  statement_hash: "442983bd6a89"
  proof_hash: "1b041cb713d2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,I,s)`$. Thus $`V`$ has a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Write $`G=G_\infty\times G_f`$, where $`G_\infty`$ is the product over the infinite places of the complex unitary groups for $`\mathrm{diag}(s)`$, and $`G_f`$ is the unitary group for the identity form over the finite adeles of $`E`$. Write $`\Gamma_V=x^{-1}U(J)(E)x\subseteq G`$ for the conjugated image of the rational unitary group, and $`\mathrm{ht}_V(g)`$ for the [height](grh_space_height.md) of $`g\in G`$. This height is the reciprocal of the first minimum of the [translate](grh_space_move.md) $`V\cdot g`$, cut off at $`1`$ before taking the reciprocal, with the convention $`0^{-1}=0`$.

We write $`\mathcal A^{\mathrm{rd}}(V)`$ for the subrepresentation of the right-translation representation $`R_f`$ on the complex vector space of all functions $`G\to\mathbb C`$ whose underlying space consists exactly of the continuous functions $`F\colon G\to\mathbb C`$ that satisfy all three conditions below.

- For every $`\gamma\in\Gamma_V`$ and every $`g\in G`$, one has $`F(\gamma g)=F(g)`$.
- There exists an open subgroup $`K\le G_f`$ such that for every $`k\in K`$ and every $`g\in G`$, one has $`F(g(1,k))=F(g)`$.
- For every $`B\in\mathbb N`$ there exists $`C\in\mathbb R`$ such that for every $`g\in G`$,

```math
|F(g)|\,\mathrm{ht}_V(g)^B\le C.
```

This space contains the zero function and is closed under pointwise complex linear combinations. The action is the restriction of right translation, $`(k\cdot F)(g)=F(g(1,k))`$ for $`k\in G_f`$, under which the space is invariant.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L59-L63)

```lean
/-- The automorphic functions of rapid decay for the space V, as a subrepresentation of the
complex functions on G under right translation by G_f. -/
noncomputable def rapidFunctions : Subrepresentation (finRightRep E s) := ⟨.ofLinearComb {y |
  V.IsAutomorphic y ∧ V.IsRapid y} ⟨0, isAutomorphic_const .., (⟨·, by simp⟩)⟩ fun _ ⟨a, c⟩ _ ⟨b,
  d⟩ u v ↦ ⟨a.map₂ b
  (u * · + v * ·), fun _ ↦ ⟨_, (by simp; grw [norm_add_le, add_mul] <;> simp; grw [(c _).choose_spec
  ·, (d _).choose_spec])⟩⟩, fun _ _ ↦ .imp (·.comp_mul_right _) (·.comp_mul_right)⟩
```
