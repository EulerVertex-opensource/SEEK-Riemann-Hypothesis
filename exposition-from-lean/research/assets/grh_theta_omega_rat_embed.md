---
type: lemma
title: "Invariance of the theta functional under rational unitary points"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j, grh_space_theta_u3f1, grh_rho_box_prod, grh_theta_omega_rat_embed_of_mul_k, grh_sum_rat_embed, grh_is_theta_functional_raw_theta, grh_box_prod_rho, grh_sum_vec_at_point, grh_omega_box_prod, grh_gap_eq_smul, grh_space_witt, grh_box_prod_vac_elem, grh_data_inner_vac_elem_vac_elem, grh_data_ext]
uses_definitions: [grh_weil_data, grh_space_theta, grh_space_omega, grh_rat_embed, grh_space_sum, grh_space_neg, grh_vac_elem, grh_std_space_2, grh_space_2, grh_std_form_2, grh_stably_unram, grh_box_prod, grh_splitting, grh_hyp_sum, grh_space_rat_vectors, grh_vec_at_point, grh_raw_theta, grh_is_theta_functional]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_omega_ratEmbed"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "46-67"
  statement_hash: "735abe162927"
  proof_hash: "88bb23fe24fc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ over $`E`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Assume $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$.

Let $`\mathcal S(V)`$ be the adelic vacuum reproducing model of signs $`s`$, let $`\omega_V`$ be its [Weil representation](../definitions/grh_space_omega.md) of the adelic unitary group of the standard form, and let $`\theta_V`$ be its [theta functional](../definitions/grh_space_theta.md). For every $`\gamma\in U(J)(E)=\{g\in\mathrm{GL}_n(E):g^*Jg=J\}`$ and every $`f\in\mathcal S(V)`$,

```math
\theta_V\bigl(\omega_V(x^{-1}\gamma_{\mathbb A}x)f\bigr)=\theta_V(f).
```

Here $`\gamma_{\mathbb A}`$ is the entrywise diagonal adelic image of $`\gamma`$, and $`x^{-1}\gamma_{\mathbb A}x`$ is the matrix of the image of $`\gamma`$ under the [rational unitary homomorphism](../definitions/grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$ in the standard coordinates. The finite index set $`n`$ may be empty.

## Proof

Let $`V^-`$ be the [negation](../definitions/grh_space_neg.md) of $`V`$ and $`W=V\oplus V^-`$ the [direct sum](../definitions/grh_space_sum.md). The Weil datum includes that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), which is the hypothesis for forming $`V^-`$. By the definitions of negation and of the sum, the rational Gram matrix of $`W`$ is $`H=\mathrm{diag}(J,-J)`$. For each space $`X`$ below, write $`\omega^{\mathrm{rat}}_X(g)=\omega_X(x_X^{-1}gx_X)`$, let $`\varphi^\circ_X`$ denote its [vacuum element](../definitions/grh_vac_elem.md), and write $`\varrho_X`$ for its Heisenberg operators. Both maps defining $`\omega^{\mathrm{rat}}_X`$ are homomorphisms. Write $`f\boxtimes y`$ for the [box product](../definitions/grh_box_prod.md) from the two summands into $`W`$, using the identity identification of the disjoint union of their index sets.

Fix $`\gamma\in U(J)(E)`$ and put $`g_0=I`$, $`g_1=\gamma`$. The group of scalars $`z\in E^\times`$ with $`\bar z z=1`$ is infinite: the Weil datum $`\mathcal W_E`$ supplies an element $`j\in E`$ with $`\bar j=-j`$ and $`j\ne 0`$ (having positive imaginary part under each chosen complex embedding), so $`j-\bar j=2j\ne 0`$ because $`\mathrm{char}E=0`$; for each $`m\in\mathbb N`$, the element $`y_m=m+j\in E`$ satisfies $`y_m-\bar y_m=2j\ne 0`$ (as conjugation fixes $`\mathbb N`$), hence $`y_m\ne 0`$ and $`\bar y_m\ne 0`$, so $`u_m=1-(y_m-\bar y_m)y_m^{-1}=\bar y_m y_m^{-1}\in E^\times`$ satisfies $`\bar u_m u_m=(y_m\bar y_m^{-1})(\bar y_m y_m^{-1})=1`$, and $`u_m=1-2j(m+j)^{-1}`$ is injective in $`m\in\mathbb N`$ because $`2j\ne 0`$ and $`\mathrm{char}E=0`$. For each $`i\in\{0,1\}`$ the determinant $`\det(TI-g_i^*)`$ is a monic polynomial, so only finitely many $`z\in E`$ make $`zI-g_i^*`$ singular. Choose one unitary scalar $`z`$ outside both finite sets. By the [invertibility of the Gram matrix over the CM field](grh_is_unit_j.md), the matrix $`J`$ is invertible. Define

```math
A_i=(zI-g_i^*)J,\qquad b_i=A_i^{-1},\qquad
k_i=-\begin{pmatrix}b_i\\zb_i\end{pmatrix},\qquad
l_i=\begin{pmatrix}g_i\\I\end{pmatrix}.
```

The matrices $`A_i`$ are invertible. Direct block multiplication gives

```math
k_i^*Hk_i=(1-\bar z z)b_i^*Jb_i=0,\qquad
l_i^*Hl_i=g_i^*Jg_i-J=0,\qquad
l_i^*Hk_i=-g_i^*Jb_i+zJb_i=A_i b_i=I.
```

For each $`i`$, these are the three frame identities for a [splitting](../definitions/grh_splitting.md) $`D_i`$ of $`W`$ with zero residual space $`I_\varnothing`$, the [standard space](../definitions/grh_std_space_2.md) on the empty index set, and frame index set $`n`$. The residual embedding has no columns, so all three residual Gram identities hold, and the dimension identity is $`|n\sqcup n|=0+2|n|`$.

Let $`M_i`$ have columns $`l_i,k_i`$ in that order, followed by the empty residual block. Since the Gram matrix of the frame of a splitting is that of the [hyperbolic sum](../definitions/grh_hyp_sum.md) $`\mathbb H_n\oplus I_\varnothing`$ with the zero residual space, both $`M_i`$ have this same Gram matrix. This matrix is invertible by the [invertibility of the Gram matrix](grh_is_unit_j.md). Thus both $`M_i`$ have left inverses because a unit Gram matrix gives a left inverse. Apply [Witt’s extension theorem for frames](grh_space_witt.md) to $`M_1`$ and $`M_0`$ to obtain $`u\in U(H)(E)`$ with $`uM_1=M_0`$. In particular, $`ul_1=l_0`$ and $`uk_1=k_0`$.

Set $`q=\mathrm{diag}(\gamma,I)\in U(H)(E)`$. Since $`ql_0=l_1`$, the element $`uq`$ satisfies $`(uq)l_0=l_0`$. Apply the [theta invariance under a rational unitary element preserving an isotropic frame up to change of basis](grh_theta_omega_rat_embed_of_mul_k.md) to $`uq`$ using the swapped splitting $`D_0^{\mathrm{symm}}`$, whose $`k`$-frame is $`l_0`$, and the frame action $`I`$. Also, $`k_0=k_1A_1A_0^{-1}`$, by the displayed formulas for the two $`k`$-frames. Thus $`uk_1=k_1A_1A_0^{-1}`$, and the same lemma applies to $`u`$ with the splitting $`D_1`$ and the invertible frame action $`A_1A_0^{-1}`$. For every $`F\in\mathcal S(W)`$, the two applications and multiplicativity give

```math
\theta_W(F)=\theta_W(\omega^{\mathrm{rat}}_W(uq)F)=\theta_W(\omega^{\mathrm{rat}}_W(u)\omega^{\mathrm{rat}}_W(q)F)=\theta_W(\omega^{\mathrm{rat}}_W(q)F).
```

Since [the rational embedding preserves block diagonal sums](grh_sum_rat_embed.md), the adelic image of $`q`$ is the block sum of the adelic image of $`\gamma`$ and the identity on $`V^-`$. Its matrix has the block form given by the matrix of the block diagonal sum in adelic unitary groups. Consequently [the Weil representation on box products for block-diagonal elements](grh_omega_box_prod.md) gives, for every $`f\in\mathcal S(V)`$ and $`y\in\mathcal S(V^-)`$,

```math
\theta_W\bigl(\omega^{\mathrm{rat}}_V(\gamma)f\boxtimes y\bigr)=\theta_W\bigl(f\boxtimes y\bigr).
```

For fixed $`y`$, define the bounded linear functional $`L_y(f)=\theta_W(f\boxtimes y)`$. If $`a\in R_V`$, the group of [rational vectors](../definitions/grh_space_rat_vectors.md) of $`V`$, write $`a=x_V^{-1}r`$ for some $`r\in E^n`$, the [adelic coordinates](../definitions/grh_vec_at_point.md) of $`r`$. By the [adelic vectors at the point of a direct sum](grh_sum_vec_at_point.md), $`a\oplus 0=x_W^{-1}(r\oplus 0)`$ is a rational vector of $`W`$. The [compatibility of the box product with Heisenberg operators](grh_box_prod_rho.md) and $`\varrho_{V^-}(0)=I`$ give

```math
\varrho_V(a)f\boxtimes y=\varrho_W(a\oplus 0)(f\boxtimes y).
```

The functional $`\theta_W`$ equals the [raw theta functional](../definitions/grh_raw_theta.md) $`\theta^{\mathrm{raw}}_W`$ because $`\varrho_W(0)=I`$. It is invariant under rational Heisenberg operators because [the raw theta functional is invariant and normalized](grh_is_theta_functional_raw_theta.md). Applying it to the last equality shows that $`L_y`$ is rationally Heisenberg invariant. By [the uniqueness up to scalars of rationally Heisenberg invariant functionals](grh_gap_eq_smul.md), applied to the [theta functional](../definitions/grh_is_theta_functional.md) $`\theta^{\mathrm{raw}}_V`$, there is a scalar $`c_y\in\mathbb C`$ with $`L_y=c_y\theta_V`$, since $`\theta_V`$ likewise equals $`\theta^{\mathrm{raw}}_V`$. Hence

```math
c_y\bigl(\theta_V(\omega^{\mathrm{rat}}_V(\gamma)f)-\theta_V(f)\bigr)=0
```

for every $`f`$ and every $`y`$.

Suppose the difference in parentheses is nonzero for some $`f`$. Then $`c_y=0`$, hence $`L_y=0`$, for every $`y\in\mathcal S(V^-)`$. Put $`F_0=\varphi^\circ_V\boxtimes\varphi^\circ_{V^-}\in\mathcal S(W)`$, and for any $`F\in\mathcal S(W)`$ write $`\widetilde F(z)=\theta^{\mathrm{raw}}_W(\varrho_W(z)F)`$ for its attached theta-evaluation function at $`z\in\mathbb A_E^{n\sqcup n}`$. For any adelic vectors $`a,b\in\mathbb A_E^n`$, take $`y=\varrho_{V^-}(b)\varphi^\circ_{V^-}`$. The [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) and the [equivariance of the box product under adelic Heisenberg operators](grh_rho_box_prod.md) yield

```math
\begin{aligned}
\widetilde{F_0}(a\oplus b)
&=\theta_W\bigl(\varrho_W(a\oplus b)(\varphi^\circ_V\boxtimes\varphi^\circ_{V^-})\bigr)\\
&=\theta_W\bigl(\varrho_V(a)\varphi^\circ_V\boxtimes\varrho_{V^-}(b)\varphi^\circ_{V^-}\bigr)\\
&=L_y(\varrho_V(a)\varphi^\circ_V)=0.
\end{aligned}
```

Every adelic vector of $`W`$ has the form $`a\oplus b`$, and by linearity $`\widetilde 0(z)=\theta^{\mathrm{raw}}_W(\varrho_W(z)0)=0`$ for every $`z\in\mathbb A_E^{n\sqcup n}`$. By [extensionality by theta evaluation in the adelic Weil model](grh_data_ext.md), it follows that $`F_0=0`$ in $`\mathcal S(W)`$, that is, $`\varphi^\circ_V\boxtimes\varphi^\circ_{V^-}=0`$. But [the box product of vacuum vectors is the vacuum vector](grh_box_prod_vac_elem.md), so this product is $`\varphi^\circ_W`$, and the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md) gives $`\langle\varphi^\circ_W,\varphi^\circ_W\rangle_W=1`$, whereas the pairing of the zero vector with itself is zero. This contradiction proves the desired equality for every $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L46-L67)

```lean
/-- The theta functional is invariant under rational points: θ(ω(γ)f) = θ(f) for every γ in the
rational unitary group of V and every f in 𝒮(V). -/
lemma Space.theta_omega_ratEmbed [WeilData E] (γ : U V.J) f
    : V.θ (V.ω (V.ratEmbed γ) f) = V.θ f := let W := V.sum V.neg; by
    by_contra; suffices boxProd signs_comp_refl V.vacElem
      V.neg.vacElem = 0 by simpa using congr(W.dataInner $this $this)
    ext; choose z a _ using ((unitary E).subtype_injective.tendsto_cofinite.eventually (.all
      (![1, γ] ·|>.1.1ᴴ.finite_spectrum))).exists.imp fun _ h ↦ (h ·|>.mul V.isUnit_J)
    let D i : W.Splitting (stdSpace E Empty) n := by
      use -fromRows (a i).2 (z.1 • (a i).2), fromRows (![1, γ] i) 1, 0, ?_, ?_,
        .trans ?_ (a i).3 <;> simp [*, W, sub_mul, two_mul, smul_smul, ← Algebra.smul_def,
        neg_add_eq_sub, mem_U.1, ← ext_iff]
    have ⟨u, hu⟩ := W.witt (.of_isUnit_gram ((D 1).gram_eq_hypSum ▸ isUnit_J _)) (.of_isUnit_gram
      ((D 0).gram_eq_hypSum ▸ isUnit_J _)) (by simp)
    simp [fromCols_ext_iff] at hu; rw [← θ_ϱ, rho_boxProd]; set y := ϱ V.neg _ _
    have := theta_omega_ratEmbed_of_mul_k (u * U.sum rfl (γ, 1)) (D 0).symm 1 (by
      erw [Matrix.mul_assoc, fromBlocks_mul_fromRows]; aesop) (boxProd signs_comp_refl f y)
    erw [map_mul, map_mul, theta_omega_ratEmbed_of_mul_k u (D 1) (a 1 * (a 0)⁻¹) (by simp [↓hu, D]),
      sum_ratEmbed] at this
    obtain ⟨⟩ : ∃ c, _ ∘L (boxProd signs_comp_refl).flip y = c • _ :=
      V.isThetaFunctional_rawTheta.eq_smul fun _ ⟨x, h⟩ (f : 𝒮 V) ↦ by
      simpa [← h] using! congr(W.rawTheta $(boxProd_rho signs_comp_refl ..)).trans
        (W.isThetaFunctional_rawTheta.1 _ ⟨x ⊕ᵥ 0, sum_vecAtPoint ..⟩ _)
    simp_all [θ, DFunLike.ext_iff, omega_boxProd signs_comp_refl (mat_sum _)]
```
