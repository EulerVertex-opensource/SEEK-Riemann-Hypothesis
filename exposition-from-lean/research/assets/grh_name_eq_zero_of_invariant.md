---
type: lemma
title: "Vanishing of an invariant functional on mixed-model operators"
status: draft
source:
  kind: note
depends_on: [grh_mem_of_cosets, grh_forall_psi0_mul_eq_one_iff, grh_u3f1_name, grh_schrodinger_act_star, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_a, grh_space_hom, grh_std_form_2, grh_vec_to_mat, grh_name, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_is_schwartz_bruhat_2, grh_std_lattice_psi0, grh_schrodinger_act]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "name_eq_zero_of_invariant"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "60-72"
  statement_hash: "38410bc555e4"
  proof_hash: "874a0a244045"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its [adelic](../definitions/grh_a.md) and finite adelic rings. Let $`n,n',p,q`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [pointed Hermitian spaces](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), and $`I=n'\times n`$. Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the diagonal adelic matrix whose infinite part is $`\mathrm{diag}(s)`$ at each infinite place and whose finite part is the identity.

Let $`P`$ be a set of finite places of $`E`$ such that $`P\cap\overline P=\varnothing`$. For any set of finite places $`Q`$, write $`e_Q`$ for the finite adele equal to $`1`$ on $`Q`$ and $`0`$ elsewhere. Let $`\Psi:\mathbb A_{E,f}^I\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`P`$. Thus $`\Psi`$ is locally constant, $`\Psi(e_Py)=\Psi(y)`$ for all $`y`$, and there is a compact subset of $`\mathbb A_{E,f}^I`$ containing $`e_Py`$ for every $`y`$ with $`\Psi(y)\ne0`$.

Let $`X\in\mathrm{Mat}_{n'\times p}(\mathbb A_E)`$, $`Y\in\mathrm{Mat}_{n\times q}(\mathbb A_E)`$, and let $`\ell:\mathcal S(V)\to\mathbb C`$ be a continuous complex-linear functional on the adelic Heisenberg Banach model of $`V`$. Write $`X_f,Y_f`$ for the entrywise finite parts and $`\mathrm{vec}^{-1}(y)`$ for the [matrix](../definitions/grh_vec_to_mat.md) with entries $`\mathrm{vec}^{-1}(y)_{ab}=y_{(a,b)}`$. Use $`*`$ for conjugate transpose and $`\varrho_V`$ for the Heisenberg operators on $`\mathcal S(V)`$. Assume that for every $`z\in \mathbb A_E^{p\times q}`$, viewed as a vector indexed by $`p\times q`$, and every $`g\in\mathcal S(V)`$,
```math
\ell\!\left(\varrho_V\!\left((X\otimes (Y^*J_{s,\mathbb A})^{\mathsf T})z\right)g\right)=\ell(g),
```
where $`\otimes`$ denotes the matrix Kronecker product. Assume also that for every $`y\in \mathbb A_{E,f}^I`$,
```math
\Psi(y)\ne0\quad\Longrightarrow\quad X_f^*\bigl(\mathrm{vec}^{-1}(y)Y_f\bigr)\ne0.
```
Then for every $`f\in\mathcal S(V)`$, with $`\mathcal N_P`$ the [naming map](../definitions/grh_name.md) of $`V`$,
```math
\ell\bigl(\mathcal N_P(\Psi)f\bigr)=0.
```

## Proof

Fix $`f\in\mathcal S(V)`$ and define the complex-linear map $`L`$ on functions $`\mathbb A_{E,f}^I\to\mathbb C`$ by $`L(\Phi)=\ell(\mathcal N_P(\Phi)f)`$. We apply the [membership criterion via local coset indicators](grh_mem_of_cosets.md) to $`\ker L`$. Fix $`y`$ with $`\Psi(y)\ne0`$. It suffices to give a neighborhood $`U`$ of $`y`$ such that $`L(C)=0`$ for every indicator $`C=\mathbf 1_B`$ of a set of the form
```math
B=\{x\in \mathbb A_{E,f}^I:t^{-1}(x-z_0)\text{ is integral at every place in }P\},
```
where $`t\in \mathbb A_{E,f}^\times\cap\widehat{\mathcal O}_E`$, $`z_0\in \mathbb A_{E,f}^I`$, and $`e_Px\in U`$ for every $`x\in B`$. Here $`\widehat{\mathcal O}_E`$ denotes the ring of finite adeles integral at all finite places.

Choose $`(i,j)\in p\times q`$ for which the $`(i,j)`$ entry of $`X_f^*(\mathrm{vec}^{-1}(y)Y_f)`$ is nonzero. Define $`K\in \mathbb A_{E,f}^I`$ by $`K_{(a,b)}=(X_f)_{ai}\,\overline{(Y_f)_{bj}}`$. Expanding the two matrix products gives
```math
d:=\bigl[X_f^*(\mathrm{vec}^{-1}(y)Y_f)\bigr]_{ij}
 =\sum_{a\in n',\,b\in n}\overline{(X_f)_{ai}}\,y_{(a,b)}\,(Y_f)_{bj}
 =\sum_{a,b}\overline{K_{(a,b)}}\,y_{(a,b)}.
```
Let $`\psi_0`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). There are $`u\in \mathbb A_{E,f}`$ and $`v\in\widehat{\mathcal O}_E`$ with $`\psi_0(uvd)\ne1`$. Indeed, if $`\psi_0(uvd)=1`$ for every such $`u,v`$, then [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md) gives $`ud\in\widehat{\mathcal O}_E`$ for all $`u\in \mathbb A_{E,f}`$. Since a finite adele with all multiples integral is zero, $`d=0`$, a contradiction.

Fix such $`u,v`$, and put
```math
\chi(x)=\psi_0\!\left(uv\sum_{a,b}\overline{K_{(a,b)}}\,x_{(a,b)}\right),\qquad \lambda=\chi(y).
```
The argument of $`\psi_0`$ is continuous as a finite sum of multiplications by fixed finite adeles. By local constancy of $`\psi_0`$, $`\chi`$ is locally constant. Thus $`U=\{x:\chi(x)=\lambda\}`$ is a neighborhood of $`y`$, and $`\lambda\ne1`$.

Consider any $`C=\mathbf 1_B`$ satisfying the conditions for this $`U`$. Since $`t\in \mathbb A_{E,f}^\times`$ is a finite idele and $`z_0\in \mathbb A_{E,f}^I`$, the function $`C=\mathbf 1_B`$ is the coset indicator equal to $`1`$ precisely when $`t^{-1}(x-z_0)`$ is integral at every place in $`P`$; hence $`C`$ is Schwartz–Bruhat above $`P`$ by part 5 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md). Set $`r=e_{\overline P}\,\overline{uv}\,K\in \mathbb A_{E,f}^I`$. The conjugation action on finite places gives $`\overline{e_P}=e_{\overline P}`$, so the formula for the [Schrödinger action of the component at the conjugate places](grh_schrodinger_act_star.md) applies to $`C`$ with the vector $`\overline{uv}\,K`$. With $`\sigma_P`$ the [Schrödinger translation operator](../definitions/grh_schrodinger_act.md) above $`P`$, the formula gives
```math
(\sigma_P(r)C)(x)=\chi(e_Px)C(x)=\lambda C(x).
```
For $`x\in B`$ the second equality follows from $`e_Px\in U`$. For $`x\notin B`$ both sides are zero.

The vector $`r`$ is unchanged by multiplication by $`e_{P\cup\overline P}`$. Thus the [Heisenberg equivariance of the name map](grh_u3f1_name.md) yields
```math
\varrho_V(\lambda_f(r))\bigl(\mathcal N_P(C)f\bigr)
 =\mathcal N_P(\lambda C)f,
```
where $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). To apply the invariance hypothesis, take $`z\in \mathbb A_E^{p\times q}`$ to be zero except at $`(i,j)`$, where it has infinite part zero and finite part $`\alpha e_{\overline P}\,\overline{uv}`$, with $`\alpha`$ the finite idele from the Weil datum. Then $`(X\otimes(Y^*J_{s,\mathbb A})^{\mathsf T})z`$ has infinite part zero. Since the finite part of $`J_{s,\mathbb A}`$ is the identity, its finite entry at $`(a,b)`$ is $`K_{(a,b)}\alpha e_{\overline P}\,\overline{uv}=\alpha r_{(a,b)}`$. This is exactly $`\lambda_f(r)`$. Applying $`\ell`$ to the operator identity and using invariance on the left and linearity on the right gives $`L(C)=\lambda L(C)`$. Since $`\lambda\ne1`$, we obtain $`L(C)=0`$.

This verifies the local coset condition at every $`y`$ with $`\Psi(y)\ne0`$. The coset criterion gives $`\Psi\in\ker L`$, and hence the asserted vanishing for the arbitrary $`f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L60-L72)

```lean
/-- Let P ∩ P̄ = ∅, Ψ Schwartz–Bruhat above P on Hom(S,T), X, Y adelic matrices, ℓ a bounded
functional invariant under ϱ(XzY*ε) for all adelic z, ε the standard form. If X_f* y Y_f ≠ 0
whenever Ψ(y) ≠ 0, then ℓ(Ψ⊗f) = 0. -/
lemma name_eq_zero_of_invariant (X : Matrix _ p (𝔸 E)) (Y : Matrix n q (𝔸 E)) {ℓ : _ →L[ℂ] ℂ} (h :
  ∀ z f, ℓ ((S.hom T).ϱ (X ⊗ₖ (Yᴴ * stdForm E s)ᵀ *ᵥ z) f) = ℓ f) (hK : ∀ y, Ψ y ≠ 0 → (X.map snd)ᴴ
  * (vecToMat y * Y.map snd) ≠ 0) f : ℓ (name _ P Ψ f) = 0 := hΨ.mem_of_cosets ((ℓ ∘L .apply ℂ _
  f).ker.comap _) fun y hy ↦ (hK y hy).imp_symm fun N ↦ ext fun i j ↦ let K x := (X x.1 i *
  star (Y x.2 j)).2; .trans (by
    simp [K, entrywise, Fintype.sum_prod_type, vecToMat, Finset.mul_sum]; ac_rfl)
    (eq_zero_of_forall_mul_integral (a := star K ⬝ᵥ y) fun u ↦
    (stdLattice.forall_psi₀_mul_eq_one_iff _).1 fun v _ ↦ by_contra (N ⟨_, .symm ⟨fun _ _ _ e ↦
    eq_zero_of_mul_eq_self_left · (.trans (by erw [ϱ_name hP', IsSchwartzBruhat.schrodingerAct_star
    hP' (star (u * v) • K), mul_right_comm, funext fun x ↦ mul_eq_mul_right_iff.2
    (or_not.imp (e x) (ite_eq_right ·)), LinearMap.map_smul]; simp; rfl) (congr(ℓ (ϱ _ $(by
    ext <;> simp [finVec, stdForm]; ring) _)).trans (h (Pi.single (i, j) (0, α.1 * idem _ * star
    (_ * u * v))) _))), (isLocallyConstant_psi₀.comp_continuous (by fun_prop)).eventually_eq _⟩⟩))
```
