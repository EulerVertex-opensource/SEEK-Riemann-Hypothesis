---
type: definition
title: "Split place for a geometric Frobenius datum"
status: draft
depends_on: [grh_frobenius_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitPlace"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "24-24"
  statement_hash: "d9b1414bfd94"
  proof_hash: "cc7749e29a2f"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a CM number field with a chosen embedding $`\iota:E\hookrightarrow\Omega`$. Assume that $`E`$ is stably unramified in the sense that it contains a primitive root of unity of order $`5040=7!`$. Let $`r\in\mathbb N`$.

A [Frobenius datum](grh_frobenius_datum.md) $`x\in\mathsf{Frob}(E)`$ consists of a finite place $`w`$ corresponding to a nonzero prime ideal $`\mathfrak p_w\subseteq\mathcal O_E`$, a valuation subring $`A`$ of $`\Omega`$ with maximal ideal $`\mathfrak m_A`$, and an element $`\sigma\in\mathrm{Gal}(\Omega/E)`$. It includes three conditions. The absolute norm $`q=\#(\mathcal O_E/\mathfrak p_w)`$ is prime. The ring $`A`$ lies over $`w`$, meaning that $`\iota(a)\in\mathfrak m_A`$ if and only if $`a\in\mathfrak p_w`$ for every $`a\in\mathcal O_E`$. Finally, $`\sigma^{-1}`$ stabilizes $`A`$ and satisfies $`\sigma^{-1}(b)\equiv b^q\pmod{\mathfrak m_A}`$ for every $`b\in A`$. Thus $`\sigma`$ is a geometric Frobenius at $`A`$.

We say that $`x`$ is split of level $`r`$ exactly when

```math
\ell\notin\mathfrak p_w \quad\text{and}\quad \bar\chi_{\ell^r}(\sigma)=1\text{ in }(\mathbb Z/\ell^r\mathbb Z)^\times.
```

Here $`\ell`$ in the first condition denotes its image in $`\mathcal O_E`$, so that condition says $`w`$ does not lie above $`\ell`$. The cyclotomic character modulo $`\ell^r`$ $`\bar\chi_{\ell^r}`$ gives the action on the $`\ell^r`$-th roots of unity in $`\Omega`$, so the second condition says that $`\sigma`$ fixes each of those roots. The definition allows $`r=0`$, when the second condition is automatic.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L24-L24)

```lean
/-- A triple (w, A, σ): w a place of prime norm not above ℓ, A a place of Ω over w, σ a
geometric Frobenius at A fixing μ_{ℓ^r}. -/
def IsSplitPlace (x : FrobeniusDatum E) := ↑ℓ ∉ x.w.1 ∧ cycCharMod Ω (ℓ ^ r) x.frob = 1
```
