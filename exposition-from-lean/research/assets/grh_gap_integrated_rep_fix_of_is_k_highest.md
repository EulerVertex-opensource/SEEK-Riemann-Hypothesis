---
type: lemma
title: "A K-highest vector of lowest K-type and large Casimir eigenvalue is fixed by kernels reproducing the discrete-series kernel"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_inv, grh_ds_coeff_one, grh_formal_degree_pos, grh_casimir_k_eq_smul_of_mem_filtration, grh_gap_casimir_k_eq_smul, grh_gap_is_unitary_casimir_ge_ds_action, grh_is_k_highest_ds_generator, grh_gap_to_l2_spec, grh_mem_orthogonal_filtration_of_casimir_k, grh_gap_coeff_map_eq_zero, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_unitary_rep_2, grh_exp_u_2, grh_ds_kernel, grh_casimir_value, grh_lowest_k_type, grh_haar_u, grh_hc_param_has_gap, grh_ds_coeff, grh_ds_coeff_smooth, grh_formal_degree, grh_casimir_k_value, grh_is_unitary_casimir_ge, grh_filtration, grh_ds_module, grh_ds_action, grh_ds_generator]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "integratedRep_fix_of_isKHighest"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "185-190"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ with a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Let $`X`$ be a complex Banach space with a bounded sesquilinear form $`B`$, and let $`\pi\colon U(J_\varepsilon)\to\mathcal L(X)`$ be a monoid homomorphism that is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`A`$. Let $`M`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$ (a $`\mathbb C`$-linear map $`\rho\colon\mathrm{Mat}_{n\times n}(\mathbb C)\to\mathrm{End}_{\mathbb C}(M)`$ with $`\rho(YZ-ZY)=\rho(Y)\rho(Z)-\rho(Z)\rho(Y)`$), and let $`\iota\colon M\to X`$ be $`\mathbb C`$-linear, such that $`\rho`$ is the derivative of $`\pi`$ along $`\iota`$: for every $`Y`$ with $`Y^*J_\varepsilon+J_\varepsilon Y=0`$ and every $`u\in M`$, the map $`t\mapsto\pi(\exp(tY))\iota(u)`$, $`t\in\mathbb R`$, with $`\exp`$ the [exponential](../definitions/grh_exp_u_2.md) into $`U(J_\varepsilon)`$, is differentiable at $`t=0`$ with derivative $`\iota(\rho(Y)u)`$.

Let $`f\colon U(J_\varepsilon)\to\mathbb C`$ be such that $`g\mapsto f(g)\lVert g\rVert^A`$ is integrable for the [Haar measure](../definitions/grh_haar_u.md), $`\lVert g\rVert`$ being the operator norm of the matrix $`g`$, and such that for every $`g\in U(J_\varepsilon)`$

```math
\int_{U(J_\varepsilon)}f(y)\,e_\lambda(y^{-1}g)\,dy=e_\lambda(g),
```

where $`e_\lambda`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md). Let $`v\in M`$ be $`K`$-highest of weight $`\Lambda`$, the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$: $`\rho(E_{aa})v=\Lambda_a v`$ for every $`a\in n`$, and $`\rho(E_{ab})v=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. Let $`c\in\mathbb R`$ satisfy

```math
\iota(\Omega v)=c\,\iota(v),\qquad \Omega=\sum_{a\in n}\sum_{b\in n}\rho(E_{ab})\,\rho(E_{ba}),\qquad \mathrm{cas}(l)\le c,
```

with $`\mathrm{cas}(l)`$ the [Casimir value](../definitions/grh_casimir_value.md). Then $`\pi(f)\,\iota(v)=\iota(v)`$, where $`\pi(f)`$ is the integrated operator: the bounded operator $`x\mapsto\int_{U(J_\varepsilon)}f(g)\,\pi(g)x\,dg`$ (Bochner integral) when this map is a bounded operator.

## Proof

**Notation.** Put $`G=U(J_\varepsilon)`$ with its [Haar measure](../definitions/grh_haar_u.md) $`dg`$, and let $`\mathfrak u=\{Y:Y^*J_\varepsilon+J_\varepsilon Y=0\}`$ be its Lie algebra. Let $`\psi=\psi_\lambda`$ be the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) restricted to $`G`$, and let $`\deg=\deg_\lambda`$ be the [formal degree](../definitions/grh_formal_degree.md). Thus $`e_\lambda=\deg\cdot\overline\psi`$ by the definition of the [discrete-series kernel](../definitions/grh_ds_kernel.md). The large-gap hypothesis says that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h_0=500|n|^3+A`$; in particular $`l`$ is injective. We write $`E_{ab}`$ also for $`\rho(E_{ab})`$, and we set

```math
x_0=\iota(v)\in X,\qquad \beta=B(x_0,x_0).
```

Steps 2 to 8 prove the rigidity identity $`B(x_0,\pi(g)x_0)=\beta\,\psi(g)`$. Step 9 deduces the claim from it.

**Step 1 (the integrated operator).** For $`g\in G`$ the matrix $`g`$ is invertible and $`n\neq\emptyset`$, so $`\lVert g\rVert>0`$. Choose $`c_\pi`$ with $`\lVert\pi(g)\rVert\le c_\pi\lVert g\rVert^A`$ for all $`g`$, and put $`C=\max(c_\pi,0)`$. Let $`\varphi(g)=f(g)\lVert g\rVert^A`$, which is integrable by hypothesis.

Since $`g\mapsto\lVert g\rVert^{-A}`$ is continuous on $`G`$, the function $`f=\varphi\cdot\lVert\cdot\rVert^{-A}`$ is strongly measurable. Fix $`x\in X`$. The map $`g\mapsto\pi(g)x`$ is continuous by strong continuity, and $`G`$ is second countable as a subspace of the matrices. So $`g\mapsto f(g)\pi(g)x`$ is strongly measurable, by part 1 of [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md). Moreover

```math
\lVert f(g)\pi(g)x\rVert\le C\,|\varphi(g)|\,\lVert x\rVert,
```

which is integrable. By part 2 of the same result, $`g\mapsto f(g)\pi(g)x`$ is Bochner integrable. Since $`X`$ is complete, $`Tx:=\int_Gf(g)\pi(g)x\,dg`$ is defined. It is linear in $`x`$ by linearity of the integral, and it satisfies $`\lVert Tx\rVert\le C\lVert\varphi\rVert_{L^1}\lVert x\rVert`$. So $`T`$ is a bounded operator, and by definition $`\pi(f)=T`$. By [the commutation of bounded operators with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md), for every bounded $`\mathbb C`$-linear functional $`\Phi`$ on $`X`$ the function $`g\mapsto f(g)\Phi(\pi(g)x)`$ is integrable and

```math
\Phi(\pi(f)x)=\int_Gf(g)\,\Phi(\pi(g)x)\,dg. \qquad\text{(1.1)}
```

**Step 2 (the form $`B`$ as an inner product).** By the [definition of a unitary representation](../definitions/grh_is_unitary_rep_2.md), $`B`$ is conjugate-linear in the first variable and linear in the second. It is also bounded, hermitian ($`\overline{B(x,y)}=B(y,x)`$), positive definite ($`\mathrm{Re}B(x,x)>0`$ for $`x\neq0`$) and $`\pi`$-invariant. Hermitian symmetry makes $`B(x,x)`$ real, so $`B(x,x)>0`$ for $`x\ne0`$. Hence $`B`$ is a complex inner product on $`X`$, conjugate-linear in the first slot. Write $`\lVert x\rVert_B=B(x,x)^{1/2}`$; we have the Cauchy–Schwarz inequality $`|B(x,y)|\le\lVert x\rVert_B\lVert y\rVert_B`$. Since $`\pi`$ is a monoid homomorphism, $`\pi(g^{-1})\pi(g)=\pi(1)=\mathrm{id}`$. Invariance therefore gives $`\lVert\pi(g)y\rVert_B=\lVert y\rVert_B`$ and

```math
B(x,\pi(g)y)=B(\pi(g^{-1})x,\pi(g^{-1})\pi(g)y)=B(\pi(g^{-1})x,y),\qquad B(\pi(g)x,y)=B(x,\pi(g^{-1})y). \qquad\text{(2.1)}
```

For fixed $`x`$ the map $`B(x,\cdot)`$ is a bounded $`\mathbb C`$-linear functional on $`X`$. For fixed $`y`$ the map $`B(\cdot,y)`$ is bounded and $`\mathbb R`$-linear.

**Step 3 (adjointness of the $`E_{ab}`$).** *Claim:* for all $`a,b\in n`$ and $`u,w\in M`$,

```math
B(\iota(E_{ab}u),\iota w)=\varepsilon_a\varepsilon_b\,B(\iota u,\iota(E_{ba}w)). \qquad\text{(3.1)}
```

(a) First we show that $`B(\iota(\rho(Y)u),\iota w)=-B(\iota u,\iota(\rho(Y)w))`$ for $`Y\in\mathfrak u`$. By (2.1) with $`g=\exp(tY)`$ and $`\exp(tY)^{-1}=\exp(t(-Y))`$,

```math
B(\pi(\exp tY)\iota u,\iota w)=B(\iota u,\pi(\exp(t(-Y)))\iota w)\qquad(t\in\mathbb R).
```

Differentiate at $`t=0`$. By the derived-action hypothesis, $`t\mapsto\pi(\exp tY)\iota u`$ has derivative $`\iota(\rho(Y)u)`$. Since $`B(\cdot,\iota w)`$ is bounded and $`\mathbb R`$-linear, the left side has derivative $`B(\iota(\rho(Y)u),\iota w)`$. Since $`-Y\in\mathfrak u`$, the curve $`t\mapsto\pi(\exp(t(-Y)))\iota w`$ has derivative $`\iota(\rho(-Y)w)=-\iota(\rho(Y)w)`$. Applying the bounded linear functional $`B(\iota u,\cdot)`$, the right side has derivative $`-B(\iota u,\iota(\rho(Y)w))`$. Derivatives are unique, so the two agree.

(b) Now fix $`a,b`$ and $`z\in\mathbb C`$, and let $`Y_z=z\varepsilon_bE_{ab}-\bar z\varepsilon_aE_{ba}`$ (matrix units). We check $`Y_z\in\mathfrak u`$, using $`J_\varepsilon E_{cd}=\varepsilon_cE_{cd}`$, $`E_{cd}J_\varepsilon=\varepsilon_dE_{cd}`$ and $`Y_z^*=\bar z\varepsilon_bE_{ba}-z\varepsilon_aE_{ab}`$:

```math
Y_z^*J_\varepsilon+J_\varepsilon Y_z=\bar z\varepsilon_a\varepsilon_bE_{ba}-z\varepsilon_a\varepsilon_bE_{ab}+z\varepsilon_a\varepsilon_bE_{ab}-\bar z\varepsilon_a\varepsilon_bE_{ba}=0 .
```

Put $`\alpha_1=B(\iota(E_{ab}u),\iota w)`$, $`\alpha_2=B(\iota(E_{ba}u),\iota w)`$, $`\alpha_3=B(\iota u,\iota(E_{ab}w))`$ and $`\alpha_4=B(\iota u,\iota(E_{ba}w))`$. Since $`\rho(Y_z)=z\varepsilon_bE_{ab}-\bar z\varepsilon_aE_{ba}`$ and $`B`$ is conjugate-linear in its first slot, (a) reads

```math
\bar z\varepsilon_b\alpha_1-z\varepsilon_a\alpha_2=-z\varepsilon_b\alpha_3+\bar z\varepsilon_a\alpha_4 .
```

For $`z=1`$ this gives $`\varepsilon_b\alpha_1-\varepsilon_a\alpha_2=-\varepsilon_b\alpha_3+\varepsilon_a\alpha_4`$. For $`z=i`$, after multiplying by $`i`$, it gives $`\varepsilon_b\alpha_1+\varepsilon_a\alpha_2=\varepsilon_b\alpha_3+\varepsilon_a\alpha_4`$. Adding the two equations gives $`\varepsilon_b\alpha_1=\varepsilon_a\alpha_4`$. Multiplying by $`\varepsilon_b=\varepsilon_b^{-1}`$ gives $`\alpha_1=\varepsilon_a\varepsilon_b\alpha_4`$, which is (3.1). The case $`a=b`$ is included.

**Step 4 (the module $`V`$ generated by $`x_0`$).** (a) *$`\ker\iota`$ is $`\rho`$-stable.* Let $`\iota(u)=0`$, let $`Y`$ be a matrix, and put $`y=\iota(\rho(Y)u)`$. Write $`\rho(Y)=\sum_{a,b}Y_{ab}E_{ab}`$. By (3.1),

```math
B(y,y)=\sum_{a,b}\overline{Y_{ab}}\,B(\iota(E_{ab}u),y)=\sum_{a,b}\overline{Y_{ab}}\,\varepsilon_a\varepsilon_b\,B(\iota u,\iota(E_{ba}\rho(Y)u))=0,
```

so $`y=0`$ by Step 2.

(b) Let $`N=\iota(M)\subseteq X`$. By (a), $`\sigma(Y)\iota(u):=\iota(\rho(Y)u)`$ is well defined. It is linear in $`Y`$ and in the vector, and it satisfies $`\sigma(YZ-ZY)=\sigma(Y)\sigma(Z)-\sigma(Z)\sigma(Y)`$ because $`\rho`$ does. So $`\sigma`$ is a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`N`$. Write $`\sigma_{ab}=\sigma(E_{ab})`$.

(c) Let $`V\subseteq N`$ be the zeroth step of the [filtration](../definitions/grh_filtration.md) of $`(\sigma,\mathbf 1,x_0)`$, where $`\mathbf 1`$ is the constant sign function. Thus $`V`$ is the least subspace of $`N`$ that contains $`x_0`$ and is stable under every $`\sigma_{ab}`$. It is stable under every $`\sigma(Y)=\sum Y_{ab}\sigma_{ab}`$, so $`\sigma`$ restricts to a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`V`$, still written $`\sigma`$. We give $`V`$ the inner product $`B`$. Every $`y\in V`$ has the form $`y=\iota(u)`$ with $`u\in M`$.

(d) *Adjointness on $`V`$.* For $`y=\iota u`$ and $`y'=\iota w`$ in $`V`$, (3.1) gives $`B(\sigma_{ab}y,y')=\varepsilon_a\varepsilon_bB(y,\sigma_{ba}y')`$.

(e) *Casimir bound on $`V`$.* Put $`\Omega_\sigma=\sum_{a,b}\sigma_{ab}\sigma_{ba}`$, the compact Casimir endomorphism of $`(N,\sigma)`$ for the constant sign function. Then $`\Omega_\sigma x_0=\iota(\Omega v)=c\,x_0`$. By [the propagation of compact Casimir eigenvalues along](../assets/grh_casimir_k_eq_smul_of_mem_filtration.md) $`M_0`$, applied to $`(N,\sigma)`$ with signs $`\mathbf 1`$, we get $`\Omega_\sigma y=c\,y`$ for every $`y\in V`$. Since $`c`$ is real and $`c\ge\mathrm{cas}(l)`$,

```math
\mathrm{Re}B(y,\Omega_\sigma y)=c\lVert y\rVert_B^2\ge\mathrm{cas}(l)\lVert y\rVert_B^2\qquad(y\in V).
```

With (d), this says that $`(V,\sigma)`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$ for $`\varepsilon`$.

(f) *$`x_0`$ is $`K`$-highest of weight $`\Lambda`$ in $`V`$.* Indeed $`\sigma_{aa}x_0=\iota(E_{aa}v)=\Lambda_ax_0`$, and $`\sigma_{ab}x_0=\iota(E_{ab}v)=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$.

**Step 5 (the model module $`D_\lambda`$).** Let $`D=D_\lambda=\mathcal U(\mathfrak g)\psi`$ be the [module generated by the Flensted–Jensen coefficient](../definitions/grh_ds_module.md), with [action](../definitions/grh_ds_action.md) $`dR`$, [generator](../definitions/grh_ds_generator.md) $`\psi`$, and inner product $`\langle y,z\rangle_D=\deg\int_G\overline{y(g)}z(g)\,dg`$.

(a) By [the unitarity of the discrete-series module](../assets/grh_gap_is_unitary_casimir_ge_ds_action.md), $`(D,dR)`$ is infinitesimally unitary with Casimir bounded below by $`\mathrm{cas}(l)`$ for $`\varepsilon`$. Moreover $`\lVert\psi\rVert_D=1`$ and $`|z(g)|\le\lVert z\rVert_D`$ for all $`z\in D`$ and $`g\in G`$.

(b) $`\langle\psi,z\rangle_D=z(1)`$ for $`z\in D`$. Let $`\iota_D`$ and $`R`$ be as in the $`L^2`$ [realization](../assets/grh_gap_to_l2_spec.md) of $`D_\lambda`$. Part 3 there with $`x=1`$ gives $`\langle\iota_D\psi,R(1)\iota_Dz\rangle=\deg\int_Gz(g)\overline{\psi(g)}\,dg=\langle\psi,z\rangle_D`$. Part 2 with $`g=1`$ gives $`\langle\iota_D\psi,R(1)\iota_Dz\rangle=z(1)`$.

(c) By the $`K`$-highest [property of the generator](../assets/grh_is_k_highest_ds_generator.md), $`\psi`$ is $`K`$-highest of weight $`\Lambda`$ for $`dR`$. (The weight there is given by the explicit formula of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type.)

(d) *Derivatives along curves.* Let $`z\in D`$, $`g\in G`$, $`Y\in\mathfrak u`$ and $`t_0\in\mathbb R`$. We claim that $`t\mapsto z(g\exp tY)`$ has derivative $`(dR(Y)z)(g\exp t_0Y)`$ at $`t_0`$. As an element of $`C^\infty(U(J_\varepsilon),\mathbb C)`$, $`z`$ is the restriction of a real-$`C^\infty`$ function $`Z`$ on all matrices. The curve $`t\mapsto g\exp(tY)`$ is smooth, so $`t\mapsto z(g\exp tY)=Z(g\exp tY)`$ is differentiable. Put $`g'=g\exp(t_0Y)`$. Since $`t_0Y`$ and $`sY`$ commute, $`g\exp((t_0+s)Y)=g'\exp(sY)`$. Hence the derivative at $`t_0`$ equals $`\frac{d}{ds}z(g'\exp sY)|_{s=0}=(dR(Y)z)(g')`$, by the definition of $`dR`$ on $`\mathfrak u`$.

**Step 6 (the sum $`P=V\oplus D`$).** Let $`P=V\times D`$ with the inner product $`\langle(y,z),(y',z')\rangle=B(y,y')+\langle z,z'\rangle_D`$, so $`\lVert(y,z)\rVert^2=\lVert y\rVert_B^2+\lVert z\rVert_D^2`$. Let $`\tau(Y)(y,z)=(\sigma(Y)y,dR(Y)z)`$; this is a $`\mathfrak{gl}_n(\mathbb C)`$-module structure, since the commutator identity holds in each component. The adjointness identity holds in each component (Steps 4d and 5a), so it holds for $`\tau`$. The Casimir of $`\tau`$ is $`\Omega_\tau(y,z)=(\Omega_\sigma y,\Omega_Dz)`$, so

```math
\mathrm{Re}\langle(y,z),\Omega_\tau(y,z)\rangle=\mathrm{Re}B(y,\Omega_\sigma y)+\mathrm{Re}\langle z,\Omega_Dz\rangle_D\ge\mathrm{cas}(l)\bigl(\lVert y\rVert_B^2+\lVert z\rVert_D^2\bigr).
```

Hence $`(P,\tau)`$ is infinitesimally unitary with Casimir bounded below by $`\mathrm{cas}(l)`$ for $`\varepsilon`$. For every $`t\in\mathbb C`$, the vector $`p_t=(x_0,t\psi)`$ is $`K`$-highest of weight $`\Lambda`$ for $`\tau`$, by Steps 4f and 5c applied componentwise.

**Step 7 (an orthogonality).** The number $`\beta`$ is real. Put $`p=p_1=(x_0,\psi)`$ and $`a=p_{-\beta}=(x_0,-\beta\psi)`$, and let $`(P_s)_{s\in\mathbb N}`$ be the filtration of $`(\tau,\varepsilon,p)`$.

(7a) *Claim.* Let $`N'`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\tau'`$, and let $`p'\in N'`$ be $`K`$-highest of some weight $`\nu`$ for the injective $`l`$. Let $`T\subseteq N'`$ be a subspace with $`p'\in T`$ and with $`\tau'_{cd}T\subseteq T`$ whenever $`\varepsilon_c=\varepsilon_d`$ and $`l_c< l_d`$. Then $`N'_0\subseteq T`$, where $`N'_0`$ is the zeroth step of the filtration of $`(\tau',\varepsilon,p')`$.

*Proof.* Call a pair $`(c,d)`$ compact if $`\varepsilon_c=\varepsilon_d`$. Call it lowering if moreover $`l_c< l_d`$. Let $`\mathcal T`$ be the set of subspaces that contain $`p'`$ and are stable under all lowering $`\tau'_{cd}`$, and let $`S=\bigcap\mathcal T`$. Then $`p'\in S\subseteq T`$. It suffices to show that $`S`$ is stable under every compact $`\tau'_{ab}`$, because then $`N'_0\subseteq S`$ by minimality of $`N'_0`$.

Fix $`T'\in\mathcal T`$ and put $`T''=\{u\in N':\tau'_{cd}u\in T'\text{ for all compact }(c,d)\}`$, a subspace. We show $`T''\in\mathcal T`$.

- $`p'\in T''`$. Let $`(c,d)`$ be compact. If $`c=d`$, then $`\tau'_{cc}p'=\nu_cp'\in T'`$. If $`c\ne d`$, then $`l_c\ne l_d`$ by injectivity. If $`l_c< l_d`$, then $`\tau'_{cd}p'\in T'`$ because $`T'`$ is stable under lowering operators. If $`l_c>l_d`$, then $`\tau'_{cd}p'=0`$ because $`p'`$ is $`K`$-highest.
- $`T''`$ is stable under lowering operators. Let $`u\in T''`$, let $`(e,f)`$ be lowering and let $`(c,d)`$ be compact. Then

```math
\tau'_{cd}\tau'_{ef}u=\tau'_{ef}\tau'_{cd}u+\delta_{de}\tau'_{cf}u-\delta_{fc}\tau'_{ed}u .
```

The first term lies in $`T'`$, because $`\tau'_{cd}u\in T'`$ and $`T'`$ is stable under $`\tau'_{ef}`$. If $`d=e`$, then $`\varepsilon_c=\varepsilon_d=\varepsilon_e=\varepsilon_f`$, so $`(c,f)`$ is compact and $`\tau'_{cf}u\in T'`$. If $`f=c`$, then $`(e,d)`$ is compact likewise. So $`\tau'_{cd}\tau'_{ef}u\in T'`$.

Hence $`S\subseteq T''`$. So for $`y\in S`$ and compact $`(a,b)`$ we get $`\tau'_{ab}y\in T'`$. As $`T'\in\mathcal T`$ was arbitrary, $`\tau'_{ab}y\in S`$. $`\square`$

(7b) Let $`T=\{w\in P:\langle a,w\rangle=0\}`$. For $`w\in T`$ and lowering $`(c,d)`$, we have $`\langle\tau_{dc}a,w\rangle=\varepsilon_d\varepsilon_c\langle a,\tau_{cd}w\rangle`$ by adjointness. Here $`\tau_{dc}a=0`$, because $`a`$ is $`K`$-highest, $`\varepsilon_d=\varepsilon_c`$ and $`l_c< l_d`$. So $`\langle a,\tau_{cd}w\rangle=0`$. Also, since $`\beta`$ is real and $`\lVert\psi\rVert_D=1`$,

```math
\langle a,p\rangle=B(x_0,x_0)+\langle-\beta\psi,\psi\rangle_D=\beta-\beta\lVert\psi\rVert_D^2=0 .
```

By (7a), applied with $`N'=P`$, $`p'=p`$ and $`\nu=\Lambda`$, we get $`P_0\subseteq T`$, that is, $`a\in P_0^\perp`$.

(7c) The vector $`a`$ is $`K`$-highest of weight $`\Lambda`$. By [the compact Casimir](../assets/grh_gap_casimir_k_eq_smul.md) on $`K`$-highest vectors, $`\tau(\mathrm{Cas}_{\mathfrak k})a=C\,a`$ with $`C=\mathrm{cas}_{\mathfrak k,l}(\Lambda)`$, the [compact Casimir value](../definitions/grh_casimir_k_value.md). We apply [the propagation of orthogonality along the filtration](../assets/grh_mem_orthogonal_filtration_of_casimir_k.md) to $`H=P`$, $`\rho=\tau`$, $`x=p`$, $`\theta=C`$, $`s=0`$ and the vector $`a`$. Its hypotheses hold: $`l`$ has a large gap relative to $`A`$; $`(P,\tau)`$ is infinitesimally unitary with Casimir $`\ge\mathrm{cas}(l)`$ (Step 6); $`p`$ is $`K`$-highest of weight $`\Lambda`$; $`\tau(\mathrm{Cas}_{\mathfrak k})a=\theta a`$ with $`\theta-C=0\le s`$; and $`a\in P_0^\perp`$. Hence $`\langle a,w\rangle=0`$ for every $`w\in P_t`$ and every $`t\in\mathbb N`$.

**Step 8 (the rigidity identity).** For $`g\in G`$ define the linear functional $`c_g`$ on $`P`$ by

```math
c_g(y,z)=B(x_0,\pi(g)y)-\beta\,z(g).
```

We verify the hypotheses of [the vanishing of bounded coefficient maps](../assets/grh_gap_coeff_map_eq_zero.md) for $`H=P`$, $`\rho=\tau`$, $`x=p`$ (of weight $`\nu=\Lambda`$) and $`h=h_0`$.

- (i) $`l`$ has gap $`h_0`$, $`(P,\tau)`$ is infinitesimally unitary with Casimir $`\ge\mathrm{cas}(l)`$, and $`p`$ is $`K`$-highest (Step 6).
- (ii) *Coefficient map.* Fix $`g\in G`$, $`Y\in\mathfrak u`$, $`(y,z)\in P`$ and $`t_0\in\mathbb R`$, and put $`g'=g\exp(t_0Y)`$. Then $`g\exp(tY)=g'\exp((t-t_0)Y)`$. Write $`y=\iota(u)`$, so that $`\pi(g\exp tY)y=\pi(g')\,\pi(\exp((t-t_0)Y))\iota(u)`$. By the derived-action hypothesis, $`t\mapsto\pi(\exp((t-t_0)Y))\iota(u)`$ has derivative $`\iota(\rho(Y)u)=\sigma(Y)y`$ at $`t_0`$. Applying the bounded linear functional $`B(x_0,\pi(g')\,\cdot\,)`$, the function $`t\mapsto B(x_0,\pi(g\exp tY)y)`$ has derivative $`B(x_0,\pi(g')\sigma(Y)y)`$ at $`t_0`$. By Step 5d, $`t\mapsto z(g\exp tY)`$ has derivative $`(dR(Y)z)(g')`$ at $`t_0`$. Hence $`t\mapsto c_{g\exp(tY)}(y,z)`$ has derivative $`c_{g'}(\tau(Y)(y,z))=c_{g\exp(t_0Y)}(\tau(Y)(y,z))`$ at $`t_0`$.
- (iii) *Bound.* By Cauchy–Schwarz, Step 2 and Step 5a,

```math
|c_g(y,z)|\le\lVert x_0\rVert_B\lVert\pi(g)y\rVert_B+\beta|z(g)|\le\lVert x_0\rVert_B\lVert y\rVert_B+\lVert x_0\rVert_B^2\lVert z\rVert_D\le D'\lVert(y,z)\rVert,
```

with $`D'=\lVert x_0\rVert_B+\lVert x_0\rVert_B^2`$.
- (iv) *Vanishing of $`c_1`$ on the filtration.* Since $`\pi(1)=\mathrm{id}`$, $`\beta`$ is real and Step 5b holds, $`c_1(y,z)=B(x_0,y)-\beta z(1)=B(x_0,y)+\langle-\beta\psi,z\rangle_D=\langle a,(y,z)\rangle`$. By (7c), $`c_1`$ vanishes on every $`P_s`$.

The cited result gives $`c_g(p)=0`$ for all $`g`$, that is,

```math
B(x_0,\pi(g)x_0)=\beta\,\psi(g)\qquad(g\in G). \qquad\text{(8.1)}
```

**Step 9 (conclusion).** If $`x_0=0`$, then $`\pi(f)x_0=0=x_0`$. Assume $`x_0\ne0`$, so $`\beta>0`$.

(9a) Fix $`h\in G`$. By (1.1) with $`\Phi=B(\pi(h)x_0,\cdot)`$, the function $`g\mapsto f(g)B(\pi(h)x_0,\pi(g)x_0)`$ is integrable with integral $`B(\pi(h)x_0,\pi(f)x_0)`$. By invariance and (8.1),

```math
B(\pi(h)x_0,\pi(g)x_0)=B(\pi(h^{-1})\pi(h)x_0,\pi(h^{-1})\pi(g)x_0)=B(x_0,\pi(h^{-1}g)x_0)=\beta\,\psi(h^{-1}g).
```

Since $`\beta\ne0`$, the function $`g\mapsto f(g)\psi(h^{-1}g)`$ is integrable, and $`B(\pi(h)x_0,\pi(f)x_0)=\beta\int_Gf(g)\psi(h^{-1}g)\,dg`$.

(9b) By [the inversion symmetry](../assets/grh_ds_coeff_inv.md) of $`\psi_\lambda`$, whose hypotheses are contained in the gap condition, $`\psi(k^{-1})=\overline{\psi(k)}`$ for $`k\in G`$. Hence

```math
e_\lambda(y^{-1}h)=\deg\,\overline{\psi(y^{-1}h)}=\deg\,\psi(h^{-1}y),\qquad e_\lambda(h)=\deg\,\psi(h^{-1}).
```

The reproducing hypothesis at $`g=h`$ therefore reads $`\int_Gf(y)\deg\,\psi(h^{-1}y)\,dy=\deg\,\psi(h^{-1})`$, with an integrable integrand by (9a). By [the positivity of the formal degree](../assets/grh_formal_degree_pos.md), $`\deg>0`$, so

```math
\int_Gf(y)\,\psi(h^{-1}y)\,dy=\psi(h^{-1})\qquad(h\in G). \qquad\text{(9.1)}
```

For $`h=1`$, [the normalization](../assets/grh_ds_coeff_one.md) $`\psi_\lambda(1)=1`$ gives $`\int_Gf\psi=1`$.

(9c) By (9a) and (9.1), $`B(\pi(h)x_0,\pi(f)x_0)=\beta\psi(h^{-1})`$. In particular $`B(x_0,\pi(f)x_0)=\beta`$. By hermitian symmetry, the reality of $`\beta`$ and $`\overline{\psi(h^{-1})}=\psi(h)`$,

```math
B(\pi(f)x_0,\pi(h)x_0)=\beta\,\psi(h)\qquad(h\in G),
```

and in particular $`B(\pi(f)x_0,x_0)=\beta`$. Now apply (1.1) with $`\Phi=B(\pi(f)x_0,\cdot)`$:

```math
B(\pi(f)x_0,\pi(f)x_0)=\int_Gf(h)\,\beta\,\psi(h)\,dh=\beta .
```

(9d) Let $`w=\pi(f)x_0-x_0`$. By sesquilinearity,

```math
B(w,w)=B(\pi(f)x_0,\pi(f)x_0)-B(\pi(f)x_0,x_0)-B(x_0,\pi(f)x_0)+B(x_0,x_0)=\beta-\beta-\beta+\beta=0 .
```

By positive definiteness (Step 2), $`w=0`$, that is, $`\pi(f)\,\iota(v)=\iota(v)`$. $`\blacksquare`$

## Formalization

```lean
lemma integratedRep_fix_of_isKHighest (hr : ∀ g, ∫ y, f y * l.dsKernel (y⁻¹ * g) = l.dsKernel g) :
  integratedRep π f (ι v) = ι v := by
```
