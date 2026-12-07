---
type: lemma
title: "Nonvanishing of the partial L-function of a base-changed character of nonzero weight on s >= 1"
status: draft
source:
  kind: note
depends_on: [lib_hecke_l_nonvanishing_re_ge_one, grh_euler_prod_erase]
uses_definitions: [grh_aut_char, grh_has_weight, grh_aut_char_l, grh_euler_prod_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "AutChar.HasWeight.L_ne_zero"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "68-69"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\nu\in\widehat{[U(1)]}`$ be a [continuous character of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\psi=(\psi_w)_w`$ be a family of complex-valued multiplicative characters of the residue fields. Assume that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame part $`\psi`$, and that $`e\ne0`$ (that is, $`e(\tau)\ne0`$ for some infinite place $`\tau`$). Let $`S`$ be a finite set of finite places of $`E`$. Then for every real number $`s\ge1`$,

```math
L^S(\nu,s)\ne0,
```

where $`L^S(\nu,\cdot)`$ is the [partial Hecke L-function](../definitions/grh_aut_char_l.md) of $`x\mapsto\nu(x/\bar x)`$ with the Euler factors at $`S\cup\bar S`$ removed.

## Proof

Let $`\chi(x)=\nu(x/\bar x)`$ be the base-change Hecke character in the [definition of the partial](../definitions/grh_aut_char_l.md) $`L`$-function. It is continuous, circle-valued, and trivial on $`E^\times`$: for $`x\in E^\times`$, the norm-one element $`x/\bar x`$ is diagonal, so $`\nu(x/\bar x)=1`$.

On an idele $`z`$ with finite component $`1`$, the [weight formula](../definitions/grh_has_weight.md) gives

```math
\chi(z)=\prod_{\tau\mid\infty}(z_\tau/\bar z_\tau)^{e(\tau)}.
```

Choose $`\tau`$ with $`e(\tau)\ne0`$. Take $`z_\tau=\exp(i\theta)`$ with $`\theta=\pi/(2e(\tau))`$, and all other components equal to $`1`$. This idele has idelic norm $`1`$, whereas $`\chi(z)=\exp(2ie(\tau)\theta)=-1`$. Thus $`\chi`$ is not $`|\cdot|_{\mathbb A_E}^{it}`$ for any real $`t`$, since every such character is $`1`$ on norm-one ideles.

Let $`B=\{w:\psi_w\ne1\}`$, a finite set by the weight hypothesis, and put

```math
T=S\cup\bar S,\qquad R=T\cup B\cup\bar B.
```

The character $`\chi`$ is unramified at each $`v\notin B\cup\bar B`$. Indeed, let $`x`$ be an idele supported at $`v`$ with its $`v`$-component an integral unit. Then $`x/\bar x`$ has integral unit finite components, is $`1`$ at infinity, and differs from $`1`$ only at $`v`$ and $`\bar v`$. At these places the tame characters are trivial, and their arguments have nonzero reductions. The weight formula therefore gives $`\chi(x)=\nu(x/\bar x)=1`$. This argument also applies if $`v=\bar v`$.

Consequently $`R`$, together with the archimedean places, satisfies the ramification hypothesis of the [Hecke nonvanishing theorem](../library/lang_algebraic_number_theory/assets/lib_hecke_l_nonvanishing_re_ge_one.md). Since $`\chi`$ is not a pure norm character, the usual partial Hecke function $`L_R(\chi,z)`$, with all finite factors in $`R`$ removed, is holomorphic and nonzero for $`\mathrm{Re}z\ge1`$.

For completeness, the requested convention may retain factors at ramified places outside $`T`$, so we compare the two functions explicitly. Write $`a_v=0`$ for $`v\in T`$ and $`a_v=\chi(x_v)`$ otherwise, where $`x_v`$ has the chosen uniformizer at $`v`$ and $`1`$ elsewhere. These are exactly the target's Euler coefficients and satisfy $`|a_v|\le1`$. Put $`A=R\setminus T`$ and

```math
P_A(z)=\prod_{v\in A}(1-a_vq_v^{-z}).
```

On real $`s>1`$, [finite Euler-factor removal](grh_euler_prod_erase.md) gives

```math
L_R(\chi,s)=L^S(\nu,s)P_A(s).
```

Here the left side agrees with the Euler product with coefficients zero on $`R`$, since every place outside $`R`$ is unramified. For all real $`s\ge1`$ each factor of $`P_A(s)`$ is nonzero, because $`|a_vq_v^{-s}|\le q_v^{-1}\le1/2`$. In particular $`L_R(\chi,s)/P_A(s)`$ has a continuous right limit at $`s=1`$ and is nonzero there. The [extension by continuity defining the Euler product](../definitions/grh_euler_prod_2.md) therefore gives the same quotient also at $`s=1`$. For every real $`s\ge1`$ we thus have

```math
L^S(\nu,s)=\frac{L_R(\chi,s)}{P_A(s)}\ne0,
```

as claimed.

## Formalization

```lean
lemma L_ne_zero (hS : S.Finite) (he : e ≠ 0) {s} : 1 ≤ s → ν.L S s ≠ 0
```

In the namespace `AutChar.HasWeight`, with the instance hypothesis `[h : ν.HasWeight e ψ]`.
