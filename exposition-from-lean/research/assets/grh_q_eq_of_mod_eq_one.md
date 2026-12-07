---
type: lemma
title: "Residue field size at primes congruent to one modulo $N_1d$"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_pow, grh_frob_elem_eq_one, grh_not_dvd_n1_mul_d_of_mod_eq_one]
uses_definitions: [grh_frob_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.q_eq_of_modEq_one"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "158-158"
  statement_hash: "22082584f7a1"
  proof_hash: "d5e9dfea2b35"
---

## Statement

Let $`P=(N_0,d)`$ be parameters with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`E=E(P,s)`$ be the cyclotomic extension of $`\mathbb Q(i\sqrt d)`$ obtained by adjoining a primitive $`N_1`$-th root of unity. Let $`p\in\mathbb N`$ be prime and let $`w`$ be a nonzero prime ideal of the ring of integers $`\mathcal O_E`$. If $`p\equiv 1\pmod{N_1d}`$ and the image of $`p`$ in $`\mathcal O_E`$ lies in $`w`$, then the absolute norm $`q_w=\#(\mathcal O_E/w)`$ equals $`p`$.

## Proof

Since $`p`$ is prime and $`p\equiv 1\pmod{N_1d}`$, [a prime congruent to one modulo](grh_not_dvd_n1_mul_d_of_mod_eq_one.md) $`N_1d`$ does not divide $`N_1d`$, so $`p\nmid N_1d`$. Since the image of $`p`$ lies in $`w`$, [the norm formula in terms of the Frobenius order](grh_q_eq_pow.md) now gives

```math
q_w=p^{\mathrm{ord}(\mathrm{Frob}_p)},
```

where $`\mathrm{Frob}_p`$ is the [Frobenius pair](../definitions/grh_frob_elem.md) at $`p`$ (at level $`s`$) and $`\mathrm{ord}`$ denotes multiplicative order. The same congruence gives $`\mathrm{Frob}_p=1`$ by [triviality of the Frobenius element in the identity congruence class](grh_frob_elem_eq_one.md). The identity has order $`1`$. Substituting yields $`q_w=p^1=p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L158-L158)

```lean
/-- If p is a prime ≡ 1 mod N₁d, every finite place w of E above p has absolute norm p. -/
lemma q_eq_of_modEq_one : w.q = p := by simp [q_eq_pow hw, ↓frobElem_eq_one, *]
```
