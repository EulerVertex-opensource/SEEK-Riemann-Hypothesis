---
type: lemma
title: "Factorization of the Modulus Theta Kernel under a Direct Sum in the Second Space"
status: draft
source:
  kind: note
depends_on: [grh_theta_box_prod_target, grh_pair_weil_box_prod_target, grh_box_prod_integrated, grh_real_box_prod_poly_vector, grh_box_prod_name, grh_hom_signs_sum_target, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_mod_kernel, grh_space_sum, grh_weil_data, grh_space_2, grh_aut_char, grh_space_hom, grh_hom_signs, grh_box_prod, grh_modulus_lift_fn, grh_vec_to_mat, grh_name, grh_vac_elem, grh_poly_vector, grh_real_signs, grh_real_box_prod, grh_mod_datum, grh_integrated, grh_pair_weil, grh_space_theta, grh_pair_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernel_sum_right"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "85-89"
  statement_hash: "0d6139aed69b"
  proof_hash: "ff05667760dc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n',n_1`$ be finite index sets, fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$, and $`s_1:n_1\to\mathbb Z^\times`$ be sign functions. A [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,t)`$ consists of a matrix $`J`$ over $`E`$ indexed by $`I\times I`$ and a frame $`x\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ equals $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite adeles. Write $`G(E,t)`$ for the adelic unitary group of this standard form.

Let $`S`$ and $`T`$ be such spaces for $`(E,n,s)`$ and $`(E,n',s')`$. Let $`a,b\in\widehat{[U(1)]}`$, the group of [continuous circle-valued characters](../definitions/grh_aut_char.md) of $`U(1)(\mathbb A_E)`$ trivial on its diagonal rational points, where $`U(1)`$ is the norm-one group for CM conjugation. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\not\subseteq\bar w`$ for every nonzero prime ideal $`w`$. Let $`V`$ be a space for $`(E,n_1,s_1)`$ and $`b'\in\widehat{[U(1)]}`$.

Put $`R=\mathcal O_E/\mathfrak m`$ and let $`V_E^\infty`$ be the set of infinite places of $`E`$. Take arbitrary functions $`\Psi:\mathrm{Mat}_{n',n}(R)\to\mathbb C`$ and $`\Psi':\mathrm{Mat}_{n_1,n}(R)\to\mathbb C`$, and arbitrary complex polynomials $`P`$ and $`P'`$ with variable sets $`V_E^\infty\times(n'\times n)`$ and $`V_E^\infty\times(n_1\times n)`$, respectively. Let $`g\in G(E,s)`$, $`h\in G(E,s')`$, and $`h'\in G(E,s_1)`$.

For a matrix $`X`$ over $`R`$ with row set $`n'\sqcup n_1`$ and column set $`n`$, let $`X_T`$ and $`X_V`$ denote its two row blocks and put $`\Psi_\oplus(X)=\Psi(X_T)\Psi'(X_V)`$. Let $`P_\oplus`$ be the product of $`P`$ and $`P'`$ after renaming their row indices by the left and right injections into $`n'\sqcup n_1`$, respectively, leaving the place and column indices fixed. Form $`T\oplus V`$ by taking block diagonal sums of the matrices and frames and concatenating the signs. Write $`\mathrm{diag}(h,h')`$ for the block diagonal embedding of the pair $`(h,h')`$ in $`G(E,s'\sqcup s_1)`$. Then the [theta kernels for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$ satisfy

```math
\theta^{S,T\oplus V}_{a,bb'}[\Psi_\oplus,P_\oplus](g,\mathrm{diag}(h,h'))
=\theta^{S,T}_{a,b}[\Psi,P](g,h)\,\theta^{S,V}_{a,b'}[\Psi',P'](g,h').
```

## Proof

Put $`H_U=\mathrm{Hom}(S,U)`$, the [Hom space](../definitions/grh_space_hom.md), for $`U=T,V,T\oplus V`$. The coordinate set of $`H_{T\oplus V}`$ is $`(n'\sqcup n_1)\times n`$. Use the bijection

```math
(n'\times n)\sqcup(n_1\times n)\longrightarrow(n'\sqcup n_1)\times n
```

that inserts each row into its summand and fixes its column. The sign on each coordinate is the product of its row and column signs by the definition of the [product sign vector](../definitions/grh_hom_signs.md), so the bijection preserves signs. This is the splitting in the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md) for the identity reindexing of $`n'\sqcup n_1`$. Write $`\boxtimes`$ for the [box product](../definitions/grh_box_prod.md) along this splitting.

Let $`M`$ be the set of finite places dividing $`\mathfrak m`$. The defining condition on $`\mathfrak m`$ gives $`M\cap\bar M=\varnothing`$. For a residue-matrix function $`\Phi`$ on the coordinates of $`H_U`$, let $`L_\Phi=\mathrm{infl}_{\mathfrak m}(\Phi\circ\mathrm{vec}^{-1})`$ be its [inflation](../definitions/grh_modulus_lift_fn.md), where $`\mathrm{vec}^{-1}`$ is the [matrix of a function on index pairs](../definitions/grh_vec_to_mat.md). On a finite adelic matrix $`Y`$, the lift is zero if some entry fails to be integral at a place of $`M`$. Otherwise, it evaluates $`\Phi`$ on the matrix obtained by multiplying each entry by the finite adelic idempotent of $`M`$ and applying the chosen reduction $`\widehat{\mathcal O}_E\to R`$ entrywise. Hence

```math
L_{\Psi_\oplus}(Y)=L_\Psi(Y_T)L_{\Psi'}(Y_V).
```

Indeed, the integrality test for $`Y`$ is the conjunction of the tests for its two blocks. If either test fails, the combined lift and the product both vanish. If both pass, entrywise reduction commutes with restriction to each block, and the identity follows from the definition of $`\Psi_\oplus`$.

Write $`N_U(\Phi)=\mathcal N_M(L_\Phi)\varphi^\circ_{H_U}`$ for the result of applying the [naming map](../definitions/grh_name.md) at $`M`$ with function $`L_\Phi`$ to the [vacuum vector](../definitions/grh_vac_elem.md) of $`H_U`$. Since $`\mathfrak m`$ is a modulus with prime-divisor set $`M`$ and $`n'\times n`$, $`n_1\times n`$ are finite, both constituent lifts $`L_\Psi`$ and $`L_{\Psi'}`$ are Schwartz–Bruhat above $`M`$ by part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md). These facts, conjugate disjointness of $`M`$, and the identity for the lifts give exactly the hypotheses of [the box product of named vacuum vectors](grh_box_prod_name.md). Thus

```math
N_T(\Psi)\boxtimes N_V(\Psi')=N_{T\oplus V}(\Psi_\oplus).
```

For each polynomial $`Q`$ on the infinite-place coordinates of $`H_U`$, let $`v_Q`$ denote the [polynomial vector](../definitions/grh_poly_vector.md) in the corresponding Fock space. At the infinite places the coordinate splitting sends $`(w,(r,c))`$ to $`(w,(r,c))`$ with $`r`$ placed in its summand of $`n'\sqcup n_1`$. It preserves the signs because the [real sign function](../definitions/grh_real_signs.md) $`s_\infty`$ uses the coordinate sign at every place. The two polynomial renamings in the [external product of polynomial Fock vectors under a sign-preserving coordinate split](grh_real_box_prod_poly_vector.md) are therefore exactly those defining $`P_\oplus`$. That result gives $`v_P\boxtimes_\infty v_{P'}=v_{P_\oplus}`$, where $`\boxtimes_\infty`$ denotes the [external product of Fock vectors](../definitions/grh_real_box_prod.md) for this infinite-place splitting.

Let $`D_U(\Phi,Q)=v_Q\otimes\Phi\otimes\varphi^\circ`$ be the [modulus datum](../definitions/grh_mod_datum.md) on $`H_U`$ with residue function $`\Phi`$ and Fock vector $`v_Q`$. By definition it is $`I_{H_U}(v_Q)N_U(\Phi)`$, with $`I_{H_U}`$ the [integrated Heisenberg action](../definitions/grh_integrated.md). The [compatibility of the box product with integrated Heisenberg actions](grh_box_prod_integrated.md) for the same splitting puts the product of two integrated vectors into integrated form by taking the Fock product of their first inputs and the adelic product of their second inputs. The two product identities above give

```math
D_T(\Psi,P)\boxtimes D_V(\Psi',P')=D_{T\oplus V}(\Psi_\oplus,P_\oplus).
```

Write $`\omega_{a,\chi}(g,k)`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on $`H_U`$ with characters $`a,\chi`$ at $`(g,k)`$, and write $`\theta_{H_U}`$ for the [theta functional](../definitions/grh_space_theta.md) of $`H_U`$. The adelic matrix of $`\mathrm{diag}(h,h')`$ is block diagonal with blocks the matrices of $`h`$ and $`h'`$ by the matrix of the block diagonal sum. This verifies the matrix hypothesis of the [compatibility of the pair Weil representation with box products under a block-diagonal target action](grh_pair_weil_box_prod_target.md) with source $`S`$ and target $`T\oplus V`$. Set $`f=D_T(\Psi,P)`$ and $`f'=D_V(\Psi',P')`$. That result gives

```math
\omega_{a,bb'}(g,\mathrm{diag}(h,h'))(f\boxtimes f')
=\bigl(\omega_{a,b}(g,h)f\bigr)\boxtimes\bigl(\omega_{a,b'}(g,h')f'\bigr).
```

The frame of $`T\oplus V`$ is block diagonal with the frames of $`T`$ and $`V`$ by the definition of the [orthogonal sum](../definitions/grh_space_sum.md), which verifies the frame hypothesis of the [theta factorization under a block-diagonal target splitting](grh_theta_box_prod_target.md) for the same target splitting. Applying $`\theta_{H_{T\oplus V}}`$ to the last equality and using that result gives the product $`\theta_{H_T}(\omega_{a,b}(g,h)f)\,\theta_{H_V}(\omega_{a,b'}(g,h')f')`$. By the definitions of the [pair theta kernel](../definitions/grh_pair_theta.md) and of the theta kernel modulo $`\mathfrak m`$, the two factors are the two constituent kernels. On the left, the identity for the data vectors identifies $`f\boxtimes f'`$ with the datum of $`\Psi_\oplus,P_\oplus`$, so the left side is the theta kernel for $`S,T\oplus V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L85-L89)

```lean
/-- Seesaw identity in the second space: the kernel of (S, T ⊕ V) for characters a, bb′, the
product ΨΨ′ on the two row blocks and PP′, at (g, h ⊕ h′), is θ^{S,T}_{a,b}[Ψ,P](g,h) ·
θ^{S,V}_{a,b′}[Ψ′,P′](g,h′). -/
lemma modKernel_sum_right b' Ψ Ψ' P P' g h h' :
  modKernel S (T.sum V) a (b * b') 𝔪 (fun x ↦ Ψ x.toRows₁ * Ψ'
  x.toRows₂) (renameRowsCols .inl id P * renameRowsCols .inr id P') g (.sum (h, h')) = modKernel S T
  a b 𝔪 Ψ P g h * modKernel S V a b' 𝔪 Ψ' P' g h' := by erw [← theta_boxProd_target signs_comp_refl,
  ← pairWeil_boxProd_target, boxProd_integrated, realBoxProd_polyVector, boxProd_name] <;> aesop
```
