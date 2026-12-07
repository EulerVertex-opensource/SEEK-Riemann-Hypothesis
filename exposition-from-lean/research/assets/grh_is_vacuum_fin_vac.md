---
type: lemma
title: "The finite vacuum is a vacuum for the finite Heisenberg datum"
status: draft
source:
  kind: note
depends_on: [grh_psi0_congr, grh_mem_std_lattice_iff_psi0, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_weil_data, grh_fin_heis, grh_lattice_measure, grh_fin_vac, grh_heisenberg_is_vacuum, grh_std_lattice_2, grh_trace_one, grh_std_lattice_psi0, grh_semichar, grh_heisenberg_2, lib_standard_additive_character_adeles]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "stdLattice.isVacuum_finVac"
  module: "Lib.Weil.Construction.FiniteVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteVacuum.lean"
  lines: "70-80"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the finite adeles, $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place, $`W=\mathbb A_{E,f}^\iota`$, and $`L=\widehat{\mathcal O}_E^{\,\iota}`$ for the [standard lattice](../definitions/grh_std_lattice_2.md). Let $`\beta_f`$ be the bicharacter of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) $`\mathsf H_f`$ on $`W`$, let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`W`$ normalized by $`\mu_f(L)=1`$, and let $`\varphi^\circ_f\colon W\to\mathbb C`$ be the [finite vacuum](../definitions/grh_fin_vac.md). Then $`\varphi^\circ_f`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(\mathsf H_f,\mu_f)`$. That is, $`\varphi^\circ_f`$ is continuous and $`\mu_f`$-integrable, $`\varphi^\circ_f(0)=1`$, $`\varphi^\circ_f(-x)=\varphi^\circ_f(x)`$ and $`\overline{\varphi^\circ_f(x)}=\varphi^\circ_f(x)`$ for every $`x\in W`$, and for every $`y\in W`$ and every $`x\in W`$,

```math
\int_W \varphi^\circ_f(z)\,\beta_f(z,y)\,\beta_f(z+y,x)\,\varphi^\circ_f\bigl(x-(z+y)\bigr)\,d\mu_f(z)=\varphi^\circ_f(y)\,\varphi^\circ_f(x),
```

where the integral is the Bochner integral, with value zero for a nonintegrable integrand.

## Proof

**Notation.** Write $`A=\mathbb A_{E,f}`$, $`u\mapsto\bar u`$ for the involution of $`A`$ induced by CM conjugation $`\sigma`$ of $`E`$, and $`\delta\colon E\to A`$ for the diagonal map. Put $`\kappa=\delta(j)\alpha\bar\alpha`$ and let $`\psi_0(u)=\psi_f(\kappa u)`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md), where $`\psi_f`$ is the [standard finite adelic character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md). Put $`c=\delta(c_0)`$ with $`c_0=(1-j^{-1})/2`$ the [trace-one element](../definitions/grh_trace_one.md), and $`h=\delta(1/2)`$, so $`2h=1`$. For $`u,v\in W`$ put $`\langle u,v\rangle=\sum_{k\in\iota}\overline{u_k}\,v_k\in A`$ (the empty sum is $`0`$). Unwinding the definitions of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) and of the [finite vacuum](../definitions/grh_fin_vac.md), and using commutativity of $`A`$,

```math
\beta_f(x,y)=\psi_0\bigl(h\langle y,x\rangle\bigr),\qquad \varphi^\circ_f(x)=\mathbf 1_L(x)\,s(x),\qquad s(x)=\psi_0\bigl(ch\langle x,x\rangle\bigr),
```

where $`s`$ is the [semicharacter](../definitions/grh_semichar.md). Throughout write $`\varphi=\varphi^\circ_f`$ and $`\beta=\beta_f`$.

**Claim 1 (adelic facts).** (a) The involution $`u\mapsto\bar u`$ is a continuous ring automorphism of $`A`$ with $`\bar{\bar u}=u`$, mapping $`\widehat{\mathcal O}_E`$ onto itself, with $`\bar h=h`$ and $`c+\bar c=1`$. (b) $`c\in\widehat{\mathcal O}_E`$ and $`\bar c\in\widehat{\mathcal O}_E`$. (c) $`L`$ is a compact open, hence closed, subgroup of $`W`$. (d) $`\langle\cdot,\cdot\rangle`$ is additive in each variable, $`\overline{\langle u,v\rangle}=\langle v,u\rangle`$, $`\langle u,v\rangle\in\widehat{\mathcal O}_E`$ for $`u,v\in L`$, and $`(u,v)\mapsto\langle u,v\rangle`$ is continuous.

*Proof.* (a) By [the cited structure of the integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), part 3 applied to $`\sigma`$, the induced map $`\sigma_{\mathbb A}`$, which is the involution $`u\mapsto\bar u`$, is a ring automorphism and a homeomorphism, extends $`\sigma`$ on $`\delta(E)`$, and maps $`\widehat{\mathcal O}_E`$ onto itself. By the explicit formula there, $`(\sigma\tau)_{\mathbb A}=\sigma_{\mathbb A}\tau_{\mathbb A}`$, so $`\sigma^2=\mathrm{id}`$ gives $`\bar{\bar u}=u`$. Next, $`\bar h=\delta(\sigma(1/2))=h`$. The Weil datum gives $`\sigma(j)=-j`$, so $`\sigma(j^{-1})=-j^{-1}`$ and $`\bar c=\delta((1+j^{-1})/2)`$, whence $`c+\bar c=\delta(1)=1`$. (b) The Weil datum says $`c_0`$ is integral over $`\mathbb Z`$, so $`c_0\in\mathcal O_E`$, and part 2 of the cited result gives $`c\in\widehat{\mathcal O}_E`$. Then $`\bar c=1-c\in\widehat{\mathcal O}_E`$. (c) By part 1 of the cited result, $`\widehat{\mathcal O}_E`$ is a compact open additive subgroup of the Hausdorff group $`A`$. Hence $`L=\widehat{\mathcal O}_E^{\,\iota}`$ is an open subgroup of the finite product $`W`$ (product topology), compact by Tychonoff, and closed because $`W`$ is Hausdorff. (d) Additivity in each variable and continuity follow from (a) and the ring axioms, since $`A`$ is a topological ring. Moreover $`\overline{\langle u,v\rangle}=\sum_k\overline{\overline{u_k}}\,\overline{v_k}=\sum_k\overline{v_k}\,u_k=\langle v,u\rangle`$. If $`u,v\in L`$, then each $`\overline{u_k}\in\widehat{\mathcal O}_E`$ by (a), and $`\widehat{\mathcal O}_E`$ is a subring, so $`\langle u,v\rangle\in\widehat{\mathcal O}_E`$. $`\square`$

**Claim 2 (the character $`\psi_0`$).** $`\psi_0`$ is a continuous additive character $`A\to\mathbb C`$ with $`|\psi_0|=1`$. Moreover $`\psi_0(o)=1`$ for $`o\in\widehat{\mathcal O}_E`$, $`\psi_0(u)\psi_0(\bar u)=1`$ and $`\psi_0(t+\bar t)=1`$ for all $`u,t\in A`$, and $`\psi_0(2u)=\psi_0(u)^2`$.

*Proof.* $`\psi_f`$ is a continuous character with values in the unit circle, and $`u\mapsto\kappa u`$ is additive and continuous. So $`\psi_0`$ is a continuous additive character of modulus one, and $`\psi_0(2u)=\psi_0(u+u)=\psi_0(u)^2`$. [The invariance lemma](grh_psi0_congr.md) for $`\psi_0`$ with $`(a,b,o,t)=(o,0,o,0)`$ gives $`\psi_0(o)=\psi_0(0)=1`$ for $`o\in\widehat{\mathcal O}_E`$. With $`(a,b,o,t)=(t+\bar t,0,0,t)`$ it gives $`\psi_0(t+\bar t)=1`$, and then $`\psi_0(u)\psi_0(\bar u)=\psi_0(u+\bar u)=1`$. $`\square`$

**Claim 3 (the bicharacter).** For all $`a,b,a'\in W`$: $`\beta(a+a',b)=\beta(a,b)\beta(a',b)`$ and $`\beta(b,a+a')=\beta(b,a)\beta(b,a')`$; $`|\beta(a,b)|=1`$; $`\beta(a,a)=1`$; $`\beta(a,b)\beta(b,a)=1`$; $`\beta(-a,b)=\beta(a,b)^{-1}=\beta(b,a)`$; $`\beta(-a,a)=1`$; and $`\beta(a,b)^2=\psi_0(\langle b,a\rangle)`$.

*Proof.* Multiplicativity follows from Claim 1(d) and additivity of $`\psi_0`$, and $`|\beta|=1`$ from Claim 2. Put $`t=ch\langle a,a\rangle`$. By Claim 1(a),(d), $`\bar t=\bar c\,h\,\langle a,a\rangle`$, so $`t+\bar t=(c+\bar c)h\langle a,a\rangle=h\langle a,a\rangle`$ and $`\beta(a,a)=\psi_0(t+\bar t)=1`$ by Claim 2. Then

```math
1=\beta(a+b,a+b)=\beta(a,a)\beta(a,b)\beta(b,a)\beta(b,b)=\beta(a,b)\beta(b,a).
```

Multiplicativity gives $`\beta(-a,b)\beta(a,b)=\beta(0,b)=1`$, so $`\beta(-a,b)=\beta(a,b)^{-1}=\beta(b,a)`$. Taking $`b=a`$ gives $`\beta(-a,a)=\beta(a,a)=1`$. Finally $`\beta(a,b)^2=\psi_0(2h\langle b,a\rangle)=\psi_0(\langle b,a\rangle)`$ by Claim 2 and $`2h=1`$. $`\square`$

**Claim 4 (cocycle identity; Lean `semichar_add`, `finVac_add`).** For every $`x\in W`$ and every $`y\in L`$,

```math
\varphi(x)\,\varphi(y)\,\beta(x,y)=\varphi(x+y).
```

*Proof.* First let $`x,y\in W`$ be arbitrary. Expanding $`\langle x+y,x+y\rangle=\langle x,x\rangle+\langle x,y\rangle+\langle y,x\rangle+\langle y,y\rangle`$ by Claim 1(d),

```math
s(x)s(y)\beta(x,y)=\psi_0(P),\qquad s(x+y)=\psi_0(Q),
```

with $`P=ch\langle x,x\rangle+ch\langle y,y\rangle+h\langle y,x\rangle`$ and $`Q=ch\langle x,x\rangle+ch\langle y,y\rangle+ch\langle x,y\rangle+ch\langle y,x\rangle`$. Using $`1-c=\bar c`$,

```math
P-Q=\bar c\,h\langle y,x\rangle-ch\langle x,y\rangle .
```

Put $`t=-ch\langle x,y\rangle`$. By Claim 1(a),(d), $`\bar t=-\bar c\,h\langle y,x\rangle`$, and

```math
P=Q+(t+\bar t)+o,\qquad o=2\bar c\,h\langle y,x\rangle=\bar c\,\langle y,x\rangle .
```

Indeed $`(t+\bar t)+o=-ch\langle x,y\rangle-\bar c h\langle y,x\rangle+2\bar c h\langle y,x\rangle=P-Q`$.

Now let $`y\in L`$. If $`x\in L`$, then $`x+y\in L`$, and $`o\in\widehat{\mathcal O}_E`$ by Claim 1(b),(d). [The invariance lemma](grh_psi0_congr.md) for $`\psi_0`$ with $`(a,b)=(P,Q)`$ gives $`\psi_0(P)=\psi_0(Q)`$, that is $`s(x)s(y)\beta(x,y)=s(x+y)`$, which is the claim because $`\varphi=s`$ on $`L`$. If $`x\notin L`$, then $`x+y\notin L`$, since $`L`$ is a subgroup and $`y\in L`$. So both sides vanish. $`\square`$

**Claim 5 (value at $`0`$, evenness, reality).** $`\varphi(0)=1`$; $`\varphi(-x)=\varphi(x)`$ for all $`x\in W`$; and $`\varphi(y)\in\{1,-1\}`$ for $`y\in L`$. Hence $`\overline{\varphi(x)}=\varphi(x)`$ for all $`x\in W`$, where the bar is complex conjugation.

*Proof.* $`0\in L`$ and $`\varphi(0)=\psi_0(0)=1`$. Since $`L=-L`$ and $`\langle -x,-x\rangle=\langle x,x\rangle`$, we get $`\varphi(-x)=\varphi(x)`$. For $`y\in L`$, Claim 4 with $`x=-y`$ gives $`\varphi(-y)\varphi(y)\beta(-y,y)=\varphi(0)=1`$. Here $`\beta(-y,y)=1`$ (Claim 3) and $`\varphi(-y)=\varphi(y)`$, so $`\varphi(y)^2=1`$. Hence $`\varphi(y)=\pm1`$ is real on $`L`$, and $`\varphi=0`$ off $`L`$. $`\square`$

**Claim 6 (continuity and integrability).** $`\varphi`$ is continuous, and $`\mu_f`$-integrable.

*Proof.* The function $`s`$ is continuous on $`W`$ by Claims 1(d) and 2. Since $`L`$ is open and closed (Claim 1(c)), $`\varphi`$ agrees with the continuous function $`s`$ on the open set $`L`$ and with $`0`$ on the open set $`W\setminus L`$, so it is continuous. Measurability: $`A`$ is second countable, being the union of the countably many open sets $`\prod_{v\in S}E_v\times\prod_{v\notin S}\mathcal O_v`$ ($`S`$ a finite set of finite places), each second countable. Hence the product $`\sigma`$-algebra on $`W`$ is its Borel $`\sigma`$-algebra, and continuous functions on $`W`$ are measurable. Finally $`|\varphi|\le\mathbf 1_L`$ and $`\mu_f(L)=1`$ (definition of the [lattice measure](../definitions/grh_lattice_measure.md)), so $`\int|\varphi|\,d\mu_f\le1<\infty`$. $`\square`$

**Claim 7 (orthogonality on $`L`$).** Let $`\chi\colon W\to\mathbb C`$ be continuous with $`\chi(z+z')=\chi(z)\chi(z')`$ and $`|\chi|=1`$. Then $`\int_L\chi\,d\mu_f=1`$ if $`\chi=1`$ on $`L`$, and $`\int_L\chi\,d\mu_f=0`$ otherwise.

*Proof.* The function $`g=\mathbf 1_L\chi`$ is measurable and bounded by $`\mathbf 1_L`$, so it is integrable and $`I=\int_L\chi\,d\mu_f=\int_W g\,d\mu_f`$. If $`\chi=1`$ on $`L`$, then $`I=\mu_f(L)=1`$. Otherwise choose $`y_0\in L`$ with $`\chi(y_0)\ne1`$. Since $`L`$ is a subgroup containing $`y_0`$, $`z+y_0\in L`$ if and only if $`z\in L`$, so $`g(z+y_0)=\chi(y_0)g(z)`$ for all $`z`$. The additive Haar measure $`\mu_f`$ is translation invariant, so $`\int_W g(z+y_0)\,d\mu_f(z)=\int_W g\,d\mu_f`$. Hence $`I=\chi(y_0)I`$, and $`I=0`$. $`\square`$

**Claim 8 (character integral over the standard lattice).** For every $`x\in W`$,

```math
\int_L\psi_0(\langle x,z\rangle)\,d\mu_f(z)=\begin{cases}1,&x\in L,\\0,&x\notin L.\end{cases}
```

*Proof.* The map $`\chi_x(z)=\psi_0(\langle x,z\rangle)`$ is continuous, multiplicative in $`z`$ and of modulus one (Claims 1(d) and 2). By Claims 1(d) and 2, $`\chi_x(z)=\psi_0\bigl(\overline{\langle z,x\rangle}\bigr)=\psi_0(\langle z,x\rangle)^{-1}`$. So $`\chi_x=1`$ on $`L`$ if and only if $`\psi_0(\langle z,x\rangle)=1`$ for all $`z\in L`$. By [the self-duality of the standard lattice](grh_mem_std_lattice_iff_psi0.md), this holds if and only if $`x\in L`$. Now apply Claim 7. $`\square`$

**The vacuum conditions.** Continuity and integrability are Claim 6, and $`\varphi(0)=1`$, evenness and reality are Claim 5. It remains to prove the twisted convolution identity. Fix $`y,x\in W`$ and let

```math
f(z)=\varphi(z)\,\beta(z,y)\,\beta(z+y,x)\,\varphi\bigl(x-(z+y)\bigr).
```

*Step 1 (the integrand on $`L`$).* Let $`z\in L`$ and put $`a=x-(z+y)`$, so $`a+z=x-y`$. Claim 4 applied to $`(a,z)`$ gives $`\varphi(a)\varphi(z)\beta(a,z)=\varphi(x-y)`$. By Claim 3, $`\beta(a,z)=\beta(x-y,z)\beta(-z,z)=\beta(x-y,z)`$, which has modulus one. Hence

```math
\varphi(z)\varphi(a)=\varphi(x-y)\,\beta(x-y,z)^{-1}=\varphi(x-y)\,\beta(x,z)^{-1}\beta(-y,z)^{-1}=\varphi(x-y)\,\beta(z,x)\,\beta(y,z),
```

using $`\beta(x,z)^{-1}=\beta(z,x)`$ and $`\beta(-y,z)^{-1}=\beta(y,z)`$ from Claim 3. Also $`\beta(z+y,x)=\beta(z,x)\beta(y,x)`$. Therefore, using $`\beta(z,y)\beta(y,z)=1`$, $`\beta(y,x)=\beta(x,y)^{-1}`$ and $`\beta(z,x)^2=\psi_0(\langle x,z\rangle)`$ (Claim 3),

```math
f(z)=\varphi(x-y)\,\beta(z,y)\beta(y,z)\,\beta(z,x)^2\,\beta(y,x)=\frac{\varphi(x-y)}{\beta(x,y)}\,\psi_0(\langle x,z\rangle)\qquad(z\in L).
```

*Step 2 (the integral).* For $`z\notin L`$ we have $`\varphi(z)=0`$, so $`f(z)=0`$. Thus $`f=C\,\mathbf 1_L\chi_x`$ with $`C=\varphi(x-y)\beta(x,y)^{-1}`$ and $`\chi_x`$ as in Claim 8. As in Claim 7, $`f`$ is measurable and $`|f|\le|C|\mathbf 1_L`$, so $`f`$ is integrable, and by Claim 8

```math
\int_W f\,d\mu_f=C\int_L\psi_0(\langle x,z\rangle)\,d\mu_f(z)=\begin{cases}C,&x\in L,\\0,&x\notin L.\end{cases}
```

*Step 3 (comparison with $`\varphi(y)\varphi(x)`$).* If $`x\notin L`$, then $`\varphi(x)=0`$ and both sides vanish. If $`x\in L`$, Claim 4 applied to $`(-y,x)`$ gives $`\varphi(-y)\varphi(x)\beta(-y,x)=\varphi(x-y)`$. Here $`\varphi(-y)=\varphi(y)`$ (Claim 5) and $`\beta(-y,x)=\beta(x,y)`$ (Claim 3). Hence $`C=\varphi(x-y)\beta(x,y)^{-1}=\varphi(y)\varphi(x)`$. In both cases $`\int_W f\,d\mu_f=\varphi(y)\varphi(x)`$. This is the twisted convolution identity, and so $`\varphi^\circ_f`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(\mathsf H_f,\mu_f)`$. $`\blacksquare`$

## Formalization

```lean
instance isVacuum_finVac :
  (finHeis E ι).IsVacuum (latticeMeasure ..) finVac := have ⟨Z, n⟩ : _ ∧ _ := by aesop
  have c :=
    IsClopen.continuous_indicator ⟨isCompact_stdLattice.isClosed, isOpen_stdLattice⟩ (by fun_prop)
  ⟨c, by simp, n, by grind [→ semichar_mul_self, mul_self_eq_one_iff, finVac, semichar], fun y x ↦
  by rw [← setIntegral_eq_integral_of_ae_compl_eq_zero, setIntegral_congr_fun
      isOpen_stdLattice.measurableSet fun z ↦ ?_,
    integral_const_mul (finVac (x - y) / (finHeis ..).β x y), integral_psi₀_stdLattice
    x] <;> simp_all [-finVac, ↓sub_add_eq_sub_sub_swap, sub_eq_add_neg, add_comm x,
    ← finVac_add]; grind [map_nsmul_eq_pow _ 2 (half * star x ⬝ᵥ z), → semichar_mul_self, finVac,
    semichar, β_mul_β, finHeis], HasCompactSupport.integrable (.intro isCompact_stdLattice Z) c⟩
```
