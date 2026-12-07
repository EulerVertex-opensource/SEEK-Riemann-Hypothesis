---
type: definition
title: "The filter of Frobenius data holding on a cofinite set of places over a nonempty open set of Galois elements"
status: draft
depends_on: [grh_frobenius_datum, grh_embedded_number_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "mostFrobenii"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "51-54"
  statement_hash: "b87a7060758c"
  proof_hash: "a1f1128f8440"
uses_definitions: []
---

## Statement

**Description.** For an [embedded number field](grh_embedded_number_field.md) $`E`$, we write $`\mathcal F_E`$ for the filter on the set $`\mathsf{Frob}(E)`$ of [Frobenius data](grh_frobenius_datum.md) whose members are the sets $`X`$ such that every nonempty open subset $`V`$ of $`G=\mathrm{Gal}(\Omega/E)`$ contains a nonempty open subset $`O`$ for which, at all but finitely many finite places $`w`$, every Frobenius datum at $`w`$ with Frobenius element in $`O`$ lies in $`X`$.

**Scope and conventions.** $`E`$ is an embedded number field, so $`E`$ is a number field with an $`E`$-algebra structure on the fixed ambient field $`\Omega`$. Put $`G:=\mathrm{Gal}(\Omega/E)`$. The sets $`V`$ and $`O`$ are open in the Krull topology on $`G`$. A Frobenius datum is a triple $`(w,A,s)`$ with:
- $`w`$ a finite place of $`E`$, an element of the set $`\Sigma_f`$ of finite places;
- $`A\in\mathrm{Spv}(\Omega)`$ a valuation subring of $`\Omega`$;
- $`s\in G`$, its Frobenius element;

and it is required that $`q_w`$, the absolute norm of $`w`$, is prime, that $`A`$ lies over $`w`$, and that $`s^{-1}`$ is a $`q_w`$-Frobenius at $`A`$. The sets $`V`$ and $`O`$ are subsets of $`G`$.

**Definition.**

```math
\mathcal F_E=\{X\subseteq\mathsf{Frob}(E) \mid \Phi(X)\},
```

where $`\Phi(X)`$ is

```math
\forall V\subseteq G \text{ open and nonempty},\ \exists O\subseteq V \text{ open and nonempty},\ \forall^{\infty} w\in\Sigma_f,\ \forall A,s \text{ with } (w,A,s)\in\mathsf{Frob}(E),\ \big(s\in O\Rightarrow (w,A,s)\in X\big).
```

Here $`\forall^\infty w`$ means that the set of $`w`$ where the condition fails is finite. The quantifier order is $`V`$, then $`O`$, then $`w`$ (cofinitely), then the Frobenius data $`(w,A,s)`$ at $`w`$. $`O`$ depends on $`V`$ and $`X`$ but not on $`w`$. The collection $`\mathcal F_E`$ satisfies the filter axioms: $`\mathsf{Frob}(E)`$ is a member, membership is upward closed, and membership is closed under finite intersection.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L51-L54)

```lean
def mostFrobenii (E : Type) [Field E] [EmbeddedNumberField E] : Filter (FrobeniusDatum E) :=
    ⟨{X | ∀ V, IsOpen V → V.Nonempty → ∃ O ⊆ V, IsOpen O ∧ O.Nonempty ∧ ∀ᶠ w in cofinite, ∀ A s p o
    f, s ∈ O → ⟨w, A, s, p, o, f⟩ ∈ X}, by aesop, fun _ _ _ ↦ by grind [Eventually.mono], fun h k ↦
    (by choose O _ b c d using h · · ·; peel k O b c; grind [this.2.2.2.mp, d.mono])⟩
```
