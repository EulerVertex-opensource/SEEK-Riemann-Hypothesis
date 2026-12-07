---
type: definition
title: "The Frobenius pair attached to a natural number"
status: draft
depends_on: [grh_place_of_int, grh_tower_deg, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.frobElem"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "36-36"
  statement_hash: "34a741804036"
  proof_hash: "09cf6565a08d"
uses_definitions: [grh_chi_k_2]
---

## Statement

Let $`P`$ be a parameter record with natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and let $`K=\mathbb Q(i\sqrt d)`$ be its quadratic field. For each $`n,p\in\mathbb N`$, let $`N_1(n)=N_0\,3^{\lfloor\log_3 n\rfloor+5}2^n`$ (the [tower degree](grh_tower_deg.md) at $`n`$, with $`\lfloor\log_3 0\rfloor`$ read as $`0`$) and let $`\Phi_P(n)`$ be the group of infinite places of the cyclotomic extension $`E_P(n)`$ obtained from $`K`$ by adjoining a primitive $`N_1(n)`$th root of unity. Write $`\mathrm{cyc}\colon\Phi_P(n)\xrightarrow{\sim}(\mathbb Z/N_1(n)\mathbb Z)^\times`$ for the [cyclotomic isomorphism](grh_place_mul_equiv.md), which identifies the places with $`\mathrm{Gal}(E_P(n)/K)`$ and then applies the cyclotomic character.

Set $`\varepsilon=\left(\frac{p}{d}\right)\in\mathbb Z`$, the Legendre symbol, that is, the value at $`p`$ of the quadratic character $`\chi_K`$ modulo $`d`$. Its value is $`0`$ if $`d\mid p`$, $`1`$ if the residue of $`p`$ modulo $`d`$ is a nonzero square, and $`-1`$ otherwise. Let $`u`$ be the residue class of the integer $`\varepsilon p`$ modulo $`N_1(n)`$. We write $`\mathrm{Frob}_p\in\Phi_P(n)\times\mathbb Z`$ for the Frobenius pair at $`p`$ (at level $`n`$), defined by

```math
\mathrm{Frob}_p=\begin{cases}
(\mathrm{cyc}^{-1}(u),\varepsilon), & \text{if }u\in(\mathbb Z/N_1(n)\mathbb Z)^\times,\\
(1_{\Phi_P(n)},\varepsilon), & \text{otherwise}.
\end{cases}
```

Here $`1_{\Phi_P(n)}`$ is the identity of the group of infinite places. The definition applies to every natural number $`p`$, including $`0`$ and composite values.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L36-L36)

```lean
/-- The pair (place named by (p/d)·p, Legendre symbol (p/d)) in Φ × ℤ; for primes p ∤ N₁d it is
the Frobenius element at p in Gal(E/ℚ) = Φ × {±1}. -/
@[simp] noncomputable def frobElem (p : ℕ) := (P.placeOfInt n (chiK P.d p * p), chiK P.d p)
```
