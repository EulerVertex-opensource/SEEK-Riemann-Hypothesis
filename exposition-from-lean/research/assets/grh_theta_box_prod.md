---
type: lemma
title: "Factorization of the theta functional on box products"
status: draft
source:
  kind: note
depends_on: [grh_exists_maps_to_rat_vectors, grh_ext_of_vac_elem, grh_space_theta_apply, grh_theta_vac_elem_eq_prod_line_theta, grh_omega_box_prod, grh_box_prod_rho, grh_box_prod_vac_elem, grh_mem_rat_vectors_iff]
uses_definitions: [grh_space_theta, grh_box_prod, grh_signed_space, grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_rat_vectors, grh_norm_neg_one_idele, grh_vac_elem, grh_space_u3f1, grh_space_omega, grh_line_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_boxProd"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "151-158"
  statement_hash: "916c4d1f420e"
  proof_hash: "5b67d6d2282e"
---

## Statement

Let $`E`$ be a CM number field with a [chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md) and equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring. Let $`n,n_1,n_2`$ be finite index sets with sign functions $`s,s_1,s_2`$, respectively, taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and let $`e:n_1\sqcup n_2\to n`$ be a bijection satisfying $`s\circ e=s_1\sqcup s_2`$, where the right-hand side restricts to $`s_i`$ on $`n_i`$. Here a space with signs $`t`$ on $`m`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places. The matrix $`J_{\mathbb A_E}`$ is obtained from $`J`$ by the diagonal embedding.

Let $`V_1`$ and $`V_2`$ be such spaces for $`(E,n_1,s_1)`$ and $`(E,n_2,s_2)`$. Suppose the frame of $`V`$, with rows and columns pulled back along $`e`$, satisfies

```math
(x_V)_{e(a),e(b)}=\begin{pmatrix}x_{V_1}&0\\0&x_{V_2}\end{pmatrix}_{a,b}
\qquad(a,b\in n_1\sqcup n_2).
```

For each space $`U`$, write $`\mathcal S(U)`$ for its complex Banach vacuum model and $`\theta_U:\mathcal S(U)\to\mathbb C`$ for its [theta functional](../definitions/grh_space_theta.md). Then for every $`f_1\in\mathcal S(V_1)`$ and every $`f_2\in\mathcal S(V_2)`$,

```math
\theta_V(f_1\boxtimes_e f_2)=\theta_{V_1}(f_1)\,\theta_{V_2}(f_2),
```

where $`\boxtimes_e`$ is the project’s continuous bilinear [box product](../definitions/grh_box_prod.md) for the given sign compatibility. The index sets may be empty.

## Proof

For a space $`U`$ on an index set $`m`$, let $`R_U`$ denote its subgroup of [rational vectors](../definitions/grh_space_rat_vectors.md). By the [description of rational vectors in an adelic frame](grh_mem_rat_vectors_iff.md), an adelic vector $`z`$ lies in $`R_U`$ exactly when $`x_Uz`$ lies in the coordinatewise diagonal image of $`E^m`$ in $`\mathbb A_E^m`$. For a sign function $`t`$, write $`I_t`$ for the [signed diagonal space](../definitions/grh_signed_space.md). Let $`\phi(z_1,z_2)=(z_1\sqcup z_2)\circ e^{-1}`$ be the identification of the two blocks with the coordinates of $`V`$.

The frame hypothesis gives $`x_V\phi(z_1,z_2)=\phi(x_{V_1}z_1,x_{V_2}z_2)`$ by block matrix multiplication. The frame of $`I_t`$ is diagonal, with entry $`1`$ at a positive coordinate and the same [chosen idele](../definitions/grh_norm_neg_one_idele.md) $`\varepsilon_{\mathbb A}`$ at each negative coordinate. Thus $`s\circ e=s_1\sqcup s_2`$ gives $`x_{I_s}\phi(z_1,z_2)=\phi(x_{I_{s_1}}z_1,x_{I_{s_2}}z_2)`$. Since membership in the diagonal image of $`E^m`$ is coordinatewise, these identities give

```math
\begin{aligned}
\phi(z_1,z_2)\in R_V&\iff z_1\in R_{V_1}\text{ and }z_2\in R_{V_2},\\
\phi(z_1,z_2)\in R_{I_s}&\iff z_1\in R_{I_{s_1}}\text{ and }z_2\in R_{I_{s_2}}.
\end{aligned}
```

By [adelic unitary transport of rational vectors](grh_exists_maps_to_rat_vectors.md), choose $`g_i\in G(E,s_i)`$ carrying $`R_{I_{s_i}}`$ into $`R_{V_i}`$ for $`i=1,2`$. Set $`g=g_1\oplus_e g_2`$, the block-diagonal embedding using the sign compatibility. By its definition, the matrix of $`g`$ pulled back along $`e`$ is block diagonal with the matrices of $`g_1`$ and $`g_2`$ on the diagonal. Hence $`g\phi(z_1,z_2)=\phi(g_1z_1,g_2z_2)`$ for the matrix actions on adelic vectors. The two rational-vector equivalences show that $`g`$ carries $`R_{I_s}`$ into $`R_V`$.

Write $`\varphi^\circ_U`$ for the [vacuum](../definitions/grh_vac_elem.md) of $`U`$, $`\varrho_U`$ for its [Heisenberg operators](../definitions/grh_space_u3f1.md) and $`\omega_U`$ for its [Weil representation](../definitions/grh_space_omega.md). For $`y_i\in\mathbb A_E^{n_i}`$ put $`u_i(y_i)=\omega_{V_i}(g_i)\varrho_{V_i}(y_i)\varphi^\circ_{V_i}`$. The block matrix identity for $`g`$ supplies the hypothesis of the [Weil representation on box products for block-diagonal elements](grh_omega_box_prod.md), which moves the two Weil operators outside the box product as $`\omega_V(g)`$. Then [compatibility of the box product with Heisenberg operators](grh_box_prod_rho.md) combines the two Heisenberg translations into translation by $`\phi(y_1,y_2)`$, and [the box product of vacuum vectors is the vacuum vector](grh_box_prod_vac_elem.md) identifies the product of the vacua with $`\varphi^\circ_V`$. Thus

```math
u_1(y_1)\boxtimes_e u_2(y_2)=\omega_V(g)\varrho_V(\phi(y_1,y_2))\varphi^\circ_V.
```

Write $`\theta^{\mathrm{line}}_c(a)`$ for the [theta value on a signed line](../definitions/grh_line_theta.md). Applying the [factorization of the translated vacuum theta value into line theta values](grh_theta_vac_elem_eq_prod_line_theta.md), using the rational-vector inclusions for $`g,g_1,g_2`$, gives

```math
\begin{aligned}
\theta_V(u_1(y_1)\boxtimes_e u_2(y_2))
&=\prod_{j\in n}\theta^{\mathrm{line}}_{s(j)}\bigl(\phi(y_1,y_2)(j)\bigr)\\
&=\left(\prod_{a\in n_1}\theta^{\mathrm{line}}_{s_1(a)}(y_1(a))\right)
  \left(\prod_{b\in n_2}\theta^{\mathrm{line}}_{s_2(b)}(y_2(b))\right)\\
&=\theta_{V_1}(u_1(y_1))\,\theta_{V_2}(u_2(y_2)).
\end{aligned}
```

The middle equality reindexes the finite product along $`e`$ and splits it over the disjoint union. An empty block contributes the empty product $`1`$.

Both sides of the desired identity are complex-valued bilinear forms that are continuous in each variable. Fix $`y_1`$. With first argument $`u_1(y_1)`$, the two continuous linear maps on $`\mathcal S(V_2)`$ agree at every $`u_2(y_2)`$, so [extensionality on Weil transforms of Heisenberg translates of the vacuum](grh_ext_of_vac_elem.md) with $`g_2`$ gives equality for every second argument. Now fix any $`f_2\in\mathcal S(V_2)`$. The two continuous linear maps on $`\mathcal S(V_1)`$ agree at every $`u_1(y_1)`$ by the preceding step. Applying the same extensionality with $`g_1`$ gives equality for every $`f_1\in\mathcal S(V_1)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L151-L158)

```lean
/-- Suppose the coordinates of V split into two parts with signs s₁, s₂ and the point of V is
block diagonal with blocks the points of V₁, V₂. Then θ of the product of f₁ and f₂ is
θ(f₁)θ(f₂). -/
lemma Space.theta_boxProd {e : n₁ ⊕ n₂ ≃ n} (hs : s ∘ e = s₁ ⊕ᵥ s₂) {V₁ V₂} (h : V.x.1.submatrix e
  e = fromBlocks V₁.x 0 0 V₂.x) f₁ f₂ : V.θ (V.boxProd hs f₁ f₂) = θ V₁ f₁ * θ V₂ f₂ := by
  obtain ⟨⟨g, a⟩, ⟨k, b⟩, _⟩ := V₁.exists_mapsTo_ratVectors, V₂.exists_mapsTo_ratVectors, id hs
  congrm($((V₁.ext_of_vacElem g fun _ ↦ V₂.ext_of_vacElem k fun _ ↦ ?_ :
    .postcomp _ V.θ ∘L boxProd _ = .smulRight V₁.θ _)) _ _); simp [-θ_apply]
  rw [theta_vacElem_eq_prod_lineTheta a, theta_vacElem_eq_prod_lineTheta b, ← omega_boxProd (g :=
    blockEmb hs (g, k)), boxProd_rho, boxProd_vacElem, theta_vacElem_eq_prod_lineTheta] <;> simp_all
    [mem_ratVectors_iff, reindex_equiv e, signedSpace, entrywise]
```
