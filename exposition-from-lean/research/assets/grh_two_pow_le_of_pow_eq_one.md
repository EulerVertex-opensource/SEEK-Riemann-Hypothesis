---
type: lemma
title: "A bound from a power congruence modulo a power of two"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "two_pow_le_of_pow_eq_one"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "86-88"
  statement_hash: "3bf298c858c6"
  proof_hash: "64b005fba082"
---

## Statement

Let $`q\in\mathbb Z`$ satisfy $`1<|q|`$. For every $`o,s\in\mathbb N`$ with $`o>0`$, if
```math
q^o\equiv 1\pmod{2^{s+1}},
```
then
```math
2^s\le (|q|+1)o.
```
Here $`\mathbb N`$ includes zero, and $`|q|`$ denotes the natural-number absolute value of $`q`$.

## Proof

Reducing the congruence modulo $`2`$ shows that $`q`$ is odd, since $`o>0`$. Choose $`d\in\{-1,1\}`$ with $`q\equiv d\pmod 4`$. Squaring the given congruence gives $`2^{s+1}\mid q^{2o}-1`$. Write $`v_2`$ for the exponent of $`2`$ in a nonzero integer. Since $`d^{2o}=1`$, lifting the exponent at $`2`$ gives
```math
v_2(q^{2o}-1)=v_2(q-d)+v_2(2o).
```
Indeed, write $`2o=2^a u`$ with $`u`$ odd. The quotient $`(q^u-d^u)/(q-d)`$ is a sum of $`u`$ odd terms, hence odd. Each subsequent doubling of the exponent $`k`$ contributes the factor $`q^k+d^k\equiv 2d^k\equiv2\pmod 4`$, so the $`a`$ doublings add exactly $`a`$ to the valuation. Thus $`s+1\le v_2(q-d)+1+v_2(o)`$, giving $`2^s\mid(q-d)o`$. The two choices of $`d`$ yield
```math
2^s\mid(q-1)o\quad\text{or}\quad 2^s\mid(q+1)o.
```
Thus there is an $`\varepsilon\in\{-1,1\}`$ such that $`2^s\mid(q+\varepsilon)o`$. Since $`|q|>1`$, we have $`q\ne 1`$ and $`q\ne-1`$, so $`q+\varepsilon\ne0`$. Together with $`o>0`$, this implies $`(q+\varepsilon)o\ne0`$.

The integer divisor bound says that an integer divisor of a nonzero integer is at most the absolute value of that integer. Applying it here, and then using multiplicativity of absolute value and the triangle inequality, yields
```math
2^s\le |(q+\varepsilon)o|
=|q+\varepsilon|o
\le (|q|+|\varepsilon|)o
=(|q|+1)o.
```
All quantities in the final inequality are nonnegative integers, so this is also the required inequality in $`\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L86-L88)

```lean
lemma two_pow_le_of_pow_eq_one (h1 : 1 < q.natAbs) {o s} (ho : 0 < o) (h : (q : ZMod (2 ^ (s + 1)))
  ^ o = 1) : 2 ^ s ≤ (q.natAbs + 1) * o := by cases two_pow_dvd_or_of_pow_eq_one ho h <;> zify <;>
  apply (le_abs_of_dvd _ ‹_›).trans <;> simp [*] <;> grind
```
