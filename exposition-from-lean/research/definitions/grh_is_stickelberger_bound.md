---
type: definition
title: "Stickelberger bound predicate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStickelbergerBound"
  module: "Lib.Cyclotomic.Voronoi.StickelbergerInteger"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean"
  lines: "31-34"
  statement_hash: "3f686683a8da"
  proof_hash: "1abf481841a1"
---

## Statement

Let $`N,e,X\in\mathbb N`$. We say that $`X`$ is a Stickelberger bound for $`(N,e)`$ if both of the following conditions hold.

1. For every prime $`\ell\in\mathbb N`$, there exists $`c\in\mathbb N`$ such that $`c\equiv 1\pmod N`$, $`\gcd(\ell,c)=1`$, and

   $`\displaystyle (c^e\mathbin{\dot{-}}1)(c^{e+1}\mathbin{\dot{-}}1)\mid X`$

   in $`\mathbb N`$, where $`u\mathbin{\dot{-}}1=\max(u-1,0)`$ and $`c^0=1`$ for every $`c`$, including $`0`$.

2. For every $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$, every characteristic-zero integral domain $`O`$ (taken in the base universe of sets), and every Dirichlet character $`\psi`$ modulo $`N`$ with values in $`O`$ satisfying $`\psi([-1]_N)=-((-1_O)^e)`$, there exists $`w\in O`$ such that for every $`m\in\mathbb N`$ with $`m\ne 0`$ and $`\gcd(m,c)=1`$, one has

   $`\displaystyle \bar m\mid\left((\bar c^{\,e+1}-1_O)\bar X-2w\sum_{0\le a< Nm}\overline{q(ca,Nm)}\,\bar a^{\,e}\,\psi([a]_N)\right)`$

   in $`O`$. Here $`a`$ ranges over natural numbers, $`\bar n`$ denotes the canonical image of $`n\in\mathbb N`$ in $`O`$, and $`q(u,v)`$ is natural-number division, equal to $`\lfloor u/v\rfloor`$ for $`v>0`$ and $`0`$ for $`v=0`$. The notation $`[a]_N`$ denotes the image of the integer $`a`$ in $`\mathbb Z/N\mathbb Z`$, which is $`\mathbb Z`$ when $`N=0`$. The character is multiplicative, sends $`1`$ to $`1`$, and vanishes on nonunits.

Congruence modulo $`0`$ means equality. When $`N=0`$, the second condition holds because $`c=1`$ and the sum is empty, and the first condition is equivalent to $`X=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Voronoi/StickelbergerInteger.lean#L31-L34)

```lean
/-- Each prime l has some c ≡ 1 mod N, l ∤ c, with (c^e − 1)(c^{e+1} − 1) ∣ X; and for every c ≡
1 mod N and character ψ mod N into a characteristic zero domain O with (−1)^eψ(−1) = −1, one
w in O has (c^{e+1} − 1)X ≡ 2w∑_{0≤a<Nm} ⌊ca/(Nm)⌋a^eψ(a) mod m for all m ≥ 1 prime to c. -/
def IsStickelbergerBound X := (∀ l, Nat.Prime l → ∃ c, c ≡ 1 [MOD N] ∧ l.Coprime c ∧ (c ^ e - 1) *
  (c ^ (e + 1) - 1) ∣ X) ∧ ∀ c, c ≡ 1 [MOD N] → ∀ O [CommRing.{0} O] [IsDomain O] [CharZero O] (ψ :
  DirichletCharacter O N), ψ (-1) = -(-1) ^ e → ∃ w, ∀ m [NeZero m], m.Coprime c → ↑m ∣
  (c ^ (e + 1) - 1) * X - 2 * w * ∑ a ∈ range (N * m), ↑(c * a / (N * m)) * (a ^ e * ψ a)
```
