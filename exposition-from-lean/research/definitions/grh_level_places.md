---
type: definition
title: "Chosen and twist places of a CM number field"
status: draft
depends_on: [grh_is_conj_apart]
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "23-27"
  statement_hash: "c13996209eb5"
  proof_hash: "eea8910e076c"
---

## Statement

Let $`E`$ be a CM number field, and write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of the ring of integers $`\mathcal O_E`$. A level-places datum on $`E`$, denoted $`\mathsf P=(c,t)`$, consists of two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ and two maps

```math
c\colon I_{\mathrm{ch}}\to\Sigma_f,\qquad t\colon I_{\mathrm{tw}}\to\Sigma_f,
```

giving the chosen places $`w^{\mathrm{ch}}_i=c(i)`$ and the twist places $`w^{\mathrm{tw}}_j=t(j)`$, respectively. Either index set may be empty.

Let $`w\colon I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}\to\Sigma_f`$ be the combined map, equal to $`c`$ on $`I_{\mathrm{ch}}`$ and to $`t`$ on $`I_{\mathrm{tw}}`$. It is required that the places are apart, that is, the family $`w`$ is [conjugate-apart](grh_is_conj_apart.md): for every $`a,b\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$,

```math
w(a)=w(b)\ \Longrightarrow\ a=b,\qquad \overline{w(a)}\ne w(b),
```

where the bar denotes the action of the CM conjugation of $`E`$ on finite places. The second condition includes $`a=b`$, so every listed place differs from its own conjugate.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L23-L27)

```lean
/-- The chosen places (`chosenPlace`) and the places over the primes of a twist (`twistPlace`). -/
structure LevelPlaces where
  (ChosenIndex TwistIndex) [fintypeChosen : Fintype ChosenIndex] [fintypeTwist : Fintype TwistIndex]
  chosenPlace : ChosenIndex → _
  twistPlace : TwistIndex → FinPlace E
  apart : IsConjApart (chosenPlace ⊕ᵥ twistPlace)
```
