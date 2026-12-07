---
type: lemma
title: "A property holding for most geometric Frobenius elements holds on a dense set"
status: draft
source:
  kind: note
depends_on: [grh_chebotarev]
uses_definitions: [grh_most_frobenii]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dense_of_mostFrobenii"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "78-80"
  statement_hash: "1a5e1e7520bb"
  proof_hash: "8643611d494b"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a number field with a chosen embedding into $`\Omega`$, and write $`G=\mathrm{Gal}(\Omega/E)`$ with its Galois topology. Let $`p`$ be a predicate on $`G`$. For a finite place $`w`$ of $`E`$, write $`q_w=|\mathcal O_E/w|`$ for its absolute norm.

Suppose that for every nonempty open set $`V\subseteq G`$ there exist a nonempty open set $`O\subseteq V`$ and a finite set $`S`$ of finite places of $`E`$ with the following property. For every finite place $`w\notin S`$ with $`q_w`$ prime, every valuation subring $`A\subseteq\Omega`$ lying over $`w`$, and every $`s\in O`$ such that $`s^{-1}`$ is an arithmetic Frobenius at $`A`$ for $`q_w`$, the predicate $`p(s)`$ holds. Here $`A`$ lies over $`w`$ if its maximal ideal contracts to $`w`$ in $`\mathcal O_E`$. An arithmetic Frobenius at $`A`$ for $`q_w`$ is an element $`\sigma\in G`$ that stabilizes $`A`$ and satisfies $`\sigma(x)\equiv x^{q_w}\pmod{\mathfrak m_A}`$ for every $`x\in A`$, where $`\mathfrak m_A`$ is the maximal ideal of $`A`$.

Then $`\{s\in G:p(s)\}`$ is dense in $`G`$.

## Proof

It suffices to meet every nonempty open $`V\subseteq G`$. Take $`O\subseteq V`$ and $`S`$ as in the hypothesis. The Chebotarev density theorem, applied to the nonempty open set $`O^{-1}`$ and $`S`$, gives $`w\notin S`$ with $`q_w`$ prime, $`A`$ over $`w`$, and an arithmetic Frobenius $`\sigma\in O^{-1}`$ at $`A`$ for $`q_w`$. Then $`s=\sigma^{-1}\in O\subseteq V`$ satisfies $`p(s)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L78-L80)

```lean
lemma dense_of_mostFrobenii {p} (h : ∀ᶠ x in mostFrobenii E, p x.frob) : Dense (Set.ofPred p) :=
  dense_iff_inter_open.2
  (let ⟨_, _, o, n, d⟩ := h · · ·; (chebotarev o.inv n.inv d).elim (by simp; tauto))
```
