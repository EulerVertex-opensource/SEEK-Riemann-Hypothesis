---
type: lemma
title: "Transformation of the theta integral under a change of adelic frames"
status: draft
source:
  kind: note
depends_on: [grh_exists_eq_move, grh_space_theta_apply, grh_ext_of_vac_elem, grh_theta_vac_elem_eq_prod_line_theta, grh_smul_eq_mat_mul_vec, grh_on_hom_mul_vec, grh_mem_rat_vectors_hom, grh_exists_maps_to_rat_vectors, grh_exists_has_fund_domain_to_adele, grh_is_embedding_rat_coord_matrix, grh_mem_gamma_iff_rat_coord_matrix, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_weil_data, grh_to_adele_2, grh_to_unitary, grh_split_tame_char, grh_theta_large, grh_space_hom, grh_rank_twist, grh_theta_integral, grh_local_datum, grh_name, grh_space_gamma, grh_pair_theta_ker, grh_pair_theta, grh_pair_weil, grh_g_mat, grh_real_heis, grh_stably_unram, grh_line_theta, grh_named_vector, grh_theta_kernel_swap, grh_space_quot_measure, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaLarge_move"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "45-62"
  statement_hash: "0a157d8af180"
  proof_hash: "6d995f4e1842"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`n,a`$ be finite index sets, with sign functions $`s:n\to\{\pm1\}`$ and $`t:a\to\{\pm1\}`$. Let $`W,W_1\in\mathrm{Space}(E,n,s)`$ and $`V,V_1\in\mathrm{Space}(E,a,t)`$. Here a space of signs $`r`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(r)`$ at each infinite place and the identity at the finite adeles. Write $`G(E,r)`$ for the adelic unitary group of this standard form, and write $`M(g)`$ for the adelic matrix of $`g`$ under the [identification](../definitions/grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$. Fix [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Take $`c\in\mathrm{GL}_n(E)`$ and $`k\in G(E,s)`$ and suppose that

```math
x_W=c_{\mathbb A}^{-1}x_{W_1}M(k),
```

where $`c_{\mathbb A}`$ is the entrywise diagonal adelic image of $`c`$.

For every $`\mu:V_E^\infty\to\mathbb Z`$ and every [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$, with finite set of places $`P_{\mathfrak c}`$, there is a complex number $`u`$ of modulus one such that, for every $`v`$ in the archimedean vacuum model of signs $`\varepsilon(w,i,j)=t(i)s(j)`$ on $`V_E^\infty\times(a\times n)`$, every function $`\Phi:\mathrm{Mat}_{a\times n}(\prod_{w\in P_{\mathfrak c}}E_w)\to\mathbb C`$, and every $`g\in G(E,s)`$,

```math
\theta^{\mathrm{lg}}_{\mathfrak c,W,V}(v,\Phi)(g)
=u\,\theta^{\mathrm{lg}}_{\mathfrak c,W_1,V_1}(v,\Phi)(kg).
```

Here $`\theta^{\mathrm{lg}}_{\mathfrak c,W,V}`$ is the [theta integral with equal rank twists](../definitions/grh_theta_large.md) for the spaces $`W,V`$. The archimedean vacuum model is the space of integrable functions satisfying the reproducing identity for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$, Gaussian $`e(x)=\exp(-\|x\|^2/2)`$, and Lebesgue measure scaled by $`\pi^{-1}`$ per complex coordinate. The theta integral is a Bochner integral, with value zero for a nonintegrable integrand.

## Proof

Apply [Landherr's theorem for Hermitian spaces with adelic points](grh_exists_eq_move.md) to $`(V_1,V)`$, using that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), as supplied by the Weil data. It gives $`c'\in\mathrm{GL}_a(E)`$ and $`k'\in G(E,t)`$ with

```math
(c')^*J_{V_1}c'=J_V,\qquad x_V=(c'_{\mathbb A})^{-1}x_{V_1}M(k').
```

The conjugation isomorphism sends a rational unitary matrix $`\gamma`$ for $`J_V`$ to $`c'\gamma(c')^{-1}`$ for $`J_{V_1}`$. Since the rational embedding for a space $`Y`$ is $`\gamma\mapsto x_Y^{-1}\gamma_{\mathbb A}x_Y`$, the frame identity identifies these two rational embeddings by conjugation by $`k'`$. Taking their images gives $`k'\Gamma_V(k')^{-1}=\Gamma_{V_1}`$.

Put $`H=\mathrm{Hom}(W,V)`$ and $`H_1=\mathrm{Hom}(W_1,V_1)`$, the [Hom spaces](../definitions/grh_space_hom.md), and let $`p=\rho_{\mathrm{Hom}}(k,k')`$, where $`\rho_{\mathrm{Hom}}`$ is the action of the pair of unitary groups on Hom matrices. The spaces $`H`$ and $`H_1`$ have the same sign function $`\sigma(i,j)=t(i)s(j)`$ on $`a\times n`$. Thus they have a common adelic model $`\mathcal S`$, with common Heisenberg operators $`\eta`$, vacuum $`e_0`$, and Weil representation $`\omega`$. Their theta functionals are denoted by $`\theta_H`$ and $`\theta_{H_1}`$. By [adelic unitary transport of rational vectors](grh_exists_maps_to_rat_vectors.md), choose $`b\in G(E,\sigma)`$ that sends the rational vectors of the standard space of signs $`\sigma`$ into the rational vectors $`R_H`$ of $`H`$.

The element $`pb`$ sends those same standard rational vectors into $`R_{H_1}`$. Indeed, let $`y`$ be such a vector, and identify $`b\cdot y`$ with an $`a\times n`$ adelic matrix $`Y`$. By the description of [rational vectors in the adelic Hom space](grh_mem_rat_vectors_hom.md), $`x_VYx_W^{-1}`$ is the diagonal adelic image of a matrix over $`E`$. By [the adelic unitary action on Hom matrices](grh_on_hom_mul_vec.md), $`(pb)\cdot y`$ is represented by $`M(k')Y M(k)^{-1}`$. The two frame identities give

```math
x_{V_1}M(k')Y M(k)^{-1}x_{W_1}^{-1}
=c'_{\mathbb A}\bigl(x_VYx_W^{-1}\bigr)c_{\mathbb A}^{-1}.
```

This is the diagonal adelic image of the rational matrix obtained by multiplying the rational representative of $`x_VYx_W^{-1}`$ on the left by $`c'`$ and on the right by $`c^{-1}`$. Another application of that description proves the required inclusion.

Now apply the [factorization of the translated vacuum theta value into line theta values](grh_theta_vac_elem_eq_prod_line_theta.md) to $`(H,b)`$ and $`(H_1,pb)`$. For each adelic vector $`z`$ indexed by $`a\times n`$, both evaluations below are the same product of [line theta values](../definitions/grh_line_theta.md) $`\theta^{\mathrm{line}}`$ for the signs $`\sigma(i,j)`$ and the coordinates $`z_{ij}`$. Since $`\omega`$ is a representation, this gives

```math
(\theta_{H_1}\circ\omega(p))\bigl(\omega(b)\eta(z)e_0\bigr)
=\theta_{H_1}\bigl(\omega(pb)\eta(z)e_0\bigr)
=\theta_H\bigl(\omega(b)\eta(z)e_0\bigr).
```

The two functionals are continuous and complex-linear. By [extensionality on Weil transforms of Heisenberg translates of the vacuum](grh_ext_of_vac_elem.md) with the element $`b`$, their agreement on all these vectors yields $`\theta_{H_1}\circ\omega(p)=\theta_H`$ on $`\mathcal S`$.

Fix $`\mathfrak c`$. Let $`\nu`$ be the character of $`\mathfrak c`$, let $`\upsilon_{U(1)}`$ be the restriction of the splitting character to the norm-one ideles, and put $`\chi=\nu^{-1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$. This is the circle-valued [rank twist](../definitions/grh_rank_twist.md) $`\nu^{-1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$ used in both character slots of $`\theta^{\mathrm{lg}}_{\mathfrak c}`$. Set $`u=\chi(\det k\, (\det k')^{-1})`$, where each determinant lies in the group of norm-one adeles. This defines a single unit-modulus scalar before choosing $`v,\Phi,g`$.

For any $`v,\Phi`$, the two instances of the [local datum](../definitions/grh_local_datum.md) $`\varphi_{v,\Phi}`$ give the same $`f\in\mathcal S`$. In both cases, the [named vector](../definitions/grh_named_vector.md) uses the pullback of $`\Phi`$ by entrywise evaluation at $`P_{\mathfrak c}`$. Unfolding the [naming map](../definitions/grh_name.md), the chosen generalized inverse is that of the same Schrödinger combination map. Its output is used in the same Heisenberg combination of operators on the common model and applied to the same vacuum. The archimedean integrated operator attached to $`v`$ is also the same, since its Heisenberg representation and real-coordinate identification depend on the common signs and Weil data.

For these data write $`K_{Y,Z}(g,h)=\theta^{Y,Z}_{\chi,\chi}(f)(g,h)`$ for either pair, where $`\theta^{Y,Z}_{\chi,\chi}`$ is the [pair theta kernel](../definitions/grh_pair_theta.md). Write $`d=\rho_{\mathrm{Hom}}(g,h)`$. The homomorphism property of $`\rho_{\mathrm{Hom}}`$ gives $`\rho_{\mathrm{Hom}}(kg,k'h)=pd`$. The functional identity just proved implies $`\theta_{H_1}(\omega(pd)f)=\theta_H(\omega(d)f)`$. By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{\chi,\chi}`$ and complex linearity of the theta functionals, the other factor in the kernel is the determinant character. Multiplicativity of the determinants and of $`\chi`$ gives

```math
u\,\frac{\chi(\det(k'h))}{\chi(\det(kg))}
=\frac{\chi(\det h)}{\chi(\det g)}.
```

Consequently $`K_{W,V}(g,h)=uK_{W_1,V_1}(kg,k'h)`$ for every $`h\in G(E,t)`$.

To integrate this identity, use $`T(h)=k'h`$ on $`G(E,t)`$ and $`\varphi(\gamma)=k'\gamma(k')^{-1}`$ from $`\Gamma_V`$ onto $`\Gamma_{V_1}`$. The map $`T`$ preserves the ambient Haar measure by left invariance, and $`\varphi`$ preserves counting measure because bijections preserve counting measure. They are equivariant for the left subgroup actions because $`T(\gamma h)=\varphi(\gamma)T(h)`$. For fixed $`kg`$ and $`f`$, the function $`F(h)=K_{W_1,V_1}(kg,h)`$ is measurable by continuity of the pair theta kernel and is invariant under left multiplication by $`\Gamma_{V_1}`$ by [swapping the two factors of the theta kernel](../definitions/grh_theta_kernel_swap.md) and the left invariance of the theta kernel under rational points. Since $`E`$ is totally complex and $`a`$ is finite, the product over the $`a\times a`$ entries of a [volume-one adelic fundamental domain](grh_exists_has_fund_domain_to_adele.md) is a measurable fundamental domain $`D`$ of volume one for the diagonal rational matrices. The difference set $`D-D`$ contains a neighborhood of zero by positivity of Haar measure and meets the rational matrices only at zero by uniqueness of representatives. Thus the rational matrix lattice is discrete. For each $`Y\in\{V,V_1\}`$, the [frame map](grh_is_embedding_rat_coord_matrix.md) $`g\mapsto x_Y M(g)x_Y^{-1}`$ is continuous and injective, and the [entrywise criterion](grh_mem_gamma_iff_rat_coord_matrix.md) sends $`\Gamma_Y`$ into this discrete lattice. The preimage of the singleton identity matrix therefore isolates the identity in $`\Gamma_Y`$. Each subgroup is discrete and inherits second countability from $`G(E,t)`$, so it is countable. Its counting measure is consequently $`\sigma`$-finite and is invariant under inversion. Since $`G(E,t)`$ is locally compact, second-countable and Hausdorff with its Borel structure, [part 3 of the cutoff theorem](grh_adelic_cutoff_finite_volume_level.md) guarantees the existence of a counting-measure cutoff for each left action, so the chosen densities $`b`$ for $`\Gamma_V`$ and $`b_1`$ for $`\Gamma_{V_1}`$ in the [cutoff-weighted Haar measures](../definitions/grh_space_quot_measure.md) $`\mu_V=b\,m`$ and $`\mu_{V_1}=b_1\,m`$ (where $`m`$ is the ambient left Haar measure on $`G(E,t)`$) are measurable cutoffs satisfying $`\sum_{\gamma\in\Gamma_V}b(\gamma h)=1`$ and $`\sum_{\gamma_1\in\Gamma_{V_1}}b_1(\gamma_1 h)=1`$ for all $`h\in G(E,t)`$. Set $`c(h)=b_1(T(h))`$. Because $`T`$ is measurable, equivariant ($`T(\gamma h)=\varphi(\gamma)T(h)`$), and $`\varphi\colon\Gamma_V\xrightarrow{\sim}\Gamma_{V_1}`$ is a bijection, $`c`$ is also a measurable cutoff for $`\Gamma_V`$: $`\sum_{\gamma\in\Gamma_V}c(\gamma h)=\sum_{\gamma\in\Gamma_V}b_1(\varphi(\gamma)T(h))=\sum_{\gamma_1\in\Gamma_{V_1}}b_1(\gamma_1 T(h))=1`$. For any $`\Gamma_V`$-invariant measurable function $`q\colon G(E,t)\to[0,\infty]`$, inserting $`1=\sum_{\gamma\in\Gamma_V}c(\gamma h)`$ into $`\int q(h)b(h)\,dm(h)`$, applying Tonelli's theorem (as $`\Gamma_V`$ is countable), and substituting $`h\mapsto\gamma^{-1}h`$ using left invariance of $`m`$ and $`\Gamma_V`$-invariance of $`q`$ gives

```math
\int q(h)b(h)\,dm(h)=\sum_{\gamma\in\Gamma_V}\int q(h)b(h)c(\gamma h)\,dm(h)=\sum_{\gamma\in\Gamma_V}\int q(h)c(h)b(\gamma^{-1}h)\,dm(h)=\int q(h)c(h)\,dm(h).
```

For every Borel set $`B\subseteq\mathbb C`$, the function $`q(h)=\mathbf 1_B(F(T(h)))`$ is measurable and $`\Gamma_V`$-invariant (since $`F(T(\gamma h))=F(\varphi(\gamma)T(h))=F(T(h))`$), so the identity above together with preservation of $`m`$ by $`T`$ yields

```math
\mu_V\bigl((F\circ T)^{-1}(B)\bigr)=\int \mathbf 1_B(F(T(h)))b_1(T(h))\,dm(h)=\int \mathbf 1_B(F(h))b_1(h)\,dm(h)=\mu_{V_1}(F^{-1}(B)).
```

Thus $`F\circ T`$ under $`\mu_V`$ and $`F`$ under $`\mu_{V_1}`$ have identical distributions, and hence equal Bochner integrals (when nonintegrable, both integrals are zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md)).

Finally, integrate the pointwise kernel identity against $`\mu_V`$ and pull out the constant $`u`$. The change of variables identifies the remaining integral with the integral of $`K_{W_1,V_1}(kg,h)`$ against $`\mu_{V_1}`$. By the definitions of the [theta integral over the second unitary variable](../definitions/grh_theta_integral.md) and of $`\theta^{\mathrm{lg}}_{\mathfrak c}`$, these are precisely the integrals in the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L45-L62)

```lean
/-- If the points of W and W₁ differ by a rational matrix and k in G, and V, V₁ have the same
signs, the theta integral for (W, V) at g is that for (W₁, V₁) at kg times a constant of
modulus 1. -/
lemma thetaLarge_move [WeilData E] (c : GL n E) (k : G E s) (hk : W.x =
  (c.map toAdele)⁻¹ * W₁.x * k.toUnitary) {μ} (𝔠 : SplitTameChar E μ) : ∃ u : Circle, ∀ v Φ g,
  thetaLarge W V 𝔠 v Φ g = u * thetaLarge W₁ V₁ 𝔠 v Φ (k * g) := by
  obtain ⟨⟨c', k', w, _⟩, a, q⟩ := V₁.exists_eq_move V, (W.hom V).exists_mapsTo_ratVectors
  use (rankTwist 𝔠.ν⁻¹ n).1 (k.det / k'.det), fun f Φ g ↦
    .symm ?_; delta thetaLarge thetaIntegral localDatum name
  rw [← (identDistrib_orbitMeasure_comp (H := V.Γ) (measurePreserving_count
    ((MulAut.conj k').subtypeEquiv (by simp [Γ, reindex_equiv (U.conj _ w), *])))
    (measurePreserving_mul_left _ k') (by simp [Subgroup.smul_def, mul_assoc])
    ((pairThetaKer ..).swap.theta_rat_mul _ ·.2)).integral_eq, ← integral_const_mul]
  congr!; simp [← Prod.mk_mul_mk, pairTheta, pairWeil, -θ_apply]
  rw [← ext_of_vacElem _ a (T := (W₁.hom V₁).θ ∘L ω _ (onHom (k, k'))) fun z ↦
    (congrArg _ (rep_apply_apply ..)).trans ((theta_vacElem_eq_prod_lineTheta (fun y h ↦ ?_)
    z).trans (theta_vacElem_eq_prod_lineTheta q z).symm)]
  simp [field]; rfl
  rw [mul_smul, smul_eq_mat_mulVec, onHom_mulVec, mem_ratVectors_hom]
  exact (mem_ratVectors_hom.1 (q y h)).imp' (c'.1 * · * c⁻¹.1) (by simp_all [mat,
               ← (c'.map _).1.mul_assoc, ← GeneralLinearGroup.val_map_apply, -coe_units_inv])
```
