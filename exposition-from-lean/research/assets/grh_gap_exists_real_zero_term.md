---
type: lemma
title: "The zero term of an adapted element factors through the real vacuum projection"
status: draft
source:
  kind: note
depends_on: [grh_gap_omega_proj_real_of_is_mixed_law, grh_integrated_real_heis_op, grh_space_omega_u3f1, grh_map_eq_integral, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_space_omega, grh_integrated, grh_proj_real, grh_u1d4ae, grh_space_u3f1, grh_adelic_heis, grh_g_mat, grh_std_form_2, grh_real_vec_2, grh_real_signs, grh_real_heis, grh_real_heis_op, grh_vac_vector, grh_is_vacuum_model, grh_is_vacuum_heis_rep, grh_heisenberg_rep]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.exists_real_zeroTerm"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "395-405"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with adelic frames $`\tilde\ell,\tilde k,\tilde\iota`$. Let $`T\colon\mathbb A_E^p\to\mathcal L(\mathcal S(V),\mathcal S(V_0))`$ be a family of bounded complex-linear maps between the [adelic Banach spaces](../definitions/grh_u1d4ae.md) that obeys the law of a mixed model: for all $`x\in\mathbb A_E^p`$, all adelic vectors $`y`$ of $`V`$ and all $`f\in\mathcal S(V)`$,

```math
T(x)\bigl(\varrho_V(y)f\bigr)=\beta_1(2x+a,\,b)\;\varrho_{V_0}(w)\bigl(T(x+a)f\bigr),
```

where $`a,b\in\mathbb A_E^p`$ and the adelic vector $`w`$ of $`V_0`$ are the coordinates of $`y`$ with respect to the adelic frames of $`D`$, so that $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$, the operators $`\varrho_V(y)`$ and $`\varrho_{V_0}(w)`$ are the [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\beta_1`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,1}`$ on $`\mathbb A_E^p`$ with all signs $`1`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) and $`t\in\mathrm{GL}_p(\mathbb A_E)`$ be such that the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). Then there is a bounded complex-linear map $`L`$ from the archimedean vacuum model of $`V`$ to that of $`V_0`$ such that for every $`v`$ in the archimedean model of $`V`$ and every $`f\in\mathcal S(V)`$,

```math
T(0)\Bigl(\omega_V(g)\bigl(I_V(v)f\bigr)\Bigr)=I_{V_0}(Lv)\Bigl(T(0)\bigl(\omega_V(g)(P^\infty_Vf)\bigr)\Bigr),
```

where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md), $`I_V`$ and $`I_{V_0}`$ are the [integrated archimedean Heisenberg actions](../definitions/grh_integrated.md), and $`P^\infty_V`$ is the [real vacuum projection](../definitions/grh_proj_real.md).

## Proof

**Notation.** Put $`Q=V_E^\infty\times n`$ and $`Q_0=V_E^\infty\times n_0`$. Let $`\varepsilon\colon Q\to\mathbb Z^\times`$ and $`\varepsilon_0\colon Q_0\to\mathbb Z^\times`$ be the [real sign functions](../definitions/grh_real_signs.md), $`\varepsilon(\tau,i)=s(i)`$ and $`\varepsilon_0(\tau,i)=s_0(i)`$. The archimedean vacuum models of $`V`$ and $`V_0`$ are the [Fock spaces](../definitions/grh_vac_vector.md) $`\mathcal F_\varepsilon`$ on $`\mathbb C^Q`$ and $`\mathcal F_{\varepsilon_0}`$ on $`\mathbb C^{Q_0}`$. These are the [vacuum models](../definitions/grh_is_vacuum_model.md) of the [Heisenberg data](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ and $`\mathrm{Heis}_{\varepsilon_0}`$, for the measure $`\mu=\pi^{-|Q|}\,d\lambda`$ (resp. $`\mu_0=\pi^{-|Q_0|}\,d\lambda`$) and the Gaussian vacuum. Write $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ and $`\varphi^\circ_{\varepsilon_0}\in\mathcal F_{\varepsilon_0}`$ for the [Gaussian vacuum vectors](../definitions/grh_vac_vector.md), and $`\varrho_\varepsilon(y)`$, $`\varrho_{\varepsilon_0}(y)`$ for the [Fock Heisenberg operators](../definitions/grh_real_heis_op.md). Let $`\lambda_\infty`$ be the [archimedean scaling map](../definitions/grh_real_vec_2.md). By the definitions of the [integrated action](../definitions/grh_integrated.md) and of the [real vacuum projection](../definitions/grh_proj_real.md), $`P^\infty_V=I_V(\varphi^\circ_\varepsilon)`$ and $`P^\infty_{V_0}=I_{V_0}(\varphi^\circ_{\varepsilon_0})`$. Write $`J_{s,\mathbb A}`$ and $`J_{s_0,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md), $`x`$ and $`x_0`$ for the adelic points of $`V`$ and $`V_0`$, and $`J,J_0`$ for their Gram matrices. Then $`\tilde\ell=x^{-1}l_{\mathbb A}`$, $`\tilde k=x^{-1}k_{\mathbb A}`$ and $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$ are the adelic frames of $`D`$, as in the [adelic frame](../definitions/grh_frame_at.md). We write $`g`$ also for its [adelic matrix](../definitions/grh_g_mat.md).

**Claim 1 (coordinates are given by matrices).** Put
```math
C_\ell=\tilde k^{H}J_{s,\mathbb A},\qquad C_k=\tilde\ell^{H}J_{s,\mathbb A},\qquad C_\iota=J_{s_0,\mathbb A}\,\tilde\iota^{H}J_{s,\mathbb A}.
```
Every $`y\in\mathbb A_E^n`$ satisfies $`y=\tilde\ell\,C_\ell y+\tilde\iota\,C_\iota y+\tilde k\,C_k y`$. Conversely, if $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$, then $`a=C_\ell y`$, $`w=C_\iota y`$ and $`b=C_k y`$. So the coordinates of $`y`$ with respect to the adelic frames of $`D`$ are $`(C_\ell y,C_\iota y,C_ky)`$. In particular they depend $`\mathbb A_E`$-linearly and continuously on $`y`$.

*Proof.* From $`x^{H}J_{\mathbb A}x=J_{s,\mathbb A}`$ we get $`J_{\mathbb A}=x^{-H}J_{s,\mathbb A}x^{-1}`$. Also $`(M_{\mathbb A})^{H}=(M^{H})_{\mathbb A}`$ for matrices $`M`$ over $`E`$, since the adelic involution restricts to CM conjugation. Hence $`\tilde u^{H}J_{s,\mathbb A}\tilde v=(u^{H}Jv)_{\mathbb A}`$ for $`u,v\in\{k,l\}`$, and $`\tilde u^{H}J_{s,\mathbb A}\tilde\iota=(u^{H}Ji)_{\mathbb A}x_0`$. The conditions defining a [splitting](../definitions/grh_splitting.md), together with their conjugate transposes (note $`J^{H}=J`$, because $`J_{\mathbb A}=x^{-H}J_{s,\mathbb A}x^{-1}`$ is Hermitian and the embedding is injective), give
```math
C_\ell\tilde\ell=1,\quad C_\ell\tilde k=0,\quad C_\ell\tilde\iota=0,\qquad C_k\tilde\ell=0,\quad C_k\tilde k=1,\quad C_k\tilde\iota=0.
```
Moreover $`C_\iota\tilde\ell=J_{s_0,\mathbb A}x_0^{H}(i^{H}Jl)_{\mathbb A}=0`$ and $`C_\iota\tilde k=0`$. Also $`C_\iota\tilde\iota=J_{s_0,\mathbb A}x_0^{H}(i^{H}Ji)_{\mathbb A}x_0=J_{s_0,\mathbb A}x_0^{H}(J_0)_{\mathbb A}x_0=J_{s_0,\mathbb A}^2=1`$. Thus, with $`F=[\tilde\ell\mid\tilde\iota\mid\tilde k]`$ and $`C`$ the matrix with row blocks $`C_\ell,C_\iota,C_k`$, we have $`CF=1`$. Since $`|n|=|n_0|+2|p|`$, the matrix $`F`$ is square after a reindexing. A one-sided inverse of a square matrix over a commutative ring is two-sided (take determinants), so $`FC=1`$, which is the first assertion. The second follows by applying $`C_\ell,C_\iota,C_k`$ to $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$ and using the relations above. $`\square`$

**Claim 2 (scaling commutes with matrices).** For finite index sets $`m,m'`$ and an adelic matrix $`A\in\mathrm{Mat}_{m\times m'}(\mathbb A_E)`$, let $`A_\infty`$ be the complex matrix indexed by $`(V_E^\infty\times m)\times(V_E^\infty\times m')`$ with entries $`(A_\infty)_{(\tau,i),(\tau',j)}=\delta_{\tau\tau'}A_{ij}(\tau)`$, where $`A_{ij}(\tau)`$ is the $`\tau`$-component of $`A_{ij}`$. Then $`\lambda_\infty(A_\infty y)=A\,\lambda_\infty(y)`$ for every $`y\in\mathbb C^{V_E^\infty\times m'}`$.

*Proof.* Put $`\kappa_\tau=(2\pi\mathrm{Im}\Phi_\tau(j))^{-1/2}`$. The $`i`$-th entry of $`A\lambda_\infty(y)`$ is $`\sum_jA_{ij}\lambda_\infty(y)(j)`$. Its $`\tau`$-component is $`\sum_jA_{ij}(\tau)\kappa_\tau y(\tau,j)=\kappa_\tau(A_\infty y)(\tau,i)`$, and its finite component is $`\sum_j(A_{ij})_f\cdot0=0`$. These are the components of $`\lambda_\infty(A_\infty y)(i)`$. $`\square`$

**Claim 3 (the kernel $`K`$).** Put $`A=t^{H}C_\ell\,g\in\mathrm{Mat}_{p\times n}(\mathbb A_E)`$ and $`B=C_\iota\,g\in\mathrm{Mat}_{n_0\times n}(\mathbb A_E)`$. For $`y\in\mathbb C^Q`$ put $`a(y)=C_\ell\,g\,\lambda_\infty(y)`$ and $`b(y)=C_k\,g\,\lambda_\infty(y)`$ in $`\mathbb A_E^p`$, and
```math
K(y)=\beta_1\bigl(a(y),b(y)\bigr)\,\exp\!\Bigl(-\sum_{q\in V_E^\infty\times p}\bigl|(A_\infty y)_q\bigr|^2\Bigr)\,\varrho_{\varepsilon_0}(B_\infty y)\,\varphi^\circ_{\varepsilon_0}\in\mathcal F_{\varepsilon_0}.
```
Then $`K\colon\mathbb C^Q\to\mathcal F_{\varepsilon_0}`$ is continuous, and $`\|K(y)\|\le\|\varphi^\circ_{\varepsilon_0}\|`$ for all $`y`$.

*Proof.* The maps $`\lambda_\infty`$, $`y\mapsto A_\infty y`$ and $`y\mapsto B_\infty y`$ are continuous ($`\mathbb R`$-linear in finitely many coordinates). Multiplication by a fixed adelic matrix is continuous on $`\mathbb A_E^n`$, since $`\mathbb A_E`$ is a topological ring. So $`a`$ and $`b`$ are continuous, and so is $`y\mapsto\beta_1(a(y),b(y))`$, because the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) is jointly continuous. The exponential factor is continuous. The [Heisenberg representation on the vacuum model](../definitions/grh_is_vacuum_heis_rep.md) has jointly continuous evaluation $`(z,v)\mapsto\varrho_{\varepsilon_0}(z)v`$, so $`y\mapsto\varrho_{\varepsilon_0}(B_\infty y)\varphi^\circ_{\varepsilon_0}`$ is continuous. Scalar multiplication is continuous, so $`K`$ is continuous. For the bound: $`|\beta_1|=1`$, the exponential factor equals $`\exp(-r)`$ with $`r\ge0`$ real and so lies in $`(0,1]`$, and $`\varrho_{\varepsilon_0}(z)`$ is an isometry ([Heisenberg representation](../definitions/grh_heisenberg_rep.md)). Hence $`\|K(y)\|\le\|\varphi^\circ_{\varepsilon_0}\|`$. $`\square`$

**Claim 4 (key identity).** Fix $`f\in\mathcal S(V)`$ and put $`u=\omega_V(g)(P^\infty_Vf)`$ and $`u_0=T(0)u\in\mathcal S(V_0)`$. Then for every $`y\in\mathbb C^Q`$,
```math
T(0)\Bigl(\omega_V(g)\bigl(I_V(\varrho_\varepsilon(y)\varphi^\circ_\varepsilon)f\bigr)\Bigr)=I_{V_0}\bigl(K(y)\bigr)u_0.
```

*Proof.* By [the integrated action of a Fock translate](grh_integrated_real_heis_op.md), $`I_V(\varrho_\varepsilon(y)\varphi^\circ_\varepsilon)f=\varrho_V(\lambda_\infty(y))(I_V(\varphi^\circ_\varepsilon)f)=\varrho_V(\lambda_\infty(y))(P^\infty_Vf)`$. By [the intertwining of the Weil and Heisenberg operators](grh_space_omega_u3f1.md), $`\omega_V(g)\varrho_V(\lambda_\infty(y))P^\infty_Vf=\varrho_V(y')\,u`$ with $`y'=g\lambda_\infty(y)`$. By Claim 1, the coordinates of $`y'`$ are $`a(y)=C_\ell y'`$, $`w'=C_\iota y'=B\lambda_\infty(y)`$ and $`b(y)=C_ky'`$. The mixed law, with the argument of the family set to zero, gives
```math
T(0)\bigl(\varrho_V(y')u\bigr)=\beta_1\bigl(a(y),b(y)\bigr)\,\varrho_{V_0}(w')\bigl(T(a(y))u\bigr).
```
Next, $`(t^{-1})^{H}t^{H}=(tt^{-1})^{H}=1`$, so Claim 2 gives $`a(y)=(t^{-1})^{H}A\lambda_\infty(y)=(t^{-1})^{H}\lambda_\infty(A_\infty y)`$. Since $`(g,t)`$ is adapted, [the real vacuum in the mixed model](grh_gap_omega_proj_real_of_is_mixed_law.md), applied with $`a=A_\infty y\in\mathbb C^{V_E^\infty\times p}`$, gives
```math
T(a(y))u=\exp\!\Bigl(-\sum_q|(A_\infty y)_q|^2\Bigr)\,P^\infty_{V_0}u_0=\exp\!\Bigl(-\sum_q|(A_\infty y)_q|^2\Bigr)\,I_{V_0}(\varphi^\circ_{\varepsilon_0})u_0.
```
By Claim 2, $`w'=\lambda_\infty(B_\infty y)`$. So [the integrated action of a Fock translate](grh_integrated_real_heis_op.md) for $`V_0`$ gives $`\varrho_{V_0}(w')(I_{V_0}(\varphi^\circ_{\varepsilon_0})u_0)=I_{V_0}(\varrho_{\varepsilon_0}(B_\infty y)\varphi^\circ_{\varepsilon_0})u_0`$. Combining these, and using that $`\varrho_{V_0}(w')`$ is linear and $`I_{V_0}`$ is linear in its first argument, the left side equals $`I_{V_0}(K(y))u_0`$. $`\square`$

**Construction of $`L`$.** First, the target Fock space $`\mathcal F_{\varepsilon_0}`$ is complete for its $`L^1(\mu_0)`$ norm by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md): indeed, $`\mathbb C^{Q_0}`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`\mathrm{Heis}_{\varepsilon_0}`$ is a Heisenberg structure on $`\mathbb C^{Q_0}`$, $`\mu_0`$ is a measure on $`\mathbb C^{Q_0}`$, and the Gaussian is a vacuum for $`(\mathrm{Heis}_{\varepsilon_0},\mu_0)`$, as recorded in the definition of the [Gaussian vacuum vector](../definitions/grh_vac_vector.md). For $`v\in\mathcal F_\varepsilon`$ define the $`\mathcal F_{\varepsilon_0}`$-valued Bochner integral
```math
Lv=\int_{\mathbb C^Q}v(y)\,K(y)\,d\mu(y).
```
It exists in the Banach space $`\mathcal F_{\varepsilon_0}`$. $`K`$ is continuous on the second-countable space $`\mathbb C^Q`$, so it is strongly measurable with separable range. Since $`v\in\mathcal F_\varepsilon`$ is $`\mu`$-integrable (hence $`\mu`$-almost everywhere strongly measurable), $`y\mapsto v(y)K(y)`$ is $`\mu`$-almost everywhere strongly measurable, and by Claim 3 $`\|v(y)K(y)\|\le\|\varphi^\circ_{\varepsilon_0}\|\,|v(y)|`$, which is $`\mu`$-integrable. Linearity of the Bochner integral makes $`L`$ complex-linear, and $`\|Lv\|\le\|\varphi^\circ_{\varepsilon_0}\|\,\|v\|_{L^1(\mu)}`$, so $`L\colon\mathcal F_\varepsilon\to\mathcal F_{\varepsilon_0}`$ is bounded. Note that $`K`$, and hence $`L`$, depends only on $`V,V_0,D,g,t`$ and not on $`f`$.

**Conclusion.** Fix $`f\in\mathcal S(V)`$ and let $`u_0`$ be as in Claim 4. Define bounded complex-linear maps into the Banach space $`\mathcal S(V_0)`$ by
```math
M\colon\mathcal F_{\varepsilon_0}\to\mathcal S(V_0),\ M(c)=I_{V_0}(c)u_0,\qquad N\colon\mathcal F_\varepsilon\to\mathcal S(V_0),\ N(v)=T(0)\Bigl(\omega_V(g)\bigl(I_V(v)f\bigr)\Bigr).
```
$`M`$ is bounded because $`I_{V_0}`$ is a bounded linear map into the operators on $`\mathcal S(V_0)`$. $`N`$ is a composite of the bounded maps $`v\mapsto I_V(v)f`$, $`\omega_V(g)`$ and $`T(0)`$. A bounded linear map commutes with the Bochner integral (Hille's theorem; Diestel and Uhl, *Vector Measures*, Ch. II, §2, Thm. 6). Hence, by Claim 4,
```math
M(Lv)=\int v(y)\,M(K(y))\,d\mu(y)=\int v(y)\,N\bigl(\varrho_\varepsilon(y)\varphi^\circ_\varepsilon\bigr)\,d\mu(y).
```
Now apply [the reproducing formula for bounded maps on the vacuum model](grh_map_eq_integral.md) to the bounded map $`N`$. Its hypotheses hold: $`W=\mathbb C^Q`$ is second countable, $`\mu`$ is an additive Haar measure, and the Gaussian is a vacuum for $`(\mathrm{Heis}_\varepsilon,\mu)`$, as recorded in the definition of the [Gaussian vacuum vector](../definitions/grh_vac_vector.md). So the last integral equals $`N(v)`$. Thus $`M(Lv)=N(v)`$, that is,
```math
I_{V_0}(Lv)\Bigl(T(0)\bigl(\omega_V(g)(P^\infty_Vf)\bigr)\Bigr)=T(0)\Bigl(\omega_V(g)\bigl(I_V(v)f\bigr)\Bigr)
```
for every $`v`$. Since $`f`$ was arbitrary and $`L`$ does not depend on $`f`$, this is the assertion. $`\blacksquare`$

## Formalization

```lean
lemma IsAdapted.exists_real_zeroTerm : ∃ L : _ →L[ℂ] _, ∀ v f,
    T 0 (V.ω g (V.integrated v f)) = V₀.integrated (L v) (T 0 (V.ω g (V.projReal f))) :=
```
