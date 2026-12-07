---
type: lemma
title: "Invariance of the rank inner product with a label character under Hall multiplication by the constant-one function"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_mul_eq_rank_inner_skew, grh_is_cuspidal_green_tau, grh_skew_mul, grh_gap_rank_inner_green_tau]
uses_definitions: [grh_label_char, grh_green_tau, grh_hall_skew]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rankInner_labelChar_mul_constOne"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "445-447"
  statement_hash: "b6e3a020f9d7"
  proof_hash: "03e7cf1d5146"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, and let $`r\in\mathbb N`$. Let $`T\colon K\to\mathbb C`$ be a multiplicative character. Assume that $`K`$ is algebraically closed and that $`T`$ is injective. Let $`c\in k[X]`$ be monic and squarefree of degree $`r`$, with $`c(0)\ne0`$. If $`c(1)\ne0`$, then for every $`A\in\mathrm{Hall}(k)`$,

```math
\langle \Xi_c,A*\mathbf{1}\rangle_r=\langle \Xi_c,A\rangle_r.
```

Here $`\mathrm{Hall}(k)`$ consists of complex-valued functions on similarity classes of all square matrices over $`k`$, including singular matrices and the size-zero class. For an endomorphism $`g`$ of $`V`$, the Hall product $`(F*H)([g])`$ is the sum of $`F([g|_W])H([g_{V/W}])`$ over all $`g`$-stable subspaces $`W\subseteq V`$, where $`g_{V/W}`$ is the induced endomorphism on the quotient. The constant-one function $`\mathbf{1}`$ takes value $`1`$ on every class. For $`j\in\mathbb N`$, the rank inner product is

```math
\langle F,H\rangle_j=\frac{1}{|\mathrm{GL}_j(k)|}\sum_{g\in\mathrm{GL}_j(k)}\overline{F([g])}\,H([g]).
```

The function $`\Xi_c`$, the [label character](../definitions/grh_label_char.md) of $`c`$ attached to $`T`$, is the Hall product of the [Green functions](../definitions/grh_green_tau.md) $`\tau_P`$ attached to $`T`$ over the monic irreducible factors $`P`$ of $`c`$, counted with multiplicity. The empty product is the Hall unit.

## Proof

For $`m\in\mathbb N`$ and $`B\in k[X]`$, consider the assertion that $`B(1)\ne0`$ implies $`\langle\Xi_B,A*\mathbf{1}\rangle_m=\langle\Xi_B,A\rangle_m`$ for every $`A\in\mathrm{Hall}(k)`$, where $`\Xi_B`$ is the label character of $`B`$ attached to $`T`$. Apply induction on labels by multiplying monic irreducible factors to this assertion using the algebraically closed field $`K`$.

For the base case $`(m,B)=(0,1)`$, let $`o`$ be the unique size-zero similarity class. The only subspace of the zero vector space is the zero subspace, so $`(A*\mathbf{1})(o)=A(o)\mathbf{1}(o)=A(o)`$. Since $`\mathrm{GL}_0(k)`$ has one element with class $`o`$, the two rank-zero inner products agree.

For the induction step, assume the assertion for $`(m,B)`$. Let $`P`$ be monic and irreducible with $`P(0)\ne0`$ and a root in $`K`$, as in the induction principle. Put $`d=\deg P`$ and suppose $`(PB)(1)\ne0`$. Since evaluation at $`1`$ is multiplicative, both $`P(1)`$ and $`B(1)`$ are nonzero. Also $`d>0`$ because a nonzero constant polynomial over a field is a unit. Multiplicativity of $`B\mapsto\Xi_B`$ and the label character of a monic irreducible polynomial give $`\Xi_{PB}=\tau_P*\Xi_B`$.

Write $`D(H)=\tau_P{}^{\perp}_dH`$ for the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) of $`H`$ by $`\tau_P`$. By vanishing outside the dimension of the polynomial, $`\tau_P`$ vanishes on classes of dimension different from $`d`$. Thus the [rank pairing for Hall multiplication by a function supported in one dimension](grh_rank_inner_mul_eq_rank_inner_skew.md) gives, for every $`H\in\mathrm{Hall}(k)`$,

```math
\langle\Xi_{PB},H\rangle_{d+m}=\langle\Xi_B,D(H)\rangle_m.
```

By the [cuspidality of Green’s class function](grh_is_cuspidal_green_tau.md), the block average of $`\tau_P`$ vanishes whenever both diagonal blocks have positive dimension. This cuspidality and $`d>0`$ give the [product rule for skewing by a cuspidal function](grh_skew_mul.md) for $`D`$. The [second conclusion of the orthonormality of Green's class functions](grh_gap_rank_inner_green_tau.md) applies because $`T`$ is faithful and $`P`$ is monic and irreducible with $`P(0)\ne0`$ and $`P(1)\ne0`$. It gives $`D(\mathbf{1})=0`$. Hence, for any $`A\in\mathrm{Hall}(k)`$,

```math
D(A*\mathbf{1})=D(A)*\mathbf{1}+A*D(\mathbf{1})=D(A)*\mathbf{1}.
```

Apply the induction hypothesis to $`D(A)`$, using $`B(1)\ne0`$. The rank reduction and the product rule then give

```math
\begin{aligned}
\langle\Xi_{PB},A*\mathbf{1}\rangle_{d+m}
&=\langle\Xi_B,D(A*\mathbf{1})\rangle_m\\
&=\langle\Xi_B,D(A)*\mathbf{1}\rangle_m\\
&=\langle\Xi_B,D(A)\rangle_m\\
&=\langle\Xi_{PB},A\rangle_{d+m}.
\end{aligned}
```

This proves the step for $`(d+m,PB)`$, so the assertion holds for the label $`(r,c)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L445-L447)

```lean
lemma rankInner_labelChar_mul_constOne : c.eval 1 ≠ 0 → ∀ A, rankInner r (labelChar T c)
  (A * constOne) = rankInner r (labelChar T c) A := hc.induction_irreducible_mul K
  (by simp [rankInner]) (by simp_all [rankInner_mul_eq_rankInner_skew greenTau_eq_zero_of_dim_ne])
```
