---
type: lemma
title: "Polarisations of a compact primitive polynomial killed by the column Laplacians"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fock_dual_pair, grh_fock_dual_pair_swap, grh_hc_param_2, grh_osc_rows, grh_lowest_k_type, grh_vacuum_weight, grh_var_sign, grh_gl_op, grh_raise_op, grh_lower_op, lib_fischer_pairing]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "polarisation_eq_of_isCompactPrimitive"
  module: "Lib.DiscreteSeries.Theta.JointHarmonicUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/JointHarmonicUnique.lean"
  lines: "24-49"
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, let $`\iota`$ be an index set, let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions, and let $`T=(\sigma,\gamma,\gamma',v_T)`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$. Write $`X_{rc}=X_{v_T(r,c)}`$ and $`\partial_{rc}=\partial/\partial X_{rc}`$ in $`\mathbb C[X_i\mid i\in\iota]`$, and $`\eta_{rc}=\sigma\varepsilon(r)\varepsilon'(c)`$ for the [sign of the variable](../definitions/grh_var_sign.md) $`X_{rc}`$. Let $`l\colon R\to\mathbb Z`$ be an injective [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, with [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda=\Lambda(l)`$, and let $`\nu^0_T`$ be the [vacuum weight](../definitions/grh_vacuum_weight.md). Let $`P\in\mathbb C[X_i\mid i\in\iota]`$ satisfy:

(a) $`P`$ is compact primitive for $`l`$ under the [row oscillator action](../definitions/grh_osc_rows.md) $`\rho_T`$: $`\rho_T(E_{ab})P=0`$ for all rows $`a,b`$ with $`\varepsilon(a)=\varepsilon(b)`$ and $`l(b)< l(a)`$;

(b) $`P`$ is killed by the row Laplacians of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$: for all columns $`c,d`$ with $`\varepsilon'(c)\ne\varepsilon'(d)`$,

```math
\sum_{r\in R,\ \eta_{rc}=1}\partial_{rc}\partial_{rd}P=0
```

(in $`T^{\mathrm{swap}}`$ the variable $`X_{rc}`$ has sign $`-\eta_{rc}`$, so the sum runs over the rows $`r`$ for which $`X_{rc}`$ has sign $`-1`$ for $`T^{\mathrm{swap}}`$).

For rows $`a,b`$ and a sign $`s\in\{1,-1\}`$ put

```math
D^s_{ab}P=\sum_{c\in C,\ \eta_{bc}=s}X_{ac}\,\partial_{bc}P .
```

Let $`a\in R`$ and $`s\in\{1,-1\}`$. Then:

1. $`D^s_{ab}P=0`$ for every row $`b`$ with $`\varepsilon(a)=\varepsilon(b)`$ and $`s\,l(b)< s\,l(a)`$;
2. if $`\rho_T(E_{aa})P=\Lambda_aP`$ and the integer $`k=s\bigl(\Lambda_a-\nu^0_T(\varepsilon(a))\bigr)`$ satisfies $`k\ge0`$, then $`D^s_{aa}P=kP`$ and $`\partial_{ac}P=0`$ for every column $`c`$ with $`\eta_{ac}=-s`$.

## Proof

Write $`\mathcal P=\mathbb C[X_i\mid i\in\iota]`$, and for a finitely supported multi-index $`m\colon\iota\to\mathbb N`$ write $`X^m=\prod_iX_i^{m_i}`$, $`m!=\prod_im_i!`$ and $`F_m`$ for the coefficient of $`X^m`$ in $`F\in\mathcal P`$. For a row $`a`$ and a sign $`t`$ put $`C_t(a)=\{c\in C:\eta_{ac}=t\}`$. If $`\varepsilon(a)=\varepsilon(b)`$ then $`\eta_{ac}=\sigma\varepsilon(a)\varepsilon'(c)=\eta_{bc}`$ for every column $`c`$, so $`C_t(a)=C_t(b)`$. With this notation $`D^s_{ab}P=\sum_{c\in C_s(b)}X_{ac}\partial_{bc}P`$. All sums over rows and columns are finite because $`R`$ and $`C`$ are finite. Partial derivatives commute.

**Claim 1 (Fischer inner product).** The form $`\langle F,H\rangle=\sum_mm!\,\overline{F_m}\,H_m`$ on $`\mathcal P`$ (compare the [Fischer pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md): $`\langle F,H\rangle`$ is the Fischer pairing of $`\overline F`$ and $`H`$) is conjugate-linear in $`F`$, linear in $`H`$, Hermitian and positive definite. For all $`i,k\in\iota`$ and $`F,H\in\mathcal P`$:

```math
\langle X_iF,H\rangle=\langle F,\partial_iH\rangle,\qquad \langle X_iF,X_kH\rangle=\langle\partial_kF,\partial_iH\rangle+\delta_{ik}\langle F,H\rangle .
```

In particular $`\langle X_iF,X_kH\rangle=\langle\partial_kF,\partial_iH\rangle`$ if $`i\ne k`$, and $`\langle X_i\partial_iF,F\rangle=\langle\partial_iF,\partial_iF\rangle\ge0`$.

*Proof.* The sum is finite since $`F`$ has finitely many nonzero coefficients. Sesquilinearity and $`\langle F,H\rangle=\overline{\langle H,F\rangle}`$ are clear, and $`\langle F,F\rangle=\sum_mm!\,|F_m|^2`$ is a nonnegative real number, zero only for $`F=0`$. Write $`e_i`$ for the $`i`$-th unit multi-index. The coefficient of $`X^m`$ in $`X_iF`$ is $`F_{m-e_i}`$ if $`m_i\ge1`$ and $`0`$ otherwise; the coefficient of $`X^n`$ in $`\partial_iH`$ is $`(n_i+1)H_{n+e_i}`$. Since $`(n+e_i)!=(n_i+1)\,n!`$,

```math
\langle X_iF,H\rangle=\sum_n(n+e_i)!\,\overline{F_n}\,H_{n+e_i}=\sum_nn!\,\overline{F_n}\,(n_i+1)H_{n+e_i}=\langle F,\partial_iH\rangle .
```

Conjugating this identity with the roles of $`F,H`$ exchanged gives $`\langle\partial_iF,H\rangle=\langle F,X_iH\rangle`$. Then, by the Leibniz rule $`\partial_i(X_kH)=X_k\partial_iH+\delta_{ik}H`$,

```math
\langle X_iF,X_kH\rangle=\langle F,X_k\partial_iH\rangle+\delta_{ik}\langle F,H\rangle=\langle\partial_kF,\partial_iH\rangle+\delta_{ik}\langle F,H\rangle .
```

Finally $`\langle X_i\partial_iF,F\rangle=\langle\partial_iF,\partial_iF\rangle`$ by the first identity. $`\square`$

We write $`\|F\|^2=\langle F,F\rangle`$.

**Claim 2 (row operators of equal sign).** If $`\varepsilon(a)=\varepsilon(b)`$, then for every $`F\in\mathcal P`$

```math
\rho_T(E_{ab})F=D^1_{ab}F-D^{-1}_{ba}F+\delta_{ab}\,\nu^0_T(\varepsilon(a))\,F ,
```

where $`D^s_{ab}F=\sum_{c\in C_s(b)}X_{ac}\partial_{bc}F`$ as in the statement (with $`F`$ in place of $`P`$).

*Proof.* By the definition of the [row oscillator action](../definitions/grh_osc_rows.md), with $`s_{ab}=1`$ because $`\varepsilon(a)=\varepsilon(b)`$, $`\rho_T(E_{ab})F=\sum_{c\in C}A_{ac}B_{bc}F+\delta_{ab}\gamma F`$, where $`A_{ac}B_{bc}`$ is the [composite](../definitions/grh_gl_op.md) of the [raising operator](../definitions/grh_raise_op.md) of $`X_{ac}`$ and the [lowering operator](../definitions/grh_lower_op.md) of $`X_{bc}`$ for the signs $`\eta`$. Fix $`c`$; the variables $`X_{ac},X_{bc}`$ have the common sign $`\eta_{ac}=\eta_{bc}`$. If it is $`1`$, then $`A_{ac}B_{bc}F=X_{ac}\partial_{bc}F`$. If it is $`-1`$, then $`A_{ac}B_{bc}F=-\partial_{ac}(X_{bc}F)=-X_{bc}\partial_{ac}F-\delta_{ab}F`$, since $`X_{ac}=X_{bc}`$ exactly when $`a=b`$ ($`v_T`$ is a bijection). Summing over $`c`$,

```math
\rho_T(E_{ab})F=\sum_{c\in C_1(b)}X_{ac}\partial_{bc}F-\sum_{c\in C_{-1}(a)}X_{bc}\partial_{ac}F+\delta_{ab}\bigl(\gamma-\#C_{-1}(a)\bigr)F .
```

The first sum is $`D^1_{ab}F`$ and the second is $`D^{-1}_{ba}F`$. Finally $`C_{-1}(a)=\{c:\sigma\varepsilon(a)\varepsilon'(c)\ne1\}`$, so $`\gamma-\#C_{-1}(a)=\nu^0_T(\varepsilon(a))`$ by the definition of the [vacuum weight](../definitions/grh_vacuum_weight.md). $`\square`$

For rows $`a,b`$ with $`\varepsilon(a)=\varepsilon(b)`$ define the complex number

```math
N(a,b)=\sum_{c\in C_1(a)}\ \sum_{d\in C_{-1}(a)}\bigl\langle\partial_{ac}\partial_{ad}P,\ \partial_{bc}\partial_{bd}P\bigr\rangle .
```

**Claim 3 (key identity).** If $`\varepsilon(a)=\varepsilon(b)`$ and $`s\in\{1,-1\}`$, then $`\langle D^{-s}_{ba}P,D^s_{ab}P\rangle=N(a,b)`$.

*Proof.* Recall $`C_t(a)=C_t(b)`$. For $`s=1`$:

```math
\langle D^{-1}_{ba}P,D^1_{ab}P\rangle=\sum_{d\in C_{-1}(a)}\ \sum_{c\in C_1(a)}\bigl\langle X_{bd}\,\partial_{ad}P,\ X_{ac}\,\partial_{bc}P\bigr\rangle .
```

In each term $`c\ne d`$ (they lie in the disjoint sets $`C_1(a)`$, $`C_{-1}(a)`$), so the variables $`X_{bd}`$ and $`X_{ac}`$ are distinct, and Claim 1 turns the term into $`\langle\partial_{ac}\partial_{ad}P,\partial_{bd}\partial_{bc}P\rangle`$, which is the $`(c,d)`$ term of $`N(a,b)`$. For $`s=-1`$:

```math
\langle D^{1}_{ba}P,D^{-1}_{ab}P\rangle=\sum_{c\in C_1(a)}\ \sum_{d\in C_{-1}(a)}\bigl\langle X_{bc}\,\partial_{ac}P,\ X_{ad}\,\partial_{bd}P\bigr\rangle ,
```

and again $`X_{bc}\ne X_{ad}`$ because $`c\ne d`$, so by Claim 1 each term equals $`\langle\partial_{ad}\partial_{ac}P,\partial_{bc}\partial_{bd}P\rangle`$, the $`(c,d)`$ term of $`N(a,b)`$. $`\square`$

**Claim 4 (compact primitivity).** If $`\varepsilon(a)=\varepsilon(b)`$ and $`l(b)< l(a)`$, then $`D^1_{ab}P=D^{-1}_{ba}P`$.

*Proof.* Here $`a\ne b`$, so Claim 2 and hypothesis (a) give $`0=\rho_T(E_{ab})P=D^1_{ab}P-D^{-1}_{ba}P`$. $`\square`$

**Claim 5 (positivity).** If $`\varepsilon(a)=\varepsilon(b)`$, then $`N(a,b)`$ is a nonnegative real number.

*Proof.* If $`a=b`$, then $`N(a,a)=\sum_{c,d}\|\partial_{ac}\partial_{ad}P\|^2\ge0`$. If $`a\ne b`$, then $`l(a)\ne l(b)`$ because $`l`$ is injective. If $`l(b)< l(a)`$, Claim 3 with $`s=1`$ and Claim 4 give $`N(a,b)=\langle D^{-1}_{ba}P,D^1_{ab}P\rangle=\|D^{-1}_{ba}P\|^2\ge0`$. If $`l(a)< l(b)`$, Claim 4 for the pair $`(b,a)`$ gives $`D^1_{ba}P=D^{-1}_{ab}P`$, and Claim 3 with $`s=-1`$ gives $`N(a,b)=\langle D^1_{ba}P,D^{-1}_{ab}P\rangle=\|D^{-1}_{ab}P\|^2\ge0`$. $`\square`$

**Claim 6 (vanishing).** $`N(a,b)=0`$ for all rows $`a,b`$ with $`\varepsilon(a)=\varepsilon(b)`$.

*Proof.* Fix $`a`$ and let $`R_a=\{b\in R:\varepsilon(b)=\varepsilon(a)\}`$. By linearity in the second argument,

```math
\sum_{b\in R_a}N(a,b)=\sum_{c\in C_1(a)}\ \sum_{d\in C_{-1}(a)}\Bigl\langle\partial_{ac}\partial_{ad}P,\ \sum_{b\in R_a}\partial_{bc}\partial_{bd}P\Bigr\rangle .
```

Fix $`c\in C_1(a)`$ and $`d\in C_{-1}(a)`$. Then $`\sigma\varepsilon(a)\varepsilon'(c)=1\ne-1=\sigma\varepsilon(a)\varepsilon'(d)`$, so $`\varepsilon'(c)\ne\varepsilon'(d)`$. Moreover, for a row $`r`$, $`\eta_{rc}=\varepsilon(r)\varepsilon(a)\cdot\sigma\varepsilon(a)\varepsilon'(c)=\varepsilon(r)\varepsilon(a)`$, so $`\eta_{rc}=1`$ exactly when $`r\in R_a`$. Hence hypothesis (b) for the columns $`c,d`$ reads $`\sum_{b\in R_a}\partial_{bc}\partial_{bd}P=0`$. Every term above vanishes, so $`\sum_{b\in R_a}N(a,b)=0`$. By Claim 5 this is a finite sum of nonnegative real numbers, so each $`N(a,b)`$ with $`b\in R_a`$ is $`0`$. $`\square`$

**Part 1.** Let $`b`$ be a row with $`\varepsilon(a)=\varepsilon(b)`$ and $`s\,l(b)< s\,l(a)`$. If $`s=1`$, then $`l(b)< l(a)`$; by Claim 4, Claim 3 (with $`s=1`$) and Claim 6, $`\|D^1_{ab}P\|^2=\langle D^{-1}_{ba}P,D^1_{ab}P\rangle=N(a,b)=0`$, so $`D^1_{ab}P=0`$ by positive definiteness (Claim 1). If $`s=-1`$, then $`l(a)< l(b)`$; by Claim 4 for the pair $`(b,a)`$, $`D^1_{ba}P=D^{-1}_{ab}P`$, and Claim 3 (with $`s=-1`$) and Claim 6 give $`\|D^{-1}_{ab}P\|^2=\langle D^1_{ba}P,D^{-1}_{ab}P\rangle=N(a,b)=0`$, so $`D^{-1}_{ab}P=0`$. This proves item 1.

**Part 2.** Assume $`\rho_T(E_{aa})P=\Lambda_aP`$ and $`k=s(\Lambda_a-\nu^0_T(\varepsilon(a)))\ge0`$. By Claim 2 with $`b=a`$, $`D^1_{aa}P-D^{-1}_{aa}P+\nu^0_T(\varepsilon(a))P=\Lambda_aP`$, that is, $`D^1_{aa}P=D^{-1}_{aa}P+(\Lambda_a-\nu^0_T(\varepsilon(a)))P`$. For $`s=1`$ this says $`D^{s}_{aa}P=D^{-s}_{aa}P+kP`$; for $`s=-1`$ it says $`D^{-1}_{aa}P=D^{1}_{aa}P-(\Lambda_a-\nu^0_T(\varepsilon(a)))P=D^{1}_{aa}P+kP`$, which is again $`D^{s}_{aa}P=D^{-s}_{aa}P+kP`$. Put $`Q=D^{-s}_{aa}P`$. Claims 3 and 6 with $`b=a`$ give

```math
0=\langle Q,D^s_{aa}P\rangle=\langle Q,Q+kP\rangle=\|Q\|^2+k\,\langle Q,P\rangle .
```

By Claim 1, $`\langle Q,P\rangle=\sum_{c\in C_{-s}(a)}\langle X_{ac}\partial_{ac}P,P\rangle=\sum_{c\in C_{-s}(a)}\|\partial_{ac}P\|^2\ge0`$, and $`k\ge0`$. So both terms $`\|Q\|^2`$ and $`k\langle Q,P\rangle`$ are nonnegative reals with sum $`0`$; hence $`\|Q\|^2=0`$ and $`Q=0`$ by Claim 1. Therefore $`D^s_{aa}P=Q+kP=kP`$. Moreover $`0=\langle Q,P\rangle=\sum_{c\in C_{-s}(a)}\|\partial_{ac}P\|^2`$, a sum of nonnegative reals, so $`\partial_{ac}P=0`$ for every column $`c`$ with $`\eta_{ac}=-s`$. This proves item 2. $`\blacksquare`$

## Formalization

```lean
lemma polarisation_eq_of_isCompactPrimitive {P} (hl : l.Injective) (h :
  T.oscRows.IsCompactPrimitive l P) (hP : T.swap.IsRowHarmonic P) a (s : ℤˣ) :
  (∀ b, ε a = ε b → s * l b < s * l a → T.polarisation P a b s = 0) ∧
  (T.oscRows.E a a P = (l.lowestKType a : ℂ) • P → let k := s * T.relWeight l a
  0 ≤ k → T.polarisation P a a s = (k : ℂ) • P ∧ ∀ c, T.varSign (a, c) = -s →
    pderiv (T.varEquiv (a, c)) P = 0) := by
```
