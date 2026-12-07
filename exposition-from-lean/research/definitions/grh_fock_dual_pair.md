---
type: definition
title: "Fock dual pair: data of a dual pair with signs in Fock space"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "25-25"
  statement_hash: "74e073458626"
  proof_hash: "74e073458626"
---

## Statement

Let $`R`$ and $`C`$ be sets of row and column indices, let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions on rows and columns, and let $`\iota`$ be a set. No finiteness of $`R`$, $`C`$ or $`\iota`$ is assumed. A Fock dual pair $`T=(\sigma,\gamma,\gamma',v_T)`$ for $`(\varepsilon,\varepsilon',\iota)`$ consists of four data. (1) A sign $`\sigma\in\mathbb Z^\times`$, that is, a unit of the integers, so $`\pm1`$. (2) An integer $`\gamma\in\mathbb Z`$. (3) A second integer $`\gamma'\in\mathbb Z`$. (4) A bijection $`v_T\colon R\times C\to\iota`$ from the set of row–column pairs $`(r,c)`$ onto $`\iota`$. It names the variable $`X_{rc}`$ of row $`r`$ and column $`c`$, so $`X_{v_T(r,c)}=X_{rc}`$. No equation or condition links the data, and $`\varepsilon`$ and $`\varepsilon'`$ enter none of them. They only label the notion, so Fock dual pairs for different sign data are regarded as different objects. The definition fixes no Fock-space, polynomial-ring or oscillator-representation structure. Any such meaning lies in later definitions that use it.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L25-L25)

```lean
/-- The data of a dual pair with signs ε, ε' in Fock space: a sign σ, integers γ, γ', and a
bijection naming the variable X_rc of row r and column c. -/
structure FockDualPair (ε : R → ℤˣ) (ε' : C → ℤˣ) ι where (σ : ℤˣ) (γ γ' : ℤ) (varEquiv : R × C ≃ ι)
```
