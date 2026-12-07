---
type: lemma
title: "The twist of a Dirichlet character by the Legendre symbol of an odd prime coprime to the modulus is non-principal"
status: draft
source:
  kind: note
  location: "Appendix A, item A.2 of the paper"
depends_on: [grh_quad_twist_apply]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "quadTwist_ne_one"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "26-29"
---

## Statement

Let $`N\in\mathbb N`$ and let $`\chi`$ be a Dirichlet character modulo $`N`$ with values in $`\mathbb C`$ (a multiplicative character of $`\mathbb Z/N\mathbb Z`$, extended by $`0`$ off the units). Let $`d`$ be a prime number with $`d\neq 2`$, and assume $`\gcd(N,d)=1`$. Let

```math
\psi=\mathrm{quad\,twist}\chi\, d={\mathrm{infl}^{\mathrm{Dir}}}_{N\mid Nd}(\chi)\cdot {\mathrm{infl}^{\mathrm{Dir}}}_{d\mid Nd}\big(\chi_d\big),
```

where $`\chi_d`$ is the quadratic character of $`\mathbb Z/d\mathbb Z`$ (the Legendre symbol $`(\cdot/d)`$), viewed as a $`\mathbb C`$-valued Dirichlet character mod $`d`$. Then $`\psi`$ is a Dirichlet character modulo $`Nd`$, and

```math
\psi\neq \mathbf 1_{Nd},
```

where $`\mathbf 1_{Nd}`$ is the trivial (principal) character modulo $`Nd`$, equal to $`1`$ on units of $`\mathbb Z/Nd\mathbb Z`$ and $`0`$ elsewhere.

## Proof

**Step 0 (value formula).** By the preceding [value formula for the quadratic twist (Lemma A.1)](grh_quad_twist_apply.md), for every $`n\in\mathbb Z`$,

```math
\psi(n)=\chi(n)\,\Big(\frac{n}{d}\Big).
```

Here $`\chi(n)`$ means $`\chi`$ evaluated at $`n \bmod N`$, and $`(n/d)=\chi_d(n \bmod d)`$. For $`n`$ coprime to $`Nd`$ this holds because induced characters agree with the original on integers coprime to the new modulus. Otherwise both sides vanish, since either $`\chi(n)=0`$ or $`(n/d)=0`$.

**Step 1 (a non-residue exists).** Since $`d`$ is prime, $`\mathbb Z/d\mathbb Z`$ is a finite field, and its characteristic is $`\mathrm{char}(\mathbb Z/d)=d\neq2`$ by the characteristic formula for residue class rings and the assumption $`d\neq 2`$. Since the quadratic character of a finite field of odd characteristic takes the value $`-1`$, there is $`a\in\mathbb Z/d\mathbb Z`$ with

```math
\chi_d(a)=-1.
```

In particular $`a\neq0`$, because $`\chi_d(0)=0`$. Let $`\alpha\in\mathbb N`$ be its standard representative, so $`\alpha \bmod d=a`$.

**Step 2 (Chinese remainder theorem).** Since $`\gcd(N,d)=1`$, the CRT gives $`n\in\mathbb N`$ with

```math
n\equiv 1 \pmod N,\qquad n\equiv \alpha \pmod d .
```

This is the only place the coprimality hypothesis is used. The residue $`n \bmod d`$ equals $`a`$ because $`n\equiv\alpha`$ gives equality of their residue classes modulo $`d`$ and $`\alpha`$ reduces to $`a`$.

**Step 3 (evaluate $`\psi(n)`$).** In $`\mathbb Z/N\mathbb Z`$ we have $`n\equiv 1`$, so $`\chi(n)=\chi(1)=1`$. In $`\mathbb Z/d\mathbb Z`$ we have $`n\equiv a`$, so $`(n/d)=\chi_d(a)=-1`$. By Step 0,

```math
\psi(n)=\chi(n)\Big(\frac nd\Big)=1\cdot(-1)=-1 .
```

**Step 4 (contradiction).** Suppose $`\psi=\mathbf 1_{Nd}`$. Then $`\psi(n)=\mathbf 1_{Nd}(n)\in\{0,1\}`$, because the trivial character takes only the values $`0`$ and $`1`$. But $`\psi(n)=-1`$, and $`-1\notin\{0,1\}`$ in $`\mathbb C`$. This is a contradiction, so $`\psi\neq\mathbf 1_{Nd}`$. $`\qquad\blacksquare`$

*Remarks.* (i) Step 4 does not need to check that $`n`$ is a unit modulo $`Nd`$. (ii) Both hypotheses are necessary. If $`d=2`$, the quadratic character mod $`2`$ is trivial. If $`d\mid N`$, take $`N=d`$ and $`\chi=\chi_d`$: then $`\psi=\chi_d^2`$ is principal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L26-L29)

```lean
lemma quadTwist_ne_one (hd : d ≠ 2) (h : N.Coprime d) : quadTwist χ d ≠ 1 :=
  (quadraticChar_exists_neg_one (ZMod.ringChar_zmod_n d ▸ hd)).elim fun a _ e ↦ (chineseRemainder
  h 1 a.val).rec fun n _ ↦ by obtain := quadTwist_apply χ d n, (quadTwist χ d).mul_apply 1 n
                              simp_all [legendreSym, ← ZMod.natCast_eq_natCast_iff, neg_eq_self]
```
