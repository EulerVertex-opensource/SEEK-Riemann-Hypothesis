---
type: lemma
title: "Galois conjugates of CM lattices exist"
status: draft
source:
  kind: note
depends_on: [grh_conj_isogeny_mem_lattice, grh_exists_is_isogeny_of_mul_mem_lattice, lib_weierstrass_discriminant_nonzero, lib_weierstrass_differential_equation, lib_weierstrass_wp_prime_zeros, lib_weierstrass_parametrization]
uses_definitions: [grh_cm_lattice, grh_is_isogeny]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.galConjugate"
  module: "Lib.CM.MainTheorem.ConjugateCurve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/MainTheorem/ConjugateCurve.lean"
  lines: "71-71"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the subfield attached to $`d`$, and let $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ be a field automorphism of $`\mathbb C`$ fixing $`K`$ pointwise. Then for every [CM lattice](../definitions/grh_cm_lattice.md) $`C=(L,t,a_1)`$ for $`d`$ there is a CM lattice $`C'=(L',t',a_1')`$ for $`d`$ with

```math
a_1'=\sigma(a_1).
```

For each fixed $`d`$ and each value $`\rho`$ attained by $`a_1`$ on CM lattices for $`d`$, choose one such lattice $`D(d,\rho)`$ with $`a_1(D(d,\rho))=\rho`$. Define the Galois conjugate by $`C^\sigma=D(d,\sigma(a_1(C)))`$.

## Proof

Write $`\Lambda_C`$ for the period lattice of $`C`$, $`t_C=t`$ for its point, and $`\wp_C`$, $`g_2(C)`$, $`g_3(C)`$ for its Weierstrass function and invariants. Put $`\omega=\omega_d=(1+i\sqrt d)/2`$ and $`e=\wp_C(t_C)`$. The automorphism $`\sigma`$ fixes $`\mathbb Q\subseteq K`$ pointwise and is injective. Since $`d`$ is prime, $`d\ne0`$, so all five conditions of the [CM lattice](../definitions/grh_cm_lattice.md) definition hold for $`C`$.

**Step 1 (the ring of integers).** (a) Let $`a\in\mathcal O_K`$. Then $`a\in K`$, because $`\mathcal O_K`$ is the image of the ring of integers of $`K`$, so $`\sigma(a)=a`$.

(b) Since $`d\equiv7\pmod8`$, we have $`d\equiv3\pmod4`$, so $`(1+d)/4\in\mathbb Z`$. The number $`\omega`$ is a root of $`x^2-x+(1+d)/4`$, because $`\omega+\overline\omega=1`$ and $`\omega\overline\omega=(1+d)/4`$. Hence $`\omega`$ is an algebraic integer in $`K`$, so $`\omega\in\mathcal O_K`$.

(c) $`\overline\omega=1-\omega\in\mathcal O_K`$.

**Step 2 (the cubic at $`t_C`$).** We have $`t_C\notin\Lambda_C`$ and $`2t_C=t_C+t_C\in\Lambda_C`$. By [the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$, $`\wp_C'(t_C)=0`$. By [the differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) at $`t_C\notin\Lambda_C`$,

```math
0=\wp_C'(t_C)^2=4e^3-g_2(C)\,e-g_3(C).
```

**Step 3 (a lattice with conjugated invariants).** By [the nonvanishing of the discriminant](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_discriminant_nonzero.md), $`g_2(C)^3-27g_3(C)^2\ne0`$. Since $`\sigma`$ is an injective ring homomorphism fixing $`27`$,

```math
\sigma(g_2(C))^3-27\,\sigma(g_3(C))^2=\sigma\bigl(g_2(C)^3-27g_3(C)^2\bigr)\ne0 .
```

By the uniformization theorem (Silverman, *The Arithmetic of Elliptic Curves*, 2nd ed., Theorem VI.5.1), there is a lattice $`\Lambda'\subset\mathbb C`$ with $`g_2(\Lambda')=\sigma(g_2(C))`$ and $`g_3(\Lambda')=\sigma(g_3(C))`$. Choose a $`\mathbb Z`$-basis of $`\Lambda'`$. It consists of two $`\mathbb R`$-linearly independent periods, so it is a period pair $`L`$ with $`\Lambda_L=\Lambda'`$. Write $`\wp_L`$ for its Weierstrass function.

**Step 4 (a point of order two).** Put $`x_0=\sigma(e)`$. Apply $`\sigma`$ to the identity of Step 2. It fixes $`4`$, so

```math
4x_0^3-g_2(L)\,x_0-g_3(L)=\sigma\bigl(4e^3-g_2(C)e-g_3(C)\bigr)=0 .
```

Thus $`(x_0,0)`$ is an affine point of the curve $`y^2=4x^3-g_2(L)x-g_3(L)`$. The map $`z\mapsto(\wp_L(z),\wp_L'(z))`$ sends $`\mathbb C\setminus\Lambda_L`$ onto the affine points of this curve ([the Weierstrass parametrization, part 2](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md), Silverman, op. cit., Prop. VI.3.6(b): $`z\mapsto[\wp_L(z),\wp_L'(z),1]`$ is a bijection $`\mathbb C/\Lambda_L\to E(\mathbb C)`$ sending exactly the class of $`\Lambda_L`$ to the point at infinity). So there is $`t'\notin\Lambda_L`$ with $`\wp_L(t')=x_0`$ and $`\wp_L'(t')=0`$. By [the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$, $`t'+t'=2t'\in\Lambda_L`$.

**Step 5 (a CM lattice for $`0`$).** Put $`a_1'=\sigma(a_1)`$. We check the three conditions required for a CM lattice for $`d=0`$.
- First, $`g_2(L)=\sigma(g_2(C))=\sigma(12e^2-4)=12\sigma(e)^2-4=12\wp_L(t')^2-4`$.
- Second, $`t'+t'\in\Lambda_L`$ and $`t'\notin\Lambda_L`$ by Step 4.
- Third, $`(a_1')^2=\sigma(a_1^2)=\sigma(12e)=12\wp_L(t')`$.

Hence $`C_0=(L,t',a_1')`$ is a CM lattice for $`0`$.

**Step 6 (the conditions involving $`d`$).** Let $`a\in\mathcal O_K`$. By the CM condition of $`C`$, $`ax\in\Lambda_C`$ for all $`x\in\Lambda_C`$. So by [the existence of an isogeny degree](grh_exists_is_isogeny_of_mul_mem_lattice.md), multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) of some degree $`N_a`$ from the period pair of $`C`$ to itself. Apply [Galois conjugation of isogenies](grh_conj_isogeny_mem_lattice.md) with $`d'=0`$, with $`C`$ and $`D`$ both equal to $`C`$, and with $`C'`$ and $`D'`$ both equal to $`C_0`$. Its hypotheses $`a_1(C_0)=\sigma(a_1(C))`$ hold by construction. Since $`\sigma(a)=a`$ by Step 1(a), parts 1 and 2 of that result give:

- (i) $`a\,l\in\Lambda_L`$ for every $`l\in\Lambda_L`$;
- (ii) if $`a\,t'\in\Lambda_L`$, then $`a\,t_C\in\Lambda_C`$.

Now define $`C'=(L,t',a_1')`$, viewed as a candidate CM lattice for $`d`$. The three conditions not involving $`d`$ hold by Step 5. The condition $`\mathcal O_K\Lambda_L\subseteq\Lambda_L`$ is (i). Suppose $`\omega t'\in\Lambda_L`$. Since $`\omega\in\mathcal O_K`$ (Step 1(b)), (ii) with $`a=\omega`$ gives $`\omega t_C\in\Lambda_C`$. This contradicts the CM condition of $`C`$, so $`\omega t'\notin\Lambda_L`$. In the same way, $`\overline\omega\in\mathcal O_K`$ (Step 1(c)) and (ii) with $`a=\overline\omega`$ give $`\overline\omega\,t'\notin\Lambda_L`$, because $`\overline\omega\,t_C\notin\Lambda_C`$.

Hence $`C'`$ is a CM lattice for $`d`$ with $`a_1(C')=a_1'=\sigma(a_1)`$. Thus $`\rho=\sigma(a_1(C))`$ is attained. For fixed $`d`$, equal values of $`\rho`$ give the same predicate $`a_1(D)=\rho`$ on CM lattices $`D`$ for $`d`$. By proof irrelevance, the choice from this predicate is independent of the proof that a witness exists, so equal conjugate invariants give the same lattice $`D(d,\rho)`$. $`\square`$

## Formalization

```lean
noncomputable def galConjugate :=
```
