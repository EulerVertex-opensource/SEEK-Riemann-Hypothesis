---
type: lemma
title: "Eventual membership under an open embedding of Galois groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_embedded_number_field, grh_most_frobenii, grh_frobenius_datum, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mostFrobenii_push"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "72-76"
  statement_hash: "588071677359"
  proof_hash: "9273c3493b7c"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ and $`F`$ be [embedded number fields](../definitions/grh_embedded_number_field.md), number fields with chosen embeddings into $`\Omega`$. Write $`\Sigma_f(E)`$ and $`\Sigma_f(F)`$ for their sets of finite places. Let $`\varphi:\mathrm{Gal}(\Omega/E)\to\mathrm{Gal}(\Omega/F)`$ be an open embedding, and let $`\pi:\Sigma_f(E)\to\Sigma_f(F)`$ be any function. If $`X\subseteq\mathsf{Frob}(E)`$ belongs to the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenius elements, then for $`\mathcal F_F`$-eventually every [Frobenius datum](../definitions/grh_frobenius_datum.md) $`y=(w',A',s')\in\mathsf{Frob}(F)`$, every $`x=(w,A,s)\in\mathsf{Frob}(E)`$ satisfying $`\pi(w)=w'`$ and $`\varphi(s)=s'`$ belongs to $`X`$.

For an embedded number field $`K`$, its finite places are the nonzero prime ideals of its ring of integers. A Frobenius datum consists of a finite place $`w`$ whose absolute norm $`q_w`$ is prime, a valuation subring $`A`$ of $`\Omega`$ lying over $`w`$, and an element $`s\in\mathrm{Gal}(\Omega/K)`$ whose inverse stabilizes $`A`$ and induces the $`q_w`$-power map on its residue field. The condition that $`A`$ lies over $`w`$ means that an integer of $`K`$ lies in $`w`$ exactly when its image lies in the maximal ideal of $`A`$. A set of data belongs to $`\mathcal F_K`$ if every nonempty open set $`V`$ in $`\mathrm{Gal}(\Omega/K)`$ contains a nonempty open subset $`O`$ such that, outside a finite set of finite places of $`K`$, every datum with Frobenius component in $`O`$ belongs to that set.

## Proof

Let $`V`$ be nonempty and open, and put $`U=\varphi^{-1}(V)`$, which is open. If $`U`$ is empty, take $`O=V`$: no datum over $`E`$ maps into it. Otherwise, apply $`X\in\mathcal F_E`$ to $`U`$ to get $`B\subseteq U`$ and a finite set $`S`$, and take $`O=\varphi(B)`$, which is open because $`\varphi`$ is an open embedding, with exceptional set $`\pi(S)`$. If $`w'\notin\pi(S)`$ and $`s'\in O`$, then every $`x`$ with $`\pi(w)=w'`$ and $`\varphi(s)=s'`$ has $`w\notin S`$ and, by injectivity of $`\varphi`$, $`s\in B`$, so $`x\in X`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L72-L76)

```lean
lemma mostFrobenii_push {F} [Field F] [EmbeddedNumberField F] {φ} (hφ : IsOpenEmbedding φ) (π :
  FinPlace E → _) {X} (h : X ∈ mostFrobenii E) : ∀ᶠ y in mostFrobenii F, ∀ x, π x.w = y.w →
  φ x.frob = y.frob → x ∈ X := fun V o n ↦
  by_cases (let ⟨_, _, b, _, d⟩ := h _ (hφ.continuous.1 _ o) ·; ⟨_, by simpa, hφ.isOpenMap _
    b, by simpa, (d.image π).subset (by grind [hφ.1.2, FrobeniusDatum])⟩) (by simp_all; grind)
```
