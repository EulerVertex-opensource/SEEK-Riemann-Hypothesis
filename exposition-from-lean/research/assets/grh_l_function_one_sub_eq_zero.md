---
type: lemma
title: "Reflection of Dirichlet L-function zeros, including imprimitive characters"
status: draft
source:
  kind: note
  location: "Appendix A, item A.27 of the paper"
depends_on: [grh_exists_is_primitive_change_level_eq, grh_analytic_at_entire_l, lib_norm_gauss_sum_of_is_primitive, grh_prod_euler_factor_ne_zero]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "LFunction_one_sub_eq_zero"
  module: "Lib.General.NumberTheory.ZeroSymmetry"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/ZeroSymmetry.lean"
  lines: "27-33"
---

## Statement

Let $`N\in\mathbb N`$ satisfy $`N\ne0`$, and let $`\chi`$ be a complex-valued Dirichlet character modulo $`N`$. For every $`s\in\mathbb C`$ such that $`\mathrm{Re}s\ne0`$, $`s\ne1`$, and $`L(\chi,s)=0`$, one has

```math
\gamma_\chi(s)=0\quad\text{or}\quad L(\chi^{-1},1-s)=0.
```

Here $`L`$ is the Dirichlet $`L`$-function, $`\chi^{-1}`$ is the inverse Dirichlet character, and

```math
\gamma_\chi(s)=
\begin{cases}
\Gamma_{\mathbb R}(s),&\chi(-1)=1,\\
\Gamma_{\mathbb R}(s+1),&\chi(-1)\ne1.
\end{cases}
```

The gamma functions take their totalized values, including value zero at their poles (see the paper's appendix “The Lean development”). The first alternative refers to these actual values.

## Proof

Since $`\mathrm{Re}s\ne0`$, we have $`s\ne0`$. Together with $`s\ne1`$, this gives $`s,1-s\in\mathbb C\setminus\{0,1\}`$.

By [Every Dirichlet character of nonzero modulus is induced by a primitive character](grh_exists_is_primitive_change_level_eq.md), choose a positive divisor $`M`$ of $`N`$, a divisibility witness $`f:M\mid N`$, and a primitive Dirichlet character $`\psi`$ modulo $`M`$ with $`{\mathrm{infl}^{\mathrm{Dir}}}_{f}(\psi)=\chi`$. For a character $`\eta`$ modulo $`M`$, write

```math
E_N(\eta,z)=\prod_{\substack{p\mid N\\p\text{ prime}}}\bigl(1-\eta(p)p^{-z}\bigr).
```

Let $`\eta`$ be any primitive complex Dirichlet character modulo $`M`$ and let $`z\in\mathbb C`$ with $`z\ne1`$. Set $`\chi_\eta={\mathrm{infl}^{\mathrm{Dir}}}_{f}(\eta)`$.

**Coefficients and Euler factors.** At a positive modulus $`K`$, the residue class of $`n`$ is a unit exactly when $`\gcd(n,K)=1`$, since an inverse exists exactly when $`un+vK=1`$ for some integers $`u,v`$. This includes $`K=1`$, where the sole residue class is the identity. A Dirichlet character is completely multiplicative on integers. On units this follows from the homomorphism property. A product with a nonunit factor is a nonunit, so both sides of the multiplicativity identity vanish in that case. The absolute value of a character is at most $`1`$, since its values on the finite unit group are roots of unity and its values on nonunits are zero.

Put $`S=\{p\text{ prime}:p\mid N,\ p\nmid M\}`$. If $`p\mid M`$, then $`\eta(p)=0`$, so the factors at such primes equal $`1`$. Thus, for every $`w\in\mathbb C`$,

```math
E_N(\eta,w)=\prod_{p\in S}\bigl(1-\eta(p)p^{-w}\bigr).
```

If some $`p\in S`$ divides $`n`$, then the residue class of $`n`$ modulo $`N`$ is a nonunit, and the definition of the lift gives $`\chi_\eta(n)=0`$. If no prime in $`S`$ divides $`n`$ and $`\gcd(n,M)=1`$, then $`\gcd(n,N)=1`$, since every prime divisor of $`N`$ divides $`M`$ or lies in $`S`$. Reduction modulo $`M`$ then gives $`\chi_\eta(n)=\eta(n)`$. If no prime in $`S`$ divides $`n`$ and $`\gcd(n,M)>1`$, then $`M\mid N`$ gives $`\gcd(n,N)>1`$, so both character values vanish. Hence, for $`n\ge1`$,

```math
\chi_\eta(n)=\eta(n)\,\mathbf 1_{\{p\nmid n\ \text{for every }p\in S\}}.
```

**The Dirichlet series on $`\mathrm{Re}w>1`$.** Evaluating integer arguments in their residue rings, the Dirichlet-series convention in the introduction gives

```math
L(\eta,w)=\sum_{n\ge1}\eta(n)n^{-w},
\qquad
L(\chi_\eta,w)=\sum_{n\ge1}\chi_\eta(n)n^{-w}
\qquad(\mathrm{Re}w>1).
```

Fix such a $`w`$ and put $`\sigma=\mathrm{Re}w`$. For $`T\subseteq S`$, let

```math
a_T(n)=\eta(n)\,\mathbf 1_{\{q\nmid n\ \text{for every }q\in T\}},
\qquad F_T(w)=\sum_{n\ge1}a_T(n)n^{-w}.
```

Since $`|n^{-w}|=|\exp(-w\log n)|=n^{-\sigma}`$ and $`|a_T(n)|\le1`$, each series converges absolutely by comparison with $`\sum_{n\ge1}n^{-\sigma}`$. The endpoint series are $`F_\varnothing(w)=L(\eta,w)`$ and $`F_S(w)=L(\chi_\eta,w)`$.

For $`p\in S\setminus T`$, put $`T'=T\cup\{p\}`$. Absolute convergence permits termwise subtraction and reindexing of the terms with $`p\mid n`$ as $`n=pm`$. For each $`q\in T`$, the primes $`q`$ and $`p`$ are distinct, so $`q\mid pm`$ exactly when $`q\mid m`$. Complete multiplicativity therefore gives $`a_T(pm)=\eta(p)a_T(m)`$. Also $`(pm)^{-w}=p^{-w}m^{-w}`$ because $`\log(pm)=\log p+\log m`$ for positive arguments. It follows that

```math
F_T(w)-F_{T'}(w)
=\sum_{m\ge1}a_T(pm)(pm)^{-w}
=\eta(p)p^{-w}F_T(w).
```

Starting from $`T=\varnothing`$ and adding each prime in $`S`$ gives

```math
L(\chi_\eta,w)=F_S(w)
=F_\varnothing(w)\prod_{p\in S}\bigl(1-\eta(p)p^{-w}\bigr)
=L(\eta,w)E_N(\eta,w).
```

When $`S=\varnothing`$, this uses the empty product $`1`$.

**Continuation.** Let $`U=\mathbb C\setminus\{1\}`$. The function $`E_N(\eta,\cdot)`$ is entire as a finite product of functions $`w\mapsto1-\eta(p)\exp(-w\log p)`$. For a Dirichlet character $`\xi`$ of positive modulus $`K`$, write $`\mathbf 1_K`$ for the principal character modulo $`K`$. The regularized function $`L^{\mathrm{ent}}(\xi,\cdot)`$ is analytic at every point by [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md). If $`\xi\ne\mathbf 1_K`$, the regularized function equals $`L(\xi,\cdot)`$. If $`\xi=\mathbf 1_K`$, it equals $`L_1^{(K)}`$, and on $`U`$ the defining formula gives

```math
L(\mathbf 1_K,w)=\frac{L_1^{(K)}(w)}{w-1}.
```

The denominator is nonzero on $`U`$, so $`L(\xi,\cdot)`$ is holomorphic there in both cases. This also applies at $`K=1`$. Thus $`L(\xi,\cdot)`$ is the meromorphic continuation of its Dirichlet series and is holomorphic at both $`s`$ and $`1-s`$.

Consequently $`L(\chi_\eta,\cdot)`$ and $`L(\eta,\cdot)E_N(\eta,\cdot)`$ are holomorphic on the connected open set $`U`$ and agree on its nonempty open subset $`\{w\in\mathbb C\mid\mathrm{Re}w>1\}`$. The identity theorem applies. The set of points where the difference vanishes on a neighborhood is open and relatively closed in $`U`$. At any limit point of that set in $`U`$, all derivatives of the difference vanish by continuity, so its Taylor series there is zero. Connectedness gives equality on $`U`$. Evaluating the equality at $`z\in U`$ gives

```math
L(\chi_\eta,z)=L(\eta,z)E_N(\eta,z).
```

Taking $`\eta=\psi`$ and $`z=s`$ in the Euler-factor identity gives

```math
0=L(\chi,s)=L(\psi,s)E_N(\psi,s).
```

By the result “nonvanishing of a finite product of Dirichlet Euler factors”, the assumption $`\mathrm{Re}s\ne0`$ implies $`E_N(\psi,s)\ne0`$. Thus $`L(\psi,s)=0`$.

The residue class of $`-1`$ modulo $`N`$ is a unit and reduces to the class of $`-1`$ modulo $`M`$. The lift formula gives $`\chi(-1)=\psi(-1)`$, so by the definition of the gamma factor, $`\gamma_\chi(s)=\gamma_\psi(s)`$. If $`\gamma_\chi(s)=0`$, the first alternative holds. Otherwise $`\gamma_\psi(s)\ne0`$.

**The completed-function quotient.** Let $`\eta`$ be a primitive complex Dirichlet character modulo $`M>0`$ and put $`D=\mathbb C\setminus\{0,1\}`$.

As explained in the introduction, this text renders the linked Lean proof, which is authoritative. The proof linked from the declaration index in the paper's appendix “The Lean development” applies Mathlib's `DirichletCharacter.IsPrimitive.completedLFunction_one_sub` to $`\psi^{-1}`$ at $`s`$. In the Mathlib revision pinned by that Lean development, the declaration uses `DirichletCharacter.completedLFunction` at $`(\psi^{-1},1-s)`$ and $`(\psi,s)`$. The multiplier is $`M^{s-1/2}\epsilon_{\mathrm{root}}(\psi^{-1})`$, where $`\epsilon_{\mathrm{root}}(\psi^{-1})`$ is the Mathlib root number of $`\psi^{-1}`$ and the power uses the real logarithm of $`M>0`$. The reflected equation below renders those applications as $`\Lambda(\psi^{-1},1-s)`$ and $`\Lambda(\psi,s)`$ with the same multiplier. This identifies $`\Lambda(\eta,w)`$ as the pinned completed function evaluated at $`(\eta,w)`$ before we use the quotient identity.

By the convention in the introduction, $`L(\eta,w)`$ is the meromorphic continuation of $`\sum_{n\ge1}\eta(n)n^{-w}`$ from $`\mathrm{Re}w>1`$. At the pinned revision, `DirichletCharacter.LFunction` agrees with the same series on that half-plane and is holomorphic on $`\mathbb C\setminus\{1\}`$. Uniqueness of meromorphic continuation identifies it with $`L(\eta,w)`$ on $`\mathbb C\setminus\{1\}`$.

Since $`(-1)^2=1`$, multiplicativity gives $`\eta(-1)^2=1`$. Set $`a=0`$ if $`\eta(-1)=1`$ and $`a=1`$ if $`\eta(-1)=-1`$. The gamma factor above and the Mathlib character gamma factor both have the totalized values

```math
\gamma_\eta(w)=\Gamma_{\mathbb R}(w+a)
=\pi^{-(w+a)/2}\Gamma\!\left(\frac{w+a}{2}\right).
```

By item 3 of Lemma 1.20 of the paper, the totalized factor vanishes exactly at $`w+a=-2n`$ for integers $`n\ge0`$. At those points the meromorphic factor has simple poles, by the simple poles of $`\Gamma`$ and the nonvanishing of the exponential prefactor.

On $`\mathrm{Re}w>1`$, the Mathlib quotient formula applies since $`w\ne0`$. The gamma factor is nonzero there, so multiplication gives

```math
\Lambda(\eta,w)=\gamma_\eta(w)L(\eta,w)
\qquad(\mathrm{Re}w>1).
```

The Mathlib differentiability theorem for the completed function applies at every $`w\in D`$. The exclusions $`w\ne0`$ and $`w\ne1`$ meet its two hypotheses even when $`M=1`$. Hence $`\Lambda(\eta,\cdot)`$ is holomorphic on $`D`$. By the meromorphic identity theorem on the connected domain $`D`$, it agrees there with the product of $`L(\eta,\cdot)`$ and the meromorphic gamma factor, with the removable values filled in.

Fix $`z\in D`$. If $`\gamma_\eta(z)\ne0`$, evaluating the product at $`z`$ and dividing gives

```math
L(\eta,z)=\frac{\Lambda(\eta,z)}{\gamma_\eta(z)}.
```

If $`\gamma_\eta(z)=0`$, the same quotient identity holds on a punctured disk about $`z`$ contained in $`D`$ and containing no other gamma pole. As $`w\to z`$ in that disk, $`\Lambda(\eta,w)`$ stays bounded by holomorphy and $`|\gamma_\eta(w)|\to\infty`$. Hence $`L(\eta,w)\to0`$, so holomorphy gives $`L(\eta,z)=0`$. The quotient at $`z`$ is also zero by totalized division, $`b/0=0`$.

Since $`s\in D`$, applying the quotient identity to $`(\psi,s)`$ gives

```math
0=L(\psi,s)=\frac{\Lambda(\psi,s)}{\gamma_\psi(s)}.
```

Multiplying by the nonzero denominator gives $`\Lambda(\psi,s)=0`$.

To apply the functional equation, we show that $`\psi^{-1}`$ is primitive. For a complex Dirichlet character $`\xi`$ of positive modulus $`K`$ and a unit $`u`$ modulo $`K`$, we have $`\xi(u)\xi(u^{-1})=\xi(1)=1`$. Define the inverse character by

```math
\xi^{-1}(a)=
\begin{cases}
\xi(a)^{-1},& a\in(\mathbb Z/K\mathbb Z)^\times,\\
0,& a\notin(\mathbb Z/K\mathbb Z)^\times.
\end{cases}
```

The value at $`1`$ is $`1`$. On units, the multiplicativity of $`\xi^{-1}`$ follows from $`(\xi(a)\xi(b))^{-1}=\xi(a)^{-1}\xi(b)^{-1}`$. A product with a nonunit factor is a nonunit, so both sides of the multiplicativity identity vanish in that case. Hence $`\xi^{-1}`$ is a character modulo $`K`$, and applying the definition twice gives $`(\xi^{-1})^{-1}=\xi`$ on units and nonunits. This includes $`K=1`$, where the sole residue class is a unit.

For a witness $`g:d\mid K`$, let $`r\colon\mathbb Z/K\mathbb Z\to\mathbb Z/d\mathbb Z`$ be canonical reduction and let $`\theta`$ be a character modulo $`d`$. Reduction is a unital ring homomorphism, so it sends units to units. For a unit $`a`$ modulo $`K`$,

```math
\begin{aligned}
{\mathrm{infl}^{\mathrm{Dir}}}_{g}(\theta^{-1})(a)
&=\theta^{-1}(r(a))
 =\bigl(\theta(r(a))\bigr)^{-1}\\
&=\bigl({\mathrm{infl}^{\mathrm{Dir}}}_{g}(\theta)(a)\bigr)^{-1}
 =\bigl({\mathrm{infl}^{\mathrm{Dir}}}_{g}(\theta)\bigr)^{-1}(a).
\end{aligned}
```

Both characters vanish on nonunits modulo $`K`$. Thus

```math
{\mathrm{infl}^{\mathrm{Dir}}}_{g}(\theta^{-1})
=\bigl({\mathrm{infl}^{\mathrm{Dir}}}_{g}(\theta)\bigr)^{-1}.
```

Use the conductor set $`S(\xi)`$ from the preceding lemma. If $`d\in S(\psi)`$, inverting a character that induces $`\psi`$ at modulus $`M`$ gives a character modulo $`d`$ that induces $`\psi^{-1}`$, so $`d\in S(\psi^{-1})`$. Conversely, if $`d\in S(\psi^{-1})`$, inverting a character that induces $`\psi^{-1}`$ gives a character modulo $`d`$ that induces $`(\psi^{-1})^{-1}=\psi`$, so $`d\in S(\psi)`$. Taking minima of the two equal sets gives

```math
\mathrm{conductor}(\psi^{-1})
=\min S(\psi^{-1})=\min S(\psi)=\mathrm{conductor}(\psi)=M.
```

Thus $`\psi^{-1}`$ is primitive. In the convention using the unique inducing primitive character (cf. Davenport, *Multiplicative Number Theory*, §5, pp. 35–36), equality of the two sets also shows that $`\psi^{-1}`$ has no inducing character at a proper divisor of $`M`$, since $`\psi`$ has none. The primitive character $`\psi^{-1}`$ induces itself at $`M`$, giving the same conductor.

**The primitive completed functional equation.**
Fix a primitive complex Dirichlet character $`\eta`$ modulo $`M>0`$ and keep $`s`$ as above. Put $`D=\mathbb C\setminus\{0,1\}`$ and $`H=\{z\in\mathbb C:\mathrm{Re}z>1\}`$. Both $`s`$ and $`1-s`$ belong to $`D`$. For a primitive character $`\rho`$ modulo $`M`$, put $`a_\rho=0`$ if $`\rho(-1)=1`$ and $`a_\rho=1`$ otherwise. Use $`M^w=\exp(w\log M)`$ throughout. The Dirichlet series continued from $`H`$ gives $`L(\rho,z)`$, and its gamma factor is $`\gamma_\rho(z)=\Gamma_{\mathbb R}(z+a_\rho)`$.

The continuation description above leaves the values of the completion at the gamma poles implicit. The translation convention in the introduction identifies the notation with the declarations used in the Lean proof linked in the lemma heading. That proof rewrites the ordinary $`L`$-functions for $`\psi`$ and $`\psi^{-1}`$ using `LFunction_eq_completed_div_gammaFactor` and reflects using `IsPrimitive.completedLFunction_one_sub`. Thus both completed values in the reflection denote the same pinned Mathlib completion `completedLFunction`, written $`F_\rho(z)`$ and evaluated at $`\rho=\eta`$ and $`\rho=\eta^{-1}`$ in the equation below. As recorded with the linked proof, Mathlib assigns $`\gamma_\rho`$ the value $`0`$ at its poles. At those points the quotient $`F_\rho/\gamma_\rho`$ cannot determine the numerator. Holomorphic continuation on $`D`$ determines its values there.

On $`H`$ the germ is

```math
P_\rho(z)=\pi^{-(z+a_\rho)/2}\Gamma\!\left(\frac{z+a_\rho}{2}\right)
\sum_{n\ge1}\rho(n)n^{-z}.
```

From now on, $`\rho`$ ranges over $`\{\eta,\eta^{-1}\}`$. The character $`\eta`$ is primitive by hypothesis, and $`\eta^{-1}`$ is primitive by the inverse-conductor identity proved above. Both have parity $`a_\eta`$, since

```math
\eta^{-1}(-1)=\eta(-1)^{-1}=\eta(-1)\in\{1,-1\}.
```

Davenport's completion is

```math
\xi(z,\rho)=(M/\pi)^{(z+a_\rho)/2}
\Gamma\!\left(\frac{z+a_\rho}{2}\right)L(z,\rho).
```

Here $`L(z,\rho)`$ is the Dirichlet series on $`H`$, so $`\xi(z,\rho)=M^{(z+a_\rho)/2}P_\rho(z)`$ there. For $`M>1`$, the theta-integral continuation makes $`\xi(\cdot,\rho)`$ entire for primitive $`\rho`$ (Davenport, *Multiplicative Number Theory*, §9, pp. 69–71). For $`M=1`$, the sole character is trivial, $`a_\rho=0`$, and the continuation of $`\pi^{-z/2}\Gamma(z/2)\zeta(z)`$ is holomorphic on $`D`$ (Davenport, *Multiplicative Number Theory*, §8, (7), p. 62). Since $`z\mapsto M^{-(z+a_\rho)/2}`$ is entire, in both cases the function

```math
Q_\rho(z)=M^{-(z+a_\rho)/2}\xi(z,\rho)
```

is holomorphic on $`D`$ and agrees with $`P_\rho`$ on $`H`$.

Mathlib defines $`F_\rho`$ by finite sums of
[even and odd completed Hurwitz zeta functions](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/LSeries/ZMod.lean).
The
[differentiability theorem](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/LSeries/DirichletContinuation.lean)
requires $`z\ne0`$ or $`M\ne1`$, and $`z\ne1`$ or $`\rho`$ nontrivial. Both conditions hold for every $`z\in D`$, so $`F_\rho`$ is holomorphic on the open set $`D`$.

On $`H`$, Mathlib's ordinary $`L`$-function equals $`\sum_{n\ge1}\rho(n)n^{-z}`$. Its gamma factor is $`\Gamma_{\mathbb R}(z)`$ for even $`\rho`$ and $`\Gamma_{\mathbb R}(z+1)`$ for odd $`\rho`$, so

```math
\gamma_\rho(z)=\Gamma_{\mathbb R}(z+a_\rho)
=\pi^{-(z+a_\rho)/2}\Gamma\!\left(\frac{z+a_\rho}{2}\right).
```

This factor is nonzero on $`H`$ because $`\mathrm{Re}((z+a_\rho)/2)>0`$ and the Gamma function has no zeros there. The pinned quotient identity $`L(\rho,z)=F_\rho(z)/\gamma_\rho(z)`$ requires $`z\ne0`$ or $`M\ne1`$, which holds on $`H`$. Multiplying by the nonzero gamma factor gives $`F_\rho=P_\rho=Q_\rho`$ on $`H`$. The set $`D`$ is open and connected and contains the nonempty open set $`H`$. The identity theorem therefore gives $`F_\rho=Q_\rho`$ on $`D`$. Since $`\Lambda(\rho,\cdot)`$ denotes $`F_\rho`$, we obtain

```math
F_\rho(z)=\Lambda(\rho,z)=M^{-(z+a_\rho)/2}\xi(z,\rho)
\qquad(z\in D,\ \rho\in\{\eta,\eta^{-1}\}).
```

The equality at gamma-factor zeros in $`D`$ follows by continuation. At such a zero the totalized quotient is $`0`$ for every numerator and supplies no value for the completion.

The quotient and reflection declarations in the linked proof also fix the normalization. Under the translation convention in the introduction and the inherited conventions of the paper's appendix “The Lean development”, the root number is the one in the
[pinned Mathlib revision](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/lake-manifest.json).
The
[root-number definition](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/LSeries/DirichletContinuation.lean) uses the Gauss sum with the
[positive-exponent additive character](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/Analysis/SpecialFunctions/Complex/CircleAddChar.lean).
It gives

```math
\epsilon_{\mathrm{root}}(\rho)=\frac{G(\rho)}{i^{a_\rho}M^{1/2}},
\qquad G(\rho)=\sum_{n=1}^M\rho(n)e^{2\pi i n/M}.
```

For $`M>1`$, put $`a=a_\eta=a_{\eta^{-1}}`$. The values of $`\eta`$ on units are roots of unity, and $`\eta`$ and $`\eta^{-1}`$ both vanish on nonunits. Hence $`\eta^{-1}=\overline\eta`$. Conjugating $`G(\eta)`$ and reindexing by $`n\mapsto -n`$ modulo $`M`$ gives

```math
\overline{G(\eta)}=\eta^{-1}(-1)G(\eta^{-1})=(-1)^aG(\eta^{-1}).
```

By [Absolute value of the Gauss sum of a primitive Dirichlet character](../library/montgomery_vaughan_2007/assets/lib_norm_gauss_sum_of_is_primitive.md), $`|G(\eta)|^2=M`$. Therefore

```math
G(\eta)G(\eta^{-1})=(-1)^aG(\eta)\overline{G(\eta)}=(-1)^aM\ne0,
```

and in particular $`G(\eta^{-1})\ne0`$.

Davenport's Gauss sum $`\tau(\rho)=\sum_{n=1}^M\rho(n)e^{2\pi i n/M}`$ is $`G(\rho)`$. His functional equation for a primitive character of modulus $`M>1`$ (Davenport, *Multiplicative Number Theory*, §9, (13)–(14), p. 71) reads

```math
\xi(1-z,\overline\rho)=\frac{i^a M^{1/2}}{G(\rho)}\,\xi(z,\rho)
```

for a character of parity $`a`$. Apply it with $`\rho=\eta^{-1}`$ and $`z=s`$. Since $`\overline\rho=\eta`$, this gives

```math
\xi(1-s,\eta)=\frac{i^a M^{1/2}}{G(\eta^{-1})}\,\xi(s,\eta^{-1}).
```

Using $`i^a(-1)^a=i^{-a}`$ for $`a\in\{0,1\}`$, the multiplier is

```math
\frac{i^a M^{1/2}}{G(\eta^{-1})}
=\frac{i^a M^{1/2}G(\eta)}{(-1)^aM}
=\frac{G(\eta)}{i^aM^{1/2}}
=\epsilon_{\mathrm{root}}(\eta).
```

Since $`s,1-s\in D`$, the identification gives

```math
\begin{aligned}
\Lambda(\eta,1-s)&=M^{-(1-s+a)/2}\xi(1-s,\eta),\\
\xi(s,\eta^{-1})&=M^{(s+a)/2}\Lambda(\eta^{-1},s).
\end{aligned}
```

The conductor powers combine to give $`M^{(s+a)/2-(1-s+a)/2}=M^{s-1/2}`$. Thus

```math
\Lambda(\eta,1-s)=M^{s-1/2}\epsilon_{\mathrm{root}}(\eta)\Lambda(\eta^{-1},s).
```

For $`M=1`$, the sole character is its own inverse, $`G(\eta)=1`$, and the common completion on $`D`$ is $`\widehat\zeta`$. Since $`a_\eta=0`$, we have $`\epsilon_{\mathrm{root}}(\eta)=1`$ and $`M^{s-1/2}=1`$. The equation is then the completed-zeta reflection $`\widehat\zeta(1-s)=\widehat\zeta(s)`$ of Lemma 1.20 of the paper, item 2. For every $`M>0`$, the pinned theorem `DirichletCharacter.IsPrimitive.completedLFunction_one_sub` gives the same equation upon substituting the identification on $`D`$. Positivity gives a nonzero modulus, and the conductor condition gives the required primitivity.

Both occurrences of $`\Lambda`$ in the reflected equation denote $`F_\rho`$ at the corresponding character, by the translation convention and the linked proof. The pinned theorem gives reflection for $`F_\rho`$ at every $`s`$. The identity theorem also identifies $`F_\rho`$ with the holomorphic continuation of $`\gamma_\rho L(\rho,\cdot)`$ from $`H`$ to $`D`$, so at gamma poles in $`D`$ the completion takes its continuation values.

Applying the primitive completed functional equation to $`\eta=\psi^{-1}`$ at $`s`$, and using $`(\psi^{-1})^{-1}=\psi`$ and $`\Lambda(\psi,s)=0`$, gives

```math
\Lambda(\psi^{-1},1-s)
=M^{s-1/2}\epsilon_{\mathrm{root}}(\psi^{-1})\Lambda(\psi,s)=0.
```

Since $`1-s\notin\{0,1\}`$, the completed-function quotient identity also gives

```math
L(\psi^{-1},1-s)=\frac{\Lambda(\psi^{-1},1-s)}{\gamma_{\psi^{-1}}(1-s)}=0.
```

The zero numerator gives zero by ordinary division when the denominator is nonzero and by totalized division when the denominator is zero.

Applying the identity for inverses and change of level to $`\psi`$ and $`f:M\mid N`$ gives $`\chi^{-1}={\mathrm{infl}^{\mathrm{Dir}}}_{f}(\psi^{-1})`$. Since $`1-s\ne1`$, the Euler-factor identity for change of level gives

```math
L(\chi^{-1},1-s)=L(\psi^{-1},1-s)E_N(\psi^{-1},1-s)=0.
```

This proves the second alternative whenever the first fails, and establishes the disjunction.

The proof in the formalization also uses the following result.

- [Nonvanishing of a finite product of Dirichlet Euler factors](grh_prod_euler_factor_ne_zero.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/ZeroSymmetry.lean#L27-L33)

```lean
lemma LFunction_one_sub_eq_zero s (h0 : s.re ≠ 0) (h1 : s ≠ 1)
    (hs : LFunction χ s = 0) : χ.gammaFactor s = 0 ∨ LFunction χ⁻¹ (1 - s) = 0 := by
  obtain ⟨M, f, ψ, _, h, rfl⟩ := exists_isPrimitive_changeLevel_eq χ
  have := ψ.changeLevel_eq_cast_of_dvd f (-1)
  simp_all [LFunction_changeLevel, ← map_inv, gammaFactor, prod_euler_factor_ne_zero, s.ext_iff,
    @LFunction_eq_completed_div_gammaFactor M, @eq_comm ℂ 1, DirichletCharacter.Even,
    IsPrimitive.completedLFunction_one_sub (ψ.conductor_inv.trans h)]; lia
```
