---
type: lemma
title: "A common eigenvector with eigenvalues prescribed by a linear functional"
status: draft
source:
  kind: note
depends_on: [grh_exists_eigenvector_of_commute]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eigenvector_of_functional'"
  module: "Lib.General.LinearAlgebra.CommonEigenvectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/CommonEigenvectors.lean"
  lines: "106-111"
  statement_hash: "b6d55c84c0f3"
  proof_hash: "444236ce3cd2"
---

## Statement

Let $`k`$ be an algebraically closed field, let $`W`$ be a $`k`$-vector space, and let $`\iota`$ be an index type, possibly empty. Let $`(\varphi_m)_{m\in\iota}`$ be a family of $`k`$-linear endomorphisms of $`W`$, and let $`S\subseteq W`$ be a finite-dimensional subspace. Assume that for every $`m\in\iota`$ and $`x\in S`$, one has $`\varphi_m(x)\in S`$, and that for every $`m,n\in\iota`$ and $`x\in S`$, one has $`\varphi_m(\varphi_n(x))=\varphi_n(\varphi_m(x))`$. Let $`\eta\colon\iota\to k`$ and let $`\ell\colon W\to k`$ be a $`k`$-linear functional. Suppose that $`S\nsubseteq\ker\ell`$ and that $`\ell(\varphi_m(x))=\eta(m)\ell(x)`$ for every $`m\in\iota`$ and every $`x\in W`$. Then there exists $`x\in S`$ with $`x\ne0`$ such that $`\varphi_m(x)=\eta(m)x`$ for every $`m\in\iota`$.

## Proof

Set $`U = S \cap \ker \ell = \{v \in S \mid \ell(v) = 0\}`$. Since $`S \nsubseteq \ker \ell`$, $`U`$ is a proper subspace of $`S`$. Because $`k`$ is algebraically closed and $`S`$ is finite-dimensional, $`\varphi_m`$-invariant, and satisfies $`\varphi_m(\varphi_n(x)) = \varphi_n(\varphi_m(x))`$ for all $`m,n \in \iota`$ and $`x \in S`$, applying [the commuting-family lemma](grh_exists_eigenvector_of_commute.md) to $`U \subsetneq S`$ gives a function $`\chi \colon \iota \to k`$ such that $`\bigcap_{m\in\iota} E_\infty(T_m, \chi(m)) \not\subseteq U`$, where $`T_m = \varphi_m|_S`$ and $`E_\infty(T_m, c) = \bigcup_{r\ge 1}\ker((T_m-cI)^r)`$ (with the empty intersection taken to be $`S`$), together with a nonzero vector $`x \in S`$ satisfying $`\varphi_m(x) = \chi(m)x`$ for every $`m \in \iota`$. We claim that $`\chi = \eta`$ (which holds vacuously if $`\iota`$ is empty). Indeed, suppose for contradiction that $`\chi(m) \ne \eta(m)`$ for some $`m \in \iota`$. For every $`w \in S`$, $`\ell((T_m - \chi(m)I)w) = \ell(\varphi_m(w)) - \chi(m)\ell(w) = (\eta(m) - \chi(m))\ell(w)`$, so by induction $`\ell((T_m - \chi(m)I)^r v) = (\eta(m) - \chi(m))^r \ell(v)`$ for all $`v \in S`$ and $`r \ge 1`$. Since $`\eta(m) - \chi(m) \ne 0`$, every $`v \in \ker((T_m - \chi(m)I)^r)`$ satisfies $`\ell(v) = 0`$ and hence lies in $`U`$. Thus $`E_\infty(T_m, \chi(m)) \subseteq U`$, so $`\bigcap_{m'\in\iota} E_\infty(T_{m'}, \chi(m')) \subseteq E_\infty(T_m, \chi(m)) \subseteq U`$, contradicting $`\bigcap_{m'\in\iota} E_\infty(T_{m'}, \chi(m')) \not\subseteq U`$. Therefore $`\chi(m) = \eta(m)`$ for all $`m \in \iota`$, and $`x`$ satisfies $`\varphi_m(x) = \eta(m)x`$ for every $`m \in \iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/CommonEigenvectors.lean#L106-L111)

```lean
lemma exists_eigenvector_of_functional' (hS : ∀ m, ∀ x ∈ S, φ m x ∈ S)
    (c : ∀ m n, ∀ x ∈ S, φ m (φ n x) = φ n (φ m x)) {η : ι → k} (l : W →ₗ[k] k) (h0 : ¬S ≤ l.ker)
    (h : ∀ m x, l (φ m x) = η m * l x) : ∃ x ∈ S, x ≠ 0 ∧ ∀ m, φ m x = η m • x := by
  have ⟨χ, H, e⟩ := exists_eigenvector_of_commute φ hS c (h0 ∘ comap_subtype_eq_top.1)
  convert e; contrapose H; exact iInf_le_of_le ‹_› (iSup₂_le fun n _ ↦ n.rec bot_le
    fun _ i _ ↦ (by simpa [*] using i ·))
```
