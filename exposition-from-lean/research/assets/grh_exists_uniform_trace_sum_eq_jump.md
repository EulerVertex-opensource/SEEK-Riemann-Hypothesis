---
type: lemma
title: "A uniform bounded trace formula for Hodge–Tate jump multiplicities"
status: draft
source:
  kind: note
depends_on: [grh_uniform_period_bound, grh_exists_hodge_frame, grh_exists_is_hodge_tate_frame, grh_mem_span_same_weight, lib_bdr_plus_complete_dvr, lib_infinite_galois_theory]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_crystalline, grh_is_pot_crys, grh_jump, grh_hodge_tate_maps, grh_theta_bd_r, grh_theta_amax, grh_theta_b_plus, grh_bd_r_plus_2, grh_t_period, grh_t_unit_2, lib_amax_bmax, lib_bdr_plus, lib_ainf, lib_ainf_cyclotomic_elements, grh_dvr]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_uniform_trace_sum_eq_jump"
  module: "Lib.PadicHodge.Limit.HodgeTateProjectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Limit/HodgeTateProjectors.lean"
  lines: "99-153"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), put $`K=\overline{\mathbb Q}_p`$, and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(K/\mathbb Q_p)`$ of open image. Fix $`n\in\mathbb N`$ and $`w\in\mathbb Z`$. Then there exists $`t\in\mathbb C_p`$ with the following property.

Let $`T`$ be a $`\mathbb Z_p`$-module with a basis $`(\epsilon_s)_{s\in S}`$ indexed by a finite set $`S`$, let $`\rho`$ be a $`\mathbb Z_p`$-linear representation of $`\Gamma`$ on $`T`$, and let $`x\in T`$. Assume that $`\rho`$ is [crystalline](../definitions/grh_is_crystalline.md) and that, for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma'\colon\mathbb Z_p\to\mathbb C_p`$ and every $`k\in\mathbb Z`$, the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\rho,\gamma',k)`$ is nonzero only if $`0\le k\le n`$. Then there is a family $`(z_s)_{s\in S}`$ in $`\mathbb C_p`$ with $`|z_s|\le1`$ for every $`s`$ such that the following holds for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon K\to\mathbb C_p`$, every group homomorphism $`r\colon\Gamma\to\mathrm{GL}_J(K)`$ on a finite index set $`J`$, and every $`\mathbb Z_p`$-linear map $`u\colon T\to\mathrm{Mat}_J(K)`$: if $`u(\rho(g)y)=r(g)\,u(y)`$ for all $`g\in\Gamma`$ and $`y\in T`$, if $`u(x)=1_J`$, and if the representation $`r`$ of $`\Gamma`$ on the column vectors $`K^J`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md), then

```math
t\sum_{s\in S}z_s\,\gamma\bigl(\mathrm{tr}u(\epsilon_s)\bigr)=\mathrm{jump}(r,\gamma,w)
\qquad\text{in }\mathbb C_p,
```

where the natural number on the right is viewed in $`\mathbb C_p`$.

## Proof

This proof assumes [the uniform period bound](grh_uniform_period_bound.md), including its matrix conclusion, [existence of a Hodge frame](grh_exists_hodge_frame.md), [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md), [same-weight spanning](grh_mem_span_same_weight.md), [the complete discrete valuation ring theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md), and [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). We write $`C=\mathbb C_p`$, $`A=A_{\max}`$, $`B^+=A[1/p]`$, $`D=B_{\mathrm{dR}}^+`$, and $`\theta=\theta_{\mathrm{dR}}`$. These are the [period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), and its [theta map](../definitions/grh_theta_bd_r.md). Write $`X=\xi/p\in A`$ for the generator in the presentation of $`A`$, and use $`\tau`$ for the [Fontaine period](../definitions/grh_t_period.md), to distinguish it from the scalar $`t`$ we must construct. The [unit convention](../definitions/grh_t_unit_2.md) makes every integer power of $`\tau`$ meaningful in $`\mathrm{Frac}(D)`$. Ring maps on matrices are entrywise.

**A uniform scalar estimate.** Apply the uniform period bound with the given group and $`h=n`$, and denote its element by $`e\in A`$. The map $`B^+\to D\to\mathrm{Frac}(D)`$ extends to $`B=B^+[1/\mu]`$: the image of $`\mu`$ is invertible because the image of $`p\mu`$ times a unit is $`\tau`$, which is invertible in $`\mathrm{Frac}(D)`$. This is also the localization construction in the standing facts for [theta](../definitions/grh_theta_b_plus.md) on $`B^+`$. Since $`e`$ maps to a unit in $`B`$, its further image is a unit in $`\mathrm{Frac}(D)`$. Thus its image in $`D`$ is nonzero. This argument needs no injectivity assertion about $`B\to\mathrm{Frac}(D)`$.

Write $`\chi=\chi_{G_p}\circ j`$ for the cyclotomic character, and abbreviate $`\mathrm{HT}_l(\rho,\gamma_0)`$ to $`\mathrm{HT}_l(\rho)`$, where $`\gamma_0:\mathbb Z_p\to C`$ is the structure map. As $`D`$ is a [discrete valuation ring](../definitions/grh_dvr.md) with uniformizer $`\xi`$, write

```math
e=\xi^m\delta,\qquad m\in\mathbb N,\quad\delta\in D^\times.
```

Let $`H=j(\Gamma)`$. It is an open subgroup of $`G_p`$, hence is closed (its complement is a union of open cosets). Infinite Galois theory gives a finite extension $`L=K^H`$ of $`\mathbb Q_p`$. Put $`O_L=\{a\in L:|a|_p\le1\}`$, embedded in $`D`$ through $`K`$. The module $`O_L`$ is finitely generated over $`\mathbb Z_p`$. To see the finiteness directly, choose a $`\mathbb Q_p`$-basis $`v_1,\ldots,v_d`$ of $`L`$ and scale it into $`O_L`$. On the compact set $`\{(a_i)\in\mathbb Z_p^d:\max_i|a_i|=1\}`$ the continuous function $`|\sum_i a_iv_i|`$ has a positive minimum, since the basis is independent. Scaling by powers of $`p`$ shows that $`O_L`$ is contained in $`p^{-N}\sum_i\mathbb Z_pv_i`$ for some $`N`$. It is a submodule of this finite free module over the noetherian ring $`\mathbb Z_p`$, so is finitely generated. Fix a finite family of generators $`(\alpha_i)_{i\in I_0}`$ of $`O_L`$.

Let $`M\subset D`$ be the image of the multiplication map $`A\otimes_{\mathbb Z_p}O_L\to D`$. It is the $`A`$-module generated by the $`\alpha_i`$. The [completion description](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) of $`D`$ implies that, modulo $`\xi^{m+1}`$, each $`\alpha_i`$ is represented by an element of $`A_{\inf}[1/p]`$. Clear its power of $`p`$ denominator, and then take a common exponent for the finitely many generators. Thus there is $`c\in\mathbb N`$, depending only on $`e`$ and $`L`$, such that

```math
\forall y\in M,\quad p^c y=a+\xi^{m+1}b
\quad\text{for some }a\in A,\ b\in D.
\qquad\text{(1)}
```

Indeed, after the assertion has been obtained for each generator, multiply its equation by the corresponding coefficient in $`A`$ and sum. Multiplication by these coefficients preserves both $`A`$ and $`\xi^{m+1}D`$.

We need the following elementary integral division estimate:

```math
q\in B^+,\quad \xi^m q\in A\quad\Longrightarrow\quad p^m q\in A.
\qquad\text{(2)}
```

Here membership refers to equality in the localization $`B^+`$. For its proof, the presentation $`A=\widehat{A_{\inf}[X]/(pX-\xi)}`$ gives

```math
A/pA\simeq\bigl(A_{\inf}/(p,\xi)\bigr)[X].
```

Reduction modulo $`p`$ is unaffected by this $`p`$-adic completion: compatible representatives can be divided by $`p`$ when their reduction is zero, since the presented ring is $`p`$-torsion free. This also follows from its realization as $`A_{\inf}[\xi/p]\subset A_{\inf}[1/p]`$ in the definition of the period rings. In this polynomial ring multiplication by $`X^m`$ is injective, even if its coefficient ring has zero divisors. Consequently $`p\mid X^m b`$ in $`A`$ implies $`p\mid b`$. Induction, cancelling $`p`$ in the $`p`$-torsion-free ring $`A`$, gives $`p^a\mid X^m b\Rightarrow p^a\mid b`$ for every $`a`$. Write $`q=b/p^l`$. If $`l\le m`$ the assertion is immediate. If $`l>m`$, the equation $`\xi^m q=a\in A`$ gives $`X^m b=p^{l-m}a`$, since $`\xi=pX`$; the preceding divisibility gives $`b=p^{l-m}b'`$ and hence $`p^m q=b'\in A`$. This proves (2).

We claim that for every $`v\in D`$ with $`ev\in M`$,

```math
|p^{m+c}\theta(\delta)\theta(v)|\le1.
\qquad\text{(3)}
```

Apply (1) to $`ev`$, obtaining $`p^cev=a+\xi^{m+1}b`$. In $`D`$ this says

```math
a=\xi^m q,\qquad q=p^c\delta v-\xi b\in D.
```

Projection from the $`\xi`$-adic completion $`D`$ of $`B^+`$ to $`B^+/\xi^mB^+`$ shows that the original element $`a\in B^+`$ belongs to $`\xi^mB^+`$ (for $`m=0`$ this is tautological). Thus there is $`q_0\in B^+`$ with $`a=\xi^m q_0`$ in $`B^+`$. Its image in $`D`$ equals $`q`$, by cancellation of the nonzero $`\xi^m`$ in the domain $`D`$. By (2), $`p^m q_0\in A`$. The [map](../definitions/grh_theta_amax.md) $`\theta_{\max}`$ takes $`A`$ to $`O_C`$ and agrees with $`\theta`$ after mapping to $`D`$. Since $`\theta(\xi)=0`$, applying it gives (3). In particular set

```math
\lambda=p^{m+c}\theta(\delta)\in C^\times,\qquad t=\lambda^{-1}.
\qquad\text{(4)}
```

The nonvanishing follows because $`\delta`$ is a unit and the residue homomorphism sends units to units. The choices in (4) depend only on $`\Gamma`$ and $`n`$; allowing dependence on $`w`$ as in the statement causes no restriction.

**The bounded projector.** Now fix $`T,\epsilon,\rho,x`$ satisfying the hypotheses. A $`\mathbb Z_p`$-algebra homomorphism from $`\mathbb Z_p`$ is its structure map, so the weight assumption in the statement implies precisely the weight assumption of the uniform period bound. Its matrix conclusion supplies $`U,U'\in\mathrm{Mat}_S(A)`$ such that

```math
UU'=eI_S,\qquad M_gj(g)(U)=U\quad(g\in\Gamma),
\qquad\text{(5)}
```

where $`M_g`$ is the matrix of $`\rho(g)`$ in $`\epsilon`$. In $`\mathrm{Frac}(D)`$, $`U`$ is invertible: its determinant times that of $`U'`$ is $`e^{|S|}\ne0`$. Consequently $`U'=eU^{-1}`$ there.

Apply the Hodge-frame theorem with coefficient ring $`\mathbb Z_p`$, its canonical compatible maps to $`K`$ and $`\mathrm{Frac}(D)`$, the filter whose only member is $`\Gamma`$, the matrix $`U`$, and $`N(g)=M_g`$. Every member of this filter is a neighborhood in the pulled-back identity filter, and (5) is exactly the required invariance equation. We obtain

```math
Y\in\mathrm{SL}_S(K),\quad W\in\mathrm{GL}_S(D),\quad k:S\to\mathbb Z,
\qquad UY=W\mathrm{diag}(\tau^{k(s)}),
\qquad\text{(6)}
```

with $`j(g)(Y)=Y`$ for every $`g`$, and $`|Y_{s\ell}|\le1`$. Thus every entry of $`Y`$ belongs to the fixed field $`L`$ and to $`O_L`$. The same is true of $`Y^{-1}=\mathrm{adj}(Y)`$, because $`\det Y=1`$ and its entries are integral polynomials in those of $`Y`$.

Let $`E=\mathrm{diag}_{s\in S}(1_{k(s)=w})`$ and define

```math
\Pi=WEW^{-1}\in\mathrm{Mat}_S(D).
```

The diagonal powers in (6) commute with $`E`$, so $`\Pi=UY E Y^{-1}U^{-1}`$ in $`\mathrm{Frac}(D)`$. Combining with (5) gives

```math
e\Pi=UY E\mathrm{adj}(Y)U'.
\qquad\text{(7)}
```

Every entry of the right side belongs to $`M`$: the coefficients from $`U,U'`$ are in $`A`$, and those from $`Y,\mathrm{adj}(Y)`$ are in the ring $`O_L`$. Let $`[x]\in\mathbb Z_p^S`$ be the coordinate vector of $`x`$, and put $`v=\Pi[x]\in D^S`$. Equation (7) implies $`ev_s\in M`$ for every $`s`$. Define

```math
a_s=\theta(v_s),\qquad z_s=\lambda a_s.
\qquad\text{(8)}
```

Estimate (3) gives $`|z_s|\le1`$. These coefficients use only the already fixed data $`T,\epsilon,\rho,x,w`$ and the choices preceding them, and use none of $`\gamma,r,u`$.

**Action on Hodge–Tate rows.** Put $`Q=\theta(W)\in\mathrm{GL}_S(C)`$. The invariance of (6), together with $`j(g)(\tau)=\chi(g)\tau`$, gives, after cancelling its nonzero diagonal powers and reducing by the equivariant map $`\theta`$,

```math
M_gj(g)(Q)\mathrm{diag}(\chi(g)^{k(s)})=Q.
\qquad\text{(9)}
```

For each $`s`$ define the $`\mathbb Z_p`$-linear map $`\beta_s:T\to C`$ by $`\beta_s(y)=(Q^{-1}[y])_s`$. Multiplying (9) by inverse matrices yields

```math
Q^{-1}M_g=\mathrm{diag}(\chi(g)^{-k(s)})j(g)(Q^{-1}),
```

and therefore

```math
\beta_s(\rho(g)y)=\chi(g)^{-k(s)}j(g)(\beta_s(y)).
\qquad\text{(10)}
```

This holds for every $`g,y`$, so $`\beta_s`$ belongs to [the Hodge–Tate map space](../definitions/grh_hodge_tate_maps.md) of weight $`k(s)`$, with the negative exponent required by that definition. Because $`Q`$ is invertible, the $`\beta_s`$ form a $`C`$-basis of all $`\mathbb Z_p`$-linear maps $`T\to C`$.

The reduction of $`\Pi`$ is $`QEQ^{-1}`$, so the vector $`a=(a_s)`$ of (8) is $`QEQ^{-1}[x]`$. Extend every $`\mathbb Z_p`$-linear functional on $`T`$ $`C`$-linearly to the coordinate space $`C^S`$. Then

```math
\beta_s(a)=1_{k(s)=w}\,\beta_s(x).
\qquad\text{(11)}
```

If $`f\in\mathrm{HT}_l(\rho)`$, same-weight spanning applies with $`R=\mathbb Z_p`$, its structure map to $`C`$, the finite free module $`T`$, and the family $`\beta_s`$. Its span hypothesis holds because they form the preceding $`C`$-basis, and (10) checks its weight hypotheses. Thus $`f`$ is a $`K`$-linear combination of those $`\beta_s`$ with $`k(s)=l`$. Equation (11), extended linearly, proves

```math
\sum_{s\in S}a_s f(\epsilon_s)=1_{l=w}\,f(x)
\qquad(f\in\mathrm{HT}_l(\rho)).
\qquad\text{(12)}
```

**All target representations and embeddings.** Fix any test data $`\gamma,r,u`$ in the statement. Apply the potentially crystalline Hodge–Tate frame theorem to the coefficient algebra $`R=K`$, the finite free module $`K^J`$ with its standard basis, and the column representation $`r`$. The algebra $`K`$ is algebraic over $`\mathbb Z_p`$, since it is algebraic over its fraction field $`\mathbb Q_p`$, and potential crystallinity is assumed. The theorem applies to the given, arbitrary $`\mathbb Z_p`$-algebra homomorphism $`\gamma:K\to C`$. It supplies $`P\in\mathrm{GL}_J(C)`$, weights $`l:J\to\mathbb Z`$, and $`\gamma`$-semilinear Hodge–Tate maps $`b_i:K^J\to C`$ of weights $`l(i)`$, whose values on the standard basis are the rows of $`P^{-1}`$. In particular,

```math
\mathrm{jump}(r,\gamma,w)=\#\{i\in J:l(i)=w\}.
\qquad\text{(13)}
```

For $`i,c\in J`$, let $`f_{ic}(y)=b_i(u(y)e_c)`$, where $`e_c`$ is the $`c`$-th standard column vector. This is $`\mathbb Z_p`$-linear. The identity $`u(\rho(g)y)=r(g)u(y)`$ makes the map $`y\mapsto u(y)e_c`$ equivariant. For each $`y`$, apply the defining Hodge–Tate equation for $`b_i`$ to the vector $`u(y)e_c`$; on its identity neighborhood it gives

```math
f_{ic}(\rho(g)y)=\chi(g)^{-l(i)}j(g)(f_{ic}(y)).
```

Thus $`f_{ic}\in\mathrm{HT}_{l(i)}(\rho)`$, without requiring $`\gamma`$ to commute with the Galois action. Put $`F(y)=P^{-1}\gamma(u(y))`$. Semilinearity and the row description give $`F(y)_{ic}=f_{ic}(y)`$. Applying (12) for every $`i,c`$ yields the matrix identity

```math
\sum_{s\in S}a_sP^{-1}\gamma(u(\epsilon_s))
=E'P^{-1}\gamma(u(x)),\qquad
E'=\mathrm{diag}_{i\in J}(1_{l(i)=w}).
```

Now use the exact normalization $`u(x)=I_J`$. Multiply on the left by $`P`$ and take traces. Trace is invariant under conjugation, is linear, and commutes with the ring homomorphism $`\gamma`$; consequently

```math
\sum_{s\in S}a_s\,\gamma(\mathrm{tr}u(\epsilon_s))
=\mathrm{tr}(PE'P^{-1})
=\#\{i\in J:l(i)=w\}
=\mathrm{jump}(r,\gamma,w).
```

Finally $`tz_s=a_s`$ by (4) and (8), giving exactly the asserted formula. Finite empty index sets are included: the determinant of an empty matrix is one and all row and trace identities remain valid. If $`S`$ is empty and a test map satisfies $`u(x)=I_J`$, then $`x=0`$ forces $`I_J=0`$, hence $`J`$ is empty as well. The scalar was fixed before the lattice, and the coefficients were fixed before every test embedding, representation and map, as required. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Limit/HodgeTateProjectors.lean#L99-L153)

```lean
lemma exists_uniform_trace_sum_eq_jump {p} [ThePrime p] Γ [Group Γ] [𝒥 : OverGp Γ p] n w : ∃ t,
  ∀ {T ι : Type} [AddCommGroup T] [Module ℤ_[p] T] [Fintype ι] (ε : Basis ι ℤ_[p] T) {ρ} x,
  IsCrystallineUpTo (R := ℤ_[p]) n ρ → ∃ z : ι → ℂ_[p], (∀ s, ‖z s‖ ≤ 1) ∧ ∀ γ (r :
  PadicRep Γ p) (u : T →ₗ[ℤ_[p]] _), (∀ g y, u (ρ g y) = (r.rep g).1 * u y) → u x = 1 →
  IsPotCrys (matrixRep r.rep) → t * ∑ s, z s * γ (u (ε s)).trace = jump (matrixRep r.rep) γ w
```
