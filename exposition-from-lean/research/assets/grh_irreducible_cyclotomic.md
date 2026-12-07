---
type: lemma
title: "Irreducibility of the $N_1$-th cyclotomic polynomial over the imaginary quadratic field"
status: draft
source:
  kind: note
depends_on: [grh_coprime_n1_d]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_k]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.irreducible_cyclotomic"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "92-100"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, let $`N_1=N_1(P,s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ be the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$ (with $`\lfloor\log_3 s\rfloor`$ read as $`0`$ for $`s=0`$), and let $`K=K(P)=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md) of $`P`$. Then the $`N_1`$-th cyclotomic polynomial $`\Phi_{N_1}`$ is irreducible in $`K[X]`$.

## Proof

Write $`n=N_1`$. Since $`16\mid18480\mid N_0\mid 2(d+1)`$, we have $`d\equiv7\pmod 8`$, in particular $`d\equiv3\pmod4`$, and $`\gcd(n,d)=1`$ by [coprimality](grh_coprime_n1_d.md) of $`N_1`$ and $`d`$. Let $`M=\mathbb Q(\zeta_d)`$ for a primitive $`d`$-th root of unity $`\zeta_d`$. Since $`d\equiv 3\pmod 4`$ is prime, the quadratic Gauss sum is a square root of $`-d`$ in $`M`$, so the Gauss sum embedding gives an embedding $`K\hookrightarrow M`$.

Let $`L=M(\zeta)`$ with $`\zeta`$ a primitive $`n`$-th root of unity. Then $`L`$ contains the primitive $`nd`$-th root of unity $`\zeta\zeta_d`$, so $`[L:\mathbb Q]\ge\varphi(nd)=\varphi(n)\varphi(d)`$, and by the tower law $`[L:M]\ge\varphi(n)`$. The minimal polynomial of $`\zeta`$ over $`M`$ divides $`\Phi_n`$, which is monic of degree $`\varphi(n)`$, so the two coincide and $`\Phi_n`$ is irreducible over $`M`$. Since $`\Phi_n`$ has integer coefficients, a factorization of $`\Phi_n`$ into factors of positive degree in $`K[X]`$ would map to such a factorization in $`M[X]`$. Hence $`\Phi_n`$ is irreducible in $`K[X]`$.

## Formalization

```lean
/-- The N₁-th cyclotomic polynomial is irreducible over K = ℚ(√−d). -/
lemma irreducible_cyclotomic : Irreducible (cyclotomic (P.N₁ s) P.K)
```
