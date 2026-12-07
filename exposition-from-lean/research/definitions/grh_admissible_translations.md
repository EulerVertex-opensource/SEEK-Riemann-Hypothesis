---
type: definition
title: "Admissible translation families"
status: draft
depends_on: [grh_pi_g_bar, grh_data_translations, grh_translations, grh_init_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.admissibleTranslations"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "269-269"
  statement_hash: "8c2466f1f367"
  proof_hash: "f9e8049f6903"
uses_definitions: []
---

## Statement

For fixed parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and any $`q\in\mathbb N`$, the admissible translations are families of finite-adele-valued functions whose entries, after multiplication by the complex conjugate of $`\overline{\pi_G}`$, are integral at every finite place not dividing $`q`$.

Let $`E`$ be the CM field of $`D`$, let $`\mathbb A_{E,f}`$ denote its finite adele ring, and set $`X_k=\mathrm{Fin}(n_k-1)\sqcup\{*\}`$ for $`k\in\mathbb N`$, where $`\mathrm{Fin}(n_k-1)=\{0,\dots,n_k-2\}`$ is the set of [initial basis indices](grh_init_index.md). Let $`K\subset E`$ be the imaginary quadratic field of $`P`$, let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$, and write $`\iota:\mathcal O_K\to\mathcal O_E`$ for the algebra map, so that $`\overline{\pi_G}`$, the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$, is the conjugate of $`\iota(\pi_G)`$, and let $`\delta\in\mathbb A_{E,f}`$ be the canonical image of the complex conjugate of $`\overline{\pi_G}`$. Let $`\mathrm{Translations}`$ be the set of [families of finite adelic translation matrices](grh_data_translations.md). We write $`\mathrm{Adm}_D(q)`$ for the set of admissible translation families. Then
```math
\mathrm{Translations}=\prod_{k\in\mathbb N}(X_{k+1}\times X_k\to\mathbb A_{E,f}),
```
```math
\mathrm{Adm}_D(q)
=\left\{t\in \mathrm{Translations}\ \middle|\ 
\forall k\in\mathbb N,\ \forall i\in X_{k+1}\times X_k,\ \forall w\in\Sigma_f,\quad
q\notin\mathfrak p_w\ \Longrightarrow\ v_w\bigl((\delta\,t_k(i))_w\bigr)\le 1
\right\}.
```
Here $`\Sigma_f`$ is the set of finite places of $`E`$, $`\mathfrak p_w`$ is the prime ideal of $`\mathcal O_E`$ associated with $`w`$, $`q`$ is mapped into $`\mathcal O_E`$, and $`v_w`$ is the multiplicative valuation on the completion $`E_w`$; thus $`v_w(a)\le1`$ means that $`a`$ is integral. The result is a subset of $`\mathrm{Translations}`$. No primality or positivity condition is imposed on $`q`$; for $`q=0`$ the implication is vacuous at every finite place, so every translation family is admissible.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L269-L269)

```lean
def admissibleTranslations q := {t : D.Translations | ∀ k, t k ∈ translations _ q (star D.piGBar)}
```
