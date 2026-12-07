---
type: lemma
title: "Complex multiplication for translated CM theta functions"
status: draft
source:
  kind: note
depends_on: [grh_gal_conjugate, grh_cm_lattice_exists_lattice_module_eq_scaled_ideal, grh_class_group_sq_bijective, lib_quadratic_field_integers_and_different, grh_exists_taylor_via_twisted_translate_theta]
uses_definitions: [grh_cm_lattice, grh_twisted_translate, grh_cm_lattice_theta, grh_scaled_ideal, grh_af, grh_prime_seven_mod_eight, grh_quad_field_2]
tags: [lean, filled-from-lean, cm-theta]
formal:
  system: lean4
  decl: "CMLattice.complex_multiplication_theta"
  module: "Lib.CM.FormalGroup.FormalHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/FormalGroup/FormalHeight.lean"
  lines: "38-43"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ with ring of integers $`\mathcal O_K`$, and let $`\mathbb A_{K,f}`$ be the ring of finite adeles of $`K`$, with diagonal embedding $`\iota_f\colon K\to\mathbb A_{K,f}`$. Let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, let $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ be a field automorphism of $`\mathbb C`$ fixing $`K`$ pointwise, and let $`\Omega_0\in\mathbb C`$ be such that the period lattice of $`C`$, as an $`\mathcal O_K`$-submodule of $`\mathbb C`$, is $`\Lambda_C=\Omega_0\mathcal O_K`$. Put $`D=C^\sigma`$, the [chosen Galois conjugate](grh_gal_conjugate.md) of $`C`$.

Then there are $`\Omega\in\mathbb C^\times`$, a positive integer $`e`$, an element $`\beta\in\mathbb A_{K,f}`$ and a map $`a`$ from the finite subsets of $`K`$ to $`K`$ such that:

1. $`\mathrm{area}(D)=|\Omega|^2\sqrt d/2`$, where the area is that of a fundamental parallelogram of $`\Lambda_D`$;
2. $`\Omega e\in\Lambda_D`$;
3. $`\beta`$ is a cluster point of $`S\mapsto\iota_f(a(S))`$ along the finite subsets of $`K`$ directed by inclusion: for every neighbourhood $`U`$ of $`\beta`$ in $`\mathbb A_{K,f}`$ and every finite $`S_0\subseteq K`$ there is a finite $`S\supseteq S_0`$ with $`\iota_f(a(S))\in U`$;
4. for every finite $`S\subseteq K`$ and every $`x\in S`$,

   $`\displaystyle \sigma_*\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{x\Omega_0}\theta_C\bigr)=\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{x\Omega a(S)}\theta_D\bigr).`$

Here $`\mathrm{sh}^{(1)}`$ is the [twisted translate](../definitions/grh_twisted_translate.md) of degree $`1`$ formed with the lattice of $`C`$ on the left and of $`D`$ on the right, $`\theta_C,\theta_D`$ are the [normalized CM theta functions](../definitions/grh_cm_lattice_theta.md), $`\mathrm{Tay}_0f=\sum_{m\ge0}\frac{f^{(m)}(0)}{m!}X^m\in\mathbb C[[X]]`$ is the Taylor series at $`0`$, and $`\sigma_*`$ applies $`\sigma`$ to every coefficient.

## Proof

Throughout, $`K\subseteq\mathbb C`$, so elements of $`K`$ and of $`\mathcal O_K`$ are also complex numbers. Fractional ideals are fractional ideals of $`\mathcal O_K`$ in $`K`$. For $`u\in\mathbb C^\times`$ and an invertible fractional ideal $`\mathfrak b`$, $`u\,\mathfrak b=\{ub:b\in\mathfrak b\}`$ is the [scaled ideal](../definitions/grh_scaled_ideal.md). For a nonzero integral ideal $`I\subseteq\mathcal O_K`$, $`\mathrm N(I)=|\mathcal O_K/I|`$ is its absolute norm, a positive integer. The absolute norm of fractional ideals is multiplicative and agrees with $`|\mathcal O_K/I|`$ on nonzero integral ideals.

**Step 1: normal form of $`\Lambda_D`$.** By [a CM lattice as a scaled fractional ideal](grh_cm_lattice_exists_lattice_module_eq_scaled_ideal.md) applied to $`D`$, there are $`v\in\mathbb C^\times`$ and an invertible fractional ideal $`\mathfrak a`$ with $`\Lambda_D=v\,\mathfrak a`$. By [squaring is a bijection of the class group](grh_class_group_sq_bijective.md), squaring is surjective, so there is a class $`c\in\mathrm{Cl}(\mathcal O_K)`$ with $`c^2=[\mathfrak a]`$. Write $`c=[\mathfrak b]`$ with $`\mathfrak b`$ an invertible fractional ideal. By the definition of a fractional ideal there is $`0\ne m\in\mathcal O_K`$ with $`m\mathfrak b\subseteq\mathcal O_K`$. Then $`\mathfrak c:=m\mathfrak b`$ is a nonzero integral ideal with $`[\mathfrak c]=[\mathfrak b]`$, hence $`[\mathfrak c]^2=[\mathfrak a]`$. So the invertible fractional ideal $`\mathfrak c^2\mathfrak a^{-1}`$ lies in the trivial class. The class group is the group of invertible fractional ideals modulo principal ones, so $`\mathfrak c^2\mathfrak a^{-1}=\gamma\mathcal O_K`$ for some $`\gamma\in K^\times`$, that is, $`\mathfrak a=\gamma^{-1}\mathfrak c^2`$. Put $`w=v\gamma^{-1}\in\mathbb C^\times`$. Then

```math
\Lambda_D=v\,\mathfrak a=\{v\gamma^{-1}y:y\in\mathfrak c^2\}=w\,\mathfrak c^2 .
```

Here $`\mathfrak c^2`$ is the square of the integral ideal $`\mathfrak c`$, which coincides with its square as a fractional ideal, and $`\mathfrak c^2\subseteq\mathcal O_K`$.

**Claim A (area of $`D`$).** Let $`(\omega_1,\omega_2)`$ be the period pair of $`D`$, so $`\mathrm{area}(D)=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$ and $`\Lambda_D=\mathbb Z\omega_1\oplus\mathbb Z\omega_2`$. Then

```math
\mathrm{area}(D)=|w|^2\,\bigl|\mathcal O_K/\mathfrak c^2\bigr|\,\frac{\sqrt d}{2}.
```

*Proof of Claim A.* Since $`w\ne0`$, the map $`y\mapsto wy`$ is an injective additive map $`\mathfrak c^2\to\mathbb C`$, and by Step 1 its image is $`\Lambda_D`$. So it is an additive isomorphism $`\mathfrak c^2\cong\Lambda_D`$, and $`\alpha_j:=\omega_j/w`$ ($`j=1,2`$) lie in $`\mathfrak c^2`$ and form a $`\mathbb Z`$-basis of $`\mathfrak c^2`$. Put $`\omega=(1+i\sqrt d)/2`$. Since $`d`$ is a prime with $`d\equiv7\pmod 8`$, the integer $`-d`$ is squarefree and $`-d\equiv1\pmod 4`$, so by [the ring of integers of a quadratic field](../library/neukirch_algebraic_number_theory/assets/lib_quadratic_field_integers_and_different.md) with $`D_0=-d`$ and $`\sqrt{D_0}=i\sqrt d`$, $`\mathcal O_K=\mathbb Z[\omega]`$. As $`\omega^2=\omega-(1+d)/4`$ with $`(1+d)/4\in\mathbb Z`$, the pair $`(1,\omega)`$ is a $`\mathbb Z`$-basis of $`\mathcal O_K`$ (it is $`\mathbb Q`$-linearly independent since $`\omega\notin\mathbb Q`$). Since $`\mathfrak c^2\subseteq\mathcal O_K`$, write $`\alpha_j=p_j+q_j\omega`$ with $`p_j,q_j\in\mathbb Z`$, and let $`\delta=p_1q_2-p_2q_1`$. By the elementary divisor theorem over $`\mathbb Z`$ (stacked bases; Lang, *Algebra*, Ch. III, Theorem 7.8), the subgroup $`\mathfrak c^2=\mathbb Z\alpha_1\oplus\mathbb Z\alpha_2`$ of $`\mathcal O_K=\mathbb Z\oplus\mathbb Z\omega`$ has index $`|\mathcal O_K/\mathfrak c^2|=|\delta|`$; indeed, in stacked bases the transition matrix becomes $`\mathrm{diag}(a_1,a_2)`$ after multiplication by unimodular matrices on both sides, which changes the determinant only by a sign, and the index is then $`|a_1a_2|`$. On the other hand, $`\mathrm{Im}(p_1p_2)=0`$, $`\mathrm{Im}(q_1q_2\overline\omega\omega)=0`$, $`\mathrm{Im}\omega=\sqrt d/2`$ and $`\mathrm{Im}\overline\omega=-\sqrt d/2`$, so

```math
\mathrm{Im}(\overline{\alpha_1}\alpha_2)=\mathrm{Im}\bigl((p_1+q_1\overline\omega)(p_2+q_2\omega)\bigr)=(p_1q_2-q_1p_2)\frac{\sqrt d}{2}=\delta\,\frac{\sqrt d}{2}.
```

Since $`\overline{\omega_1}\omega_2=|w|^2\,\overline{\alpha_1}\alpha_2`$, we get $`\mathrm{area}(D)=|w|^2|\delta|\sqrt d/2=|w|^2|\mathcal O_K/\mathfrak c^2|\sqrt d/2`$. This proves Claim A.

**Step 2: items 1 and 2.** Let $`n=\mathrm N(\mathfrak c)`$, a positive integer since $`\mathfrak c\ne0`$. Put $`\Omega=wn\in\mathbb C^\times`$ and $`e=n`$. The ideal $`\mathfrak c^2`$ is a nonzero integral ideal, as $`\mathcal O_K`$ is a domain, so $`|\mathcal O_K/\mathfrak c^2|=\mathrm N(\mathfrak c^2)=\mathrm N(\mathfrak c)^2=n^2`$ by multiplicativity of the norm. By Claim A,

```math
\mathrm{area}(D)=|w|^2\,\mathrm N(\mathfrak c^2)\,\frac{\sqrt d}{2}=|w|^2n^2\,\frac{\sqrt d}{2}=|\Omega|^2\,\frac{\sqrt d}{2}.
```

This is item 1. The additive group $`\mathcal O_K/\mathfrak c`$ has order $`n`$, so by Lagrange's theorem $`n\cdot(1+\mathfrak c)=0`$, that is, $`n\in\mathfrak c`$. Hence $`n^2=n\cdot n\in\mathfrak c\cdot\mathfrak c=\mathfrak c^2`$, and

```math
\Omega e=wn^2\in w\,\mathfrak c^2=\Lambda_D ,
```

which is item 2.

**Step 3: item 4.** By the definition of the [chosen Galois conjugate](grh_gal_conjugate.md), $`D=C^\sigma`$ is a CM lattice for $`d`$ with $`a_1(D)=\sigma(a_1(C))`$. The hypothesis $`\Lambda_C=\Omega_0\mathcal O_K`$ is the scaled ideal of $`\Omega_0`$ and the unit fractional ideal $`\mathcal O_K`$. So for every $`z\in\mathbb C`$, $`z\in\Lambda_C`$ if and only if $`z=\Omega_0a`$ for some $`a\in\mathcal O_K`$. Hence [Galois conjugation of torsion translates of CM theta functions](grh_exists_taylor_via_twisted_translate_theta.md) applies to $`C`$, $`D`$ and $`\sigma`$, with $`\Omega_0`$ as the generator of $`\Lambda_C`$ over $`\mathcal O_K`$. For every finite $`S\subseteq K`$ it gives $`v_S\in\Lambda_D`$ with

```math
\sigma_*\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{x\Omega_0}\theta_C\bigr)=\mathrm{Tay}_0\bigl(\mathrm{sh}^{(1)}_{xv_S}\theta_D\bigr)\qquad(x\in S).
```

By Step 1, for each finite $`S`$ we may choose $`y_S\in\mathfrak c^2`$ with $`v_S=wy_S`$. Define $`a(S)=y_S/n\in K`$. For $`x\in S`$ we have $`x\,\Omega\,a(S)=x\,wn\,y_S/n=x\,wy_S=x\,v_S`$, so the displayed identity is exactly item 4.

**Step 4: item 3.** For each finite place $`\mathfrak p`$ of $`K`$ let $`K_{\mathfrak p}`$ be the completion and $`\mathcal O_{\mathfrak p}`$ its valuation ring, and let $`\widehat{\mathcal O}_K=\prod_{\mathfrak p}\mathcal O_{\mathfrak p}\subseteq\mathbb A_{K,f}`$. Each $`\mathcal O_{\mathfrak p}`$ is compact. By the definition of the restricted product topology on $`\mathbb A_{K,f}`$, the subspace topology on $`\widehat{\mathcal O}_K`$ is the product topology. By Tychonoff's theorem, $`\widehat{\mathcal O}_K`$ is compact. Every $`y\in\mathcal O_K`$ is integral at every finite place, so $`\iota_f(y)\in\widehat{\mathcal O}_K`$. Since $`\iota_f`$ is a ring homomorphism and $`y_S\in\mathfrak c^2\subseteq\mathcal O_K`$,

```math
\iota_f(a(S))=\iota_f(n^{-1})\,\iota_f(y_S)\in M:=\iota_f(n^{-1})\,\widehat{\mathcal O}_K\qquad\text{for every finite }S\subseteq K .
```

Multiplication by the fixed element $`\iota_f(n^{-1})`$ is continuous on the topological ring $`\mathbb A_{K,f}`$, so $`M`$ is compact.

We claim that some $`\beta\in M`$ satisfies item 3. Suppose not. Then every $`m\in M`$ has an open neighbourhood $`U_m`$ in $`\mathbb A_{K,f}`$ and a finite $`S_m\subseteq K`$ such that $`\iota_f(a(S))\notin U_m`$ for every finite $`S\supseteq S_m`$. By compactness, $`M\subseteq U_{m_1}\cup\dots\cup U_{m_k}`$ for finitely many $`m_1,\dots,m_k\in M`$. Here $`k\ge1`$, since $`M\ni\iota_f(a(\varnothing))`$ is nonempty. Put $`S=S_{m_1}\cup\dots\cup S_{m_k}`$, a finite subset of $`K`$. Then $`\iota_f(a(S))\in M`$ lies in some $`U_{m_j}`$, although $`S\supseteq S_{m_j}`$, a contradiction. Hence such a $`\beta`$ exists. Any neighbourhood of $`\beta`$ contains an open one, so the property holds for all neighbourhoods. This is item 3.

Steps 2 to 4 give $`\Omega\in\mathbb C^\times`$, the positive integer $`e=n`$, $`\beta\in\mathbb A_{K,f}`$ and the map $`a`$ with items 1 to 4. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/FormalGroup/FormalHeight.lean#L38-L43)

```lean
lemma CMLattice.complex_multiplication_theta {d} [PrimeSevenModEight d] (C :
  CMLattice d) σ {Ω₀} (h₀ : C.latticeModule = scaledIdeal d (Ω₀, 1)) : let D := C.galConjugate σ
  ∃ Ω : ℂˣ, D.area = ‖Ω.1‖ ^ 2 * √d / 2 ∧ ∃ e : ℕ+, Ω.1 * e ∈ D.latticeModule ∧ ∃ β a,
    MapClusterPt β .atTop (algebraMap (QuadField d) (𝔸f (QuadField d)) ∘ a) ∧ ∀ S :
    Finset (QuadField d), ∀ x ∈ S, taylorVia σ (C.twistedTranslate 1 (x * Ω₀) C.θ) =
    taylorAtZero (D.twistedTranslate 1 (x * Ω * a S) D.θ) := by
```
