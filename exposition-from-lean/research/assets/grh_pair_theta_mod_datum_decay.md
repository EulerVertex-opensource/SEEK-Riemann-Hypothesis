---
type: lemma
title: "Rapid decay in the first variable of the theta kernel for modular data"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_name_le, grh_disjoint_places_star, grh_vac_elem_mem_finite_part, grh_space_one_le_height, grh_space_height_pos, grh_exists_short_basis_matrix, grh_exists_short_isotropic, grh_vec_at_point_hom, grh_mul_coord_matrix_ne_zero, grh_is_primitive_matrix_of_lift_fn_ne_zero, grh_u3f1_apply, grh_theta_kernel_moderate_growth, grh_weil_model_complete_schwartz_bruhat, grh_apply_vec_at_point_add, grh_is_theta_functional_raw_theta]
uses_definitions: [grh_weil_data, grh_weighted_norm, grh_pair_theta, grh_mod_datum, grh_space_height, grh_pair_theta_ker, grh_space_2, grh_modulus_lift_fn, grh_name, grh_pair_weil, grh_vec_to_mat, grh_vac_elem, grh_mat_to_vec, grh_rat_map, grh_vec_at_point, grh_coord_matrix, grh_integrated, grh_modulus_places, grh_theta_kernel_swap, grh_is_schwartz_bruhat_2, grh_raw_theta, grh_space_theta, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairTheta_modDatum_decay"
  module: "Lib.Weil.DualPair.ModularDataDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ModularDataDecay.lean"
  lines: "59-67"
  statement_hash: "a62795a6d6c6"
  proof_hash: "5f778ad708ec"
---

## Statement

Let $`E`$ be a CM field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. Their adelic frames put their forms into the prescribed diagonal sign form at each infinite place and into the identity form at the finite adeles. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on rational points.

Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate. Assume that the set $`P=\mathrm{places}(\mathfrak m)`$ of finite places dividing $`\mathfrak m`$ is nonempty. Let $`\Psi:\mathrm{Mat}_{n',n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ satisfy the following condition. Whenever $`\Psi(Y)\ne0`$, there is a matrix $`Q`$ over $`\mathcal O_E/\mathfrak m`$ with $`QY=I_n`$.

Write $`\theta^{S,T}_{a,b}(F)(g,h)`$ for the [theta kernel of the pair](../definitions/grh_pair_theta.md), the theta functional of $`\mathrm{Hom}(S,T)`$ applied to the twisted Weil translate of $`F`$ by $`(g,h)`$. Write $`F_v=v\otimes\Psi\otimes\varphi^\circ`$ for the [modulus datum](../definitions/grh_mod_datum.md) with archimedean Fock vector $`v`$, the function $`\Psi`$ at the places dividing $`\mathfrak m`$ via the [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$ and the [naming map](../definitions/grh_name.md), and the vacuum elsewhere. Put $`\iota=V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\varepsilon(w,(i,j))=s'(i)s(j)`$. On the Fock space of sign vector $`\varepsilon`$, use the [weighted norm](../definitions/grh_weighted_norm.md)

```math
\|v\|_{(N)}=\int_{\mathbb C^{\iota}}(1+\|y\|_\infty)^N|v(y)|\,d\mu(y),
```

where $`\mu`$ is Lebesgue measure divided by $`\pi^{|\iota|}`$. Write $`\mathrm{ht}_S(g)`$ and $`\mathrm{ht}_T(h)`$ for the [heights](../definitions/grh_space_height.md), the reciprocals of the first minima of the respective moved lattices, with the minima capped at $`1`$.

For every $`M\in\mathbb N`$, there exist $`B,N\in\mathbb N`$ and $`C\in\mathbb R`$ such that for every $`v`$ in this Fock space, every $`h\in G(E,s')`$, and every $`g\in G(E,s)`$, if $`\|v\|_{(N)}<\infty`$, then

```math
\bigl|\theta^{S,T}_{a,b}(F_v)(g,h)\bigr|\,\mathrm{ht}_S(g)^M
\le C\,\|v\|_{(N)}\,\mathrm{ht}_T(h)^B.
```

Here $`G(E,s)`$ is the product of the unitary groups of $`\mathrm{diag}(s)`$ at the infinite places and the unitary group of the identity form over the finite adeles. The weighted norm on the right is taken as a real number under the finiteness hypothesis.

## Proof

Fix $`M`$ and put $`V=\mathrm{Hom}(S,T)`$. Use the adelic data space $`\mathcal S(V)`$, which is a complex Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), and its theta functional $`\theta=\theta_V`$. For each $`g,h`$, define $`L_{g,h}(F)=\theta(\omega_{a,b}(g,h)F)`$, where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md). Form the [swapped kernel](../definitions/grh_theta_kernel_swap.md) $`(\mathcal K^{S,T}_{a,b})^{\mathrm{swap}}`$ of the [theta kernel for the pair](../definitions/grh_pair_theta_ker.md), which is a theta kernel for $`(T,S)`$ on $`\mathcal S(V)`$ with representation $`(h,g)\mapsto\omega_{a,b}(g,h)`$ and functional $`\theta`$. Applying [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) to $`(\mathcal K^{S,T}_{a,b})^{\mathrm{swap}}`$ yields constants $`Y\in\mathbb R`$ and $`A\in\mathbb N`$, independent of $`h`$, $`g`$, and $`F`$, such that for all $`h\in G(E,s')`$, $`g\in G(E,s)`$, and $`F\in\mathcal S(V)`$,

```math
|L_{g,h}(F)|\le Y\|F\|\bigl(\mathrm{ht}_T(h)\mathrm{ht}_S(g)\bigr)^A.
```

Let $`\widetilde\Psi=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$, where $`\mathrm{vec}^{-1}`$ takes [the matrix of a function on index pairs](../definitions/grh_vec_to_mat.md). Since [the finite places dividing a modulus are disjoint from their conjugates](grh_disjoint_places_star.md), $`P`$ is disjoint from its conjugate. Because $`\mathfrak m`$ is a modulus with prime divisors $`P=\mathrm{places}(\mathfrak m)`$ and $`\Psi\circ\mathrm{vec}^{-1}\colon(\mathcal O_E/\mathfrak m)^{n'\times n}\to\mathbb C`$, [part 6 of completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that the inflation $`\widetilde\Psi`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`P`$. The [vacuum element](../definitions/grh_vac_elem.md) $`\varphi^\circ_V`$ of $`V`$ belongs to its finite part because [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md). Choose a uniform short-basis constant for $`T`$ using the [uniform height bound for short basis matrices](grh_exists_short_basis_matrix.md), and denote its real value by $`Z`$. Apply the [weighted Fock moment bound for the adelic Weil kernel](grh_exists_norm_name_le.md) with these finite data, column index sets $`p=n'`$ and $`q`$ a singleton, moment parameter $`M`$, growth exponent $`A`$, and constants $`Y,Z`$. It gives a real constant $`C`$ before $`v,g,h`$ are chosen.

Take any $`v,h,g`$ with $`\|v\|_{(M+A)}<\infty`$. Put $`\rho=\mathrm{ht}_T(h)`$ and $`H=\mathrm{ht}_S(g)`$. Since [the adelic height is at least one](grh_space_one_le_height.md) and [the adelic height is positive](grh_space_height_pos.md), $`\rho\ge1`$ and $`H>0`$. The moderate-growth inequality supplies the bound on $`L_{g,h}`$ required by the moment bound. The remaining hypothesis of that estimate is conditional on $`H>2`$.

Suppose $`H>2`$. Use the short basis of the moved space $`T\cdot h`$ to choose $`D\in\mathrm{GL}_{n'}(E)`$ whose columns lie in its lattice ball of radius $`Z\rho`$. By the existence of [a short nonzero isotropic vector at height greater than two](grh_exists_short_isotropic.md), there is a nonzero one-column matrix $`u`$ over $`E`$ with $`u^*J_Su=0`$ and column in the lattice ball of $`S\cdot g`$ of radius $`2/H`$. Take $`D,u`$ as the two matrices in the estimate, with radii $`x=Z\rho`$ and $`y=2/H`$. The product of the two chosen radii is $`xy=Z\rho(2/H)`$, and $`u^*J_Su=0`$ supplies the second disjunct of the isotropy condition.

For any rational $`n'\times1`$ matrix $`z`$, the Heisenberg parameter required in the invariance condition is $`t=\mathrm{vec}(x_T^{-1}(zu^*J_S)_{\mathbb A}x_S)`$, the [vectorization](../definitions/grh_mat_to_vec.md) of the [adelic matrix](../definitions/grh_rat_map.md) of $`zu^*J_S`$ in the chosen frames of $`T`$ and $`S`$. By the [adelic coordinates of a rational matrix in the Hom space](grh_vec_at_point_hom.md), this is the [vector at the adelic point](../definitions/grh_vec_at_point.md) of $`V`$ attached to the rational matrix $`zu^*J_S`$. For each vector $`F\in\mathcal S(V)`$, write $`\widetilde F(w)=\theta^{\mathrm{raw}}_V(\varrho(w)F)`$ for its theta coefficient via the [raw theta functional](../definitions/grh_raw_theta.md). The definition of the [theta functional](../definitions/grh_space_theta.md) gives $`\theta(F)=\theta^{\mathrm{raw}}_V(\varrho(0)F)=\widetilde F(0)`$ and $`\theta(\varrho(t)F)=\widetilde{\varrho(t)F}(0)`$. The [pointwise formula for the adelic Heisenberg action](grh_u3f1_apply.md) gives $`\widetilde{\varrho(t)F}(0)=\beta(0,t)\widetilde F(0+t)`$, where $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), and $`\beta(0,t)=1`$ by multiplicativity in the first argument, so $`\theta(\varrho(t)F)=\widetilde F(t)`$. Applying [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) (which rests on [invariance of the raw theta functional under rational Heisenberg translations](grh_is_theta_functional_raw_theta.md)) to the rational vector $`\mathrm{vec}(zu^*J_S)`$ and $`0\in\mathbb A_E^{n'\times n}`$ yields $`\beta(t,0)\widetilde F(t+0)=\widetilde F(0)`$, and $`\beta(t,0)=1`$ by multiplicativity in the second argument, giving $`\widetilde F(t)=\widetilde F(0)=\theta(F)`$, as required.

Choose a place $`w\in P`$. For any finite adelic vector $`y`$ with $`\widetilde\Psi(y)\ne0`$, let $`U=\mathrm{vec}^{-1}(y)`$. Applying [local primitivity wherever the adelic lift is nonzero](grh_is_primitive_matrix_of_lift_fn_ne_zero.md) with the matrix of entry indices and the support hypothesis on $`\Psi`$ shows that $`U_w`$ is integral and has an integral left inverse over $`\mathcal O_w`$. The same inverse works over $`E_w`$. If $`x_T`$ is the frame of $`T`$, then $`X=h^{-1}x_T^{-1}D_{\mathbb A}`$ is an invertible adelic matrix, where $`D_{\mathbb A}`$ is the diagonal adelic image of $`D`$. Its underlying matrix is the [coordinate matrix](../definitions/grh_coord_matrix.md) $`h^{-1}\tilde D`$ of $`D`$ with respect to $`T`$ and $`h`$. Apply the [nonvanishing of an adelic coordinate matrix product under a left-inverse condition](grh_mul_coord_matrix_ne_zero.md) with the nonzero matrix $`u`$, the invertible matrix $`X`$, and the evaluation homomorphism $`\mathbb A_{E,f}\to E_w`$. With $`g^{-1}\tilde u`$ the coordinate matrix of $`u`$ with respect to $`S`$ and $`g`$, it yields

```math
(h^{-1}\tilde D)_f^*\,U\,(g^{-1}\tilde u)_f\ne0.
```

This verifies the first alternative of the estimate's final disjunction for every such $`y`$ and completes the conditional hypothesis.

By the definition of the modulus datum, the vector in the conclusion of the moment bound is the result of applying the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V(v)`$ to $`\mathcal N_P(\widetilde\Psi)\varphi^\circ_V`$, where $`\mathcal N_P`$ is the naming map of $`V`$ for $`P`$. This is exactly $`F_v`$. The resulting inequality is

```math
|L_{g,h}(F_v)|H^M\le C\,\|v\|_{(M+A)}\,\rho^{M+2A}.
```

By the definition of $`\theta^{S,T}_{a,b}`$, $`L_{g,h}(F_v)=\theta^{S,T}_{a,b}(F_v)(g,h)`$. Thus $`B=M+2A`$, $`N=M+A`$, and the constant $`C`$ obtained above work for all $`v,h,g`$ under the stated moment hypothesis.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ModularDataDecay.lean#L59-L67)

```lean
/-- Let 𝔪 ≠ (1), Ψ be supported on left invertible matrices mod 𝔪, and θ the kernel of v ⊗ Ψ.
For each M there are B, N, C with |θ(g,h)| ht(g)^M ≤ C mom_N(v) ht(h)^B for all g, h and all
v with finite N-th moment. -/
lemma pairTheta_modDatum_decay [WeilData E] a b {Ψ} (o : Nonempty 𝔪.places) (h :
  support Ψ ⊆ {y | HasLeftInv y}) M : ∃ B N C, ∀ v h g, weightedNorm N v ≠ ⊤ → ‖pairTheta S T a b
  (modDatum S T 𝔪 Ψ v) (g, h)‖ * S.height g ^ M ≤ C * (weightedNorm N v).toReal * T.height h ^
  B := let ⟨_, _, H⟩ := (pairThetaKer ..).swap.moderate_growth; ⟨_, _, (exists_norm_name_le a b
    𝔪.disjoint_places_star vacElem_mem_finitePart ..).imp fun _ D v k g ↦ (D v g k (θ _) _
    _ · (one_le_height k) (height_pos g) (H k g) fun l ↦ (T.exists_short_basis_matrix.choose_spec
    k).rec fun Y u ↦ ⟨_, (S.exists_short_isotropic l).imp fun x ⟨h0, i, e⟩ ↦ ⟨_, _, u, e, le_rfl,
    .inr i, by simp [← vecAtPoint_hom], .inl fun y c ↦ (S.mul_coordMatrix_ne_zero h0 (_ * (_ * Y.map
    _)) ((isPrimitiveMatrix_of_liftFn_ne_zero _ (by tauto) o.some.2 c).2.imp (by tauto)) :)⟩⟩)⟩
```
