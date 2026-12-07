---
type: lemma
title: "The adelic form of prescribed type attached to an algebraic form"
status: draft
source:
  kind: note
depends_on: [grh_is_automorphic_alg_form_coeff, grh_prod_formal_degree, grh_gram_form_conj_weyl_rep_eq_ds_coeff, grh_mem_rapid_functions, grh_ds_coeff_one, grh_weyl_norm_sq_weyl_eval_perm_array, grh_is_haar_measure_haar_u, grh_scalar_of_commute_schur, grh_has_gap, grh_ds_coeff_inv, grh_ds_coeff_of_mem_max_compact_u, grh_coe_weyl_norm_sq, grh_is_probability_measure_haar_u, grh_schur_map]
uses_definitions: [grh_space_is_form, grh_type_kernel, grh_of_alg_form, grh_std_space_2, grh_space_is_std, grh_is_hc_param_2, grh_weyl_index, grh_conj_weyl_rep, grh_gram_form, grh_highest_vector, grh_ds_kernel, grh_alg_form, grh_alg_form_coeff, grh_rapid_functions, grh_haar_u, grh_schur_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isForm_ofAlgForm"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "64-67"
  statement_hash: "661216803b50"
  proof_hash: "29a2dbd47f8e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`\Phi`$ be its set of infinite places. Let $`n`$ be a finite index set and write $`N=|n|`$. Fix $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$, $`e:\Phi\to\mathbb Z`$, $`l:\Phi\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V=(J,y)`$ be a space of signs $`s`$, so $`J`$ is a matrix over $`E`$, $`y\in\mathrm{GL}_n(\mathbb A_E)`$, and $`y^*Jy`$, with $`J`$ embedded diagonally in the adeles, is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), namely $`s`$ is identically $`1`$ and $`y=1`$.

Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. Thus for every $`w\in\Phi`$, the map $`l_w:n\to\mathbb Z`$ is injective, and for every $`i\in n`$ there is a natural number $`p< N`$ such that

```math
l_w(i)=2\left(e_w+\sum_{p< h< N}\kappa_w(h)\right)+N-1-2p,
```

where the outer arithmetic is in $`\mathbb Z`$ and the sum is over natural numbers $`h`$.

Write $`G_\infty=\prod_{w\in\Phi}U(\mathrm{diag}s)`$, $`G_f=U(I_n)(\mathbb A_{E,f})`$, and $`G=G_\infty\times G_f`$. Let $`W=\mathbb C^{I_{n,\kappa}}`$, with $`I_{n,\kappa}`$ the [Weyl index set](../definitions/grh_weyl_index.md). Write $`\rho_s=\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) on $`W`$ for the signs $`s`$, $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ for the [Gram form on Weyl coordinates](../definitions/grh_gram_form.md), and $`v=v^+_{\kappa,l}`$ for the [highest weight coordinate vector](../definitions/grh_highest_vector.md). For every $`\psi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$, let $`F=F_\psi`$ be its [highest-vector coefficient](../definitions/grh_of_alg_form.md), and let $`e_{l,s}`$ be the [type kernel](../definitions/grh_type_kernel.md) (a function on $`G_\infty`$, not the integer weight $`e`$):

```math
F(g_\infty,g_f)=\bigl\langle v,\rho_s(g_\infty^{-1})\psi(g_f)\bigr\rangle_{G_{n,\kappa}},\qquad e_{l,s}(x)=\prod_{w\in\Phi}e_{l_w/2}(x_w),
```

where each local [discrete-series kernel](../definitions/grh_ds_kernel.md) $`e_{l_w/2}`$ uses the signs $`s`$. Here the space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of [algebraic forms](../definitions/grh_alg_form.md) consists of functions $`G_f\to W`$ with open right stabilizer and satisfying $`\psi(\gamma_f a)=\rho_1(\gamma_\infty)\psi(a)`$ for every $`\gamma\in U(I_n)(E)`$ and $`a\in G_f`$, using the rational embeddings for the standard space.

Then $`F`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e_{l,s}`$ on $`V`$. It is continuous and invariant under left translation by $`\Gamma_V=y^{-1}U(J)(E)y`$. There exists an open subgroup $`L\le G_f`$ such that $`F(g(1,k))=F(g)`$ for every $`k\in L`$ and $`g\in G`$. There exists $`C\in\mathbb R`$ such that $`|F(g)|\le C`$ for every $`g\in G`$. If $`e_{l,s}`$ is integrable for the designated measure on $`G_\infty`$, then for every $`g\in G`$,

```math
\int_{G_\infty}e_{l,s}(x)F\bigl(g(x,1)\bigr)\,dx=F(g).
```

## Proof

Since $`V=(J,y)`$ is standard, $`s=1`$ and $`y=1`$, so $`J_{\mathbb A_E}=y^*J_{\mathbb A_E}y=I_n`$ and hence $`J=I_n`$ by injectivity of the diagonal embedding $`E\hookrightarrow\mathbb A_E`$; thus $`V`$ is the [standard space](../definitions/grh_std_space_2.md) $`I_n`$ with all-positive signs. Write $`\rho=\rho_1`$ and let $`\ell:W\to\mathbb C`$ be the complex-linear functional $`\ell(z)=\langle v,z\rangle_{G_{n,\kappa}}`$. By the definitions of $`F_\psi`$ and of the [coefficient map](../definitions/grh_alg_form_coeff.md), $`F`$ is the coefficient function $`F^{\ell}_\psi`$ attached to $`\psi`$ by $`\ell`$. [The automorphy of coefficients of algebraic forms](grh_is_automorphic_alg_form_coeff.md) supplies continuity, left $`\Gamma_V`$-invariance, and right invariance under an open subgroup of $`G_f`$. Since all signs are $`1`$, [the rapid decay of automorphic functions when all signs agree](grh_mem_rapid_functions.md) applies. Membership in the space $`\mathcal A^{\mathrm{rd}}(V)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) gives rapid decay; taking $`B=0`$ in the rapid-decay bound $`|F(g)|\,\mathrm{ht}_V(g)^B\le C`$ (using $`\mathrm{ht}_V(g)^0=1`$) yields the required uniform bound $`|F(g)|\le C`$.

Assume $`e_{l,s}`$ is integrable and fix $`g=(a,t)\in G`$. Put $`b=\rho(a^{-1})\psi(t)`$. Since $`(ax)^{-1}=x^{-1}a^{-1}`$ and $`\rho`$ is a representation, we have

```math
F(g)=\ell(b),\qquad F\bigl(g(x,1)\bigr)=\ell\bigl(\rho(x^{-1})b\bigr).
```

Put $`D=|I_{n,\kappa}|`$. The local kernel is the local formal degree times the conjugate of the local coefficient. By [the product formula for the compact formal degrees](grh_prod_formal_degree.md), $`D`$ is the product of the formal degrees. By [the highest-vector coefficient of the conjugate Weyl representation](grh_gram_form_conj_weyl_rep_eq_ds_coeff.md), $`\langle v,\rho(x)v\rangle_{G_{n,\kappa}}`$ is the product of the conjugated local coefficients. Combining these identities, with the real degree product viewed in $`\mathbb C`$, yields

```math
e_{l,s}(x)=D\,\ell\bigl(\rho(x)v\bigr).
```

Evaluating the coefficient identity $`\langle v,\rho(x)v\rangle_{G_{n,\kappa}}=\prod_{w\in\Phi}\overline{\psi_{l_w}(x_w)}`$ at the identity $`x=1\in G_\infty`$ (where $`\rho(1)=\mathrm{id}_W`$) and applying [the Flensted–Jensen coefficient takes the value one at the identity](grh_ds_coeff_one.md) to each $`l_w`$ gives

```math
\ell(v)=\langle v,v\rangle_{G_{n,\kappa}}=\prod_{w\in\Phi}\overline{\psi_{l_w}(I_n)}=1.
```

For each $`w`$, injectivity of $`l_w`$ orders the $`N`$ rows strictly by decreasing value. Their positions $`p_w(i)=\#\{j\in n:l_w(j)>l_w(i)\}`$ therefore give a bijection from $`n`$ to $`\{0,\ldots,N-1\}`$. By definition, $`v`$ is the Weyl evaluation vector at the permutation array of these bijections. The [permutation-evaluation identity](grh_weyl_norm_sq_weyl_eval_perm_array.md) gives squared Weyl norm $`1`$, and [the squared Weyl norm equals the complex Gram quadratic form](grh_coe_weyl_norm_sq.md) gives $`\ell(v)=1`$ for this vector. If $`I_{n,\kappa}`$ were empty, the sum defining its Gram square would be zero. Thus $`D>0`$.

Each factor $`U(I_n)=\{u\in\mathrm{GL}_n(\mathbb C):u^*u=I_n\}`$ is closed and bounded in $`M_n(\mathbb C)`$, hence compact, so the finite product $`G_\infty=\prod_{w\in\Phi}U(I_n)`$ is compact. Since $`I_n^*=I_n`$ and $`I_n^2=I_n`$, [The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md) shows that the designated [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_1`$ on each factor $`U(I_n)`$ is a left Haar measure. Each factor has the identity form, so [the compact Cayley-chart measure has total mass one](grh_is_probability_measure_haar_u.md) gives $`\mu_1(U(I_n))=1`$. The finite product $`dx`$ is therefore left invariant and has total mass one. Let $`T_0\colon W\to W`$ be the complex-linear endomorphism $`T_0(z)=\ell(z)\,v`$. For $`x=(x_w)_{w\in\Phi}\in G_\infty`$, the matrix of $`\rho(x)`$ in the standard basis of $`W=\mathbb C^{I_{n,\kappa}}`$ is $`\bigl(\prod_{w\in\Phi}\det(\overline{x_w})^{e_w}\bigr)S_\kappa((\overline{x_w})_{w\in\Phi})`$, where $`S_\kappa`$ is the [Schur matrix](../definitions/grh_schur_2.md). To see that $`A\mapsto S_\kappa(A)`$ has polynomial entries, let $`R=\mathbb C[X_{w,a,b}\mid w\in\Phi,\ a,b\in n]`$ be the polynomial ring over $`\mathbb C`$ with one indeterminate for each matrix entry, and let $`X=(X_w)_{w\in\Phi}`$ be the generic tuple of $`n\times n`$ matrices over $`R`$ with $`(X_w)_{a,b}=X_{w,a,b}`$. For any complex tuple $`A=(A_w)_{w\in\Phi}\in\prod_{w\in\Phi}M_n(\mathbb C)`$, let $`\mathrm{ev}_A\colon R\to\mathbb C`$ be the unique $`\mathbb C`$-algebra homomorphism (in particular, unital ring homomorphism) sending each $`X_{w,a,b}`$ to $`(A_w)_{a,b}`$, so that applying $`\mathrm{ev}_A`$ entrywise to $`X`$ gives $`X^{\mathrm{ev}_A}=A`$. Since $`\Phi`$ and $`n`$ are finite and the source and target row sets at every $`w\in\Phi`$ are both equal to $`n`$ (so $`|n|\le|n|`$ and there is no natural number $`h`$ with $`|n|< h<|n|`$), [Schur matrices commute with extension of coefficients](grh_schur_map.md) yields

```math
S_\kappa(A)=S_\kappa^{\mathbb C}(X^{\mathrm{ev}_A})=\mathrm{ev}_A\bigl(S_\kappa^R(X)\bigr),
```

and hence each entry $`S_\kappa(A)_{ij}=S_\kappa^R(X)_{ij}\big|_{X=A}`$ is a fixed polynomial in the entries of $`A`$. Because every polynomial in the entries of $`A`$ is continuous and $`I_{n,\kappa}`$ is finite, $`A\mapsto S_\kappa(A)`$ is continuous on $`\prod_{w\in\Phi}M_n(\mathbb C)`$. On $`G_\infty=\prod_{w\in\Phi}U(I_n)`$, entrywise conjugation $`x_w\mapsto\overline{x_w}`$ is continuous, each $`\det(\overline{x_w})`$ is a continuous nonvanishing function on $`U(I_n)`$, and inversion on $`\mathbb C^\times`$ is continuous, so every integer power $`x_w\mapsto\det(\overline{x_w})^{e_w}`$ is continuous. Since $`\Phi`$ is finite, $`x\mapsto\rho(x)`$ is continuous into the finite-dimensional space $`\mathrm{End}_{\mathbb C}(W)`$, and since group inversion on $`U(I_n)`$ is given by $`x_w^{-1}=x_w^*`$ and is therefore continuous, the map $`x\mapsto\rho(x)T_0\rho(x^{-1})`$ is continuous on the compact group $`G_\infty`$. Being continuous on a compact space with values in a finite-dimensional complex normed space, it is bounded and Borel measurable (hence strongly measurable), and therefore Bochner integrable with respect to the probability measure $`dx`$. Define

```math
T=\int_{G_\infty}\rho(x)\,T_0\,\rho(x^{-1})\,dx\in\mathrm{End}_{\mathbb C}(W).
```

For every $`y\in G_\infty`$, left multiplication by $`\rho(y)`$ and right multiplication by $`\rho(y^{-1})`$ are continuous $`\mathbb C`$-linear endomorphisms of $`\mathrm{End}_{\mathbb C}(W)`$ and therefore commute with the Bochner integral. Left invariance of $`dx`$ then yields

```math
\rho(y)\,T\,\rho(y^{-1})
=\int_{G_\infty}\rho(yx)\,T_0\,\rho\bigl((yx)^{-1}\bigr)\,dx
=\int_{G_\infty}\rho(x)\,T_0\,\rho(x^{-1})\,dx
=T,
```

so $`T\rho(y)=\rho(y)T`$ for all $`y\in G_\infty`$. Given any tuple $`g=(g_w)_{w\in\Phi}`$ of complex $`n\times n`$ matrices satisfying $`g_w^*g_w=I_n`$, its entrywise complex conjugate $`y=(\overline{g_w})_{w\in\Phi}`$ satisfies $`y_w^*y_w=\overline{g_w^*g_w}=I_n`$ and hence lies in $`G_\infty`$. The matrix of $`\rho(y)`$ in the standard basis of $`W`$ is $`\bigl(\prod_{w\in\Phi}\det(g_w)^{e_w}\bigr)S_\kappa(g)`$, where the scalar prefactor is nonzero because each $`g_w`$ is unitary. Dividing the commutation relation with $`\rho(y)`$ by this nonzero scalar shows that the matrix of $`T`$ commutes with $`S_\kappa(g)`$ for every unitary tuple $`g`$. By [Schur’s lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), there exists $`c\in\mathbb C`$ such that $`T=c\,\mathrm{id}_W`$.

The trace is a continuous linear functional on $`\mathrm{End}_{\mathbb C}(W)`$, so it commutes with the integral defining $`T`$. Conjugation preserves the trace, and the rank-one map $`T_0(z)=\ell(z)v`$ has trace $`\ell(v)`$. Thus

```math
cD=\mathrm{tr}(T)=\int_{G_\infty}\mathrm{tr}(T_0)\,dx=\ell(v)=1,
```

where the integral of the constant uses the total mass one. Since $`D>0`$, this gives $`c=D^{-1}`$.

The same normalization can be seen in the highest-vector coefficient. Since $`\ell(v)=1`$ and the continuous $`\mathbb C`$-linear functional $`A\mapsto\ell(Av)`$ on $`\mathrm{End}_{\mathbb C}(W)`$ commutes with the Bochner integral defining $`T`$, we have

```math
c=c\,\ell(v)=\ell(Tv)
=\int_{G_\infty}\ell\bigl(\rho(x)\,T_0\bigl(\rho(x^{-1})v\bigr)\bigr)\,dx
=\int_{G_\infty}\ell\bigl(\rho(x)v\bigr)\,\ell\bigl(\rho(x^{-1})v\bigr)\,dx.
```

By [every real gap bound holds for all-positive Harish–Chandra parameters](grh_has_gap.md), each $`l_w`$ has gap $`0`$ for the constant sign $`1`$. Indeed, $`l_w`$ is injective, the parameter formula gives $`l_w(i)\equiv N-1\pmod 2`$, and there are no pairs of opposite signs. Thus [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md) gives $`\psi_{l_w}(x_w^{-1})=\overline{\psi_{l_w}(x_w)}`$ on $`U(I_n)`$. Together with [the highest-vector coefficient of the conjugate Weyl representation](grh_gram_form_conj_weyl_rep_eq_ds_coeff.md), this gives

```math
\ell\bigl(\rho(x)v\bigr)\,\ell\bigl(\rho(x^{-1})v\bigr)
=\left(\prod_{w\in\Phi}\overline{\psi_{l_w}(x_w)}\right)\left(\prod_{w\in\Phi}\psi_{l_w}(x_w)\right)
=\prod_{w\in\Phi}|\psi_{l_w}(x_w)|^2.
```

For the all-positive sign vector, the maximal compact subgroup is $`K_1=U(I_n)`$ itself, so [the discrete-series coefficient on the maximal compact subgroup](grh_ds_coeff_of_mem_max_compact_u.md) identifies each $`\psi_{l_w}`$ on $`U(I_n)`$ with a weight minor, a finite product of principal minors divided by powers of the nonvanishing determinant. Hence each $`x_w\mapsto|\psi_{l_w}(x_w)|^2`$ is continuous on the compact group $`U(I_n)`$, and therefore integrable with respect to the finite measure $`\mu_1`$. Fubini's theorem for the finite product measure $`dx=\prod_{w\in\Phi}d\mu_1(x_w)`$ yields

```math
c=\int_{G_\infty}\prod_{w\in\Phi}|\psi_{l_w}(x_w)|^2\,dx
=\prod_{w\in\Phi}\int_{U(I_n)}|\psi_{l_w}(x_w)|^2\,d\mu_1(x_w),
```

with real values viewed in $`\mathbb C`$. By definition of the [discrete-series kernel](../definitions/grh_ds_kernel.md), each local formal degree is $`\mathrm{deg}(l_w)=\bigl(\int_{U(I_n)}|\psi_{l_w}(x_w)|^2\,d\mu_1(x_w)\bigr)^{-1}`$, and by [the product formula for the compact formal degrees](grh_prod_formal_degree.md), $`\prod_{w\in\Phi}\mathrm{deg}(l_w)=D`$. Since $`D>0`$, every factor $`\mathrm{deg}(l_w)`$ is nonzero; by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md), every local integral $`\int_{U(I_n)}|\psi_{l_w}(x_w)|^2\,d\mu_1(x_w)`$ is nonzero and equals $`\mathrm{deg}(l_w)^{-1}`$. Hence

```math
c=\prod_{w\in\Phi}\mathrm{deg}(l_w)^{-1}=D^{-1}.
```

Finally, the integrand $`x\mapsto\ell(\rho(x)v)\,\ell(\rho(x^{-1})b)=\ell(\rho(x)\,T_0(\rho(x^{-1})b))`$ is continuous on $`G_\infty`$ and hence integrable, and the continuous $`\mathbb C`$-linear functional $`A\mapsto\ell(Ab)`$ commutes with the Bochner integral defining $`T`$. Pulling the constant $`D`$ out of the integral and using $`T=D^{-1}\mathrm{id}_W`$ with $`D>0`$ gives

```math
\begin{aligned}
\int_{G_\infty}e_{l,s}(x)F\bigl(g(x,1)\bigr)\,dx
&=D\int_{G_\infty}\ell\bigl(\rho(x)v\bigr)\,\ell\bigl(\rho(x^{-1})b\bigr)\,dx\\
&=D\int_{G_\infty}\ell\bigl(\rho(x)\,T_0\bigl(\rho(x^{-1})b\bigr)\bigr)\,dx\\
&=D\,\ell(Tb)=D\bigl(D^{-1}\ell(b)\bigr)=\ell(b)=F(g).
\end{aligned}
```

This proves the convolution identity at every $`g`$ under the stated integrability condition. Together with automorphy and boundedness, it gives all the conditions in the definition of a bounded automorphic form of type $`e_{l,s}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L64-L67)

```lean
lemma isForm_ofAlgForm : V.IsForm (typeKernel l s) (ofAlgForm l s ψ) :=
  i.std_induction ⟨isAutomorphic_algFormCoeff ψ, ((stdSpace ..).isAutomorphic_algFormCoeff
  ψ).mem_rapidFunctions.2.bounded, by simp [funext_iff, h.prod_formalDegree, h _,
  ← h.gramForm_conjWeylRep_eq_dsCoeff, ← Complex.ofReal_prod]⟩
```
