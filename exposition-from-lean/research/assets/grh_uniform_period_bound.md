---
type: lemma
title: "A uniform denominator for integral crystalline periods over A_max"
status: draft
source:
  kind: note
depends_on: [grh_exists_kummer_chart, grh_gap_exists_is_period_matrix, grh_gap_exists_frame, grh_gap_radius_lemma, grh_is_unit_smul_of_dvd_mu, lib_amax_bmax_inclusions]
uses_definitions: [grh_the_prime, grh_over_gp, lib_amax_bmax, grh_fixed_periods, grh_is_crystalline, grh_jump, grh_kummer_chart, grh_is_chart_of, grh_lift_chart, grh_fixes_theta_z, grh_fixes_lambda, grh_bicommutant, grh_chart_e, grh_chart_z, lib_ainf_cyclotomic_elements, grh_frob_gal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.uniform_period_bound"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "168-198"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and let $`h\in\mathbb N`$. Let $`A=A_{\max}`$ and $`B=B_{\max}`$ be [Colmez's period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) (the ring $`B`$ is the period ring of the definition of [crystalline](../definitions/grh_is_crystalline.md)), with their actions of $`G_p`$, and write $`a\mapsto\bar a`$ for the natural map $`A\to B`$.

There exists $`a\in A`$ such that $`\bar a`$ is a unit of $`B`$ and the following holds. Let $`T`$ be a $`\mathbb Z_p`$-module with a basis $`e=(e_i)_{i\in I}`$ indexed by a finite set $`I`$, and let $`\rho`$ be a $`\mathbb Z_p`$-linear representation of $`\Gamma`$ on $`T`$. Assume that $`\rho`$ is crystalline and that, for the (unique) $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon\mathbb Z_p\to\mathbb C_p`$ and every $`k\in\mathbb Z`$, the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\rho,\gamma,k)`$ is nonzero only if $`0\le k\le h`$. Let $`(A\otimes_{\mathbb Z_p}T)^\Gamma`$ be the set of [periods fixed](../definitions/grh_fixed_periods.md) by every $`g\in\Gamma`$ under the action $`x\otimes t\mapsto j(g)(x)\otimes\rho(g)t`$. Then:

1. for every $`t\in T`$,

   $`\displaystyle a\otimes t\in\mathrm{span}_A\bigl((A\otimes_{\mathbb Z_p}T)^\Gamma\bigr);`$

2. there are $`I\times I`$ matrices $`U,U'`$ with entries in $`A`$ such that $`UU'=a\cdot 1_I`$ and, for every $`g\in\Gamma`$,

```math
M_g\,j(g)(U)=U,
```

where $`M_g`$ is the matrix of $`\rho(g)`$ in the basis $`e`$, with entries mapped from $`\mathbb Z_p`$ to $`A`$, and $`j(g)(U)`$ is obtained by applying $`j(g)`$ to each entry of $`U`$.

## Proof

We use [existence of a Kummer chart](grh_exists_kummer_chart.md), [existence of period matrices](grh_gap_exists_is_period_matrix.md), [existence of a frame](grh_gap_exists_frame.md), [the radius lemma](grh_gap_radius_lemma.md), and [the unit criterion for translates of divisors](grh_is_unit_smul_of_dvd_mu.md) of $`\mu`$, together with [the period-ring inclusions and actions](../library/colmez_theorie_iwasawa_representations/assets/lib_amax_bmax_inclusions.md).

Write $`B^+=A[1/p]`$. Throughout the proof, structure maps are understood when elements or matrices over $`A_{\inf}`$ or $`A`$ occur in $`B^+`$ or $`B`$. All matrix actions are entrywise. Frobenius $`\varphi`$ and the Galois actions preserve $`A`$, extend to $`B^+`$ and $`B`$, commute with one another, and fix $`\mathbb Z_p`$; these are the properties in the cited period-ring inclusion theorem. The inclusions $`A\hookrightarrow B^+\hookrightarrow B`$ are injective. Set

```math
\tau=[\varepsilon^{1/p}]-1,\qquad
\mu=[\varepsilon]-1,\qquad
\xi=\sum_{r=0}^{p-1}[\varepsilon^{1/p}]^r.
```

The [cyclotomic-element identity](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) is $`\xi\tau=\mu`$.

First fix the multiplier, before choosing $`T`$, its basis or its representation. Apply [existence of a Kummer chart](grh_exists_kummer_chart.md) to $`(\Gamma,j)`$. Denote the resulting [Kummer chart](../definitions/grh_kummer_chart.md) by $`c`$, its coefficient ring by $`\Lambda=W(\mathbb F_{p^f})`$, its [coordinate](../definitions/grh_chart_z.md) by $`z`$, its [element associated](../definitions/grh_chart_e.md) to $`\xi`$ by $`E`$, and its exponent by $`e_c`$. Every $`j(g)`$, for $`g\in\Gamma`$, [fixes](../definitions/grh_fixes_theta_z.md) $`\Lambda`$ and $`\theta(z)`$. The Kummer-chart condition says that the fixer of these two objects is contained in the image of the designated subgroup of $`\Gamma`$, hence in $`j(\Gamma)`$. Thus $`c`$ is a [chart](../definitions/grh_is_chart_of.md) for $`j`$, as required by the period-matrix theorem. The Kummer-chart data also provide an element $`t_0\in G_p`$ fixing $`\Lambda`$ and $`\theta(z)`$ and satisfying $`t_0(z)=[\varepsilon]z`$: take the image of the designated subgroup element for exponent $`1`$.

Choose $`l\in\mathbb N`$ with $`3e_c\le p^l`$, which exists since $`p\ge2`$, and let $`\beta\colon A_{\inf}\to A`$ be the structure map. Define

```math
a=\beta\bigl(\varphi^l(E\tau)\bigr)^h\in A.
```

Indeed, by the [chart definition](../definitions/grh_lift_chart.md) there is a unit $`w\in A_{\inf}^\times`$ with $`Ew=\xi`$. Consequently $`(E\tau)w=\mu`$, so $`E\tau\mid\mu`$ in $`A_{\inf}`$. Apply [the unit criterion](grh_is_unit_smul_of_dvd_mu.md) with $`(n,g)=(l,1)`$ to conclude that $`\beta(\varphi^l(E\tau))`$ has unit image in $`B`$; its $`h`$-th power does too. The choices of $`c`$ and $`l`$, and therefore $`a`$, involve only $`(\Gamma,j)`$, the fixed prime and $`h`$.

Now let $`T`$, $`e=(e_i)_{i\in I}`$ and $`\rho`$ be arbitrary as in the statement, and write $`M_g`$ for the matrix of $`\rho(g)`$. Apply [the period-matrix theorem](grh_gap_exists_is_period_matrix.md) with its parameters $`a_0=0`$ and $`b_0=h`$. Its jump condition is exactly $`-a_0=0\le k\le h=b_0`$, with the same jump convention and canonical coefficient map as here. Since $`\rho`$ is crystalline, it yields a matrix $`N\in M_I(B^+)`$ that is a period matrix with exponent $`h`$ and unit $`1`$, and whose image in $`M_I(B)`$ equals the invariant period matrix furnished by that theorem. In particular, for every $`g\in\Gamma`$,

```math
M_g\,j(g)(N)=N\qquad\text{in }M_I(B^+).
```

To justify the ring in this equality, its image in $`M_I(B)`$ is the invariant-matrix identity in the period-matrix theorem, and $`B^+\to B`$ is injective entrywise. Taking the lower parameter equal to zero is what gives this invariance without an additional cyclotomic factor.

Apply [the frame theorem](grh_gap_exists_frame.md) to $`N`$. It gives matrices $`Q,L\in M_I(A_{\inf})`$ and $`Z,Z'\in M_I(B^+)`$ with

```math
QL=\tau^h1_I,\qquad
NZ=E^hQ,\qquad
Z'Z=E^h1_I.
```

Every entry of $`Z`$ belongs to the chart [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$. For each Galois element fixing $`\Lambda`$ and $`\theta(z)`$ there is a matrix $`G`$ over $`A_{\inf}`$ with $`g(Z)=ZG`$. In particular such a $`G`$ exists for $`t_0`$. These are precisely the matrix hypotheses of [the radius lemma](grh_gap_radius_lemma.md): the chart is $`c`$, its Galois element is $`t_0`$, its exponent is $`h`$, and $`3e_c\le p^l`$. Apply that lemma with its additional parameter $`b=0`$. We obtain

```math
V\in\mathrm{GL}_I(A),\qquad C\in M_I(B^+),\qquad
\varphi^l(Z)=CV,
```

where $`g(C)=C`$ for every $`g\in G_p`$ [fixing](../definitions/grh_fixes_lambda.md) $`\Lambda`$ pointwise. The last spanning assertion of the radius lemma is not needed here. In particular $`j(g)(C)=C`$ for every $`g\in\Gamma`$ by the previously established property of the chart.

Put

```math
q=\beta\bigl(\varphi^l(E^hQ)\bigr),\qquad
r=\beta\bigl(\varphi^l(L)\bigr),\qquad
U=qV^{-1},\qquad U'=Vr.
```

Here $`\varphi^l`$ and $`\beta`$ are applied entrywise to matrices, and $`E^hQ`$ means scalar multiplication. Thus $`q,r,U,U'`$ have entries in $`A`$; both $`V`$ and $`V^{-1}`$ are integral over $`A`$ because $`V`$ belongs to $`\mathrm{GL}_I(A)`$. Direct multiplication in $`M_I(A)`$ gives

```math
\begin{aligned}
UU'&=qV^{-1}Vr=qr\\
&=\beta\bigl(\varphi^l(E^hQL)\bigr)
=\beta\bigl(\varphi^l(E^h\tau^h)\bigr)1_I
=a1_I.
\end{aligned}
```

This calculation uses only $`QL=\tau^h1_I`$ and multiplication of matrices over a commutative ring; it requires no scalar cancellation.

Apply $`\varphi^l`$ to $`NZ=E^hQ`$ in $`B^+`$ and use $`\varphi^l(Z)=CV`$. This gives

```math
q=\varphi^l(N)CV,
\qquad\text{hence}\qquad U=\varphi^l(N)C
\quad\text{in }M_I(B^+),
```

where the second equality is obtained by multiplying on the right by $`V^{-1}`$. For any $`g\in\Gamma`$, the commutation of Frobenius with Galois, the fact that Frobenius fixes the entries of $`M_g\in M_I(\mathbb Z_p)`$, and the invariance of $`N`$ show that

```math
M_g\,j(g)(\varphi^l(N))
=\varphi^l\bigl(M_g\,j(g)(N)\bigr)
=\varphi^l(N).
```

Since $`j(g)(C)=C`$, the displayed expression for $`U`$ now gives $`M_gj(g)(U)=U`$ in $`M_I(B^+)`$. Each entry of both sides lies in $`A`$, and the structure map $`A\to B^+`$ is injective, so this is an equality in $`M_I(A)`$. This proves the required factorization and invariance in assertion 2.

For completeness, the invariant columns give the spanning assertion directly. For each $`s\in I`$ let

```math
v_s=\sum_{i\in I}U_{is}\otimes e_i\in A\otimes_{\mathbb Z_p}T.
```

The coefficient vector of $`g(v_s)`$ in the base-changed basis $`(1\otimes e_i)_{i\in I}`$ is the $`s`$-th column of $`M_gj(g)(U)`$, so the established equality says that $`g(v_s)=v_s`$ for every $`g\in\Gamma`$. Thus every $`v_s`$ belongs to $`(A\otimes_{\mathbb Z_p}T)^\Gamma`$, in the sense of [fixed periods](../definitions/grh_fixed_periods.md). Given $`t\in T`$, write $`t=\sum_i x_i e_i`$ with $`x_i\in\mathbb Z_p`$, regard $`x=(x_i)`$ as a vector over $`A`$, and put $`y=U'x`$. The identity $`UU'=a1_I`$ gives $`Uy=ax`$, so

```math
a\otimes t=\sum_{s\in I}y_sv_s.
```

This is a finite $`A`$-linear combination of fixed periods and proves assertion 1. When $`I`$ is empty, $`T=0`$ and every matrix and tensor equality above has its usual empty-matrix meaning. When $`h=0`$, the chosen multiplier is $`1`$ and the same computations apply. The construction used no restriction on the rank, lattice, basis or representation beyond the stated hypotheses, and the multiplier was fixed before any of them was chosen.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Comparison/CrystallineLimit.lean#L168-L198)

```lean
lemma Lift.uniform_period_bound {p} [ThePrime p] Γ [Group Γ] [OverGp Γ p] h : ∃ a : Amax, IsUnit
  (a : Bcris) ∧ ∀ {T ι : Type} [AddCommGroup T] [Module ℤ_[p] T] [Fintype ι] (e : Basis ι ℤ_[p] T)
  {ρ}, IsCrystallineUpTo h ρ → (∀ t, a ⊗ₜ t ∈ span Amax (fixedPeriods ρ _ ⊤)) ∧ ∃ U U', U * U' =
  a • 1 ∧ ∀ g : Γ, ((ρ g).toMatrix e e).map ((↑) : _ → Amax) * U.map (toGp g • ·) =
  U
```
