---
type: lemma
title: "The discrete-series projection kills translates of K-highest vectors of weight outside the root cone"
status: draft
source:
  kind: note
depends_on: [grh_gap_integral_conj_weight_minors_smul, grh_integral_conj_weight_minors_mul_ds_coeff, grh_gap_integrable_norm_pow_smul, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_ds_coeff_inv, grh_gap_analytic_at_ds_coeff, grh_measure_preserving_haar_u, grh_is_haar_measure_haar_u, grh_k_type_norm_sq_pos, lib_fubini_tonelli, lib_tonelli_nonnegative, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_integral_image_measure]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_unitary_rep_2, grh_exp_u_2, grh_ds_kernel, grh_haar_u, grh_lowest_k_type, grh_root_cone, grh_hc_param_has_gap, grh_ds_coeff, grh_formal_degree, grh_ds_module, grh_haar_k, grh_weight_minors, grh_k_type_norm_sq]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "integratedRep_eq_zero_of_notMem_rootCone"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "101-116"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\{\pm1\}`$ a sign vector, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ with a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Put $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`dg`$. Let $`X`$ be a complex Banach space, $`B`$ a bounded sesquilinear form on $`X`$, and $`\pi\colon G\to\mathcal L_{\mathbb C}(X,X)`$ a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`A`$. Let $`M`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$, and let $`\iota\colon M\to X`$ be complex linear such that $`\rho`$ is the derivative of $`\pi`$ along $`\iota`$: for every $`Y\in\mathfrak u(J_\varepsilon)`$ and $`v\in M`$, the map $`t\mapsto\pi(\exp tY)\,\iota(v)`$ ($`t\in\mathbb R`$, with $`\exp`$ [↗](../definitions/grh_exp_u_2.md) the exponential into $`G`$) has derivative $`\iota(\rho(Y)v)`$ at $`t=0`$.

Let $`e_\lambda`$ be the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l`$ and $`\pi(e_\lambda)`$ the integrated representation: the bounded operator $`x\mapsto\int_Ge_\lambda(g)\,\pi(g)x\,dg`$ if this map is a bounded operator, and an unspecified bounded operator otherwise. Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$ and $`C_l`$ its [root cone](../definitions/grh_root_cone.md). Let $`\nu\colon n\to\mathbb Z`$ and let $`v\in M`$ be $`K`$-highest of weight $`\nu`$ for $`l`$: $`\rho(E_{aa})v=\nu_av`$ for every $`a\in n`$, and $`\rho(E_{ab})v=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. If $`\nu-\Lambda\notin C_l`$, then for every $`y\in G`$

```math
\pi(e_\lambda)\bigl(\pi(y)\,\iota(v)\bigr)=0.
```

## Proof

**Notation.** $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`G=U(J)`$ with the [Cayley-chart measure](../definitions/grh_haar_u.md) $`dg`$. $`K=K_\varepsilon=U(J)\cap U(n)`$ carries its [normalized Haar measure](../definitions/grh_haar_k.md) $`dk`$. $`E_{ab}`$ is the matrix unit and $`\mathfrak u(J)=\{Y:Y^*J+JY=0\}`$. Write $`\psi_\lambda`$ for the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), so that $`e_\lambda(g)=\deg_\lambda\overline{\psi_\lambda(g)}`$ with $`\deg_\lambda`$ the [formal degree](../definitions/grh_formal_degree.md). $`m_\nu`$ is the [weight-minor function](../definitions/grh_weight_minors.md) and $`c_\nu=\int_K|m_\nu(k)|^2\,dk`$ is the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm of $`\nu`$. The large gap of $`l`$ means that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`500|n|^3+A`$. In particular $`l`$ is injective and has some gap, so every cited result below that assumes a gap applies. $`B`$ is conjugate-linear in the first and complex-linear in the second variable. The map $`\pi`$ is a monoid homomorphism, so $`\pi(g)\pi(g^{-1})=\pi(1)=\mathrm{id}`$ and $`\pi(g)\pi(h)=\pi(gh)`$.

**Step 0 (reduction).** Put $`x_0=\pi(y)\iota(v)`$ and $`u=\pi(e_\lambda)x_0`$. If $`\iota(v)=0`$, then $`x_0=0`$, and $`u=0`$ because $`\pi(e_\lambda)`$ is a linear operator. So assume $`\iota(v)\ne0`$. It suffices to show

```math
B(w,u)=0\qquad\text{for every }w\in X.\qquad(*)
```

Indeed, $`(*)`$ with $`w=u`$ gives $`\mathrm{Re}B(u,u)=0`$. Positive definiteness of $`B`$ (part of the [definition of a unitary representation](../definitions/grh_is_unitary_rep_2.md)) then forces $`u=0`$.

**Claim 1 (adjoint of $`\pi(g)`$).** For $`g\in G`$ and $`a,b\in X`$, $`B(\pi(g)a,b)=B(a,\pi(g^{-1})b)`$.

*Proof.* By invariance, $`B(\pi(g)a,b)=B(\pi(g)a,\pi(g)\pi(g^{-1})b)=B(a,\pi(g^{-1})b)`$. $`\square`$

**Claim 2 (Cauchy–Schwarz).** For every $`x\in X`$, $`B(x,x)`$ is a real number $`\ge0`$. For all $`a,b\in X`$, $`|B(a,b)|^2\le B(a,a)\,B(b,b)`$.

*Proof.* Hermitian symmetry gives $`\overline{B(x,x)}=B(x,x)`$, so $`B(x,x)\in\mathbb R`$. It is $`>0`$ for $`x\ne0`$ by positivity and $`0`$ for $`x=0`$. For the inequality, if $`b=0`$ both sides vanish. Otherwise put $`\beta=B(b,b)>0`$ and $`s=B(b,a)/\beta`$. Using sesquilinearity and $`B(a,b)=\overline{B(b,a)}`$,

```math
0\le B(a-sb,a-sb)=B(a,a)-sB(a,b)-\bar sB(b,a)+|s|^2\beta=B(a,a)-\frac{|B(a,b)|^2}{\beta}.
```

$`\square`$

**Claim 3 (adjoint of the matrix units).** For all $`a,b\in n`$ and $`v',w'\in M`$,

```math
B\bigl(\iota(\rho(E_{ab})v'),\iota(w')\bigr)=\varepsilon_a\varepsilon_b\,B\bigl(\iota(v'),\iota(\rho(E_{ba})w')\bigr).
```

*Proof.* (i) Let $`Y\in\mathfrak u(J)`$. In $`G`$ we have $`\exp(tY)^{-1}=\exp(-tY)=\exp(t(-Y))`$, because by [the definition](../definitions/grh_exp_u_2.md) of $`\exp`$ for each $`Z\in\mathfrak u(J)`$, the inverse matrix of $`\exp Z`$ is $`\exp(-Z)`$. Also $`-Y\in\mathfrak u(J)`$. By Claim 1, for all $`t\in\mathbb R`$,

```math
B\bigl(\pi(\exp tY)\iota(v'),\iota(w')\bigr)=B\bigl(\iota(v'),\pi(\exp t(-Y))\iota(w')\bigr).
```

The map $`B(\cdot,\iota(w'))`$ is real-linear and bounded, and $`B(\iota(v'),\cdot)`$ is complex-linear and bounded. So by the derived-action hypothesis, the left side is differentiable at $`t=0`$ with derivative $`B(\iota(\rho(Y)v'),\iota(w'))`$. The right side is differentiable at $`t=0`$ with derivative $`B(\iota(v'),\iota(\rho(-Y)w'))=-B(\iota(v'),\iota(\rho(Y)w'))`$, using that $`\rho`$ and $`\iota`$ are linear. By uniqueness of derivatives,

```math
B\bigl(\iota(\rho(Y)v'),\iota(w')\bigr)=-B\bigl(\iota(v'),\iota(\rho(Y)w')\bigr)\qquad(Y\in\mathfrak u(J)).\qquad\text{(1)}
```

(ii) For $`z\in\mathbb C`$ put $`Y_z=z\varepsilon_bE_{ab}-\bar z\varepsilon_aE_{ba}`$. The $`(i,j)`$ entry of $`Y^*J+JY`$ is $`\overline{Y_{ji}}\varepsilon_j+\varepsilon_iY_{ij}`$. If $`a\ne b`$, the only possibly nonzero entries are at $`(a,b)`$, namely $`\overline{-\bar z\varepsilon_a}\,\varepsilon_b+\varepsilon_az\varepsilon_b=0`$, and at $`(b,a)`$, namely $`\bar z\varepsilon_b\varepsilon_a-\varepsilon_b\bar z\varepsilon_a=0`$. If $`a=b`$, then $`Y_z=\varepsilon_a(z-\bar z)E_{aa}`$ and the only entry is $`2\varepsilon_a\mathrm{Re}\bigl(\varepsilon_a(z-\bar z)\bigr)=0`$. So $`Y_z\in\mathfrak u(J)`$. Since $`\rho`$ is complex-linear, $`\rho(Y_z)=z\varepsilon_bP-\bar z\varepsilon_aQ`$ with $`P=\rho(E_{ab})`$ and $`Q=\rho(E_{ba})`$. Put

```math
\alpha=B(\iota Pv',\iota w'),\quad\beta=B(\iota Qv',\iota w'),\quad\gamma=B(\iota v',\iota Pw'),\quad\delta=B(\iota v',\iota Qw').
```

Since $`\varepsilon_a,\varepsilon_b`$ are real, (1) for $`Y_z`$ reads $`\bar z\varepsilon_b\alpha-z\varepsilon_a\beta=-z\varepsilon_b\gamma+\bar z\varepsilon_a\delta`$. For $`z=1`$ this gives $`\varepsilon_b\alpha-\varepsilon_a\beta=-\varepsilon_b\gamma+\varepsilon_a\delta`$. For $`z=\mathrm i`$, after dividing by $`-\mathrm i`$, it gives $`\varepsilon_b\alpha+\varepsilon_a\beta=\varepsilon_b\gamma+\varepsilon_a\delta`$. Adding, $`2\varepsilon_b\alpha=2\varepsilon_a\delta`$. Since $`\varepsilon_b^2=1`$, $`\alpha=\varepsilon_a\varepsilon_b\delta`$, which is the claim. $`\square`$

**Claim 4 ($`\nu`$ is $`K`$-dominant for $`-l`$).** If $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$, then $`\nu_b\le\nu_a`$.

*Proof.* Here $`a\ne b`$, and $`\rho(E_{ab})v=0`$ because $`v`$ is $`K`$-highest. In $`\mathfrak{gl}_n`$, $`E_{ab}E_{ba}-E_{ba}E_{ab}=E_{aa}-E_{bb}`$. So by the bracket relation of the $`\mathfrak{gl}_n`$-module $`\rho`$,

```math
\rho(E_{ab})\rho(E_{ba})v=\rho(E_{ba})\rho(E_{ab})v+\rho(E_{aa}-E_{bb})v=(\nu_a-\nu_b)\,v.
```

Claim 3 with $`(a,b)`$ replaced by $`(b,a)`$, $`v'=v`$ and $`w'=\rho(E_{ba})v`$ gives, since $`\varepsilon_a\varepsilon_b=1`$,

```math
B\bigl(\iota\rho(E_{ba})v,\iota\rho(E_{ba})v\bigr)=B\bigl(\iota v,\iota\rho(E_{ab})\rho(E_{ba})v\bigr)=(\nu_a-\nu_b)\,B(\iota v,\iota v).
```

By Claim 2 the left side is real and $`\ge0`$. Also $`B(\iota v,\iota v)>0`$ because $`\iota(v)\ne0`$ (Step 0). Hence $`\nu_a-\nu_b\ge0`$. $`\square`$

In the notation of the cited results, Claim 4 says that $`\nu`$ is $`K`$-dominant for the order $`-l`$: $`\nu_j\le\nu_i`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`-l_i<-l_j`$. Moreover $`\nu\ne\Lambda`$: the zero vector lies in $`C_l`$ (every sum $`\sum_io_i\cdot0=0\le0`$), while $`\nu-\Lambda\notin C_l`$.

**Claim 5 (regularity).**

(a) $`dg`$ is $`\sigma`$-finite, and $`dk`$ is a probability measure on the compact metrizable group $`K`$. By [the left Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md), $`dg`$ is finite on compact sets. If $`g^*Jg=J`$, then $`|\det g|^2\det J=\det J`$ with $`\det J=\pm1`$, so $`\det g\ne0`$. Hence $`G=\{g\in M_n(\mathbb C):g^*Jg=J\}`$ is closed in $`M_n(\mathbb C)`$, and $`G=\bigcup_N\{g\in G:\|g\|\le N\}`$ is a countable union of compact sets of finite measure. $`G`$ and $`K`$ are second countable and metrizable, so the Borel $`\sigma`$-algebra of $`K\times G`$ is the product $`\sigma`$-algebra, and continuous functions on $`K\times G`$ are measurable for it.

(b) By [analyticity of the coefficient](grh_gap_analytic_at_ds_coeff.md), $`\psi_\lambda`$ (as a function on $`M_n(\mathbb C)`$) is analytic, hence continuous, at every point of $`G`$. So $`\psi_\lambda`$ is continuous on $`G`$. Since inversion is continuous on $`G`$, the functions $`g\mapsto\psi_\lambda(g^{-1})`$ and $`e_\lambda=\deg_\lambda\overline{\psi_\lambda}`$ are continuous on $`G`$. By [the inversion formula](grh_ds_coeff_inv.md), $`\psi_\lambda(g^{-1})=\overline{\psi_\lambda(g)}`$. Hence $`|\psi_\lambda(g^{-1})|=|\psi_\lambda(g)|`$ and

```math
e_\lambda(g)=\deg_\lambda\,\psi_\lambda(g^{-1})\qquad(g\in G).\qquad\text{(2)}
```

(c) $`\psi_\lambda`$ lies in the [module](../definitions/grh_ds_module.md) $`\mathcal U(\mathfrak g)\psi_\lambda`$, an intersection of subspaces each containing $`\psi_\lambda`$. So [integrability of that module against norm powers](grh_gap_integrable_norm_pow_smul.md), with $`C=0`$, shows that $`\psi_\lambda`$ is $`dg`$-integrable. By (b) and (a), $`g\mapsto\psi_\lambda(g^{-1})`$ is then also integrable, with $`\int_G|\psi_\lambda(g^{-1})|\,dg=\int_G|\psi_\lambda|\,dg=:I_\psi<\infty`$. Moreover, by [integrability of the kernel against norm powers](grh_gap_integrable_norm_pow_smul_ds_kernel.md) with $`C=A`$, the function $`g\mapsto e_\lambda(g)\|g\|^A`$ is integrable.

(d) $`m_\nu`$ is continuous on $`K`$, hence bounded there, say by $`M_\nu`$. For $`k\in K`$ we have $`\det k\ne0`$. So only the finitely many thresholds $`t`$ with $`\min(0,\min_i\nu_i)< t\le\max(0,\max_i\nu_i)`$ contribute factors different from $`1`$, and $`m_\nu(k)`$ is a fixed finite product of principal minors of $`k`$ divided by powers of $`\det k`$. These are polynomials in the entries of $`k`$ and the inverse of a nonvanishing polynomial.

(e) Fix $`w\in X`$ and put $`F(h)=B(w,\pi(h)\iota v)`$ for $`h\in G`$. The map $`F`$ is continuous, by strong continuity of $`\pi`$ and boundedness of $`B(w,\cdot)`$. By Claim 2 and invariance,

```math
|F(h)|^2\le B(w,w)\,B(\pi(h)\iota v,\pi(h)\iota v)=B(w,w)\,B(\iota v,\iota v),
```

so $`|F|\le M_F:=\bigl(B(w,w)B(\iota v,\iota v)\bigr)^{1/2}`$ on $`G`$.

**Claim 6 (the integrated representation as an integral).** For every $`x\in X`$, the function $`\Phi_x(g)=e_\lambda(g)\pi(g)x`$ is Bochner integrable on $`G`$, and $`\pi(e_\lambda)x=\int_G\Phi_x\,dg`$. Consequently, for every $`w\in X`$,

```math
B\bigl(w,\pi(e_\lambda)x\bigr)=\int_Ge_\lambda(g)\,B\bigl(w,\pi(g)x\bigr)\,dg.
```

*Proof.* $`\Phi_x`$ is continuous by Claim 5(b) and strong continuity. $`G`$ is second countable, so $`\Phi_x`$ is strongly measurable by [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md), part 1. The growth bound gives $`c`$ with $`\|\pi(g)\|\le c\|g\|^A`$, so $`\|\Phi_x(g)\|\le|c|\,|e_\lambda(g)|\,\|g\|^A\|x\|`$. This is integrable by Claim 5(c), so $`\Phi_x`$ is Bochner integrable (same result, part 2). The map $`x\mapsto\int\Phi_x`$ is complex-linear by linearity of $`\Phi_x`$ in $`x`$ and of the integral. By the norm inequality, $`\|\int\Phi_x\|\le\bigl(|c|\int_G|e_\lambda(g)|\|g\|^A\,dg\bigr)\|x\|`$. So it is a bounded operator, and by the definition of $`\pi(e_\lambda)`$ in the statement, $`\pi(e_\lambda)x=\int\Phi_x`$. The final formula follows by applying the bounded functional $`B(w,\cdot)`$, which [commutes with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md). $`\square`$

**Claim 7 ($`K`$-average of $`F`$).** For every $`h\in G`$,

```math
c_\nu\,F(h)=\int_K\overline{m_\nu(x)}\,F(hx)\,dx.
```

*Proof.* By Claim 1 with $`g=h^{-1}`$, $`F(hx)=B(w,\pi(h)\pi(x)\iota v)=B(\pi(h^{-1})w,\pi(x)\iota v)`$. Apply [averaging](grh_gap_integral_conj_weight_minors_smul.md) a $`K`$-highest vector against the conjugate weight minors to the continuous linear functional $`\varphi=B(\pi(h^{-1})w,\cdot)`$. Its hypotheses hold: $`l`$ has a gap, $`\pi`$ is unitary for $`B`$ with growth exponent $`A`$, $`\rho`$ is the derived action along $`\iota`$, $`\nu`$ is $`K`$-dominant for $`-l`$ (Claim 4), and $`v`$ is $`K`$-highest of weight $`\nu`$ for $`l`$. The lemma gives $`\int_K\overline{m_\nu(x)}\,F(hx)\,dx=c_\nu\,B(\pi(h^{-1})w,\iota v)`$, and $`B(\pi(h^{-1})w,\iota v)=B(w,\pi(h)\iota v)=F(h)`$ by Claim 1 again. $`\square`$

**Claim 8 (transfer to $`\psi_\lambda`$).**

```math
c_\nu\int_G\psi_\lambda(g^{-1})\,F(gy)\,dg=\int_G\Bigl(\int_K\overline{m_\nu(x)}\,\psi_\lambda(yxh^{-1})\,dx\Bigr)F(h)\,dh.
```

*Proof.* Let $`H(x,g)=\overline{m_\nu(x)}\,\psi_\lambda(g^{-1})\,F(gyx)`$ on $`K\times G`$. It is continuous (Claim 5), hence measurable. Also $`|H(x,g)|\le M_\nu M_F|\psi_\lambda(g^{-1})|`$. By [Tonelli](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) (both measures are $`\sigma`$-finite, Claim 5(a)), $`\int_{K\times G}|H|\le M_\nu M_FI_\psi<\infty`$, so $`H`$ is integrable. By Claim 7 with $`h=gy`$ and linearity of the integral, the left side equals $`\int_G\int_KH(x,g)\,dx\,dg`$. By [Fubini](../library/folland_real_analysis/assets/lib_fubini_tonelli.md), this is $`\int_K\int_GH(x,g)\,dg\,dx`$.

Fix $`x\in K`$ and let $`R(g)=gyx`$. It is a bijection of $`G`$ of the form $`g\mapsto agb`$ with $`a=1`$, $`b=yx\in G`$ and $`b^*Jb=J`$. So by [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) (with $`J'=J`$ and the scalar $`1`$), $`R`$ is measurable and $`R_*dg=dg`$. Put $`f_x(h)=\psi_\lambda(yxh^{-1})F(h)`$, a continuous function. Then $`f_x(R(g))=\psi_\lambda(yx(gyx)^{-1})F(gyx)=\psi_\lambda(g^{-1})F(gyx)`$, which is integrable in $`g`$. By [integration against an image measure](../library/halmos_measure_theory/assets/lib_integral_image_measure.md), part 2, $`f_x`$ is integrable and

```math
\int_G\psi_\lambda(g^{-1})F(gyx)\,dg=\int_G\psi_\lambda(yxh^{-1})F(h)\,dh.
```

The same result, part 1, applied to $`|\psi_\lambda(yxh^{-1})|`$, gives $`\int_G|\psi_\lambda(yxh^{-1})|\,dh=\int_G|\psi_\lambda(g^{-1})|\,dg=I_\psi`$. Hence the continuous function $`H'(x,h)=\overline{m_\nu(x)}\psi_\lambda(yxh^{-1})F(h)`$ on $`K\times G`$ satisfies $`\int_K\int_G|H'|\,dh\,dx\le M_\nu M_FI_\psi`$. By Tonelli it is integrable on $`K\times G`$. So far the left side equals $`\int_K\int_GH'(x,h)\,dh\,dx`$. By Fubini this is $`\int_G\int_KH'(x,h)\,dx\,dh`$, which is the right side. $`\square`$

**Conclusion.** For each $`h\in G`$, apply the $`K`$-average of $`\overline{m_\nu}`$ [against](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`\psi_\lambda`$ with the gap of $`l`$, the points $`x:=y`$ and $`b:=h^{-1}`$ of $`G`$, and the weight $`\nu`$. Here $`\nu`$ is $`K`$-dominant for $`-l`$ (Claim 4) and $`\nu-\Lambda\notin C_l`$, so $`\nu\ne\Lambda`$ (after Claim 4). The lemma gives

```math
\int_K\overline{m_\nu(x)}\,\psi_\lambda(yxh^{-1})\,dx=0 .
```

By Claim 8, $`c_\nu\int_G\psi_\lambda(g^{-1})F(gy)\,dg=0`$. By [positivity](grh_k_type_norm_sq_pos.md) of the $`K`$-type norm applied to the integer vector $`\nu`$, $`c_\nu>0`$, so $`\int_G\psi_\lambda(g^{-1})F(gy)\,dg=0`$. Finally, by Claim 6 with $`x=x_0`$, $`\pi(g)x_0=\pi(gy)\iota v`$, and (2),

```math
B(w,u)=\int_Ge_\lambda(g)\,F(gy)\,dg=\deg_\lambda\int_G\psi_\lambda(g^{-1})\,F(gy)\,dg=0 .
```

The constant $`\deg_\lambda`$ comes out of the integral of the integrable function $`g\mapsto e_\lambda(g)F(gy)`$. This proves $`(*)`$ for every $`w\in X`$, and by Step 0, $`\pi(e_\lambda)\bigl(\pi(y)\iota(v)\bigr)=0`$. $`\blacksquare`$

## Formalization

```lean
lemma integratedRep_eq_zero_of_notMem_rootCone {ν} (hv : l.IsKHighest ρ ν v) (q :
  ν - l.lowestKType ∉ l.rootCone) y : integratedRep π l.dsKernel (π y (ι v)) = 0 :=
```
