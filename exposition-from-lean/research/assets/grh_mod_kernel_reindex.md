---
type: lemma
title: "Invariance of the modulus theta kernel under coordinate relabelling"
status: draft
source:
  kind: note
depends_on: [grh_theta_box_prod, grh_omega_box_prod, grh_box_prod_integrated, grh_real_box_prod_poly_vector, grh_box_prod_name, grh_lift_fn_one, grh_name_box_indicator, grh_vac_elem_apply_eq_prod_line_theta, grh_space_theta_apply, grh_proj_on_vac_elem, grh_poly_vector_one, grh_vac_elem_mem_finite_part, grh_proj_real_of_mem_finite_part, grh_weil_model_complete_schwartz_bruhat, grh_reduction_surjective, grh_lift_fn_single]
uses_definitions: [grh_mod_kernel, grh_space_reindex, grh_pair_weil, grh_g_mat, grh_integrated, grh_poly_vector, grh_name, grh_std_space_2, grh_modulus_lift_fn, grh_space_hom, grh_weil_data, grh_space_2, grh_std_form_2, grh_vec_to_mat, grh_mod_datum, grh_proj_on, grh_proj_real, grh_pair_theta, grh_is_schwartz_bruhat_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernel_reindex"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "131-141"
  statement_hash: "00c6866a1388"
  proof_hash: "bec089265003"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for this CM type. Let $`n,n',n_1,n_2`$ be finite, possibly empty, index sets with sign functions $`s,s',s_1,s_2`$, respectively, valued in $`\mathbb Z^\times=\{1,-1\}`$. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Such a space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^\dagger J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the diagonal adelic image of $`J`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ has matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity over the finite adeles. Write $`G(E,s)`$ for the corresponding product of the archimedean unitary groups and the finite adelic unitary group of the identity form.

Fix continuous circle-valued characters $`a,b`$ of the norm-one adelic group that are trivial on its rational points. Fix a modulus $`\mathfrak m`$, a nonzero ideal of $`\mathcal O_E`$ prime to its conjugate, and put $`R=\mathcal O_E/\mathfrak m`$. Let $`e:n\to n_1`$ be a bijection with $`s\circ e^{-1}=s_1`$, and let $`e':n'\to n_2`$ be a bijection with $`s'\circ(e')^{-1}=s_2`$. For every function $`\Psi:\mathrm{Mat}_{n'\times n}(R)\to\mathbb C`$, every complex polynomial $`P`$ in variables indexed by $`V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and every $`g\in G(E,s)`$ and $`h\in G(E,s')`$, one has

```math
\theta^{S_1,T_1}_{a,b}[\Psi_1,P_1](g_1,h_1)=\theta^{S,T}_{a,b}[\Psi,P](g,h).
```

Here $`\theta^{S,T}_{a,b}[\Psi,P](g,h)`$ denotes the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$. The spaces $`S_1=e_*S`$ and $`T_1=e'_*T`$ are the [reindexed spaces](../definitions/grh_space_reindex.md), obtained by relabelling both indices of their matrices and adelic points along $`e,e'`$, respectively. The elements $`g_1=e_*g`$ and $`h_1=e'_*h`$ are obtained by the corresponding relabellings of the adelic unitary matrices. For $`X\in\mathrm{Mat}_{n_2\times n_1}(R)`$, the new function is $`\Psi_1(X)=\Psi((X_{e'(r),e(c)})_{r\in n',\,c\in n})`$. The polynomial $`P_1=(e',e)_*P`$ is obtained by renaming each variable $`X_{w,(r,c)}`$ to $`X_{w,(e'(r),e(c))}`$ and fixing the coefficients.

## Proof

Put $`Q=n'\times n`$, $`Q_1=n_2\times n_1`$, and $`d=e'\times e:Q\to Q_1`$. Write $`W=\mathrm{Hom}(S,T)`$ and $`W_1=\mathrm{Hom}(S_1,T_1)`$ for the [Hom spaces](../definitions/grh_space_hom.md). Their signs at $`(r,c)`$ and $`d(r,c)`$ are $`s'(r)s(c)`$ and $`s_2(e'(r))s_1(e(c))`$, respectively, so they agree. Let $`W_0=I_\varnothing`$ be the [standard definite space](../definitions/grh_std_space_2.md) on the empty index set. Use the bijection $`\iota:\varnothing\sqcup Q\to Q_1`$ that sends each element of the second summand to its image under $`d`$. The sign agreement defines the box product $`\boxtimes`$ with factors on $`W_0`$ and $`W`$ and values on $`W_1`$.

The frame of $`W`$ is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. Simultaneous row and column relabelling of square matrices preserves products, since the sum over the intermediate index is reindexed by a bijection. It preserves the identity and hence also commutes with inversion. The entries of the frame of $`W`$ at $`((r,c),(u,v))`$ are $`(x_T)_{r,u}(x_S^{-1})_{v,c}`$. The frame of $`W_1`$ has these same entries at $`(d(r,c),d(u,v))`$, by the definition of the reindexed spaces. Its pullback along $`\iota`$ is therefore block diagonal with the empty frame of $`W_0`$ and the frame of $`W`$. This is the matrix hypothesis of the [factorization of the theta functional on box products](grh_theta_box_prod.md).

Let $`A=\rho_{\mathrm{Hom}}(g,h)`$ and $`A_1=\rho_{\mathrm{Hom}}(g_1,h_1)`$ be the pair actions. On rectangular adelic matrices $`A`$ acts by $`X\mapsto hXg^{-1}`$. If $`D`$ transports such matrices by $`(DX)_{e'(r),e(c)}=X_{r,c}`$, then relabelling the two matrix multiplication sums gives $`D(hXg^{-1})=h_1(DX)g_1^{-1}`$. Thus the matrix of $`A_1`$ pulled back along $`\iota`$ is block diagonal with the matrix of the identity on $`W_0`$ and the matrix of $`A`$. This supplies the matrix hypothesis of [the Weil representation on box products for block-diagonal elements](grh_omega_box_prod.md). Also, the square matrices for $`g_1`$ and $`h_1`$ are obtained from those for $`g`$ and $`h`$ by changing the coordinate basis via the respective bijections. The determinant is unchanged by such a basis change, including in dimension zero. Since the determinant on $`G(E,s)`$ is the determinant of the underlying adelic matrix, evaluating the pair character gives the same scalar $`a(\det h)b(\det g)^{-1}`$ for both pairs.

Let $`M`$ be the set of finite places dividing $`\mathfrak m`$. The modulus condition makes $`M`$ disjoint from its conjugate. Write $`L,L_1`$ for the functions obtained by applying the [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$ to $`\Psi\circ\mathrm{vec}^{-1}`$ and $`\Psi_1\circ\mathrm{vec}^{-1}`$ on the respective residue-vector spaces, where $`\mathrm{vec}^{-1}`$ is the [matrix of a function on index pairs](../definitions/grh_vec_to_mat.md). Write $`L_0=\mathrm{infl}_{\mathfrak m}(1)`$ on the empty coordinate space. For a finite adelic vector $`z`$ indexed by $`Q_1`$, integrality of every coordinate at all places in $`M`$ holds for $`z`$ exactly when it holds for $`z\circ d`$. If it holds, masking the coordinates outside $`M`$ and reducing modulo $`\mathfrak m`$ use the same maps in each coordinate. The pullback in the definition of $`\Psi_1`$ therefore gives $`L_1(z)=L(z\circ d)`$. When integrality fails, both values are zero. Since $`L_0`$ is identically one by vacuous integrality, this is precisely the product of $`L_0`$ and $`L`$ under $`\iota`$.

For a space $`V`$ in this decomposition, denote its vacuum by $`\varphi^\circ_V`$ and put $`N_V(L')=\mathcal N_M(L')\varphi^\circ_V`$ for a finite adelic test function $`L'`$, where $`\mathcal N_M`$ is the [naming map](../definitions/grh_name.md) of $`V`$. Since $`\varnothing`$ and $`Q`$ are finite index sets and $`L_0`$ and $`L`$ are the lifts modulo the modulus $`\mathfrak m`$ of complex-valued functions on $`R^\varnothing`$ and $`R^Q`$, respectively, part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that both $`L_0`$ and $`L`$ are [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`M`$. For $`L_0`$, masking fixes the unique empty vector, and $`L_0`$ is constant on this compact singleton. For $`L`$, write $`P_M z`$ for the vector obtained by setting all components outside $`M`$ to zero. Inflation reads only $`P_M z`$, so $`P_M^2=P_M`$ gives $`L(P_M z)=L(z)`$. To see local constancy, expand the residue function on the finite set $`R^Q`$ as a linear combination of point indicators. By [surjectivity of reduction](grh_reduction_surjective.md), each residue vector has a coordinatewise integral lift. For such a representative, the [lift of the point indicator](grh_lift_fn_single.md) is the indicator of its congruence coset for the idele generating the modulus. These indicators are locally constant by part 5 of the same Schwartz–Bruhat result, so their finite linear combination $`L`$ is locally constant everywhere, including where integrality fails. If $`L(z)\ne0`$, then $`z`$ is integral at each place in $`M`$, so $`P_M z`$ lies in $`\prod_{w\in M}\mathcal O_{E_w}^{Q}`$ embedded by zero outside $`M`$. In particular it lies in the compact standard lattice $`\widehat{\mathcal O}_E^{Q}`$ used for the box indicator in part 2. With the function identity just proved and the conjugate disjointness of $`M`$, [the box product of named vacuum vectors](grh_box_prod_name.md) gives $`N_{W_0}(L_0)\boxtimes N_W(L)=N_{W_1}(L_1)`$.

Define $`F_0=I_{W_0}(v_1)N_{W_0}(L_0)`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md) and $`v_1`$ is the [polynomial vector](../definitions/grh_poly_vector.md) of the constant polynomial $`1`$. Define $`F=I_W(v_P)N_W(L)`$ and $`F_1=I_{W_1}(v_{P_1})N_{W_1}(L_1)`$. These last two vectors are the respective [modulus data](../definitions/grh_mod_datum.md) $`v_P\otimes\Psi\otimes\varphi^\circ`$ and $`v_{P_1}\otimes\Psi_1\otimes\varphi^\circ`$. At the infinite places the coordinate splitting induced by $`\iota`$ has an empty first summand and sends $`(w,(r,c))`$ in the second summand to $`(w,(e'(r),e(c)))`$. By the [external product of polynomial Fock vectors under a sign-preserving coordinate split](grh_real_box_prod_poly_vector.md), the real box product of $`v_1`$ and $`v_P`$ is $`v_{P_1}`$, since the embedded first polynomial is $`1`$ and the second is renamed by this map. Together with the identity for the named vectors, the [compatibility of the box product with integrated Heisenberg actions](grh_box_prod_integrated.md) now yields $`F_1=F_0\boxtimes F`$.

The empty factor contributes exactly one. By [the lift of the constant one function](grh_lift_fn_one.md), $`L_0`$ is the box indicator above $`M`$. Since [the integral-box indicator names the adelic projection](grh_name_box_indicator.md), its naming operator is the [finite-place averaging operator](../definitions/grh_proj_on.md) $`P^M_{W_0}`$, and [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md), so $`N_{W_0}(L_0)=\varphi^\circ_{W_0}`$. Since [the constant polynomial one gives the Gaussian vacuum](grh_poly_vector_one.md), $`v_1=\varphi^\circ_\varepsilon`$ with $`\varepsilon`$ the unique sign function on the empty archimedean coordinate set of $`W_0`$, and the integrated operator in $`F_0`$ is the [real vacuum projection](../definitions/grh_proj_real.md) $`P^\infty_{W_0}`$. It fixes $`\varphi^\circ_{W_0}`$, because [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md) and [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md). Thus $`F_0=\varphi^\circ_{W_0}`$. By [the evaluation of the theta functional](grh_space_theta_apply.md) at $`0`$, $`\theta_{W_0}(F_0)`$ is the value of this vacuum at zero in the project's theta realization. The hypothesis of the [factorization of the vacuum in the theta realization](grh_vac_elem_apply_eq_prod_line_theta.md) holds on $`W_0`$ because both adelic vectors attached to any rational vector on the empty index set are the unique empty vector. The resulting product at zero is empty, so $`\theta_{W_0}(F_0)=1`$.

Apply the box product formula for the Weil representation using the checked block matrix for $`A_1`$, and then apply the theta factorization using the checked block frame. Since the Weil representation sends the identity to the identity, this gives

```math
\theta_{W_1}\bigl(\omega_{W_1}(A_1)F_1\bigr)
=\theta_{W_0}(F_0)\,\theta_W\bigl(\omega_W(A)F\bigr)
=\theta_W\bigl(\omega_W(A)F\bigr).
```

By the definitions of the theta kernel modulo $`\mathfrak m`$, of the [pair theta kernel](../definitions/grh_pair_theta.md) and of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), each kernel value is the corresponding expression in this equality multiplied by its determinant character scalar, which can be taken outside the theta functional by complex linearity. The scalars agree, proving the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L131-L141)

```lean
/-- The theta kernel θ[Ψ, P](g, h) is unchanged when the coordinates of S and T are relabelled
by sign-compatible bijections e, e′ and Ψ, P, g, h are relabelled accordingly. -/
lemma modKernel_reindex e he e' he' Ψ P g h : modKernel (S.reindex (t := s₁) e he) (T.reindex (t :=
  s₂) e' he') a b 𝔪 (Ψ <| ·.submatrix e' e) (renameRowsCols e' e P) (.reindex e he g)
  (.reindex _ he' h) = modKernel S T a b 𝔪 Ψ P g h := by
  subst_vars; simp [pairWeil, G.det, U.det, ← G.mat.eq_1]
  convert mul_one _
  rw [← (_ : θ _ (ω _ 1 (integrated _ (polyVector _ 1) (name (stdSpace E Empty) _ (𝔪.liftFn 1)
    _))) = 1), ← theta_boxProd (e := .trans (.sumEmpty ..) (e'.prodCongr e)), ← omega_boxProd,
    boxProd_integrated, realBoxProd_polyVector, boxProd_name]; aesop
  all_goals simp [funext_iff, ← ext_iff, hom, Space.reindex, ← map_inv, liftFn_one,
    name_boxIndicator, vacElem_apply_eq_prod_lineTheta, θ_apply, reindex_equiv e, reindex_equiv e']
  aesop
```
