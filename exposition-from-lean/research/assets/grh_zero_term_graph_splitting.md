---
type: lemma
title: "The zero term of a doubled datum along a graph Lagrangian is a Weil matrix coefficient"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_eq_quot_mean, grh_theta_box_prod_source, grh_rho_box_prod, grh_pair_weil_of_mem_gamma, grh_exists_theta_neg_source, grh_is_theta_functional_raw_theta, grh_map_j, grh_map_u3f1]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_space_sum, grh_space_neg, grh_norm_neg_one_idele, grh_std_map, grh_box_prod, grh_splitting, grh_std_space_2, grh_splitting_zero_term, grh_space_theta, grh_aut_char, grh_weil_matrix_coeff, grh_rat_embed, grh_space_u3f1, grh_space_rat_vectors, grh_quot_mean, grh_data_inner, grh_adelic_heis, grh_std_form_2, grh_space_gamma, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "zeroTerm_graphSplitting"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "95-109"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$. Write $`U(J_S)(E)=\{\delta\in\mathrm{GL}_n(E):\delta^*J_S\delta=J_S\}`$ and $`\delta\mapsto x_S^{-1}\delta x_S`$ for the [rational embedding](../definitions/grh_rat_embed.md) into $`G(E,s)`$.

**The doubled space.** Let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$ (Gram matrix $`-J_S`$, signs $`-s`$, frame $`\varepsilon_{\mathbb A}x_S`$ with $`\varepsilon_{\mathbb A}`$ the [chosen idele with finite part of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$) and let $`D=S\oplus S^-`$ be the [direct sum](../definitions/grh_space_sum.md), indexed by $`n\sqcup n`$, with Gram matrix $`J_D=\mathrm{diag}(J_S,-J_S)`$. Let $`\boxtimes\colon\mathcal S(\mathrm{Hom}(S,T))\times\mathcal S(\mathrm{Hom}(S^-,T))\to\mathcal S(\mathrm{Hom}(D,T))`$ be the [box product](../definitions/grh_box_prod.md) for the sign-compatible bijection $`(m\times n)\sqcup(m\times n)\to m\times(n\sqcup n)`$ sending the copy of $`(i,j)`$ in the $`k`$-th summand to $`(i,\iota_k(j))`$. Let $`N\colon\mathcal S(\mathrm{Hom}(S,T))\to\mathcal S(\mathrm{Hom}(S^-,T))`$, $`(N\varphi)(X)=\overline{\varphi(\varepsilon_{\mathbb A}^{-1}X)}`$, be the negation transport (the [semilinear transport](../definitions/grh_std_map.md) for complex conjugation along multiplication of the adelic coordinates by $`\varepsilon_{\mathbb A}^{-1}`$), and let $`c_{S,T}\in\mathbb C`$ be the number of modulus one fixed, by a choice, among those provided by [the conjugation property of the negation transport](grh_exists_theta_neg_source.md). The *doubled datum* of $`f',f\in\mathcal S(\mathrm{Hom}(S,T))`$ is

```math
\Delta(f',f)=f\boxtimes\bigl(c_{S,T}\,Nf'\bigr)\in\mathcal S(\mathrm{Hom}(D,T)).
```

**Graph Lagrangians and zero terms.** For $`\delta\in U(J_S)(E)`$ the pair $`k_\delta=\begin{pmatrix}\delta\\-1\end{pmatrix}`$, $`l_\delta=\begin{pmatrix}\delta\\1\end{pmatrix}\tfrac12J_S^{-1}`$ (with the empty matrix) is a complete splitting of $`D`$ indexed by $`n`$, and its Lagrangian is the graph

```math
L_\delta=\{(\delta v,-v):v\in E^n\}\subseteq E^{n\sqcup n}.
```

For a Lagrangian $`L`$ of $`D`$ (an $`E`$-subspace of $`E^{n\sqcup n}`$ equal to its own orthogonal for $`(x,y)\mapsto x^*J_Dy`$) let $`Z_L\colon\mathcal S(\mathrm{Hom}(D,T))\to\mathbb C`$ be the zero term along $`L`$: with $`P_L=(k_L,l_L)`$ the complete splitting of $`D`$ indexed by $`\{1,\dots,r_L\}`$ (where $`r_L=\dim_E L`$) with Lagrangian $`L`$ fixed by a choice, $`Z_L=\theta_{\mathrm{Hom}(I_\varnothing,T)}\circ Z_{P_L^T}`$, where $`P_L^T`$ is the [splitting](../definitions/grh_splitting.md) of $`\mathrm{Hom}(D,T)`$ relative to $`\mathrm{Hom}(I_\varnothing,T)`$ (with $`I_\varnothing`$ the [standard space](../definitions/grh_std_space_2.md) on the empty index set) with matrices $`J_T^{-1}\otimes(k_L^*J_D)^{\mathsf T}`$, $`1\otimes(l_L^*J_D)^{\mathsf T}`$ and the empty matrix, $`Z_{P_L^T}`$ is its [zero-term operator](../definitions/grh_splitting_zero_term.md), and $`\theta_{\mathrm{Hom}(I_\varnothing,T)}`$ is the [theta functional](../definitions/grh_space_theta.md).

Let $`b`$ be an [automorphic character](../definitions/grh_aut_char.md) of the norm-one adeles and $`c^b_{f,f'}`$ the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md), $`c^b_{f,f'}(g)=\langle f',\omega_{1,b}(g,1)f\rangle_{\mathrm{Hom}(S,T)}`$. Then for every $`\delta\in U(J_S)(E)`$ and all $`f,f'\in\mathcal S(\mathrm{Hom}(S,T))`$,

```math
Z_{L_\delta}\bigl(\Delta(f',f)\bigr)=c^b_{f,f'}\bigl(x_S^{-1}\delta^{-1}x_S\bigr).
```

## Proof

This proof is conditional on the following six results for the given Weil datum: the [quotient-mean formula for the inner product](grh_data_inner_eq_quot_mean.md), [source theta factorization](grh_theta_box_prod_source.md), [Heisenberg equivariance of the box product](grh_rho_box_prod.md), [rational-point pullback formula](grh_pair_weil_of_mem_gamma.md), [negation phase identity](grh_exists_theta_neg_source.md), and [invariance of the raw theta functional](grh_is_theta_functional_raw_theta.md). All spaces, signs, finite index sets and characters in those statements are exactly of the types in the present Statement; the particular rational-point hypothesis is checked below.

Put $`A=\mathbb A_E`$, $`V=\mathrm{Hom}(S,T)`$, $`V^-=\mathrm{Hom}(S^-,T)`$ and $`W=\mathrm{Hom}(D,T)`$. Identify $`A^{m\times n}`$ with matrices $`Y=(Y_{ij})`$ using the ordered pair of indices $`(i,j)`$; thus

```math
(B\otimes C)\mathrm{vec}(Y)=\mathrm{vec}(BYC^{\mathsf T}).
```

Here $`\mathrm{vec}`$ merely records the entries with those indices and requires no ordering of either finite set. Embedded rational matrices will be written without the embedding symbol. Write $`X=x_V=x_T\otimes x_S^{-\mathsf T}`$ and

```math
R_V=X^{-1}E^{m\times n},\qquad
F_u^U(z)=\theta_U(\varrho_U(z)u)
\quad (u\in\mathcal S(U)).
```

For a framed space $`U`$, write $`J_{U,\mathrm{std}}=x_U^*J_Ux_U`$ for its [standard adelic form](../definitions/grh_std_form_2.md). The group $`R_V`$ is the [rational-vector subgroup](../definitions/grh_space_rat_vectors.md). The notation $`F_u^U`$ always means theta evaluation, not the underlying function in the vacuum model. Since $`\varrho_U(0)=1`$, the [theta functional](../definitions/grh_space_theta.md) equals the raw theta functional. It is continuous, and the [Heisenberg representation](../definitions/grh_space_u3f1.md) is continuous, so $`F_u^U`$ is continuous.

We first justify using the displayed graph splitting rather than the splitting chosen in the definition of $`Z_{L_\delta}`$. Put $`J=J_S`$. Direct block multiplication, using $`\delta^*J\delta=J`$, gives

```math
k_\delta^*J_Dk_\delta=0,\qquad
l_\delta^*J_Dl_\delta=0,\qquad
l_\delta^*J_Dk_\delta
=\tfrac12J^{-1}(\delta^*J\delta+J)=1.
```

We used $`(J^{-1})^*=J^{-1}`$ in the last equality. The residual space has empty indices, so its inclusion and all conditions involving it are empty matrices. The dimension equality is $`2|n|=2|n|`$. Thus this is a complete splitting, and the injective map $`v\mapsto(\delta v,-v)`$ has image $`L_\delta`$.

More generally, suppose two complete splittings $`P,C`$ have this same Lagrangian. Their isotropic frames $`k_P,k_C`$ are injective because $`l_P^*J_Dk_P=1`$ and $`l_C^*J_Dk_C=1`$. Their columns are therefore bases of the same rational subspace. There is an invertible rational change of basis $`B`$ with $`k_C=k_PB`$, also when the bases have different finite index sets. The isotropic frames of the corresponding Hom splittings satisfy

```math
\begin{aligned}
k_{C^T}
&=J_T^{-1}\otimes(k_C^*J_D)^{\mathsf T}\\
&=\bigl[J_T^{-1}\otimes(k_P^*J_D)^{\mathsf T}\bigr]
 (1_m\otimes\overline B)
=k_{P^T}(1_m\otimes\overline B).
\end{aligned}
```

Multiplying by $`x_W^{-1}`$ preserves this equality. The matrix $`1_m\otimes\overline B`$ is an invertible rational map between the parameter spaces and carries their entire rational lattices onto one another. Consequently it induces an isomorphism of their compact additive adelic quotients. An isomorphism of compact groups carries Haar probability measure to Haar probability measure: its pushforward is translation invariant and has total mass one, which characterizes that measure.

For completeness the integrands really are functions on these quotients. Fix any $`\Phi\in\mathcal S(W)`$. If $`K=x_W^{-1}k_{P^T}`$, then $`K^*J_{W,\mathrm{std}}K=0`$, by the splitting Gram identity and the frame identity. The [adelic Heisenberg bicharacter](../definitions/grh_adelic_heis.md) is therefore one on any pair $`KY,KY'`$. The model formula for the Heisenberg operators gives

```math
\varrho(a)\varrho(b)=\beta(a,b)\varrho(a+b).
```

For a rational parameter $`\gamma`$, $`K\gamma`$ belongs to $`R_W`$. Rational invariance of the raw theta functional now implies

```math
F_\Phi^W(K(Y+\gamma))
=\theta_W\bigl(\varrho_W(K\gamma)\varrho_W(KY)\Phi\bigr)
=F_\Phi^W(KY).
```

This continuous periodic function descends to a continuous function on the compact parameter quotient and is integrable there. Thus the defining [zero-term formula](../definitions/grh_splitting_zero_term.md), evaluated at the unique residual vector $`0`$, and the probability-measure change of variable above show that both complete splittings give the same scalar. The residual space is $`\mathrm{Hom}(I_\varnothing,T)`$; its theta evaluation at $`0`$ is precisely its theta functional, with no additional normalization. We may therefore compute $`Z_{L_\delta}`$ with $`P=(k_\delta,l_\delta)`$.

Write $`\varepsilon=\varepsilon_{\mathbb A}`$ and

```math
g=x_S^{-1}\delta^{-1}x_S,\qquad
Q=J_T^{-1}\otimes J_S^{\mathsf T},\qquad
\mathcal A=X^{-1}Q.
```

The matrix $`Q`$ is an invertible rational matrix, with inverse $`J_T\otimes J_S^{-\mathsf T}`$. Hence $`\mathcal A`$ is an invertible continuous additive map from $`A^{m\times n}`$ to itself, and

```math
\mathcal A(E^{m\times n})=X^{-1}E^{m\times n}=R_V.
```

It induces an isomorphism

```math
A^{m\times n}/E^{m\times n}\ \longrightarrow\ A^{m\times n}/R_V
```

preserving Haar probability measure. Its action in matrix coordinates is

```math
z=\mathrm{vec}^{-1}\bigl(\mathcal A\mathrm{vec}(Y)\bigr)
=x_T^{-1}J_T^{-1}YJ_Sx_S.
```

We next calculate $`K=x_W^{-1}k_{P^T}`$ explicitly. The frame of $`D`$ is $`\mathrm{diag}(x_S,\varepsilon x_S)`$, and therefore the inverse Hom frame acts on the first and second blocks by $`x_T^{-1}\otimes x_S^{\mathsf T}`$ and $`x_T^{-1}\otimes(\varepsilon x_S)^{\mathsf T}`$, respectively. Also

```math
k_\delta^*J_D=(\delta^*J_S,\ J_S),\qquad
\delta^*J_S=J_S\delta^{-1}.
```

It follows from the displayed Kronecker convention that the first and second matrix blocks of $`K\mathrm{vec}(Y)`$ are

```math
\begin{aligned}
x_T^{-1}J_T^{-1}Y\delta^*J_Sx_S
&=x_T^{-1}J_T^{-1}YJ_S\delta^{-1}x_S=zg,\\
x_T^{-1}J_T^{-1}YJ_S(\varepsilon x_S)&=\varepsilon z.
\end{aligned}
```

In particular the second component has a positive sign: the minus sign in the second block of $`k_\delta`$ cancels the minus sign in $`J_D`$.

The semilinear transport $`N`$ intertwines Heisenberg operators in the form

```math
\varrho_{V^-}(\varepsilon z)Nu=N\varrho_V(z)u. \qquad\text{(1)}
```

Here is a direct check, at the level of underlying vacuum-model functions. Set $`\phi(x)=\varepsilon^{-1}x`$. The defining bicharacter compatibility of the [semilinear transport](../definitions/grh_std_map.md) says

```math
\beta_{V^-}(\varepsilon z,x)
=\overline{\beta_V(z,\phi(x))}.
```

Thus, at an arbitrary model coordinate $`x`$, the left side of (1) is

```math
\beta_{V^-}(\varepsilon z,x)\,
\overline{u(\varepsilon^{-1}x-z)}
=\overline{\beta_V(z,\varepsilon^{-1}x)\,
 u(\varepsilon^{-1}x-z)},
```

which is the right side. The compatibility uses the prescribed negation of the signs at infinity and the norm $`-1`$ finite component of $`\varepsilon`$; it introduces no scalar phase.

Let $`c=c_{S,T}`$, the precise phase fixed in the Statement. Apply its defining negation phase identity to the vector $`\varrho_V(z)f'`$, and use (1) and complex linearity of the Heisenberg operators. We obtain

```math
\begin{aligned}
F_{cNf'}^{V^-}(\varepsilon z)
&=\theta_{V^-}\bigl(cN(\varrho_V(z)f')\bigr)\\
&=\overline{\theta_V(\varrho_V(z)f')}
=\overline{F_{f'}^V(z)}.
\end{aligned} \qquad\text{(2)}
```

No choice of a second phase is made. Heisenberg equivariance of the box product applies to the sign-compatible coordinate decomposition $`(m\times n)\sqcup(m\times n)\simeq m\times(n\sqcup n)`$. Source theta factorization applies because the source frame is exactly the block sum frame used above. These two assumed results and (2) give

```math
\begin{aligned}
F_{\Delta(f',f)}^W(K\mathrm{vec}(Y))
&=\theta_W\bigl((\varrho_V(zg)f)
 \boxtimes(\varrho_{V^-}(\varepsilon z)cNf')\bigr)\\
&=F_f^V(zg)\,\overline{F_{f'}^V(z)}.
\end{aligned} \qquad\text{(3)}
```

Write $`\Gamma_S=x_S^{-1}U(J_S)(E)x_S`$ and $`\Gamma_T=x_T^{-1}U(J_T)(E)x_T`$ for the [rational unitary subgroups](../definitions/grh_space_gamma.md). Now $`g`$ is the rational embedding of $`\delta^{-1}\in U(J_S)(E)`$, so $`g\in\Gamma_S`$; also $`1`$ is the rational embedding of $`1\in U(J_T)(E)`$, so $`1\in\Gamma_T`$. The characters $`1,b`$ have exactly the automorphic triviality required by the rational-point pullback formula. With $`h=\omega_{1,b}(g,1)f`$, that formula gives

```math
F_h^V(z)=F_f^V(zg). \qquad\text{(4)}
```

This applies to theta evaluation. In particular no assertion that the underlying vacuum-model function transforms by an unnormalized pullback is needed. The automorphic twist contributes no character scalar at this rational point: $`\det g`$ is the embedded rational norm-one element $`\det(\delta^{-1})`$, on which $`b`$ is one. All other Weil normalizations in (4) are precisely those of the assumed rational-point formula.

The function $`H(z)=F_h^V(z)\overline{F_{f'}^V(z)}`$ is a continuous function on $`A^{m\times n}`$ periodic under $`R_V`$. Indeed, for $`\gamma\in R_V`$, the Heisenberg composition identity and rational theta invariance give, for every model vector $`u`$,

```math
F_u^V(z+\gamma)=\beta_V(\gamma,z)^{-1}F_u^V(z).
```

The common multiplier has modulus one and cancels in the product defining $`H`$. Therefore $`H`$ descends to a continuous, hence integrable, function on the compact quotient by $`R_V`$. This also verifies that changing chosen representatives in either quotient has no effect.

Apply the zero-term defining integral to the complete splitting $`P^T`$, evaluate its residual theta functional at zero, and use (3), (4), and the isomorphism induced by $`\mathcal A`$. We obtain

```math
\begin{aligned}
Z_{L_\delta}(\Delta(f',f))
&=\int_{A^{m\times n}/E^{m\times n}}
 H\bigl(\mathcal A\mathrm{vec}(Y)\bigr)\,d[Y]\\
&=\int_{A^{m\times n}/R_V}F_h^V(z)\,
 \overline{F_{f'}^V(z)}\,d[z]\\
&=\langle f',h\rangle_V
=c^b_{f,f'}(x_S^{-1}\delta^{-1}x_S).
\end{aligned}
```

The penultimate equality is the assumed quotient-mean formula for the [model inner product](../definitions/grh_data_inner.md), with its first argument $`f'`$ and second argument $`h`$. The integrals use [Haar quotient means](../definitions/grh_quot_mean.md), each of total mass one. This explains why neither the rational matrix $`Q`$ nor the adelic frame $`X^{-1}`$ contributes a determinant factor: they identify both the ambient group and its rational lattice, and the measures are the normalized measures on the resulting quotients. All integrands above are integrable, so the convention assigning zero to a nonintegrable integral does not enter.

Finally, if $`n`$ or $`m`$ is empty, the relevant matrix space $`A^{m\times n}`$ and its quotient are singletons, carrying probability mass one. Empty Gram matrices and frames are invertible as maps of the zero module, every displayed block and Kronecker identity remains an identity of maps with the indicated indices, and the isotropic-basis change is the unique invertible empty map when appropriate. The residual space remains the empty Hom space, whose evaluation at zero is its theta functional. The phase identity and theta factorization already include empty indices. Consequently the same computation proves the claimed formula in these cases as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L95-L109)

```lean
lemma zeroTerm_graphSplitting δ f f' : (graphSplitting S δ).lagrangian.zeroTerm T
  (doubleDatum f' f) = weilMatrixCoeff b f f' (S.ratEmbed δ⁻¹) := by
```

The section variables supply `{E n m : Type} [Field E] [CMType E] [WeilData E] [Fintype n] [Fintype m] {s t} {S : Space E n s} {T : Space E m t} (b : AutChar E)`. In the same file, `doubleDatum` (line 56) is `(boxProd homSigns_sum_source).flip.comp ((exists_theta_negSource S T).choose • negSource.map)`, so `doubleDatum f' f = f ⊠ (c • negSource.map f')`, and `graphSplitting S δ` (line 65) is the complete splitting of `S.sum S.neg` with `k = fromRows δ (-1)` and `l = fromRows δ 1 * (2⁻¹ • S.J⁻¹)`, whose Lagrangian is the column span of `k`.
