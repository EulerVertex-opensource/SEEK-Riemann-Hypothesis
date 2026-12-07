---
type: definition
title: "Sign of a Fock variable by its label"
status: draft
depends_on: [grh_var_sign, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.η"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "47-47"
  statement_hash: "30d6634fabef"
  proof_hash: "5f7719717501"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets of row indices, column indices, and variable labels, respectively. Let $`\varepsilon:R\to\mathbb Z^\times`$ and $`\varepsilon':C\to\mathbb Z^\times`$ assign signs to rows and columns, where $`\mathbb Z^\times=\{-1,1\}`$ is the group of integer units under multiplication. A [Fock dual pair](grh_fock_dual_pair.md) $`T=(\sigma,\gamma,\gamma',v_T)`$ for these sign assignments consists of an overall sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'\in\mathbb Z`$, and a bijection $`v_T:R\times C\to\iota`$ that names the variable in row $`r`$ and column $`c`$ by $`v_T(r,c)`$.

We write $`\eta_T:\iota\to\mathbb Z^\times`$ for the sign function that sends each label $`i\in\iota`$ to the [sign of the variable](grh_var_sign.md) $`X_{rc}`$ it labels:

```math
\eta_T(i)=\sigma\,\varepsilon_r\,\varepsilon'_c,\qquad (r,c)=v_T^{-1}(i).
```

The formula depends on the overall sign, the sign assignments, and the labeling bijection. It is independent of the integers $`\gamma`$ and $`\gamma'`$. The sets may be empty or infinite, subject to the existence of the stated bijection.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L47-L47)

```lean
/-- The signs of the variables as a function on ι: the variable named by (r, c) has sign σ ε_r
ε'_c. -/
@[simp] abbrev η := T.varSign ∘ T.varEquiv.symm
```
