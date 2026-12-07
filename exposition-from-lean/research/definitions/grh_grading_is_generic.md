---
type: definition
title: "Genericity for a graded adelic unitary group"
status: draft
depends_on: [grh_weil_data, grh_rat_bessel, grh_unipotent, grh_grade_of, grh_rat_coord_matrix, grh_std_add_char, grh_grading_shift, grh_space_2, grh_std_form_2, grh_grading_2, grh_bessel_group, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.IsGeneric"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "48-52"
  statement_hash: "5730d40c61b0"
  proof_hash: "421cf7ee6030"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a sign vector, and write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for the adeles and finite adeles of $`E`$. Write $`G=G(E,\varepsilon)`$ for the product of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the unitary group of the identity matrix over $`\mathbb A_{E,f}`$. Fix a [space](grh_space_2.md) $`V=(J,x)`$, where $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_{n}(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A_E}x=J_{\varepsilon,\mathbb A}`$. Here $`J_{\mathbb A_E}`$ is the entrywise diagonal image of $`J`$, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the identity at the finite places. Write $`M_V(g)=xgx^{-1}`$ for the [matrix](grh_rat_coord_matrix.md) of $`g\in G`$ in rational coordinates.

For a set $`X`$, a natural number $`s`$, and $`N\in E`$, fix a [grading](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$. Its indexing bijection is $`X\sqcup\{0,\ldots,s-1\}\simeq n`$. In this indexing, $`J`$ has the identity block on $`X`$, zero mixed blocks, and a string block with entry zero unless $`a+b=s-1`$. On that antidiagonal the entry is $`1`$ if $`a\ne b`$ and $`-N`$ if $`a=b`$. The grading requires $`N\ne0`$ and $`\overline N=N`$ and supplies a scalar $`c\in E`$ with $`c\ne0`$ and $`\overline c=c`$. Let $`\mathrm{gr}_Y`$ be the [grade function](grh_grade_of.md), equal to $`0`$ on $`X`$ and to the integer $`s-1-2b`$ at string index $`b`$.

Let $`B_Y`$ be the [Bessel subgroup](grh_bessel_group.md). Its defining condition on $`h\in G`$ is $`(M_V(h)-I)_{ik}=0`$ whenever $`\mathrm{gr}_Y(i)\le \mathrm{gr}_Y(k)`$ and either $`k`$ is a string index with $`\mathrm{gr}_Y(k)\ge0`$ or $`k`$ is an $`X`$ index with $`\mathrm{gr}_Y(k)\ge1`$. Let $`B_Y(E)=\Gamma_V\cap B_Y`$ be the [rational Bessel subgroup](grh_rat_bessel.md), where $`\Gamma_V=x^{-1}U(J)(E)x`$ in adelic coordinates. Let $`N_Y`$ be the [unipotent subgroup](grh_unipotent.md), the subgroup of $`u\in G`$ for which $`(M_V(u)-I)_{ab}=0`$ whenever $`\mathrm{gr}_Y(a)\le \mathrm{gr}_Y(b)`$.

The [shift matrix](grh_grading_shift.md) $`\mathsf L_Y`$ is obtained by embedding an $`E`$-valued matrix entrywise into $`\mathbb A_E`$. Its $`X`$ block and mixed blocks are zero. In the string block, the entry in row $`a`$ and column $`b`$ is

```math
\begin{cases}
-Nc & a=b+1\text{ and }2b+1=s,\\
-Nc^2 & a=b+1,\ 2b+1\ne s,\text{ and }2a=s,\\
c & a=b+1,\ 2b+1\ne s,\text{ and }2a\ne s,\\
0 & a\ne b+1.
\end{cases}
```

Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, with distinguished element $`j\in E`$. For $`z=((z_v)_{v\mid\infty},z_f)\in\mathbb A_E`$, the [standard additive character](grh_std_add_char.md), viewed in $`\mathbb C`$, is

```math
\psi_E(z)=\exp\!\left(-2\pi i\sum_{v\mid\infty}2\mathrm{Re}z_v\right)\psi_f(z_f),
```

where $`\psi_f(z_f)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ whose diagonal finite adelic image differs from $`z_f`$ by an integral finite adele.

For a function $`P\colon G\to\mathbb C`$, we say that $`P`$ is generic for $`Y`$ if the following three conditions hold.

1. $`P`$ is continuous.
2. For every $`\gamma\in B_Y(E)`$ and every $`g\in G`$, one has $`P(\gamma g)=P(g)`$.
3. For every $`g\in G`$ and every $`u\in N_Y`$, if $`(M_V(u)-I)_{ab}=0`$ for all $`a,b\in n`$ with $`\mathrm{gr}_Y(a)<\mathrm{gr}_Y(b)+2`$ (that is, $`M_V(u)-I`$ has degree at least $`2`$ for the weights $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$), then

   $`\displaystyle P(ug)=\psi_E\!\left(\iota(j/2)\,\mathrm{tr}\bigl(\mathsf L_Y M_V(u)\bigr)\right)P(g).`$

Here $`j/2`$ is formed in $`E`$ before applying the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$, and the trace is the matrix trace over $`\mathbb A_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L48-L52)

```lean
/-- The conditions on P : G → ℂ: continuous, left invariant under rational points of
`Grading.besselGroup`, and P(ng) = χ(n)P(g) for unipotent n with n − 1 raising grades by at least
2. -/
structure Grading.IsGeneric [WeilData E] (P : G E ε → ℂ) where
  continuous : Continuous P
  rat_mul : Y.ratBessel.FixesLeft P
  unipotent_mul g : ∀ n ∈ Y.unipotent, HasDegreeGe Y.gradeOf Y.gradeOf 2 (V.ratCoordMatrix n - 1) →
    P (n * g) = stdAddChar E ((WeilData.j / 2 : E) * (Y.shift * V.ratCoordMatrix n).trace) * P g
```
