---
type: lemma
title: "Theta lift of the auxiliary datum at principal level"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_sum, grh_reduce_family_lift_residue, grh_theta_kernel_exists_clm_lift, grh_pair_weil_integrated_fin, grh_mem_level_of, grh_lift_equivariant]
uses_definitions: [grh_level_of_2, grh_pair_theta_kernel, grh_integrated, grh_aux_datum, grh_mod_datum, grh_level_indicator, grh_weil_data, grh_aux_pair_2, grh_real_heis, grh_rapid_functions, grh_res_det_datum, grh_space_lift, grh_name, grh_modulus_lift_fn, grh_vec_to_mat, grh_vac_vector, grh_is_vacuum_model, grh_twist_lift, grh_pair_theta_ker]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.lift_auxDatum_eq_lift_modDatum"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "49-56"
  statement_hash: "d31356335bec"
  proof_hash: "4b2d282a11da"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`r,n`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`W`$ for the space of $`O`$, let $`s=\varepsilon_O`$ be its signs, and let $`I_n`$ be the standard definite Hermitian space indexed by $`n`$. Write $`\mathcal K_O`$ for the [theta kernel](../definitions/grh_pair_theta_kernel.md) of $`(W,I_n)`$ with the characters $`a`$ and $`b`$ of $`O`$, and put $`V=\mathrm{Hom}(W,I_n)`$.

Let $`v`$ be any vector in the real Fock model of $`V`$. Its coordinates are indexed by triples $`(\tau,i,j)`$ with $`\tau`$ an infinite place of $`E`$, $`i\in n`$, and $`j\in r`$, and the sign in coordinate $`(\tau,i,j)`$ is $`s(j)`$. This is the space of integrable functions satisfying the pointwise reproducing identity for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ with those signs, Gaussian $`e(x)=\exp(-\|x\|^2/2)`$, and Lebesgue measure divided by $`\pi`$ to the number of complex coordinates. Write $`T_v f=I_V(v)f`$ for the [integrated real Heisenberg action](../definitions/grh_integrated.md) on $`\mathcal S(V)`$.

Let $`y`$ be a complex-valued function on the adelic unitary group of $`W`$, expressed in the frame of $`W`$. Assume $`y`$ is automorphic and rapidly decreasing, $`y\in\mathcal A^{\mathrm{rd}}(W)`$, the space of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md). Thus it is continuous, left invariant under the rational subgroup, right invariant under some open subgroup of the finite adelic group, and $`|y(g)|\mathrm{ht}_W(g)^B`$ is bounded in $`g`$ for every $`B\in\mathbb N`$. Assume also that $`y(g(1,k))=y(g)`$ for every $`g`$ and every $`k`$ in the standard finite adelic lattice stabilizer $`K_0`$ whose reduction is the identity at each chosen place of $`O`$.

Let $`\mathcal M`$ and $`\mathcal Q`$ be the chosen and twist places of $`O`$. Let $`\mathfrak m=MQ`$, where $`M`$ and $`Q`$ are the products of the corresponding prime ideals. The function $`\Psi=\mathbf 1^{\mathrm{lev}}_O`$, the [indicator of the level conditions](../definitions/grh_level_indicator.md), on $`n\times r`$ matrices over $`\mathcal O_E/\mathfrak m`$ is $`1`$ when the reduction at every place of $`\mathcal M`$ is the inclusion matrix of the inclusion $`u_O\colon r\hookrightarrow n`$ and the rows indexed by $`u_O`$, taken in $`r`$-index order, form the identity at every place of $`\mathcal Q`$. It is $`0`$ otherwise. Put $`c=\prod_{w\in\mathcal Q}|\mathrm{GL}_r(k_w)|`$, where $`k_w`$ is the residue field and $`\mathrm{GL}_r`$ uses the index set $`r`$. The empty product is $`1`$.

Let $`\Upsilon=\Upsilon_O`$ be the [auxiliary datum](../definitions/grh_aux_datum.md), the vector in $`\mathcal S(V)`$ obtained by naming the [residue determinant function](../definitions/grh_res_det_datum.md) $`\Psi_O`$ modulo $`M^2Q`$ and applying it to the vacuum. In the [modulus datum](../definitions/grh_mod_datum.md) $`v\otimes\Psi\otimes\varphi^\circ`$ (with $`W`$, $`I_n`$ and $`\mathfrak m`$ fixed), a function on residue matrices is lifted to finite adelic coordinates by reduction on the integral locus at the places dividing the modulus, and by zero off that locus. The resulting function is named at those places and applied to the vacuum, after which $`T_v`$ is applied. Then the following equality holds as an equality of complex-valued functions on the adelic unitary group of $`I_n`$, with $`c`$ acting as a complex scalar, where $`\Theta_{\mathcal K_O}`$ is the [theta lift](../definitions/grh_space_lift.md).

```math
\Theta_{\mathcal K_O}(T_v\Upsilon,y)
=\Theta_{\mathcal K_O}\bigl(v\otimes c\Psi\otimes\varphi^\circ,y\bigr).
```

## Proof

For a function $`F`$ on the residue matrices modulo $`\mathfrak m`$, write $`B(F)`$ for the vector obtained by applying the [naming map](../definitions/grh_name.md) $`\mathcal N_S`$ at the set $`S`$ of places dividing $`\mathfrak m`$ to the lifted function and then applying the resulting operator to the vacuum of $`V`$. By definition, the modulus datum $`v\otimes F\otimes\varphi^\circ`$ with real vector $`v`$ is $`T_v B(F)`$. The [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$ and the naming map $`\mathcal N_S`$ are complex-linear. Pullback along the [matrix map](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$ and evaluation at the vacuum are also complex-linear. Hence $`B(c\Psi)=cB(\Psi)`$.

Let $`e`$ also denote the Gaussian as a Fock vector, the [Fock vacuum vector](../definitions/grh_vac_vector.md) $`\varphi^\circ_\varepsilon`$. We first show that $`T_vT_e=T_v`$. Write $`R(u)`$ for the real Heisenberg operator, $`\beta`$ for its bicharacter, and $`d\mu`$ for the normalized real Haar measure. The Heisenberg operators satisfy $`R(u)R(w)=\beta(u,w)R(u+w)`$ and act isometrically in the vacuum model. In the real coordinates the twisted translation by $`u`$ shifts by $`u`$ and multiplies by the unit-modulus factor $`\beta(u,\cdot)`$, which preserves the $`L^1`$ norm and gives this multiplication law. By the integrated-action formula, for every $`f\in\mathcal S(V)`$ we can combine the two integrals defining $`T_vT_e f`$. The norm of the double integrand is bounded by $`|v(u)||e(w)|\|f\|`$, which is integrable. Applying Fubini and changing variables to $`t=u+w`$ gives

```math
T_vT_e f
=\int \left(\int v(u)e(t-u)\beta(u,t-u)\,d\mu(u)\right)R(t)f\,d\mu(t).
```

Since $`\beta`$ is multiplicative in its second variable and $`\beta(u,u)=1`$, we have $`\beta(u,t-u)=\beta(u,t)`$. The inner integral is therefore $`v(t)`$ by the reproducing identity of the [vacuum model](../definitions/grh_is_vacuum_model.md). This proves the operator identity, and in particular $`T_v(e\otimes\Psi\otimes\varphi^\circ)=T_v B(\Psi)`$.

Let $`H=\prod_{w\in\mathcal Q}\mathrm{GL}_r(k_w)`$. For $`A\in H`$ let $`k_A=\widetilde s_A\in K_0`$ be the [twist lift](../definitions/grh_twist_lift.md), set $`g_A=(1,k_A)`$ in the adelic group of $`W`$, and write $`\Omega_A=\omega(g_A,1)`$, where $`\omega`$ is the action of $`\mathcal K_O`$. The [decomposition of the auxiliary datum into Weil translates of the level indicator](grh_upsilon_eq_sum.md) gives

```math
\Upsilon=\sum_{A\in H}\Omega_A T_e B(\Psi).
```

The action $`\omega`$ is the twisted pair Weil action by the definition of the [theta kernel for a pair](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{W,I_n}_{a,b}`$. Since $`\Omega_A`$ acts through finite adelic elements, the [commutation of finite adelic Weil operators with archimedean integration](grh_pair_weil_integrated_fin.md) gives $`T_v\Omega_A=\Omega_A T_v`$. Applying the linear operator $`T_v`$ to the sum and using the operator identity already proved yields

```math
T_v\Upsilon=\sum_{A\in H}\Omega_A T_v B(\Psi).
```

By the definition of $`\widetilde s_A`$ and the [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md), the reduction of $`k_A`$ at each chosen place is the identity. Together with $`k_A\in K_0`$, this shows, by [membership in the level subgroup](grh_mem_level_of.md), that $`k_A`$ lies in the [congruence level subgroup](../definitions/grh_level_of_2.md) $`K`$ for the chosen places $`w^{\mathrm{ch}}_i`$ and the trivial subgroup. The level hypothesis thus gives $`y(gg_A)=y(g)`$ for all $`g`$. Apply the [right-translation equivariance of the theta lift](grh_lift_equivariant.md) to the automorphic function $`y`$ with source element $`g_A`$ and target element $`1`$. For every datum $`f`$ and every target point $`h`$, it gives

```math
\Theta_{\mathcal K_O}(\Omega_A f,y)(h)=\Theta_{\mathcal K_O}(f,y)(h).
```

Fix $`h`$. Rapid automorphy [gives a continuous complex-linear functional](grh_theta_kernel_exists_clm_lift.md) $`L_h`$ on $`\mathcal S(V)`$ with $`L_h(f)=\Theta_{\mathcal K_O}(f,y)(h)`$ for every $`f`$. Applying $`L_h`$ to the sum for $`T_v\Upsilon`$, all $`|H|=c`$ terms have the same value by equivariance. Consequently

```math
\Theta_{\mathcal K_O}(T_v\Upsilon,y)(h)
=cL_h(T_v B(\Psi))
=L_h(T_v B(c\Psi))
=\Theta_{\mathcal K_O}\bigl(v\otimes c\Psi\otimes\varphi^\circ,y\bigr)(h).
```

Since $`h`$ was arbitrary, the two lifts are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L49-L56)

```lean
/-- Let y be automorphic and rapidly decreasing on U(W), fixed by the principal level at the
places M. Its theta lift by v ⊗ Υ is ∏_{w∈Q} #GL_r(k_w) times its lift by the datum
`modDatum` with real part v and function `AuxPair.levelIndicator`; Υ = `AuxPair.auxDatum`. -/
lemma AuxPair.lift_auxDatum_eq_lift_modDatum v {y} (hy : y ∈ O.W.rapidFunctions) (h : HasLevel y
  (levelOf O.chosenPlace ⊥)) : lift O.pairThetaKernel (integrated _ v O.auxDatum) y = lift
  O.pairThetaKernel (modDatum _ _ _ ((Nat.card (O.TwistGL r) : ℂ) • O.levelIndicator) v) y := by
  have e A f g :=
    (O.pairThetaKernel.lift_equivariant hy.1 (integrated _ v f) (1, (O.twistLift A).1) 1 g).symm
  simp_all [upsilon_eq_sum, ← Prod.mk_one_one, fun A ↦ h _ (mem_levelOf.2 ⟨(O.twistLift A).2, funext
    (congrFun (reduceFamily_liftResidue (w := O.placeAt) _) <| inl ·)⟩),
    (O.pairThetaKernel.exists_clm_lift hy).choose_spec, funext_iff, modDatum, Pi.smul_comp]
```
