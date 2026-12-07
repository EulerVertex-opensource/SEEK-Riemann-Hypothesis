---
type: lemma
title: "Integrated hermitian Gauss sums are bounded by an ideal zeta value"
status: draft
source:
  kind: note
depends_on: [lib_integral_finite_adeles_compact_open, lib_fubini_tonelli]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_std_lattice_2, grh_ideal_zeta, grh_volud4, lib_standard_additive_character_adeles]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "lintegral_gauss_sum_le_idealZeta"
  module: "Lib.SiegelWeil.Mass.TorusMajorant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Mass/TorusMajorant.lean"
  lines: "73-107"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Write $`\mathbb A_{E,f}`$ for its ring of finite adeles, $`x\mapsto\bar x`$ for the involution of $`\mathbb A_{E,f}`$ induced by complex conjugation, $`\widehat{\mathcal O}_E`$ for the subring of everywhere integral finite adeles, and $`\psi_f`$ for the finite part of the [standard additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md). Give $`\mathbb A_{E,f}`$ the Haar measure with $`\mathrm{vol}(\widehat{\mathcal O}_E)=\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2}/\sqrt{|D_E|}`$ ([this constant](../definitions/grh_volud4.md), where $`D_E`$ is the discriminant of $`E`$), and $`\mathbb A_{E,f}^n`$ the product measure. Let $`\mathbb A^+=\{z\in\mathbb A_{E,f}:\bar z=z\}`$ carry the Haar measure for which $`\{z\in\mathbb A^+:\psi_f(zx)=1\text{ for all }x\in\widehat{\mathcal O}_E\}`$ has measure $`1`$.

Let $`\mu\in\mathbb N`$ with $`\zeta_{\widehat{\mathcal O}_E}(\mu)\le2`$ (the [ideal zeta sum](../definitions/grh_ideal_zeta.md) of the subring $`\widehat{\mathcal O}_E`$ of $`\mathbb A_{E,f}`$), let $`n`$ be a finite index set with $`2(\mu+1)\le|n|`$, and let $`\Gamma\in\mathbb A_{E,f}`$. Then, in $`[0,\infty]`$,

```math
\int_{\mathbb A^+}\Bigl|\int_{\widehat{\mathcal O}_E^{\,n}}\psi_f\bigl(\tfrac12\,b\,(w^{\mathrm H}w-\Gamma)\bigr)\,dw\Bigr|\,db\;\le\;\zeta_{\widehat{\mathcal O}_E}(\mu)\,\mathrm{vol}_{\widehat{\mathcal O}}(E)^{|n|},
```

where $`\widehat{\mathcal O}_E^{\,n}`$ is the [standard lattice](../definitions/grh_std_lattice_2.md), $`w^{\mathrm H}w=\sum_{i\in n}\bar w_iw_i`$, $`\tfrac12`$ is the image of $`2^{-1}\in E`$, the inner integral is the (complex Bochner) integral over $`\widehat{\mathcal O}_E^{\,n}`$ against the product measure, and the outer integral is the integral of a $`[0,\infty]`$-valued function.

## Proof

Put $`R=\widehat{\mathcal O}_E`$, $`V=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ and $`d=|n|`$. Thus $`0< V<\infty`$ and the measure of $`R^n`$ is $`V^d`$. By the [compact-open description of the integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), $`R`$ is a compact open subring, preserved by conjugation. The [standard finite character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ is continuous, has modulus one, and is trivial on $`R`$.

Write

```math
C=\{b\in\mathbb A^+:\psi_f(bx)=1\text{ for every }x\in R\}.
```

This is an additive subgroup containing $`R\cap\mathbb A^+`$, hence is open in $`\mathbb A^+`$. Its translates are measurable and have measure $`1`$ by the normalization in the statement.

For $`b\in\mathbb A^+`$ define an ideal of $`R`$ by

```math
I_b=\{u\in R:\psi_f(bux)=1\text{ for every }x\in R\},
\qquad q_b=|R/I_b|.
```

Closure under addition and negatives follows from the character law; if $`u\in I_b`$ and $`r\in R`$, then $`\psi_f(b(ru)x)=\psi_f(bu(rx))=1`$ for every $`x\in R`$, proving the ideal property. Clear the finitely many nonintegral local components of $`b`$ to choose a nonzero integer $`N`$ with $`Nb\in R`$. Then $`NR\subseteq I_b`$. Multiplication by $`N`$ is an automorphism of the finite adele ring, so $`NR`$ is open; the compact group $`R`$ has only finitely many cosets modulo $`NR`$. Consequently $`I_b`$ is open of finite index, $`q_b\ge1`$, and translation invariance gives

```math
\mathrm{vol}(I_b)=V/q_b.
\qquad\text{(1)}
```

We first bound the Gauss integral for a fixed $`b`$. Set $`q(w)=\sum_{i\in n}\bar w_iw_i`$ and

```math
H(b)=\int_{R^n}\psi_f\bigl(\tfrac12 bq(w)\bigr)\,dw.
```

The shift $`\Gamma`$ only multiplies this integral by $`\psi_f(-b\Gamma/2)`$, of modulus one. By the local trace formula defining $`\psi_f`$, the finite adelic trace is unchanged by CM conjugation and therefore

```math
\psi_f\bigl((z+\bar z)/2\bigr)=\psi_f(z)
\qquad(z\in\mathbb A_{E,f}).
\qquad\text{(2)}
```

This identity uses equality of the traces before applying the character and is valid also at places above $`2`$.

All functions on the compact integration domains below are continuous and bounded. We may use [Fubini's theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) and the translation $`w=v+u`$ in the compact group $`R^n`$. Since $`b=\bar b`$, (2) transforms the cross term in $`q(v+u)-q(v)`$ and gives

```math
\begin{aligned}
|H(b)|^2
&=\int_{R^n}\int_{R^n}
\psi_f\bigl(\tfrac12 bq(u)\bigr)
\psi_f\bigl(b\textstyle\sum_i\bar v_i u_i\bigr)\,dv\,du\\
&=V^d\int_{I_b^n}\psi_f\bigl(\tfrac12 bq(u)\bigr)\,du.
\end{aligned}
\qquad\text{(3)}
```

For the last equality, the inner function of $`v`$ is an additive character of $`R^n`$. Its integral is $`V^d`$ if it is trivial, and zero otherwise: translating by a point where a nontrivial character has value different from $`1`$ proves the zero assertion. As conjugation maps $`R`$ onto itself, triviality is exactly $`u_i\in I_b`$ for every $`i`$. Taking absolute values in (3) and using (1) yields

```math
|H(b)|^2\le V^d\mathrm{vol}(I_b)^d
=V^{2d}q_b^{-d},
\qquad |H(b)|\le V^d q_b^{-d/2}.
\qquad\text{(4)}
```

We next estimate the measure of each ideal stratum. For a finite-index ideal $`I\subseteq R`$, put $`q_I=|R/I|`$ and

```math
B_I=\{b\in\mathbb A^+:I_b=I\},\qquad
S_I=\{b\in\mathbb A^+:\psi_f(bu)=1\text{ for every }u\in I\}.
```

We have $`B_I\subseteq S_I`$, by taking $`x=1`$ in the definition of $`I_b`$. The character $`\chi_b:R\to\mathbb C^\times`$, $`\chi_b(x)=\psi_f(bx)`$, descends to $`R/I`$ for $`b\in S_I`$. Two such characters are equal exactly when their parameters differ by an element of $`C`$. A finite abelian group of order $`q_I`$ has at most $`q_I`$ complex circle-valued characters: their value vectors are nonzero, pairwise orthogonal vectors in the $`q_I`$-dimensional space of complex-valued functions on the group. Orthogonality follows by translating the sum of any nontrivial character, exactly as for the compact integral above. Thus $`S_I`$ is a union of at most $`q_I`$ cosets of $`C`$.

Furthermore $`I_{b+c}=I_b`$ whenever $`c\in C`$, because $`ux\in R`$ for $`u,x\in R`$. Therefore $`B_I`$ is also a union of some of these finitely many cosets. In particular it is measurable, and

```math
\mathrm{vol}(B_I)\le q_I.
\qquad\text{(5)}
```

Every parameter belongs to exactly one $`B_I`$, since $`I_b`$ has finite index. There are only countably many finite-index ideals to consider: every summand $`q_I^{-\mu}`$ in the [ideal zeta sum](../definitions/grh_ideal_zeta.md) is strictly positive, and that sum is at most $`2`$. A family of nonnegative terms with finite total sum has countable support, as follows by taking the union over positive integers $`k`$ of the finite sets of summands at least $`1/k`$.

The function $`H`$ is measurable; indeed continuity under the compact integral follows by dominated convergence, using the constant integrable bound $`1`$ on $`R^n`$. We may consequently integrate over the countable measurable partition $`(B_I)_I`$. Equations (4)–(5) give, with all sums and the outer integral in $`[0,\infty]`$,

```math
\begin{aligned}
\int_{\mathbb A^+}|H(b)|\,db
&=\sum_I\int_{B_I}|H(b)|\,db\\
&\le V^d\sum_I q_I^{1-d/2}
\le V^d\sum_I q_I^{-\mu}
=V^d\zeta_R(\mu).
\end{aligned}
```

The second inequality uses $`d\ge2(\mu+1)`$ and $`q_I\ge1`$. Restoring the unit-modulus shift factor gives exactly the stated bound for every $`\Gamma`$.

## Formalization

```lean
lemma lintegral_gauss_sum_le_idealZeta {E : _} [Field E] [CMType E]
    [WeilData E] (hμ : idealZeta (Ô E) μ ≤ 2) [Fintype
  n] (hd : 2 * (μ + 1) ≤ card n) Γ : ∫⁻ b : selfAdjoint _, ‖∫ w in SetLike.coe (stdLattice E n), (ψf
  E ((2⁻¹ : E) * (b.1 * (star w ⬝ᵥ w - Γ))) : ℂ)‖ₑ ≤ idealZeta (Ô E) μ * volÔ E ^ card n
```
