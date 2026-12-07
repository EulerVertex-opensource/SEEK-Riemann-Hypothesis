---
type: lemma
title: "Twist-free expansion of the determinant period over the residue group"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_mod_datum_kf, grh_apply_det_eq_char_of_tame_part, grh_mod_kernel_bilin_apply]
uses_definitions: [grh_det_period, grh_det_kernel, grh_std_class_sum, grh_lift_mod, grh_has_weight, grh_aut_char, grh_modulus_2, lib_unitary_group_hermitian_adelic, grh_char_of_tame_part, grh_mod_kernel]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "detPeriod_eq_stdClassSum_sum"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "44-50"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a Weil datum, let $`\Phi`$ be its set of infinite places, let $`n`$ be a finite index set, $`c\colon\Phi\to\mathbb N`$, $`\mathfrak m`$ a [modulus](../definitions/grh_modulus_2.md) of $`E`$, and $`\psi=(\psi_w)_w`$ a family of complex-valued multiplicative characters of the residue fields. Let $`\alpha\in\widehat{[U(1)]}`$ [have weight](../definitions/grh_has_weight.md) $`\tau\mapsto-c(\tau)`$ with tame part $`\psi`$, and assume $`\psi_w=1`$ for every finite place $`w`$ not dividing $`\mathfrak m`$. Let $`K_0\le G_f(E,n)`$ be the [stabilizer of the standard lattice](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and for $`y\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ let $`\widetilde y\in K_0`$ be its [chosen lift](../definitions/grh_lift_mod.md). Let $`\mathbf 1_1\colon\mathrm{Mat}_{n\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ be the indicator function of the identity matrix. Then the [determinant period](../definitions/grh_det_period.md) satisfies

```math
\Lambda_n(\alpha,c,\mathfrak m,\psi)=\sum_{\Gamma\backslash G_f(E,n)/K_0}\Bigl(g\mapsto\sum_{y\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)}\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\mathbf 1_1]\bigl(g\,\widetilde y\bigr)\Bigr),
```

the [class sum for the standard definite space](../definitions/grh_std_class_sum.md) at level $`K_0`$ of the displayed function of $`g\in G_f(E,n)`$, where $`\Theta^{\det}`$ is the [determinant kernel](../definitions/grh_det_kernel.md). Here $`\Gamma=\Gamma_{I_n,f}`$, with the subgroup taken from the class-sum definition linked above.

## Proof

Put $`R=\mathcal O_E/\mathfrak m`$, let
$`\chi=\chi_\psi`$ be the [multiplicative character attached to the tame part](../definitions/grh_char_of_tame_part.md),
and write $`\delta_y`$ for the indicator of the matrix $`y`$ in
$`\mathrm{Mat}_{n\times n}(R)`$. Abbreviate the determinant kernel
$`\Theta^{\det}_{n,\alpha,c,\mathfrak m}`$ by $`\Theta`$.
For a residue-matrix function $`\Psi`$ and an integral element $`k\in K_0`$
with reduction $`y`$, the [action on modulus data](grh_pair_weil_mod_datum_kf.md),
applied with source element $`1`$ and target element $`k`$, gives
```math
\Theta[\Psi](gk)
=\alpha(\det_f k)\,
\Theta[X\mapsto\Psi(y^{-1}X)](g).                       \qquad\text{(1)}
```
To see that the order of the factors is correct, in the
[modulus-kernel definition](../definitions/grh_mod_kernel.md) first act on
the datum $`v_{P_c}\otimes\Psi\otimes\varphi^\circ`$ by the pair $`(1,k)`$,
then by $`(1,g)`$. The representation law gives $`(1,gk)`$, and the integral
action formula changes the residue function to $`\Psi(y^{-1}X)`$,
with scalar $`\alpha(\det_f k)`$. Its real vector $`v_{P_c}`$ is unchanged
because $`k`$ has trivial infinite components. Apply the linear theta
functional to obtain (1).

Now take $`y\in\mathrm{GL}_n(R)`$ and $`k=\widetilde y`$.
The lift has reduction exactly $`y`$ by its [defining specification](../definitions/grh_lift_mod.md).
The hypotheses on the weight and tame part imply, by
[tame determinant evaluation](grh_apply_det_eq_char_of_tame_part.md), that
$`\alpha(\det_f\widetilde y)=\chi(\det y)`$. Since
$`y^{-1}X=1`$ if and only if $`X=y`$, (1) becomes
```math
\Theta[\delta_1](g\widetilde y)
=\chi(\det y)\,\Theta[\delta_y](g).                      \qquad\text{(2)}
```

The ring $`R`$ is finite: a nonzero ideal of the number ring contains a
nonzero rational integer, and the number ring is a free abelian group
of finite rank. Thus its quotient is a quotient of a finite group
$`(\mathbb Z/a\mathbb Z)^{[E:\mathbb Q]}`$ for some $`a\ne0`$.
For every square matrix $`X`$ over $`R`$ one has the finite identity
```math
\chi(\det X)=
\sum_{y\in\mathrm{GL}_n(R)}\chi(\det y)\,\delta_y(X).     \qquad\text{(3)}
```
If $`X`$ is invertible, exactly its own summand survives. If $`X`$ is not
invertible, its determinant is a nonunit, and its reduction is zero
at some maximal ideal of $`R`$. Such maximal ideals are the images of
the prime ideals dividing $`\mathfrak m`$. At that place the corresponding
factor of $`\chi(\det X)`$ is $`\psi_w(0)=0`$, so the left side of (3)
vanishes, as does every summand on the right. Invertibility is equivalent
to the determinant being a unit by the adjugate identity. This also
handles an empty index set $`n`$: its unique matrix is invertible with
determinant $`1`$. If $`\mathfrak m`$ is the unit ideal, $`R`$ is the zero
ring; its unique matrix is invertible and $`\chi`$ is the empty product
$`1`$, so (3) still holds.

By [bilinearity of the modulus kernel](grh_mod_kernel_bilin_apply.md),
the map $`\Psi\mapsto\Theta[\Psi](g)`$ is complex linear for every $`g`$.
Apply it to (3), then use (2), to obtain the pointwise equality
```math
\Theta[X\mapsto\chi(\det X)](g)
=\sum_{y\in\mathrm{GL}_n(R)}
\chi(\det y)\Theta[\delta_y](g)
=\sum_{y\in\mathrm{GL}_n(R)}\Theta[\delta_1](g\widetilde y).
```
The [definition of the determinant period](../definitions/grh_det_period.md)
is the class sum at $`K_0`$ of the first expression. Taking the same
class sum of these equal functions gives exactly the asserted formula.

## Formalization

```lean
lemma detPeriod_eq_stdClassSum_sum [h : α.HasWeight (-c ·) ψ] (hψ : ∀ w ∉ 𝔪.places, ψ w = 1) :
    detPeriod n α c 𝔪 ψ = stdClassSum (Kf E n) fun g ↦ ∑ y : GL n 𝔪.ResRing,
  detKernel n α c 𝔪 (Pi.single 1 1) (g * liftMod y)
```
