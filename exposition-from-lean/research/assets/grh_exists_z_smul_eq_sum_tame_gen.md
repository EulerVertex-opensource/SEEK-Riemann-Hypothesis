---
type: lemma
title: "A polynomial in the tame generator killing Frobenius maps the Kisin module into z times the Kisin lattice"
status: draft
source:
  kind: note
depends_on: [grh_frame_theorem, grh_smul_mem_kisin_ainf, grh_conj_form_mem_forms, grh_apply_eq_of_mem_frac_span, grh_kisin_ainf_le_frac_span, grh_pow_smul_gal_sub_mem_span_of_dvd, grh_linear_frob_apply, grh_smul_eq_of_fixed_near_one, grh_z_dvd_sub, grh_z_dvd_of_dvd_e_pow_mul]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_tame_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_linear_frob, grh_kisin_module, grh_kisin_ainf, grh_chart_z, grh_ambient, grh_frob_group, grh_frob_group_inr, grh_kummer_chart, grh_in_class, grh_is_pot_crys, grh_dpcris, grh_jump_lattice_forms, grh_crys_forms, grh_jump_lattice_conj_form, grh_frac_span, grh_bicommutant, grh_chart_e, grh_fixes_lambda, grh_jump_bound]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.TameChart.exists_z_smul_eq_sum_tameGen"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "43-61"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`d`$ be a [tame Kummer chart](../definitions/grh_tame_chart.md) on $`\Gamma`$, with distinguished element $`s\in\Gamma`$ and [chart coordinate](../definitions/grh_chart_z.md) $`z\in A_{\inf}`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`d`$ and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$, with underlying lattice $`T`$ and representation $`\rho`$. Let $`q=\sum_{k=0}^{D}a_kX^k\in\mathbb Z_p[X]`$ with $`D=\deg q`$, and assume that

```math
\sum_{k=0}^{D}a_k\,\beta_{s,0}^{\,k}=0\quad\text{in }\mathrm{End}_{B_{\mathrm{cris}}}(B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T),
```

where $`\beta_{s,0}`$ is the [linear Frobenius](../definitions/grh_linear_frob.md) of $`\rho`$ at $`(s,0)`$ and the $`a_k`$ act as scalars. Then for every $`x`$ in the [Kisin module](../definitions/grh_kisin_module.md) $`\mathfrak M(L)`$ there is $`y`$ in the [Kisin lattice](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ such that

```math
z\cdot y=\sum_{k=0}^{D}a_k\,\bigl((\varphi^0,s^k)\cdot x\bigr)
```

in the [ambient module](../definitions/grh_ambient.md) $`W(C^\flat)\otimes_{\mathbb Z_p}T`$. Here $`(\varphi^0,s^k)`$ is the image of $`s^k`$ in the [Frobenius group](../definitions/grh_frob_group.md) under the [inclusion](../definitions/grh_frob_group_inr.md) of $`\Gamma`$, acting diagonally by $`w\otimes t\mapsto j(s^k)(w)\otimes\rho(s^k)t`$.

## Proof

**Notation.** Write $`B=B_{\mathrm{cris}}`$ (Colmez's $`B_{\max}`$), $`V=B\otimes_{\mathbb Z_p}T`$, $`X=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for the ambient module, $`\beta=\beta_{s,0}`$, and $`h`$ for the [jump bound](../definitions/grh_jump_bound.md) of $`L`$. For $`g\in\Gamma`$ let $`A_g`$ be the $`\mathbb Z_p`$-linear endomorphism $`b\otimes t\mapsto j(g)(b)\otimes\rho(g)t`$ of $`V`$, and write $`gx=(\varphi^0,g)\cdot x`$ for $`x\in X`$. Let $`\Gamma'`$ be the distinguished subgroup of the underlying [Kummer chart](../definitions/grh_kummer_chart.md), $`S_B\subseteq B^+=A_{\max}[1/p]`$ the [bicommutant](../definitions/grh_bicommutant.md), $`E`$ the [chart element](../definitions/grh_chart_e.md), $`\iota\colon A_{\inf}\to B^+`$ and $`\iota_{\mathrm{dR}}\colon B^+\to B_{\mathrm{dR}}`$ the structure maps, $`\gamma=\iota_{\mathrm{dR}}\circ\iota`$, and $`\kappa\colon B\to B_{\mathrm{dR}}`$ the canonical map. We use two standard properties of $`\kappa`$: it is injective and $`G_p`$-equivariant, since Colmez's ring $`B_{\max}`$ is a $`G_p`$-stable subring of $`B_{\mathrm{dR}}`$. Write $`\mathcal F_L`$ for the [forms](../definitions/grh_jump_lattice_forms.md) and $`\mathcal F_L^{\mathrm{cris}}`$ for the [crystalline forms](../definitions/grh_crys_forms.md). For $`\mu\in\mathcal F_L`$ and $`g\in\Gamma`$, write $`\mu^g(x)=j(g)^{-1}\cdot\mu(gx)`$ for the [conjugate functional](../definitions/grh_jump_lattice_conj_form.md). If $`q=0`$, read $`D=0`$; both sides of the claim are then $`0`$ with $`y=0`$, and the argument below covers this case anyway. Put

```math
\Xi=\sum_{k=0}^{D}a_k\,(s^kx)\in X .
```

**Step 0: standing facts.**

(a) *Normality.* By the [tame chart](../definitions/grh_tame_chart.md), $`\Gamma'`$ is normal in $`\Gamma`$. So for every $`g\in\Gamma`$ and $`h'\in\Gamma'`$ we have $`gh'g^{-1}\in\Gamma'`$.

(b) *Weil pairs.* $`(j(s),0)`$ is a Weil pair, that is, $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts trivially on its residue field. Hence so does $`j(s^k)^{-1}=(j(s)^{-1})^k`$, and $`(j(s^k),0)`$ is a Weil pair for every $`k\in\mathbb N`$.

(c) *Fixing $`\Lambda`$.* By the tame chart, $`j(s^k)`$ [fixes the image](../definitions/grh_fixes_lambda.md) of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise for every $`k`$.

(d) *Potential crystallinity.* By condition 1 of the [jump lattice](../definitions/grh_jump_lattice.md), $`T`$ [lies in the class](../definitions/grh_in_class.md) whose first clause asks the elements $`d\in V`$ with $`A_{h'}d=d`$ for $`(N\vee F)`$-almost every $`h'`$ to span $`V`$ over $`B`$. Here $`N=j^*\mathcal N_{G_p}(1)`$. Each such $`d`$ satisfies $`A_{h'}d=d`$ for $`N`$-almost every $`h'`$, so $`d\in D_{\mathrm{pcris}}(\rho)`$, the set of [potentially crystalline periods](../definitions/grh_dpcris.md). Hence $`D_{\mathrm{pcris}}(\rho)`$ spans $`V`$ over $`B`$, and $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md).

(e) *Near the identity.* By the Kummer chart axioms, there is a neighborhood $`U_0`$ of $`1`$ in $`G_p`$ with $`j^{-1}(U_0)\subseteq\Gamma'`$.

**Step 1: membership of $`\Xi`$.** Since $`x\in\mathfrak M=(\mathfrak M_{\inf})_{\mathcal K_0}`$ (the [Kisin module](../definitions/grh_kisin_module.md)), we have $`x\in\mathfrak M_{\inf}`$. By Step 0(a) and [Galois stability of the Kisin lattice](grh_smul_mem_kisin_ainf.md) applied to $`g=s^k`$, we get $`s^kx\in\mathfrak M_{\inf}`$ for each $`k`$. Since $`\mathfrak M_{\inf}`$ is an $`A_{\inf}`$-submodule and $`a_k\in\mathbb Z_p`$ acts through $`\mathbb Z_p\to A_{\inf}`$, it follows that $`\Xi\in\mathfrak M_{\inf}`$.

**Step 2: reduction to a divisibility test.** Apply item 5 of the [frame theorem](grh_frame_theorem.md) with $`d=z`$. Its premise asks that for all $`m\in\mathbb N`$ and $`r\in A_{\inf}`$, $`\iota(z)\mid\iota(E^mr)`$ in $`B^+`$ implies $`z\mid r`$ in $`A_{\inf}`$. This is [divisibility](grh_z_dvd_of_dvd_e_pow_mul.md) by $`z`$ ignores powers of $`E`$, applied to the chart underlying $`d`$. Hence by Step 1 it suffices to show

```math
\gamma(E)^{2h}\,\mu(\Xi)\in B^+\cdot\gamma(z)\qquad\text{for every }\mu\in\mathcal F_L^{\mathrm{cris}},\qquad(*)
```

where $`B^+\cdot\gamma(z)`$ is the $`B^+`$-submodule of $`B_{\mathrm{dR}}`$ generated by $`\gamma(z)`$. Item 5 then gives $`\Xi\in z\,\mathfrak M_{\inf}`$, that is, $`\Xi=z\cdot y`$ for some $`y\in\mathfrak M_{\inf}`$, which is the claim. Fix $`\mu\in\mathcal F_L^{\mathrm{cris}}`$ and a $`\mathbb Z_p`$-linear $`l\colon T\to B`$ with $`\mu(1\otimes t)=\kappa(l(t))`$ for all $`t\in T`$.

**Step 3: the twisted functionals $`\Lambda_g`$.** For $`g\in\Gamma`$, the map $`t\mapsto j(g)^{-1}\bigl(l(\rho(g)t)\bigr)`$ is $`\mathbb Z_p`$-linear $`T\to B`$, because $`\rho(g)`$ is $`O`$-linear, hence $`\mathbb Z_p`$-linear, and $`j(g)^{-1}`$ acts on $`B`$ by a ring automorphism fixing $`\mathbb Z_p`$. Let $`\Lambda_g\colon V\to B`$ be its $`B`$-linear extension, $`\Lambda_g(b\otimes t)=b\cdot j(g)^{-1}\bigl(l(\rho(g)t)\bigr)`$.

(a) *Twisting rule.* For $`g,g'\in\Gamma`$ and $`v\in V`$,

```math
\Lambda_{g'}(A_gv)=j(g)\cdot\Lambda_{g'g}(v).
```

Both sides are additive in $`v`$, so it suffices to take $`v=b\otimes t`$. The left side is $`j(g)(b)\cdot j(g')^{-1}(l(\rho(g')\rho(g)t))`$. The right side is $`j(g)(b)\cdot j(g)j(g'g)^{-1}(l(\rho(g'g)t))=j(g)(b)\cdot j(g')^{-1}(l(\rho(g'g)t))`$, since $`j(g'g)^{-1}=j(g)^{-1}j(g')^{-1}`$.

(b) *Invariance under $`\Gamma'`$.* Let $`k\in\mathbb N`$ and $`g\in\Gamma'`$. By Step 0(a) and [conjugates of forms are forms](grh_conj_form_mem_forms.md), $`\mu^{s^k}\in\mathcal F_L`$. For $`t\in T`$ we have $`s^k(1\otimes t)=1\otimes\rho(s^k)t`$, so by equivariance of $`\kappa`$,

```math
\mu^{s^k}(1\otimes t)=j(s^k)^{-1}\kappa\bigl(l(\rho(s^k)t)\bigr)=\kappa\bigl(\Lambda_{s^k}(1\otimes t)\bigr).\qquad\text{(1)}
```

The form condition $`\mu^{s^k}(1\otimes\rho(g)t)=j(g)\cdot\mu^{s^k}(1\otimes t)`$ thus reads $`\kappa\bigl(j(s^k)^{-1}l(\rho(s^kg)t)\bigr)=\kappa\bigl(j(g)j(s^k)^{-1}l(\rho(s^k)t)\bigr)`$. By injectivity of $`\kappa`$, followed by applying $`j(g)^{-1}`$, we get $`j(s^kg)^{-1}l(\rho(s^kg)t)=j(s^k)^{-1}l(\rho(s^k)t)`$, that is, $`\Lambda_{s^kg}(1\otimes t)=\Lambda_{s^k}(1\otimes t)`$. Both maps are $`B`$-linear and $`b\otimes t=b\cdot(1\otimes t)`$, so $`\Lambda_{s^kg}=\Lambda_{s^k}`$.

(c) *Crystalline conjugates.* By (1) and Step 3(b), $`\mu^{s^k}\in\mathcal F_L^{\mathrm{cris}}`$, with $`\mathbb Z_p`$-linear map $`t\mapsto j(s^k)^{-1}l(\rho(s^k)t)`$.

**Step 4: the polynomial identity $`\sum_ka_k\Lambda_{s^k}=0`$.** Let $`y\in D_{\mathrm{pcris}}(\rho)`$, fixed by $`A_{g}`$ whenever $`j(g)\in U_1`$, for a neighborhood $`U_1`$ of $`1`$. Fix $`k`$ and put $`b_k=\Lambda_{s^k}(y)\in B`$. For $`g\in\Gamma`$ with $`j(g)\in U_0\cap U_1`$ we have $`g\in\Gamma'`$ by Step 0(e). Then Steps 3(b) and 3(a) with $`g'=s^k`$ give

```math
j(g)\cdot b_k=j(g)\cdot\Lambda_{s^kg}(y)=\Lambda_{s^k}(A_gy)=\Lambda_{s^k}(y)=b_k .
```

By Step 0(b) and [a Weil-pair Frobenius fixes periods fixed near](grh_smul_eq_of_fixed_near_one.md) $`1`$, with $`m=0`$, we get $`j(s^k)\cdot b_k=b_k`$. Next we use the following claim.

*Claim A (powers of $`\beta`$ on periods).* For every $`y'\in D_{\mathrm{pcris}}(\rho)`$ and every $`k\in\mathbb N`$, $`\beta^k(y')=A_{s^k}(y')`$, where $`\beta^0=\mathrm{id}_V`$.

*Proof of Claim A.* First, $`A_gA_{g'}=A_{gg'}`$ for $`g,g'\in\Gamma`$ and $`A_1=\mathrm{id}_V`$: both sides are additive, and on $`b\otimes t`$ they give $`j(g)(j(g')(b))\otimes\rho(g)\rho(g')t=j(gg')(b)\otimes\rho(gg')t`$, because $`j`$ and $`\rho`$ are homomorphisms. Next, $`A_{s^k}(y')\in D_{\mathrm{pcris}}(\rho)`$. Indeed, let $`U'_1`$ be a neighborhood of $`1`$ in $`G_p`$ with $`A_gy'=y'`$ whenever $`j(g)\in U'_1`$, and put $`\sigma=j(s)^k`$. Conjugation $`u\mapsto\sigma^{-1}u\sigma`$ is continuous on the topological group $`G_p`$ and fixes $`1`$, so $`U'=\{u\in G_p:\sigma^{-1}u\sigma\in U'_1\}`$ is a neighborhood of $`1`$. If $`g\in\Gamma`$ has $`j(g)\in U'`$, then $`g''=s^{-k}gs^k`$ has $`j(g'')=\sigma^{-1}j(g)\sigma\in U'_1`$, so $`A_{g''}y'=y'`$ and

```math
A_g\bigl(A_{s^k}y'\bigr)=A_{gs^k}y'=A_{s^kg''}y'=A_{s^k}\bigl(A_{g''}y'\bigr)=A_{s^k}y' .
```

Now induct on $`k`$. For $`k=0`$ both sides equal $`y'`$. Suppose $`\beta^k(y')=A_{s^k}(y')`$. By Step 0(b), $`(j(s),0)`$ is a Weil pair, and by Step 0(d), $`\rho`$ is potentially crystalline. So the [agreement of the linear Frobenius](grh_linear_frob_apply.md) on $`D_{\mathrm{pcris}}`$ for $`(s,0)`$ applies to the period $`A_{s^k}(y')`$ and gives, since $`\varphi^0=\mathrm{id}`$,

```math
\beta^{k+1}(y')=\beta\bigl(A_{s^k}y'\bigr)=A_s\bigl(A_{s^k}y'\bigr)=A_{s^{k+1}}(y') .
```

This proves Claim A. $`\square`$

Hence, by Claim A and Step 3(a) with $`g'=1`$,

```math
\Lambda_1(\beta^ky)=\Lambda_1(A_{s^k}y)=j(s^k)\cdot\Lambda_{s^k}(y)=\Lambda_{s^k}(y).
```

The hypothesis says $`\sum_ka_k\beta^k=0`$ with $`a_k\in\mathbb Z_p`$ acting as scalars through $`\mathbb Z_p\to B`$. Since $`\Lambda_1`$ is $`B`$-linear,

```math
0=\Lambda_1\Bigl(\sum_{k=0}^Da_k\beta^ky\Bigr)=\sum_{k=0}^Da_k\Lambda_{s^k}(y).
```

Thus the $`B`$-linear maps $`\sum_ka_k\Lambda_{s^k}`$ and $`0`$ from $`V`$ to $`B`$ agree on $`D_{\mathrm{pcris}}(\rho)`$. This set spans $`V`$ over $`B`$ by Step 0(d), and a linear map is determined by its values on a spanning set. Hence $`\sum_{k=0}^Da_k\Lambda_{s^k}=0`$.

**Step 5: the conjugate sum vanishes at $`x`$.** Let $`\Phi=\sum_{k=0}^Da_k\mu^{s^k}`$, an $`A_{\inf}`$-linear map $`X\to B_{\mathrm{dR}}`$. By (1) and Step 4, for every $`t\in T`$,

```math
\Phi(1\otimes t)=\kappa\Bigl(\sum_ka_k\Lambda_{s^k}(1\otimes t)\Bigr)=0 .
```

In particular $`\Phi`$ and $`0`$ agree on $`1\otimes e_j`$ for the chosen basis $`(e_j)`$ of $`T`$. We have $`x\in\mathfrak M_{\inf}\subseteq(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ by [the Kisin lattice lies in the saturation](grh_kisin_ainf_le_frac_span.md). So the fact that [functionals agreeing on the basis agree on the saturation](grh_apply_eq_of_mem_frac_span.md) gives $`\Phi(x)=0`$, that is,

```math
\sum_{k=0}^Da_k\,w_k=0,\qquad w_k:=\mu^{s^k}(x)=j(s^k)^{-1}\mu(s^kx).\qquad\text{(2)}
```

**Step 6: Galois differences.** Fix $`k`$. By Step 3(c) and item 4 of the [frame theorem](grh_frame_theorem.md), applied to $`\mu^{s^k}\in\mathcal F_L^{\mathrm{cris}}`$ and $`x\in\mathfrak M`$, there is $`\sigma_k\in S_B`$ with $`\gamma(E)^h\,w_k=\iota_{\mathrm{dR}}(\sigma_k)`$. By Step 0(c) and [z divides Galois differences in the bicommutant](grh_z_dvd_sub.md), $`\iota(z)\mid j(s^k)\cdot y'-y'`$ in $`B^+`$ for every $`y'\in S_B`$. Then [the Galois-difference lemma](grh_pow_smul_gal_sub_mem_span_of_dvd.md), with $`g=j(s^k)`$, $`d=\iota(z)\in B^+`$, $`m=h`$ and the element $`w_k`$, gives

```math
\gamma(E)^{2h}\bigl(j(s^k)\cdot w_k-w_k\bigr)\in B^+\cdot\iota_{\mathrm{dR}}(\iota(z))=B^+\cdot\gamma(z).\qquad\text{(3)}
```

By the definition of $`w_k`$, $`j(s^k)\cdot w_k=\mu(s^kx)`$.

**Step 7: conclusion.** The map $`\mu`$ is $`A_{\inf}`$-linear, and $`a_k\in\mathbb Z_p`$ acts on $`X`$ through $`A_{\inf}`$ and on $`B_{\mathrm{dR}}`$ through $`B^+`$, compatibly. Using (2),

```math
\gamma(E)^{2h}\mu(\Xi)=\sum_{k=0}^Da_k\,\gamma(E)^{2h}\mu(s^kx)=\sum_{k=0}^Da_k\,\gamma(E)^{2h}\bigl(j(s^k)\cdot w_k-w_k\bigr)+\gamma(E)^{2h}\sum_{k=0}^Da_kw_k ,
```

and the last sum vanishes. Each term of the remaining sum lies in the $`B^+`$-submodule $`B^+\cdot\gamma(z)`$ by (3). This proves $`(*)`$, and by Step 2 there is $`y\in\mathfrak M_{\inf}`$ with $`z\cdot y=\sum_{k=0}^Da_k\,((\varphi^0,s^k)\cdot x)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/SparseThickLetters.lean#L43-L61)

```lean
lemma exists_z_smul_eq_sum_tameGen (r : aeval (linearFrob L.ρ d.tameGen 0) q = 0) {x} (hx : x ∈ L.kisinModule) :
    ∃ y ∈ L.kisinAinf, d.z.1 • y = ∑ k ∈ range (q.natDegree + 1), q.coeff k • inr (d.tameGen ^ k) • x :=
```
