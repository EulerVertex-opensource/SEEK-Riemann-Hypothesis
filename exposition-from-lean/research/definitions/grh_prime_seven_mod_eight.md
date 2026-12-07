---
type: definition
title: "Primes congruent to 7 modulo 8"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "PrimeSevenModEight"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "40-40"
  statement_hash: "e360b1d33daa"
  proof_hash: "e360b1d33daa"
---

## Statement

For a natural number $`d`$, the proof structure for primality and congruence to seven modulo eight records that $`d`$ is prime and has remainder 7 on division by 8. The record consists of a pair of proofs of

```math
d\text{ is prime} \quad\text{and}\quad d \bmod 8 = 7,
```

where $`\bmod`$ is natural-number remainder. Equivalently, $`d`$ is prime and $`d \equiv 7 \equiv -1 \pmod 8`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L40-L40)

```lean
class PrimeSevenModEight extends Fact d.Prime where mod_eight : d % 8 = 7
```
