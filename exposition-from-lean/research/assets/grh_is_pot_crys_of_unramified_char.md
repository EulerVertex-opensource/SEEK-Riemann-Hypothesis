---
type: lemma
title: "Potential crystallinity and Frobenius of scalar characters trivial on inertia near the identity"
status: draft
source:
  kind: note
depends_on: [grh_coeff_ring_eventually_mem, grh_linear_frob_apply, grh_is_local_galois_of_finite, grh_frobenius_spec, lib_tilt_cp_valuation_ring_alg_closed, lib_witt_vectors_char_p_components, lib_continuity_galois_action_tilt, lib_continuity_galois_action_cp_cyclotomic]
uses_definitions: [grh_is_weil_pair, grh_is_pot_crys, grh_jump, grh_is_killed_by, grh_the_prime, grh_over_gp, grh_inertia_group, grh_coeff_ring, grh_frob_gal, grh_theta_b_plus, grh_dpcris, grh_linear_frob, grh_hodge_tate_maps, lib_fontaine_theta]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isPotCrys_of_unramified_char"
  module: "Lib.PadicHodge.Characters.UnramifiedPeriods"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/UnramifiedPeriods.lean"
  lines: "154-193"
---

## Statement

Let $`p`$ be a [prime](../definitions/grh_the_prime.md) and write $`G_p=\mathrm{Gal}(\overline{\mathbb{Q}}_p/\mathbb{Q}_p)`$. Let $`\Gamma`$ be a group with a topology and a [group homomorphism](../definitions/grh_over_gp.md) $`j\colon\Gamma\to G_p`$ that is an open embedding. Let $`\nu\colon\Gamma\to\overline{\mathbb{Q}}_p^\times`$ be a continuous character such that $`\nu(g)=1`$ whenever $`g`$ is sufficiently close to $`1`$ and $`(j(g),0)`$ is a [Weil pair](../definitions/grh_is_weil_pair.md).

Let $`T`$ be a commutative $`\overline{\mathbb{Q}}_p`$-algebra whose given $`\mathbb{Z}_p`$-algebra structure agrees with the one induced by $`\mathbb{Z}_p\to\overline{\mathbb{Q}}_p\to T`$. Suppose the representation $`\rho\colon\Gamma\to\mathrm{End}_{\overline{\mathbb{Q}}_p}(T)`$ satisfies $`\rho(g)(x)=\nu(g)\cdot x`$ for every $`g`$ and $`x`$. The following conclusions hold.

1. $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md);
2. $`\rho`$ has the same [Hodge–Tate jumps](../definitions/grh_jump.md) as the trivial action on $`T`$;
3. for every $`s \in \Gamma`$ and $`k \in \mathbb{N}`$ such that $`(j(s), k)`$ is a [Weil pair](../definitions/grh_is_weil_pair.md), the polynomial $`X - \nu(s)`$ [kills](../definitions/grh_is_killed_by.md) $`(\rho, s, k)`$.

## Proof

Choose an open subgroup $`U\le\Gamma`$ on which $`\nu`$ is trivial on inertia and $`|\nu(g)-1|<1`$. Let $`H=j(U)`$, an open subgroup of $`G_p`$, let $`L=\overline{\mathbb Q}_p^{H}`$ be its finite fixed-field extension of $`\mathbb Q_p`$, and set $`U_H=j^{-1}(H)`$. The [finite-extension formula](../assets/grh_is_local_galois_of_finite.md) gives residue cardinality $`p^f`$ for $`L`$, where $`f>0`$. By the [Frobenius and density lemma](../assets/grh_frobenius_spec.md), choose $`\sigma\in U_H`$ such that $`j(\sigma)`$ is an arithmetic Frobenius for $`H`$, acting on the residue field by the $`p^f`$-power map. Write $`I_H`$ for the [inertia subgroup](../definitions/grh_inertia_group.md) of $`H`$. The same lemma gives density of $`\{j(\sigma)^n h:n\in\mathbb N,\ h\in I_H\}`$ in $`H`$. The restriction $`j\colon U_H\to H`$ is a homeomorphism, so $`\{\sigma^n i:n\in\mathbb N,\ i\in j^{-1}(I_H)\}`$ is dense in $`U_H`$.

The polynomial $`X^f-\nu(\sigma)`$ has value of norm less than $`1`$ at $`1`$. Factoring it into linear terms shows that some root $`a`$ satisfies $`a^f=\nu(\sigma)`$ and $`|1-a|<1`$. By [eventual membership in coefficient rings](../assets/grh_coeff_ring_eventually_mem.md), choose a [coefficient ring](../definitions/grh_coeff_ring.md) $`O`$ containing $`1-a`$. Then $`a`$ is a unit of $`O`$, and $`|1-a|^N\le |p|`$ for some $`N`$, so $`(1-a)^N\in pO`$.

Write $`A_{\mathrm{inf}}`$ for the ring of $`p`$-typical Witt vectors of the tilt of the ring of integers of $`\mathbb C_p`$. Here $`B^+=A_{\max}[1/p]`$ and $`B_{\mathrm{cris}}=B^+[1/\mu]`$, where $`A_{\max}`$ is the $`p`$-adic completion of $`A_{\mathrm{inf}}[X]/(pX-\xi)`$, $`\xi`$ is the chosen generator of the kernel of Fontaine's map on $`A_{\mathrm{inf}}`$, and $`\mu=[\varepsilon]-1`$ for the Teichmüller lift $`[\varepsilon]`$ of the chosen cyclotomic tilt element.

Put $`S=A_{\mathrm{inf}}\otimes_{\mathbb Z_p}O`$, let $`\varphi`$ act by Witt Frobenius on the first factor, and set $`\alpha=1\otimes a`$ and $`\delta=1-\alpha`$. The map $`\varphi-1`$ is surjective on $`A_{\mathrm{inf}}`$. Indeed, modulo $`p`$ it is $`t\mapsto t^p-t`$ on the [tilted valuation ring](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md). For each $`b`$ in that ring, $`X^p-X-b`$ has a root in its algebraically closed fraction field, and the root belongs to the ring by integrality. The [Witt component formulas, part 4](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md) identify reduction modulo $`p^r`$ with truncation to the first $`r`$ components, since the tilt is perfect. Successively correcting the error modulo each power of $`p`$ therefore gives a solution in $`A_{\mathrm{inf}}`$. Tensoring with $`O`$ gives surjectivity of $`\varphi-1`$ on $`S`$.

Write $`D(x)=\alpha\varphi(x)-x`$. If $`v=D(t)+\delta^r b`$, choose $`h`$ with $`\varphi(h)-h=b`$. Then
```math
v=D(t+\delta^r h)+\delta^{r+1}\varphi(h).
```
Starting with $`t=0`$, $`r=0`$, and $`b=v`$, repeat this step $`N`$ times. Since $`\delta^N\in pS`$, every $`v`$ has the form $`D(t)+pv_1`$. The ring $`S`$ is $`p`$-adically complete because $`O`$, the ring of integers of a finite extension of $`\mathbb Q_p`$, is finite free over $`\mathbb Z_p`$. Iterating on the remainders starting with $`v=1`$ and summing the corrections with factors $`1,p,p^2,\ldots`$ gives $`D(x)=1`$. Thus $`y=1+\delta x`$ satisfies $`\alpha\varphi(y)=y`$. It is a unit since $`\delta^N\in pS`$ makes the geometric series for $`(1+\delta x)^{-1}`$ converge.

Every element $`m`$ of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) commutes with $`\varphi`$ and fixes $`\alpha`$, so $`(my)y^{-1}`$ is fixed by $`\varphi`$. The fixed ring in $`A_{\mathrm{inf}}`$ is $`\mathbb Z_p`$, since each Frobenius-fixed Witt component lies in $`\mathbb F_p`$ and $`W(\mathbb F_p)=\mathbb Z_p`$ by [parts 4–5 of the Witt component formulas](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md). Expanding in a $`\mathbb Z_p`$-basis of $`O`$ now gives $`(my)y^{-1}=1\otimes o`$ for some $`o\in O`$.

For a [Weil pair](../definitions/grh_is_weil_pair.md) $`(s',k)`$ in $`G_p\times\mathbb N`$, take $`m=\varphi^k s'`$. Let $`\kappa`$ be the residue field of the tilt. For a tilt element $`x=(x_n)_{n\ge0}`$, reduce $`x_0\in\mathcal O_{\mathbb C_p}/p`$ to the residue field of $`\mathbb C_p`$. This ring map is $`G_p`$-equivariant by the [coordinatewise Galois action](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_tilt.md). Since $`x^\sharp\bmod p=x_0`$ and the [tilt valuation](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md) is $`v(x^\sharp)`$, the kernel is exactly the maximal ideal of the tilt. The isometric inclusion $`\overline{\mathbb Q}_p\hookrightarrow\mathbb C_p`$ induces an injection on residue fields. It is onto because density gives, for every integral element of $`\mathbb C_p`$, an algebraic element differing from it by an element of positive valuation. For any integral algebraic representative $`b`$, choose $`b_0=b`$ and $`b_{n+1}^p=b_n`$ in $`\overline{\mathbb Q}_p`$. All $`b_n`$ are integral, so $`(b_n\bmod p)_n`$ is a tilt element mapping to the residue of $`b`$. This identifies $`\kappa`$ equivariantly with the residue field of $`\overline{\mathbb Q}_p`$.

Under this identification the Weil-pair hypothesis gives $`(s')^{-1}z=z^{p^k}`$ for every $`z\in\kappa`$. Taking $`z=s't`$ gives $`(s't)^{p^k}=t`$. By [Witt functoriality and componentwise Frobenius, parts 2 and 4](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md), $`m`$ therefore fixes every reduced Witt component, and it fixes the $`O`$ factor as well. The image of $`y`$ in $`W(\kappa)\otimes_{\mathbb Z_p}O`$ is a unit, so reducing $`my=(1\otimes o)y`$ gives $`1\otimes o=1\otimes 1`$. The map $`O\to W(\kappa)\otimes_{\mathbb Z_p}O`$ is injective because $`\mathbb Z_p=W(\mathbb F_p)\to W(\kappa)`$ is injective and $`O`$ is free. Hence $`o=1`$. Iterating $`\varphi(y)=\alpha^{-1}y`$ and commuting $`s'`$ with $`\varphi`$ gives
```math
\varphi^k s'y=y,\qquad s'y=(1\otimes a^k)y.
```

Let $`\theta\colon A_{\mathrm{inf}}\to\mathbb C_p`$ be the composite of $`A_{\mathrm{inf}}\to B^+`$ with [Fontaine's map](../definitions/grh_theta_b_plus.md) on $`B^+`$. For a $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon\overline{\mathbb Q}_p\to\mathbb C_p`$, define $`\Theta_\gamma\colon A_{\mathrm{inf}}\otimes_{\mathbb Z_p}O\to\mathbb C_p`$ by $`\Theta_\gamma(b\otimes o)=\theta(b)\gamma(o)`$. Write $`\Theta`$ for $`\Theta_\gamma`$ with $`\gamma`$ the canonical inclusion. As $`y`$ is a unit, each $`\Theta_\gamma(y)`$ is nonzero.

Write $`y=\sum_{i=1}^r b_i\otimes o_i`$. The action fixes the $`O`$ factor, so equivariance of [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) gives
```math
\Theta(j(g)^{-1}y)=\sum_{i=1}^r o_i\,j(g)^{-1}(\theta(b_i)).
```
For $`c\in\mathbb C_p`$ and $`\varepsilon>0`$, choose $`c_0\in\overline{\mathbb Q}_p`$ with $`|c-c_0|<\varepsilon`$. The stabilizer of $`c_0`$ is open in $`G_p`$ since $`\mathbb Q_p(c_0)/\mathbb Q_p`$ is finite. For $`h`$ in this stabilizer, the [isometric Galois action](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md) on $`\mathbb C_p`$ and the ultrametric inequality give $`|h(c)-c|\le\max\{|h(c)-h(c_0)|,|c_0-c|\}=|c-c_0|<\varepsilon`$. Since $`|\tau h(c)-\tau(c)|=|h(c)-c|`$, the orbit map is continuous at every $`\tau\in G_p`$. Applying this to each $`c=\theta(b_i)`$ and composing with the continuous map $`g\mapsto j(g)^{-1}`$ proves continuity of the finite sum. The map $`g\mapsto\nu(g)\Theta(y)`$ is continuous by continuity of $`\nu`$, so equality of the two maps into the Hausdorff field $`\mathbb C_p`$ defines a closed subset of $`U_H`$. For $`g=\sigma^n i`$ with $`i\in j^{-1}(I_H)`$, the residue action of $`j(g)`$ is the $`p^{fn}`$-power map, so $`(j(g)^{-1},fn)`$ is a Weil pair. Since $`\nu(i)=1`$, the unramified-period formula gives $`j(g)^{-1}y=(1\otimes a^{fn})y`$ with $`a^{fn}=\nu(g)`$. Density gives the equality throughout $`U_H`$. For each $`g\in U_H`$, take $`o_g\in O`$ with $`j(g)y=(1\otimes o_g)y`$. Applying the equality to $`g^{-1}`$ and canceling $`\Theta(y)`$ gives $`o_g=\nu(g)^{-1}`$ in $`\overline{\mathbb Q}_p`$.

Let $`\Phi\colon A_{\mathrm{inf}}\otimes_{\mathbb Z_p}O\to B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ be the tensor map induced by $`A_{\mathrm{inf}}\to B_{\mathrm{cris}}`$ and $`O\hookrightarrow\overline{\mathbb Q}_p\to T`$. For each $`x\in T`$, the element $`d_x=(1\otimes x)\Phi(y)`$ is fixed by $`j(g)\otimes\rho(g)`$ on $`U_H`$, since the scalar $`o_g`$ from the period cancels $`\nu(g)`$. Hence $`d_x`$ lies in the [module of potentially crystalline periods](../definitions/grh_dpcris.md). The elements $`1\otimes x`$ span $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ over $`B_{\mathrm{cris}}`$, and multiplication by the unit $`\Phi(y)`$ is surjective and $`B_{\mathrm{cris}}`$-linear. Thus the $`d_x`$ span and $`\rho`$ is potentially crystalline.

For each $`\gamma`$, write $`y`$ as a finite sum of tensors and shrink $`U_H`$ to a neighborhood on which $`j(g)`$ fixes the $`\gamma`$-images of the finitely many coefficients from $`O`$ in this sum. Such a neighborhood exists because $`\gamma`$ agrees on $`\overline{\mathbb Q}_p`$ with an element of $`G_p`$ followed by the inclusion in $`\mathbb C_p`$, so each of these images is algebraic over $`\mathbb Q_p`$. By Galois equivariance of $`\theta`$, on this neighborhood

```math
j(g)\Theta_\gamma(y)=\Theta_\gamma(j(g)y)=\gamma(\nu(g)^{-1})\Theta_\gamma(y).
```

Fix a weight $`u`$ and put $`w=\Theta_\gamma(y)\ne0`$. For a weight-$`u`$ [Hodge–Tate map](../definitions/grh_hodge_tate_maps.md) $`f`$ for $`\rho`$, semilinearity gives $`f(\rho(g)x)=\gamma(\nu(g))f(x)`$. For each $`x`$, intersect the neighborhood where the weight equation holds with the one where $`j(g)w=\gamma(\nu(g))^{-1}w`$. There, writing $`\chi`$ for the cyclotomic character on $`\Gamma`$, we have
```math
\chi(g)^{-u}j(g)(w f(x))=\gamma(\nu(g))^{-1}w f(\rho(g)x)=w f(x).
```
This is the weight-$`u`$ equation for the trivial action. Multiplication by $`w^{-1}`$ reverses the calculation, so $`f\mapsto wf`$ is a $`\overline{\mathbb Q}_p`$-linear isomorphism of the two map spaces. Their jump multiplicities at $`\gamma`$ and $`u`$ therefore agree.

For any Weil pair $`(j(s),k)`$, the [action formula](../assets/grh_linear_frob_apply.md) gives the [linear Frobenius](../definitions/grh_linear_frob.md) on each $`d_x`$ by the action of $`\varphi^k j(s)\otimes\rho(s)`$. The identity $`\varphi^k j(s)y=y`$ gives $`(1\otimes\nu(s)x)\Phi(y)`$ as the result. Since the $`d_x`$ span, the linear Frobenius acts on the whole tensor product by the scalar $`\nu(s)`$ through the second factor. Thus $`X-\nu(s)`$ kills $`(\rho,s,k)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/UnramifiedPeriods.lean#L154-L193)

```lean
lemma isPotCrys_of_unramified_char [Algebra (PadicAlgCl p) T] [IsScalarTower ℤ_[p] (PadicAlgCl p) T]
  (hj : IsOpenEmbedding 𝒥.toGp) (c : Continuous ν) (hI : ∀ᶠ g in 𝓝 1, IsWeilPair (toGp g) 0 →
  ν g = 1) {ρ : Γ →* End _ T} (e : ∀ g x, ρ g x = (ν g).1 • x) : IsPotCrys ρ ∧ jump ρ = jump
  (1 : Γ →* End _ T) ∧ ∀ s k, IsWeilPair (toGp s) k → IsKilledBy ρ s k (X - C (ν s).1) := by
  have ⟨U, hU⟩ := NonarchimedeanGroup.is_nonarchimedean _ (mem_comap'.1 (nearOne_eq_nhds_one hj ▸
    hI.and (Metric.continuous_iff'.1 (Units.continuous_val.comp c) 1 1 one_pos)))
  have ⟨L, ⟨_, f, n, _⟩, _⟩ := IsLocalGalois.of_finite (U ⊓ ⟨_, 𝒥.2.1⟩)
  obtain ⟨⟨⟨_, u, φ, rfl⟩, hφ⟩, F, -⟩ := L.frobenius_spec
  -- `φ` is a Frobenius of `U`, of degree `f`, and `a ≡ 1` is an `f`-th root of `ν φ`
  have ⟨a, b, h⟩ : ∃ a, a ^ f = (ν φ).1 ∧ ‖1 - a‖ < 1 := by_contra fun _ ↦ (hU u rfl).2.not_ge (by
    simpa [dist_eq_norm', (right_ne_zero_of_mul (n.1 ▸ index_ne_zero_of_finite)).pos] using
   pow_le_norm_aeval (X ^ f - C (ν φ).1 :) (ν 1).1 zero_le_one (by simp_all))
  have ⟨O, hO⟩ := (CoeffRing.eventually_mem h.le).exists
  obtain ⟨y, hy, E, W⟩ := exists_unramified_period (1 - ⟨_, hO⟩ : ↑O) (by simpa [O.dvd_iff_norm_le]
    using (exists_pow_lt_of_lt_one (norm_pos_iff.2 (NeZero.ne (p : ↑O))) h).imp (by bound))
  let Θ γ := productMap ((thetaBPlus.restrictScalars _).comp (toAlgHom _ Ainf _)) (.comp γ O.1.val)
  -- `g⁻¹ • y = ν g * y` on `U`: after `θ` this is a closed condition, true on `φ ^ k` times inertia
  have K : ∀ᶠ g in nearOne Γ, ∃ o, toGp g • y = 1 ⊗ₜ o * y ∧ o.1 = (ν g⁻¹).1 := ⟨_, U.mem_nhds_one,
    fun g _ ↦ (E _).imp fun o h ↦ ⟨h, by simpa [h, Θ, (hy.map _).ne_zero, ← map_inv₀, coe_eq] using
    (hj.isClosed_iff'.1 (isClosed_eq (y.exists_finset.rec (by simp_intro .. [Θ]; fun_prop))
    (by fun_prop) : IsClosed {g | Θ (toAlgHom ..) (toGp g⁻¹ • y) = ν g * Θ (toAlgHom ..) y}) _
    (Set.MapsTo.closure (by rintro _ ⟨⟨k, ⟨_, u, i, rfl⟩, hi⟩, rfl⟩; exact ⟨φ ^ k * i, by simp [↓W
    (toGp (φ ^ k * i))⁻¹ (f * k)
    (by simpa [IsWeilPair, residueCard_padic, ↓n] using! (hφ.pow k).mul_iff.2 hi), Θ,
    b, (hU u _).1 (inv_mem hi), coe_eq]⟩) continuous_subtype_val (F hφ ⟨toGp g⁻¹, by simpa⟩)))⟩⟩
  let Φ := Algebra.TensorProduct.map (toAlgHom ℤ_[p] Ainf Bcris) ((toAlgHom _ _ T).comp O.1.val)
  have P (m : FrobGal) h g x y : tensorAction _ m (ρ g) (1 ⊗ₜ x * Φ y) =
    coefEnd _ _ (ν h).1 (1 ⊗ₜ ρ (h⁻¹ *
    g) x * Φ (m • y)) := y.exists_finset.rec (by simp_intro .. [Φ, tensorAction, e, Finset.mul_sum])
  have D x : 1 ⊗ₜ x * Φ y ∈ Dpcris ρ := K.mono fun g ⟨o, h, k⟩ ↦ by
    erw [P _ 1, h]; simp [Φ, *, algebraMap_eq_smul_one]
  have Z : Surjective (mulRight Bcris _) := (hy.map Φ).unit.mulRight_bijective.2
  have S : IsPotCrys ρ := (Submodule.ker_mkQ _).symm.trans (ker_eq_top.2 ((cancel_right Z).1
    (by ext; simp [Submodule.mem_span_of_mem, D])))
  use S, ?_, fun s k w ↦ ⟨S, (cancel_right Z).1 ?_⟩ <;> ext γ
  simpa using y.exists_finset.elim fun S Y ↦ (exists_gp_eq_algHom γ).elim fun s r ↦
    (jump_twist_of_period (v := 0) (ν ·⁻¹ |>.1) (hy.map (Θ γ)).ne_zero (K.mp ((S.eventually_all.2
    fun i _ ↦ eventually_nearOne_apply_eq Γ (s i.2)).mono fun g l ⟨o, h, k⟩ ↦ by
    simpa +contextual [Θ, *] using congr(Θ γ $h).symm)) (by simp [e])).symm
  simp [linearFrob_apply, P _ s, *]
```
