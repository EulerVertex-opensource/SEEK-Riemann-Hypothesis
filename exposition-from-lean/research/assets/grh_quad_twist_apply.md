---
type: lemma
title: "Value of the quadratic twist character at an integer"
status: draft
source:
  kind: note
  location: "Appendix A, item A.1 of the paper"
depends_on: []
uses_definitions: [grh_quad_twist]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "quadTwist_apply"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "20-22"
---

## Statement

Let $`N \in \mathbb{N}`$ (including $`N = 0`$, where $`\mathbb{Z}/0\mathbb{Z} = \mathbb{Z}`$), let $`\chi`$ be a complex Dirichlet character modulo $`N`$ (that is, a multiplicative character of $`\mathbb{Z}/N\mathbb{Z}`$ into $`\mathbb{C}`$ vanishing on non-units), and let $`d`$ be a prime. Let $`\chi_K`$ be the integer-valued quadratic character modulo $`d`$, and let $`\tilde\chi_K = \iota \circ \chi_K`$ be its composition with the canonical inclusion $`\iota : \mathbb{Z} \to \mathbb{C}`$.

For any $`M, K \in \mathbb{N}`$ with $`M \mid K`$, the lift of a Dirichlet character $`\eta`$ modulo $`M`$ to modulus $`K`$ is the Dirichlet character modulo $`K`$ sending each unit $`a \in (\mathbb{Z}/K\mathbb{Z})^\times`$ to $`\eta(a \bmod M)`$ via the canonical reduction map $`\mathbb{Z}/K\mathbb{Z} \to \mathbb{Z}/M\mathbb{Z}`$, and sending every non-unit of $`\mathbb{Z}/K\mathbb{Z}`$ to $`0`$. Define the quadratic twist $`\psi = \mathrm{quad\,twist}(\chi,d)`$ of $`\chi`$ by $`d`$ at modulus $`Nd`$ as the pointwise product

```math
\psi = A \cdot B,
```

where $`A`$ is the lift of $`\chi`$ to modulus $`Nd`$ along $`N \mid Nd`$ and $`B`$ is the lift of $`\tilde\chi_K`$ to modulus $`Nd`$ along $`d \mid Nd`$. (For $`N > 0`$, this is the [quadratic twist character](../definitions/grh_quad_twist.md) of [Definition A.75](../definitions/grh_quad_twist.md); because the two divisibilities $`N \mid Nd`$ and $`d \mid Nd`$ and the lifting construction hold for all $`N \in \mathbb{N}`$, the same formula defines $`\psi`$ at $`N = 0`$, where $`Nd = 0`$ and $`(\mathbb{Z}/0\mathbb{Z})^\times = \{\pm 1\}`$.)

Then for every integer $`n`$,

```math
\psi(n) = \chi(n) \cdot \left(\tfrac{n}{d}\right),
```

where $`\left(\tfrac{n}{d}\right) \in \{-1, 0, 1\} \subset \mathbb{Z}`$ is the Legendre symbol (defined as the quadratic character of the finite field $`\mathbb{Z}/d\mathbb{Z}`$, including $`d = 2`$), viewed in $`\mathbb{C}`$, and any Dirichlet character modulo $`M`$ is evaluated at an integer $`n`$ via its residue class $`n \bmod M \in \mathbb{Z}/M\mathbb{Z}`$.

## Proof

**Step 0 (identification).** By definition, both the Legendre symbol $`\left(\tfrac{n}{d}\right)`$ and the integer-valued Dirichlet character $`\chi_K`$ modulo $`d`$ are given by the quadratic character of the finite field $`\mathbb{Z}/d\mathbb{Z}`$ evaluated at $`n \bmod d`$. Hence $`\left(\tfrac{n}{d}\right)`$ viewed in $`\mathbb{C}`$ equals $`\tilde\chi_K(n)`$, where $`\tilde\chi_K = \iota \circ \chi_K`$.

Since $`\psi = A \cdot B`$ is the pointwise product of $`A`$ and $`B`$, we have $`\psi(n) = A(n)B(n)`$. Observe that for any natural number $`M`$ (including $`M = 0`$, where $`\mathbb{Z}/0\mathbb{Z} = \mathbb{Z}`$ has units $`\{\pm 1\}`$, and $`M = 1`$, where $`\mathbb{Z}/1\mathbb{Z}`$ is the zero ring and every residue class is a unit) and any integer $`n`$, the residue class $`n \bmod M`$ is a unit in $`\mathbb{Z}/M\mathbb{Z}`$ if and only if $`n`$ is coprime to $`M`$ (that is, $`un + vM = 1`$ for some $`u, v \in \mathbb{Z}`$): indeed, $`un \equiv 1 \pmod{M}`$ holds for some $`u \in \mathbb{Z}`$ if and only if $`un + vM = 1`$ for some $`u, v \in \mathbb{Z}`$.

**Case 1: $`n`$ is coprime to $`Nd`$.** Then $`n \bmod Nd`$ is a unit in $`\mathbb{Z}/Nd\mathbb{Z}`$. Since the canonical reduction maps send $`n \bmod Nd`$ to $`n \bmod N \in \mathbb{Z}/N\mathbb{Z}`$ and $`n \bmod d \in \mathbb{Z}/d\mathbb{Z}`$, the definition of lifting yields $`A(n) = \chi(n \bmod N) = \chi(n)`$ and $`B(n) = \tilde\chi_K(n \bmod d) = \tilde\chi_K(n)`$. Therefore $`\psi(n) = A(n)B(n) = \chi(n)\tilde\chi_K(n) = \chi(n)\left(\tfrac{n}{d}\right)`$.

**Case 2: $`n`$ is not coprime to $`Nd`$.** Then $`n \bmod Nd`$ is not a unit in $`\mathbb{Z}/Nd\mathbb{Z}`$, so $`\psi(n) = 0`$ because a Dirichlet character vanishes on non-units. To show that $`\chi(n)\tilde\chi_K(n) = 0`$, it suffices to show that $`\chi(n) = 0`$ or $`\tilde\chi_K(n) = 0`$. If $`n`$ were coprime to both $`N`$ and $`d`$, there would exist integers $`u_1, v_1, u_2, v_2`$ with $`u_1 n + v_1 N = 1`$ and $`u_2 n + v_2 d = 1`$; multiplying these identities yields $`(u_1 u_2 n + u_1 v_2 d + v_1 u_2 N)n + (v_1 v_2)(Nd) = 1`$, so $`n`$ would be coprime to $`Nd`$, contradicting the case assumption. Hence $`n`$ is not coprime to $`N`$ or not coprime to $`d`$. In the first case $`n \bmod N`$ is not a unit in $`\mathbb{Z}/N\mathbb{Z}`$, so $`\chi(n) = 0`$; in the second case $`n \bmod d`$ is not a unit in $`\mathbb{Z}/d\mathbb{Z}`$, so $`\tilde\chi_K(n) = 0`$. In either case $`\chi(n)\tilde\chi_K(n) = 0 = \psi(n)`$, so both sides agree. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L20-L22)

```lean
lemma quadTwist_apply (n : ℤ) : quadTwist χ d n = χ n * legendreSym d n :=
  show _ = _ * (chiK d).ringHomComp (algebraMap ..) n by  grind [quadTwist, MulChar.mul_apply,
  changeLevel_eq_cast_of_dvd', apply_eq_zero_iff, IsCoprime.mul_right]
```
