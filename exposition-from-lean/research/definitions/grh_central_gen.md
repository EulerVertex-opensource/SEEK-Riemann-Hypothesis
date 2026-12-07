---
type: definition
title: "Chosen integral norm-one finite adele at a prime dividing π"
status: draft
depends_on: [grh_pi_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.centralGen"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "185-185"
  statement_hash: "0b17f6f4ed87"
  proof_hash: "361e2d439f69"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data of type $`\mathrm{Data}(P)`$, with CM field $`E`$, and let $`w\in\mathcal P_\pi`$, the [finite set of primes](grh_pi_places.md) of $`E`$ dividing $`\pi`$. Write $`N`$ for the level prime and $`v_w`$ for the multiplicative valuation on the completion $`E_w`$. We write $`z_w^{\mathrm{ad}}`$ for the witness $`\nu`$ selected by [the existence of an integral norm-one finite adele generating the residue units](../assets/grh_exists_central_gen.md) at $`w`$, for $`D`$ and $`w`$, and put $`\nu=z_w^{\mathrm{ad}}`$. It belongs to the unitary subgroup of the finite adele ring $`\mathbb A_{E,f}`$, so $`\nu\nu^*=1`$, where $`\nu^*`$ is induced by CM conjugation on $`E`$. Writing $`\nu_u`$ for its component in $`E_u`$, the selected witness satisfies all three conditions.

- For every finite place $`u`$ of $`E`$, the component $`\nu_u`$ lies in the valuation ring of $`E_u`$.
- For every finite place $`u`$ of $`E`$, if $`u\ne w`$ and $`\bar u\ne w`$, then $`\nu_u=1`$. Here $`\bar u`$ is the conjugate finite place.
- For every $`i\in\mathbb N`$, including $`0`$,

```math
v_w(\nu_w^i-1)<1\quad\Longrightarrow\quad (N-1)\mid i.
```

The subtraction $`N-1`$ is in $`\mathbb N`$, with $`N\ge 2`$ because $`N`$ is prime.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L185-L185)

```lean
/-- A chosen integral norm-one finite adele, equal to 1 away from w and w̄, whose w-component
has order divisible by N − 1 (so generates the units) modulo w (`Data.exists_centralGen`). -/
noncomputable def centralGen := (D.exists_centralGen w).choose
```
