---
type: lemma
title: "Positivity of the normalized product of partial Hecke L-values at every integer index"
status: draft
source:
  kind: note
depends_on: [lib_hecke_l_nonvanishing_re_ge_one, grh_mem_ud4]
uses_definitions: [grh_l_value_prod_int, grh_split_tame_char, grh_has_weight, grh_aut_char_l]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "lValueProdInt_pos"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "31-33"
  statement_hash: "c008f0f1a871"
  proof_hash: "677644d21caf"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and let $`\mathfrak c`$ be a split tame character of weight $`\mu`$. Thus $`\mathfrak c`$ consists of a continuous circle-valued character $`\nu`$ of the norm-one adeles, trivial on rational points, a family $`\psi`$ of multiplicative characters of the finite residue fields, and a nonempty finite set $`S`$ of finite places. These data satisfy the weight condition that $`\nu`$ has weight $`\mu`$ with tame residue characters $`\psi`$, $`\psi_w\ne 1`$ exactly when $`w\in S`$, $`\bar w\notin S`$ for every $`w\in S`$, and $`\mu(v)>0`$ at every infinite place $`v`$.

Write $`q_w`$ for the absolute norm of $`w`$ and $`L^S(s,\nu)`$ for the partial Hecke $`L`$-function of $`x\mapsto\nu(x/\bar x)`$ with the Euler factors at $`S\cup\bar S`$ omitted, using the right-hand extension at $`s=1`$ from the definition *partial Hecke L-function of a norm-one adelic character*. For $`n\in\mathbb N`$ define

```math
P(n)=\left(\prod_{w\in S}q_w\right)^{n^2}\prod_{j=1}^{n}|L^S(j,\nu)|^2.
```

The products are taken in $`\mathbb R`$, with empty products equal to $`1`$ and the integer arguments of $`L^S`$ viewed as real numbers. For every $`e\in\mathbb Z`$,

```math
0<\frac{P(\max(e,0))}{P(\max(-e,0))},
```

where both maxima are viewed as natural numbers. The right side is the integer-indexed $`L`$-value product ratio $`\Pi_{\mathfrak c}(e)`$.

## Proof

For each finite place $`w`$, the absolute norm $`q_w`$ equals the residue-field cardinality $`|k_w|`$ (see *Cardinality of the residue field at a finite place*). Since $`|k_w|\ge2`$, we have $`\prod_{w\in S}q_w>0`$. At $`n=0`$ the exponent is zero and the $`L`$-value product is empty, giving $`P(0)=1`$. For $`n\ge1`$, it suffices to show $`L^S(j,\nu)\ne0`$ for every integer $`j\ge1`$. Then each $`|L^S(j,\nu)|^2`$ is positive.

Set $`T=S\cup\bar S`$ and $`\chi(x)=\nu(x/\bar x)`$. Since CM conjugation is a continuous involution of the adelic ring, $`x\mapsto x/\bar x`$ is a continuous homomorphism from the ideles to the norm-one adeles. For a principal idele $`a\in E^\times`$, the quotient $`a/\bar a`$ is diagonal and has norm one, so $`\nu(a/\bar a)=1`$. Thus $`\chi`$ is a unitary Hecke character of $`\mathbb A_E^\times/E^\times`$. Write $`\chi_v`$ for its restriction to ideles with every component away from $`v`$ equal to $`1`$.

Let $`v\notin T`$ be finite and view $`u\in\mathcal O_v^\times`$ as an idele supported at $`v`$. Every finite component of $`u/\bar u`$ is a unit because CM conjugation carries each local integer ring and its units to the corresponding ring and units. By the componentwise criterion in [Lemma A.87](grh_mem_ud4.md), the finite part of $`u/\bar u`$ is integral. Its archimedean components are $`1`$, and only its finite components at $`v`$ and $`\bar v`$ can differ from $`1`$. The weight formula in [Definition A.200](../definitions/grh_has_weight.md) gives $`\chi_v(u)=1`$ because the residue characters at $`v`$ and $`\bar v`$ are trivial on units, and every other residue character is evaluated at $`1`$. Hence the finite ramification set

```math
R=\{v<\infty:\chi_v|_{\mathcal O_v^\times}\ne1\}
```

is contained in $`T`$. For a finite place $`v\notin R`$, let $`\varpi_v`$ be a uniformizer, that is, a generator of the maximal ideal of $`\mathcal O_v`$. The value $`\chi_v(\varpi_v)`$ is independent of the choice because two such generators differ by a unit. For finite $`v\notin T`$, it is the local coefficient in $`L^S(s,\nu)`$.

At a complex place $`v`$, the idele $`x`$ with component $`z\in\mathbb C^\times`$ at $`v`$ and $`1`$ elsewhere gives a quotient $`x/\bar x`$ with component $`z/\bar z`$ at $`v`$ and $`1`$ elsewhere. The weight formula gives $`\chi_v(z)=(z/|z|)^{2\mu(v)}`$. There is at least one complex place, and $`\mu(v)>0`$, so we can choose $`z`$ of modulus $`1`$ with $`z^{2\mu(v)}\ne1`$. The resulting idele has idelic absolute norm $`1`$ and $`\chi`$-value different from $`1`$. Thus $`\chi`$ cannot equal $`|\cdot|_{\mathbb A}^{i\tau}`$ for any $`\tau\in\mathbb R`$.

Let $`L_{\mathrm{fin}}(s,\chi)`$ be the standard finite Hecke $`L`$-function. In Lang's convention the Euler product runs over all finite primes, with coefficient zero at the ramified primes [Lang, *Algebraic Number Theory*, Ch. XV, §4, pp. 312–314]. Its Euler factors are $`(1-\chi_v(\varpi_v)q_v^{-s})^{-1}`$ at finite $`v\notin R`$ and $`1`$ at finite $`v\in R`$. For $`\mathrm{Re}s>1`$, the Euler product converges absolutely and is nonzero. By Ramakrishnan and Valenza (*Fourier Analysis on Number Fields*, §7.4, Theorem 7-19), the completed Hecke $`L`$-function is holomorphic on $`\mathrm{Re}s=1`$ because $`\chi`$ is outside the norm-twist family. It is nonzero there by their Theorem 7-28 in §7.7. Their local factor formula in §7.1 gives the archimedean factor at each complex place as $`\Gamma_{\mathbb C}(s+|2\mu(v)|/2)=\Gamma_{\mathbb C}(s+\mu(v))`$, which is holomorphic and nonzero for $`\mathrm{Re}s\ge1`$. Dividing out these factors gives holomorphy at every point of $`\mathrm{Re}s\ge1`$ and nonvanishing throughout that region for $`L_{\mathrm{fin}}(s,\chi)`$. The nonvanishing of $`L_{\mathrm{fin}}(1,\chi)`$ also follows directly from Lang's Theorem 2, since $`\chi`$ is nontrivial [Lang, *Algebraic Number Theory*, Ch. XV, §4, p. 313].

Comparing the local factors gives, for real $`s>1`$,

```math
L^S(s,\nu)=L_{\mathrm{fin}}(s,\chi)
\prod_{w\in T\setminus R}\bigl(1-\chi_w(\varpi_w)q_w^{-s}\bigr).
```

The correction is a finite product. Its factors are entire and nonzero for $`\mathrm{Re}s\ge1`$, since unitarity and $`q_w\ge2`$ give

```math
|\chi_w(\varpi_w)q_w^{-s}|=q_w^{-\mathrm{Re}s}\le q_w^{-1}<1
\qquad(\mathrm{Re}s\ge1).
```

The right-hand side therefore has a finite nonzero limit as real $`s\downarrow1`$. By the right-hand extension in the definition of the *partial Hecke L-function of a norm-one adelic character* used in the statement, this limit equals $`L^S(1,\nu)`$. The same identity shows $`L^S(j,\nu)\ne0`$ for every integer $`j>1`$.

It follows that $`P(n)>0`$ for all $`n\in\mathbb N`$. Both $`\max(e,0)`$ and $`\max(-e,0)`$ are natural numbers, so the ratio of their $`P`$-values is positive for every $`e\in\mathbb Z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L31-L33)

```lean
lemma lValueProdInt_pos : 0 < lValueProdInt 𝔠
  e := by apply_rules [div_pos, mul_pos] <;> simp +contextual [sq_pos_iff,
  ↓finprod_mem_coe_finset, (𝔠.weight_pos _).ne', 𝔠.hasWeight.L_ne_zero, funext_iff, Finset.prod_pos]
```
