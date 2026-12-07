---
type: lemma
title: "Cyclotomic polynomial expansion by the tower degree"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_tower_deg, grh_parameters_n1, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.expand_towerDeg_cyclotomic"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "162-164"
  statement_hash: "54eab386f24b"
  proof_hash: "1c9d515f57c4"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter pair of natural numbers satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, put $`c=\lfloor\log_3 s\rfloor+5`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. The [tower degree](../definitions/grh_tower_deg.md) of $`s`$ is $`3^{\lfloor\log_3s\rfloor+5}2^s=3^c2^s`$, and $`N_1(s)=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$. Writing $`\Phi_n(X)`$ for the $`n`$th cyclotomic polynomial over $`\mathbb C`$, the following identity holds in $`\mathbb C[X]`$:

```math
\Phi_{N_0}\bigl(X^{3^{\lfloor\log_3s\rfloor+5}2^s}\bigr)=\Phi_{N_1(s)}(X).
```

## Proof

Prime-power substitution in cyclotomic polynomials, specialized to $`\mathbb C`$, says that if $`p`$ is prime and $`p\mid N`$, then $`\Phi_N(X^{p^k})=\Phi_{Np^k}(X)`$ for every $`k\in\mathbb N`$. Since $`18480=2\cdot9240=3\cdot6160`$ and $`18480\mid N_0`$, both $`2`$ and $`3`$ divide $`N_0`$. Applying the lemma with $`p=2`$ and $`k=s`$ gives $`\Phi_{N_0}(X^{2^s})=\Phi_{N_0 2^s}(X)`$.

Substitute $`X^{3^c}`$ for $`X`$ in this identity. The equality $`(X^{3^c})^{2^s}=X^{3^c2^s}`$ gives

```math
\Phi_{N_0}(X^{3^c2^s})=\Phi_{N_0 2^s}(X^{3^c}).
```

Since $`3\mid N_0`$, we also have $`3\mid N_0 2^s`$. Applying the lemma with $`p=3`$, $`N=N_0 2^s`$, and $`k=c`$ identifies the right-hand side with $`\Phi_{(N_0 2^s)3^c}(X)`$. By associativity and commutativity of multiplication, $`(N_0 2^s)3^c=N_0(3^c2^s)=N_1(s)`$, proving the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L162-L164)

```lean
lemma Parameters.expand_towerDeg_cyclotomic : expand ℂ (towerDeg s) (cyclotomic P.N₀ ℂ) =
  cyclotomic (P.N₁ s) ℂ := by erw [expand_mul, expand_pow_cyclotomic,
  expand_pow_cyclotomic] <;> norm_num <;> grind [Parameters, towerDeg]
```
