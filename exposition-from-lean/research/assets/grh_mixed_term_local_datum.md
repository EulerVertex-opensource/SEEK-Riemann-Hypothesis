---
type: lemma
title: "Mixed-model slice of a local datum with separated finite coordinates"
status: draft
source:
  kind: note
depends_on: [grh_mixed_term_integrated, grh_proj_real_of_mem_finite_part, grh_name_mem_finite_part, grh_smul_name, grh_reads_at_is_schwartz_bruhat, grh_proj_on_vac_elem, grh_psi_apply, grh_has_integral_conductor_psi, grh_gap_mixed_model, grh_gap_omega_name_of_is_mixed_law, grh_gap_mixed_term_omega_vac_elem, grh_vac_elem_mem_finite_part, grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_data_ext, grh_is_open_integral_box]
uses_definitions: [grh_reads_at_2, grh_space_hom, grh_vec_to_mat, grh_mat_to_vec, grh_scale_idele, grh_local_datum, grh_vacuum_factor, grh_reads_at_psi, grh_real_coord, grh_vacuum_fn, grh_fin_vec_2, grh_lattice_measure, grh_weil_data, grh_space_2, grh_semilocal_field, grh_splitting, grh_frame_at, grh_name, grh_integrated, grh_named_vector, grh_proj_on, grh_std_lattice_psi0, grh_fin_frame_vector, grh_splitting_zero_term, grh_heis_rep, grh_std_form_2, grh_k_adelic, grh_i_adelic, grh_adelic_heis, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mixedTerm_localDatum"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "86-108"
  statement_hash: "391780fe9657"
  proof_hash: "9ba19659fff5"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adeles and finite adeles, and $`\widehat{\mathcal O}_E`$ for the ring of everywhere integral finite adeles. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$, respectively, valued in $`\mathbb Z^\times`$. Let $`W,W',V'`$ be [Hermitian spaces with adelic frames](../definitions/grh_space_2.md) with index sets and signs $`(n,s)`$, $`(n',s')`$, and $`(r',t')`$, respectively. Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), with compact open subring $`O`$ and additive Haar measure $`\nu`$ normalized by $`\nu(O)=1`$. Let $`S`$ be a set of finite places of $`E`$ and $`\rho:\mathbb A_{E,f}\to F`$ a unital ring homomorphism. Let $`p`$ be a finite index set and $`T`$ a framed Hermitian space with index set $`r`$ and signs $`t`$.

For any set $`B`$ of finite places, let $`e_B`$ be the idempotent finite adele with component $`1`$ on $`B`$ and $`0`$ elsewhere. Assume that $`\rho`$ [reads the finite adelic components](../definitions/grh_reads_at_2.md) at $`S`$. Thus $`S`$ is disjoint from its conjugate $`\bar S`$, and $`\rho(a)\in O`$ if and only if $`e_Sa\in\widehat{\mathcal O}_E`$ for every $`a\in\mathbb A_{E,f}`$. Also, $`\rho`$ is continuous and has a continuous additive section $`\sigma:F\to\mathbb A_{E,f}`$ with $`\rho\sigma=\mathrm{id}_F`$ and $`\sigma(\rho(a))=e_Sa`$. Write $`\psi_\rho`$ for the [additive character induced](../definitions/grh_reads_at_psi.md) by $`\rho`$, $`b\mapsto\psi_f(j\alpha\alpha^*\sigma(b))`$, where $`\psi_f`$ is the standard finite adelic additive character, $`\sigma`$ is the section chosen in the definition of $`\psi_\rho`$, and $`j,\alpha`$ come from the Weil data. Here $`*`$ denotes CM conjugation on finite adeles and conjugate transpose on matrices.

Put $`M'=\mathrm{Hom}(W',V')`$ and $`M=\mathrm{Hom}(W,T)`$ with their induced adelic frames. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`M'`$ over $`M`$ indexed by $`p`$. Let $`u\in\mathrm{GL}_p(\mathbb A_E)`$ and assume that $`D`$ is adapted at $`(1,u)`$. This means that the columns of the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(1,u)`$ of $`D`$ at $`(1,u)`$ are orthonormal at every infinite place and that its finite entries are integral. Let $`B_\rho`$ be that frame with each entry replaced by $`\rho`$ of its finite component. Let $`U\subseteq\mathrm{Mat}_{r',n'}(F)`$ and let $`\Phi:\mathrm{Mat}_{r',n'}(F)\to\mathbb C`$ be locally constant, compactly supported, and zero outside $`U`$.

Take $`x\in\mathbb A_E^p`$ and $`v`$ in the archimedean Fock model of $`M'`$, with coordinate indices $`(\tau,(i,j))\in V_E^\infty\times(r'\times n')`$ and signs $`t'(i)s'(j)`$. Let $`\Psi:\mathrm{Mat}_{r,n}(F)\to\mathbb C`$ and $`f:p\to(F\to\mathbb C)`$, writing $`f_i=f(i)`$. Write $`x_{i,f}`$ and $`x_{i,\tau}`$ for the finite component and the component at $`\tau`$ of $`x_i`$. For every $`y\in\mathrm{Mat}_{r,n}(F)`$ and every $`z\in F^p`$, assume
```math
\Phi\!\left(\mathrm{vec}^{-1}\!\left[B_\rho
\begin{pmatrix}(\rho(x_{i,f}))_{i\in p}\\ z\\ \mathrm{vec}(y)\end{pmatrix}\right]\right)
=\left(\prod_{i\in p} g_i(z_i)\right)\Psi(y),
\qquad
g_i(b)=\begin{cases}f_i(b),& b\in O,\\0,& b\notin O.\end{cases}
```
The column blocks are ordered as the first isotropic block, the second isotropic block, and the smaller-space block. The [vectorization](../definitions/grh_mat_to_vec.md) $`\mathrm{vec}`$ and its [inverse](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$ identify a matrix with its function on row–column pairs.

Let $`\xi_{\mathcal W}`$ be the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data, with finite component $`\alpha`$ and component $`(2\pi\mathrm{Im}\iota_\tau(j))^{-1/2}`$ at the infinite place $`\tau`$, where $`\iota_\tau`$ is its chosen embedding. Let $`v_x`$ be the slice of $`v`$ at the archimedean coordinates $`(x_{i,\tau})_{(\tau,i)}`$ in the mixed model [attached](grh_gap_mixed_model.md) to $`D`$ at $`(1,u)`$. Write $`Z_D(b)`$ for the mixed-model term of $`D`$ at $`b`$ from $`\mathcal S(M')`$ to $`\mathcal S(M)`$, and $`c_D`$ for the [vacuum factor](../definitions/grh_vacuum_factor.md) of $`D`$ at $`(1,u)`$, the chosen nonzero complex vacuum constant. Set $`c_x=c_D`$ if $`e_{(S\cup\bar S)^c}x_{i,f}\in\widehat{\mathcal O}_E`$ for every $`i\in p`$, and $`c_x=0`$ otherwise. Then in $`\mathcal S(M)`$, with $`\varphi_{v,\Phi}\in\mathcal S(M')`$ and $`\varphi_{v_x,\Psi}\in\mathcal S(M)`$ the [local data in the adelic Weil model](../definitions/grh_local_datum.md) at $`S`$ formed using the entrywise projection $`\rho`$,
```math
Z_D((u^{-1})^*(\xi_{\mathcal W} x))\,\varphi_{v,\Phi}
=\left(c_x\prod_{i\in p}\int_O\psi_\rho\!\left(\rho(x_{i,f}^*)b\right)f_i(b)\,d\nu(b)\right)\cdot\varphi_{v_x,\Psi}.
```
The product over empty $`p`$ is $`1`$. Each set integral is a Bochner integral for the restriction of $`\nu`$ to $`O`$, with value zero for a nonintegrable integrand.

## Proof

For a function $`G`$ on matrices over $`F`$, write $`\widetilde G`$ for its pullback to finite adelic vectors by reshaping and applying $`\pi`$ entrywise. Let $`\mathcal N_{X,S}(H)`$ be the [naming operator](../definitions/grh_name.md) at $`S`$ on the Weil model of $`X`$, with finite adelic input function $`H`$, and let $`I_X(w)`$ be the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) with Fock vector $`w`$. By the definitions of the [named vector](../definitions/grh_named_vector.md) and of the local datum, the input vector is $`I_{M'}(v)\mathcal N_{M',S}(\widetilde\Phi)\varphi^\circ_{M'}`$, where $`\varphi^\circ_{M'}`$ is the vacuum vector. [The vacuum belongs to the finite part](grh_vac_elem_mem_finite_part.md), and [the naming operator preserves this subspace](grh_name_mem_finite_part.md). Consequently, since [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), it fixes $`\mathcal N_{M',S}(\widetilde\Phi)\varphi^\circ_{M'}`$.

Put $`a=(x_{i,f})_{i\in p}`$ and $`a_0=e_{(S\cup\bar S)^c}a`$, with multiplication coordinatewise. Apply [the formula for the mixed term of the integrated archimedean Heisenberg action](grh_mixed_term_integrated.md) to $`\xi_{\mathcal W} x`$. Its real coordinate map divides by the nonzero infinite components of $`\xi_{\mathcal W}`$, so the resulting real slice is precisely $`v_x`$. The purely finite component of $`\xi_{\mathcal W} x`$ is the [finite-place vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(a)=(0,\alpha a)`$. The left-hand side becomes
```math
I_M(v_x)\Bigl[Z_D((u^{-1})^*\lambda_f(a))\,\mathcal N_{M',S}(\widetilde\Phi)\varphi^\circ_{M'}\Bigr].
```
We first verify that the family of mixed-model terms $`(Z_D(b_0))_{b_0\in\mathbb A_E^p}`$ satisfies the mixed law for $`D`$. Write $`Q_D\colon\mathcal S(M')\to\mathcal S(M)`$ for the [zero term](../definitions/grh_splitting_zero_term.md) along $`D`$, so that $`Z_D(b_0)=Q_D\circ\varrho_{M'}(\tilde\ell b_0)`$, where $`\varrho_{M'}`$ and $`\varrho_M`$ are the [adelic Heisenberg representations](../definitions/grh_heis_rep.md) on $`\mathcal S(M')`$ and $`\mathcal S(M)`$. Since $`Q_D`$ and $`\varrho_{M'}(\tilde\ell b_0)`$ are continuous complex-linear maps, each $`Z_D(b_0)`$ is a continuous complex-linear map $`\mathcal S(M')\to\mathcal S(M)`$. Let $`J_{M'},X_{M'}`$ and $`J_M,X_M`$ be the Gram matrices and invertible adelic frames of $`M'`$ and $`M`$, and let $`J_{\varepsilon',\mathbb A}`$ and $`J_{\varepsilon,\mathbb A}`$ be their [standard forms](../definitions/grh_std_form_2.md) for the sign functions $`\varepsilon'(i_1,j_1)=t'(i_1)s'(j_1)`$ and $`\varepsilon(i_1,j_1)=t(i_1)s(j_1)`$. Write $`k,\ell,\iota_D`$ for the matrices of $`D`$ over $`E`$, and $`A_{\mathbb A}`$ for the entrywise image of a matrix or vector $`A`$ over $`E`$ under the diagonal embedding $`E\hookrightarrow\mathbb A_E`$. Set $`\tilde\ell=X_{M'}^{-1}\ell_{\mathbb A}`$, $`\tilde k=X_{M'}^{-1}k_{\mathbb A}`$ ([standard adelic coordinates](../definitions/grh_k_adelic.md)), and $`\tilde\iota=X_{M'}^{-1}(\iota_D)_{\mathbb A}X_M`$ ([the adelic inclusion](../definitions/grh_i_adelic.md)). Let $`\beta`$, $`\beta_0`$, and $`\beta_1`$ be the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^{r'\times n'}`$, $`\mathbb A_E^{r\times n}`$, and $`\mathbb A_E^p`$ with signs $`\varepsilon'`$, $`\varepsilon`$, and $`\mathbf 1`$, respectively, so that $`\beta(y,y')=\psi_E\bigl((j/2)_{\mathbb A}\,y'^*J_{\varepsilon',\mathbb A}y\bigr)`$, $`\beta_0(w,w')=\psi_E\bigl((j/2)_{\mathbb A}\,w'^*J_{\varepsilon,\mathbb A}w\bigr)`$, and $`\beta_1(z,z')=\psi_E\bigl((j/2)_{\mathbb A}\,z'^*z\bigr)`$.

Since $`X_{M'}^*(J_{M'})_{\mathbb A}X_{M'}=J_{\varepsilon',\mathbb A}`$ and $`J_{\varepsilon',\mathbb A}`$ is Hermitian, $`(J_{M'})_{\mathbb A}=(X_{M'}^{-1})^*J_{\varepsilon',\mathbb A}X_{M'}^{-1}`$ is Hermitian, so $`J_{M'}^*=J_{M'}`$ because the diagonal embedding is injective and commutes with the involutions. By [the adelic Gram identity in standard coordinates](grh_gram_at_point_eq_map.md), $`(X_{M'}^{-1}A_{\mathbb A})^*J_{\varepsilon',\mathbb A}(X_{M'}^{-1}B_{\mathbb A})=(A^*J_{M'}B)_{\mathbb A}`$. The splitting relations $`k^*J_{M'}k=\ell^*J_{M'}\ell=0`$, $`\ell^*J_{M'}k=I_p`$ (hence $`k^*J_{M'}\ell=(\ell^*J_{M'}k)^*=I_p`$), $`\iota_D^*J_{M'}k=\iota_D^*J_{M'}\ell=0`$, and $`\iota_D^*J_{M'}\iota_D=J_M`$ (together with $`X_M^*(J_M)_{\mathbb A}X_M=J_{\varepsilon,\mathbb A}`$) give
```math
\tilde\ell^*J_{\varepsilon',\mathbb A}\tilde\ell=\tilde k^*J_{\varepsilon',\mathbb A}\tilde k=0,\quad \tilde\ell^*J_{\varepsilon',\mathbb A}\tilde k=\tilde k^*J_{\varepsilon',\mathbb A}\tilde\ell=I_p,\quad \tilde\iota^*J_{\varepsilon',\mathbb A}\tilde\ell=\tilde\iota^*J_{\varepsilon',\mathbb A}\tilde k=0,\quad \tilde\iota^*J_{\varepsilon',\mathbb A}\tilde\iota=J_{\varepsilon,\mathbb A}.
```
Put $`\tilde\ell^\vee=\tilde k^*J_{\varepsilon',\mathbb A}`$, $`\tilde\iota^\vee=J_{\varepsilon,\mathbb A}\tilde\iota^*J_{\varepsilon',\mathbb A}`$, and $`\tilde k^\vee=\tilde\ell^*J_{\varepsilon',\mathbb A}`$. Let $`B_D=(\tilde\ell\mid\tilde\iota\mid\tilde k)`$ and let $`C_D`$ have row blocks $`\tilde\ell^\vee,\tilde\iota^\vee,\tilde k^\vee`$. The Gram relations and $`J_{\varepsilon,\mathbb A}^2=I`$ yield $`C_DB_D=I`$. Since $`|r'\times n'|=|r\times n|+2|p|`$, $`B_D`$ is a square matrix over the commutative ring $`\mathbb A_E`$ with left inverse $`C_D`$, so $`\det(C_D)\det(B_D)=1`$ and $`B_D`$ is invertible with two-sided inverse $`C_D`$, giving $`\tilde\ell\tilde\ell^\vee+\tilde\iota\tilde\iota^\vee+\tilde k\tilde k^\vee=I`$. Thus every $`y\in\mathbb A_E^{r'\times n'}`$ decomposes as $`y=\tilde\ell d+\tilde\iota w_0+\tilde kc`$ with $`d=\tilde\ell^\vee y`$, $`w_0=\tilde\iota^\vee y`$, and $`c=\tilde k^\vee y`$.

For $`X\in\{M',M\}`$ and a model vector $`h\in\mathcal S(X)`$, write $`\widehat h(z)=\theta^{\mathrm{raw}}_X(\varrho_X(z)h)`$ for its evaluation via the [raw theta functional](../definitions/grh_raw_theta.md), and set $`\beta_{M'}=\beta`$ and $`\beta_M=\beta_0`$; by the Heisenberg multiplication law $`\varrho_X(z)\varrho_X(y')=\beta_X(z,y')\varrho_X(z+y')`$ and linearity of $`\theta^{\mathrm{raw}}_X`$, we have $`\widehat{\varrho_X(y')h}(z)=\beta_X(z,y')\,\widehat h(z+y')`$. Fix $`h\in\mathcal S(M')`$ and $`y_0\in\mathbb A_E^{r\times n}`$, and put $`\Theta(b')=\widehat h(\tilde\iota y_0+\tilde kb')`$ for $`b'\in\mathbb A_E^p`$. Since $`z\mapsto\varrho_{M'}(z)h`$ and $`\theta^{\mathrm{raw}}_{M'}`$ are continuous, $`\Theta`$ is continuous. For any $`\xi\in E^p`$, applying [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) to $`\gamma=k\xi\in E^{r'\times n'}`$ (for which $`X_{M'}^{-1}\gamma_{\mathbb A}=\tilde k\xi_{\mathbb A}`$) gives $`\beta(\tilde k\xi_{\mathbb A},\tilde\iota y_0+\tilde kb')\,\Theta(b'+\xi_{\mathbb A})=\Theta(b')`$. Because $`(\tilde\iota y_0+\tilde kb')^*J_{\varepsilon',\mathbb A}\tilde k\xi_{\mathbb A}=0`$ by the Gram relations, $`\beta(\tilde k\xi_{\mathbb A},\tilde\iota y_0+\tilde kb')=1`$, so $`\Theta`$ is $`E^p`$-invariant. Hence $`\Theta`$ descends to a continuous (therefore integrable) function on the compact quotient $`Q=\mathbb A_E^p/E^p`$, and the Haar probability integral defining $`\widehat{Q_Dh}(y_0)`$ is independent of coset representatives and invariant under translations on $`Q`$. For any $`c\in\mathbb A_E^p`$ and $`z=\tilde\iota y_0+\tilde kb'`$, the Gram relations give $`(\tilde kc)^*J_{\varepsilon',\mathbb A}z=0`$, so $`\beta(z,\tilde kc)=1`$ and $`\widehat{\varrho_{M'}(\tilde kc)h}(z)=\Theta(b'+c)`$; translation invariance of the Haar probability measure $`\mu_Q`$ on $`Q`$ yields $`\widehat{Q_D(\varrho_{M'}(\tilde kc)h)}(y_0)=\widehat{Q_Dh}(y_0)`$ for every $`y_0`$, so [extensionality by theta evaluation](grh_data_ext.md) gives $`Q_D(\varrho_{M'}(\tilde kc)h)=Q_Dh`$. For any $`w_0\in\mathbb A_E^{r\times n}`$ and $`z=\tilde\iota y_0+\tilde kb'`$, the Gram relations give $`(\tilde\iota w_0)^*J_{\varepsilon',\mathbb A}z=w_0^*J_{\varepsilon,\mathbb A}y_0`$, so $`\beta(z,\tilde\iota w_0)=\beta_0(y_0,w_0)`$ and
```math
\widehat{Q_D(\varrho_{M'}(\tilde\iota w_0)h)}(y_0)=\int_Q\beta_0(y_0,w_0)\,\widehat h\bigl(\tilde\iota(y_0+w_0)+\tilde k\tilde q\bigr)\,d\mu_Q(q)=\beta_0(y_0,w_0)\,\widehat{Q_Dh}(y_0+w_0)=\widehat{\varrho_M(w_0)(Q_Dh)}(y_0),
```
where $`\tilde q\in\mathbb A_E^p`$ denotes a chosen representative of $`q\in Q`$. By [extensionality by theta evaluation](grh_data_ext.md), $`Q_D(\varrho_{M'}(\tilde\iota w_0)h)=\varrho_M(w_0)(Q_Dh)`$.

Now let $`b_0\in\mathbb A_E^p`$, $`y=\tilde\ell d+\tilde\iota w_0+\tilde kc\in\mathbb A_E^{r'\times n'}`$, and $`h\in\mathcal S(M')`$, and put $`v_0=\tilde\ell(b_0+d)`$. By the Gram relations, $`y^*J_{\varepsilon',\mathbb A}\tilde\ell b_0=c^*b_0`$, so $`\beta(\tilde\ell b_0,y)=\beta_1(b_0,c)`$ and $`\varrho_{M'}(\tilde\ell b_0)\varrho_{M'}(y)=\beta_1(b_0,c)\,\varrho_{M'}(v_0+\tilde\iota w_0+\tilde kc)`$. Likewise, $`\beta(\tilde\iota w_0,v_0)=1`$ and $`\beta(\tilde kc,\tilde\iota w_0+v_0)=\psi_E\bigl((j/2)_{\mathbb A}(b_0+d)^*c\bigr)=\beta_1(c,b_0+d)`$. Expanding $`1=\beta_1(b_0+d+c,b_0+d+c)`$ with $`\beta_1(b_0+d,b_0+d)=\beta_1(c,c)=1`$ gives $`\beta_1(c,b_0+d)=\beta_1(b_0+d,c)^{-1}`$, whence
```math
\varrho_{M'}(\tilde kc)\varrho_{M'}(\tilde\iota w_0)\varrho_{M'}(v_0)=\beta_1(b_0+d,c)^{-1}\varrho_{M'}(v_0+\tilde\iota w_0+\tilde kc).
```
Combining these identities and using multiplicativity of $`\beta_1`$ in its first variable gives $`\varrho_{M'}(\tilde\ell b_0)\varrho_{M'}(y)=\beta_1(b_0,c)\beta_1(b_0+d,c)\,\varrho_{M'}(\tilde kc)\varrho_{M'}(\tilde\iota w_0)\varrho_{M'}(v_0)=\beta_1\bigl(b_0+(b_0+d),c\bigr)\,\varrho_{M'}(\tilde kc)\varrho_{M'}(\tilde\iota w_0)\varrho_{M'}(v_0)`$. Applying $`Q_D`$ and the two identities just proved yields
```math
Z_D(b_0)\bigl(\varrho_{M'}(y)h\bigr)=\beta_1\bigl(b_0+(b_0+\tilde\ell^\vee y),\,\tilde k^\vee y\bigr)\,\varrho_M(\tilde\iota^\vee y)\,Z_D(b_0+\tilde\ell^\vee y)h,
```
which is the mixed law for $`D`$.

By [the Schwartz–Bruhat property of pullbacks along a map that reads the components](grh_reads_at_is_schwartz_bruhat.md) at $`S`$, $`\widetilde\Phi`$ is Schwartz–Bruhat above $`S`$. Apply the [formula for the Weil action on names for an adapted splitting whose mixed term satisfies a mixed law](grh_gap_omega_name_of_is_mixed_law.md), with the identity group element, the mixed law just proved for $`Z_D`$, and the conjugate disjointness supplied by the reading hypothesis on $`\pi`$. Since the Weil representation acts as the identity at the identity element, the bracket equals
```math
\mathcal N_{M,S}(\Xi)\Bigl[Z_D((u^{-1})^*\lambda_f(a_0))\,P^S_{M'}\varphi^\circ_{M'}\Bigr],
\qquad
\Xi=\widetilde\Phi_a.
```
Here $`\widetilde\Phi_a`$ denotes the slice datum of $`\widetilde\Phi`$ at $`a`$ for $`D`$ at $`S`$, with group element $`1`$ and basis change $`u`$. [The finite-place averaging operator](../definitions/grh_proj_on.md) $`P^S_{M'}`$ [fixes the vacuum](grh_proj_on_vac_elem.md). Apply the [formula for the mixed term of the vacuum under an adapted splitting](grh_gap_mixed_term_omega_vac_elem.md), with the witness used to define $`c_D`$. Since $`u^*(u^{-1})^*=1`$, the result inside the naming operator is $`c_D\,|\varphi^\circ_{\mathbb A}(\lambda_f(a_0))|^2\varphi^\circ_M`$. The Gaussian in the [vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ is $`1`$ at zero infinite coordinates. The finite components are $`\alpha(a_0)_i`$, so multiplying by $`\alpha^{-1}`$ in the lattice test gives $`(a_0)_i`$. When all those coordinates are integral, the remaining vacuum factor is a character value of modulus one. When the test fails, the vacuum function is zero. The original expression is thus $`c_x I_M(v_x)\mathcal N_{M,S}(\Xi)\varphi^\circ_M`$.

Let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`\mathbb A_{E,f}^p`$ normalized by the standard lattice, let $`\Lambda_{S^c}`$ be the integral box of vectors integral off $`S`$, and let $`q:\mathbb A_{E,f}^p\to F^p`$ apply $`\pi`$ coordinatewise. Write $`\eta=\nu^{\otimes p}`$ for product Haar measure. The pushforward of $`\mu_f|_{\Lambda_{S^c}}`$ under $`q`$ is $`\eta`$ on all of $`F^p`$. To see this, $`q`$ is continuous, and every $`z\in F^p`$ has the lift $`(\sigma(z_i))_i`$ supported on $`S`$. Indeed, $`\sigma\pi=e_S\cdot`$ and $`\pi\sigma=\mathrm{id}_F`$ imply $`e_S\sigma(z_i)=\sigma(z_i)`$, so $`e_{S^c}\sigma(z_i)=(1-e_S)\sigma(z_i)=0\in\widehat{\mathcal O}_E`$. The lift $`s_0(z)=(\sigma(z_i))_i`$ therefore lies in $`\Lambda_{S^c}`$. Because $`\Lambda_{S^c}`$ is the preimage of the open standard lattice $`\widehat{\mathcal O}_E^{\,p}`$ under the continuous map $`v\mapsto e_{S^c}v`$, it is an open (hence Borel measurable) additive subgroup of $`\mathbb A_{E,f}^p`$, and $`O^p`$ is compact and open (hence Borel measurable) in $`F^p`$. Set $`\mu'=q_*(\mu_f|_{\Lambda_{S^c}})`$. Since $`q`$ is an additive homomorphism with $`q(s_0(z))=z`$ and $`s_0(z)\in\Lambda_{S^c}`$, every Borel set $`A\subseteq F^p`$ satisfies $`q^{-1}(A+z)\cap\Lambda_{S^c}=(q^{-1}(A)\cap\Lambda_{S^c})+s_0(z)`$, so translation invariance of $`\mu_f`$ yields $`\mu'(A+z)=\mu'(A)`$. By the reading hypothesis, which characterizes $`\pi(\zeta)\in O`$ for a finite adele $`\zeta`$, $`q^{-1}(O^p)`$ consists of the vectors integral on $`S`$, so $`\Lambda_{S^c}\cap q^{-1}(O^p)=\widehat{\mathcal O}_E^{\,p}`$. Hence $`\mu'(O^p)=\mu_f(\widehat{\mathcal O}_E^{\,p})=1`$, while $`\eta(O^p)=1`$ by the normalization of $`\nu`$. Because $`O^p`$ is compact and open in $`F^p`$, every compact subset of $`F^p`$ is covered by finitely many translates of $`O^p`$ and thus has finite $`\mu'`$-measure, and every nonempty open subset $`V_0\subseteq F^p`$ has finitely many translates covering $`O^p`$ and thus satisfies $`\mu'(V_0)>0`$. Since $`F^p`$ is locally compact and Polish (hence second countable), $`\mu'`$ is a regular additive Haar measure on $`F^p`$. By uniqueness of additive Haar measure on $`F^p`$, $`\mu'`$ is a positive scalar multiple of $`\eta`$, and evaluating both measures on $`O^p`$ gives $`\mu'=\eta`$.

Fix a smaller-space finite adelic vector $`w`$, and obtain $`y_w`$ from $`w`$ by reshaping and applying $`\pi`$ entrywise. In the definition of the slice datum, the integration variable $`b`$ ranges over $`\Lambda_{S^c}`$. Its character factor is
```math
\psi_0\!\left(e_S\sum_{i\in p}a_i^*b_i\right)
=\psi_\pi\!\left(\sum_{i\in p}\pi(a_i^*)\pi(b_i)\right)
=\prod_{i\in p}\psi_\pi\!\left(\pi(a_i^*)\pi(b_i)\right),
```
where $`\psi_0`$ is the [standard-lattice additive character](../definitions/grh_std_lattice_psi0.md). The first equality uses [the evaluation](grh_psi_apply.md) of $`\psi_\pi`$ on projected finite adeles and the fact that $`\pi`$ is a ring homomorphism. The second uses the additive character law. By the definition of the [finite adelic vector of a splitting frame](../definitions/grh_fin_frame_vector.md), the finite frame multiplies the concatenated vector with blocks $`(a,b,\mathrm{vec}(\mathrm{vec}^{-1}(w)))`$. Applying $`\pi`$ to each output entry commutes with that matrix-vector product because each entry is a finite sum of products. Thus the argument of $`\Phi`$ after reshaping is exactly the one in the factorization hypothesis with $`y=y_w`$ and $`z=q(b)`$.

The integrand for $`\Xi(w)`$ is therefore the pullback under $`q`$ of the product of the character factors and this evaluation of $`\Phi`$. As a function of $`z\in F^p`$, that product is continuous by continuity of $`\Phi`$, the matrix operations, and $`\psi_\pi`$, whose continuity follows from [the integral conductor](grh_has_integral_conductor_psi.md) of $`\psi_\pi`$. The factorization makes the product vanish outside $`O^p`$. Since $`O^p`$ is compact, the product is integrable. The pushforward identity changes the measure to $`\eta`$ on $`F^p`$, and the indicator factors then restrict the integral to $`O^p`$, giving
```math
\Xi(w)=\int_{O^p}\Psi(y_w)\prod_{i\in p}\bigl[\psi_\pi(\pi(a_i^*)z_i)f_i(z_i)\bigr]\,d\eta(z).
```

If $`\Psi(y_w)=0`$, this integral is zero. If some $`f_i`$ vanishes throughout $`O`$, both the displayed integral and the product of one-variable integrals are zero. For the remaining case with $`p`$ nonempty, choose $`b_i\in O`$ with $`f_i(b_i)\ne0`$ for every $`i`$. Holding $`y=y_w`$ and every coordinate except $`z_i`$ at these points in the factorization expresses $`f_i|_O`$ as a continuous function divided by the nonzero constant $`\Psi(y_w)\prod_{j\ne i}f_j(b_j)`$. Each one-variable integrand is therefore continuous on the compact set $`O`$ and integrable there. The restriction of $`\eta`$ to $`O^p`$ is the product of the restrictions of $`\nu`$ to $`O`$. Fubini's theorem for finite products factors the integral. For empty $`p`$, the product space is a single point of mass one, so the same formula holds by direct evaluation. In every case,
```math
\Xi(w)=\left(\prod_{i\in p}\int_O\psi_\pi(\pi(a_i^*)b)f_i(b)\,d\nu(b)\right)\widetilde\Psi(w).
```
This identity holds for all $`w`$. By [compatibility of the naming map with complex scalar multiplication](grh_smul_name.md), the product of integrals passes outside the naming operator, and $`I_M(v_x)`$ is complex-linear in the adelic vector on which it acts. The remaining vector $`I_M(v_x)\mathcal N_{M,S}(\widetilde\Psi)\varphi^\circ_M`$ is $`\varphi_{v_x,\Psi}`$, giving the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L86-L108)

```lean
/-- Let 1 be adapted to u, Φ Schwartz–Bruhat with Φ(lu*⁻¹x + kuz + ιy) = ∏1_O f_i(z_i)·Ψ(y). The
slice of v ⊗ Φ at u*⁻¹κx is 0 unless x is integral off S ∪ S̄; then it is
c∏∫_O ψ(x̄_i t)f_i(t)dt·(real slice) ⊗ Ψ, with c = `vacuumFactor`. -/
lemma mixedTerm_localDatum [Fintype p] (h : ReadsAt S π) {D : (W'.hom V').Splitting _ p} {u} (hu :
  D.IsAdapted 1 u) {Φ U} (k : Φ ∈ schwartzBruhat U) x v {Ψ} (f : _ → _ → _) (H : ∀ y z, Φ (vecToMat
  ((D.frameAt 1 u).map (π ·.2) *ᵥ ((π ·.2) ∘ x ⊕ᵥ z ⊕ᵥ matToVec y))) = (∏ i, ite (z i ∈ O) (f i
  (z i)) 0) * Ψ y) : D.mixedTerm (u⁻¹.1ᴴ *ᵥ WeilData.scaleIdele E • x) (localDatum _ _ v Φ h) = (ite
  (∀ i, idem S.conjClosureᶜ * (x i).2 ∈ Ô E) (vacuumFactor hu).1 0 * ∏ i, ∫ t in V.O, h.ψ (π (star
  (x i).2) * t) * f i t) • localDatum W T (hu.mixedModel.slice (fun p ↦ (x p.2).1 p.1) v) Ψ h := by
  rw [mixedTerm_integrated hu, projReal_of_mem_finitePart (name_mem_finitePart ..), ← map_smul,
    mul_smul, smul_name]
  congr!; simp [realCoord, Units.smul_def]
  refine .trans (by aesop)
    ((hu.omega_name_of_isMixedLaw isMixedLaw_mixedTerm _ _ h.1 (h.isSchwartzBruhat k)).trans ?_)
  rw [projOn_vacElem, hu.mixedTerm_omega_vacElem.choose_spec.2, map_smul]; rcongr
  split <;> simp_all [vacuumFn, finVec, ← conjTranspose_mul, vacuumFactor]
  simp [← integral_indicator isCompact_O.measurableSet, Set.indicator, ← mul_ite_zero, -mul_ite,
    ← H, ← integral_mul_const, ← integral_fintype_prod_volume_eq_prod, sliceDatum, finFrameVector,
    mul_assoc, ← h.psi_apply, ↓dotProduct_smul, vecToMat, Matrix.map, entrywise]
  obtain ⟨⟨_, σ, _, e, f⟩, _⟩ := h.3, k.1.continuous, h.hasIntegralConductor_psi.1; refine .trans
    (by rcongr; erw [← map_prod h.ψ.toMonoidHom]; rfl') ((MeasurePreserving.mk ?z (by
    simpa [volume_O, volume_pi] using! (map_restrict_addHaar_eq (latticeMeasure ..) volume
      (.compLeft π p) ?z isOpen_integralBox.measurableSet
      (⟨σ ∘ ·, by simp [mem_integralBox, idem_compl, sub_mul, ← f, e, funext_iff]⟩)
    (.univ_pi fun _ ↦ isCompact_O.measurableSet) (.trans (by simp [Set.ext_iff, h.2]; tauto)
    integralBox_compl_inter)).1)).hasLaw.integral_comp ?_) <;> fun_prop
```
