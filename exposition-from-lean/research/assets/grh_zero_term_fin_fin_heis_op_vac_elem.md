---
type: lemma
title: "The finite zero term of a Heisenberg translate of the vacuum"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_fin_support, grh_adjoint_mul_vec_fin_frame_vector, grh_fin_heis_op_vac_elem, grh_fin_heis_op_fin_heis_op, grh_zero_term_fin_fin_heis_op_fin_frame_vector, grh_exists_eq_smul_omega_vac_elem, grh_zero_term_fin_spec, grh_vac_elem_mem_finite_part, grh_space_omega_u3f1, grh_mul_vec_fin_vec]
uses_definitions: [grh_zero_term_fin, grh_fin_heis_op, grh_vac_elem, grh_space_omega, grh_weil_data, grh_i_adelic, grh_k_adelic, grh_fin_frame_vector, grh_trace_one, grh_af, grh_semichar, grh_fin_vec_2, grh_space_u3f1, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTermFin_finHeisOp_vacElem"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "58-75"
  statement_hash: "2d7553a9ed52"
  proof_hash: "0cb6990129a0"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`A_f=\mathbb A_{E,f}`$ for its finite adele ring and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s_0:n_0\to\{\pm1\}`$, and let $`V`$ and $`V_0`$ be Hermitian spaces with adelic frames indexed by $`n`$ and $`n_0`$, respectively. In these frames the Gram matrices are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s_0)`$ at each infinite place and the identity at the finite places. Let $`D`$ be a splitting of $`V`$ over $`V_0`$ with isotropic frames $`k,l`$ indexed by $`p`$ and isometric embedding $`i:V_0\to V`$ orthogonal to both. The pairing matrix of $`l`$ with $`k`$ is the identity and $`|n|=|n_0|+2|p|`$. Write $`I,K,L`$ for the finite components of the adelic frame matrices $`\tilde\iota,\tilde k,\tilde\ell`$ of $`D`$ in standard coordinates ([splitting embedding](../definitions/grh_i_adelic.md), [isotropic frame](../definitions/grh_k_adelic.md) $`k`$, and isotropic frame $`l`$). Use $`\dagger`$ for conjugate transpose with respect to the CM involution.

Write $`T_W(u)`$ for the normalized [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(u)`$ on the Weil model $`\mathcal S(W)`$, $`\varphi^\circ_W`$ for its [vacuum](../definitions/grh_vac_elem.md), and $`\omega_W`$ for its [Weil representation](../definitions/grh_space_omega.md). Let $`Z^{\mathrm{fin}}_D:\mathcal S(V)\to\mathcal S(V_0)`$ be the [finite zero-term map](../definitions/grh_zero_term_fin.md), the complex-linear map that first integrates against the Fock vacuum moved by the archimedean component of the adapted element for $`t=1`$ fixed in its definition, then takes the zero term along $`D`$.

Fix $`g\in G_f(E,n_0)=\{g\in\mathrm{GL}_{n_0}(A_f):g^\dagger g=1\}`$ and $`c\in\mathrm{Mat}_{p\times n_0}(A_f)`$. Suppose $`B\in\mathrm{Mat}_{n\times n_0}(A_f)`$ satisfies $`B=Ig+Kc`$ and every entry of $`B`$ lies in $`\widehat{\mathcal O}_E`$. Then there exists $`C\in\mathbb C`$ such that for every $`y\in A_f^n`$ there exists $`\zeta\in\mathbb C`$, either zero or a root of unity, for which the following equality holds in $`\mathcal S(V_0)`$.

```math
Z^{\mathrm{fin}}_D\bigl(T_V(y)\varphi^\circ_V\bigr)
=(\zeta C)\,\omega_{V_0}(1,g)\bigl(T_{V_0}(B^\dagger y)\varphi^\circ_{V_0}\bigr).
```

## Proof

Set $`f_0=Z^{\mathrm{fin}}_D(\varphi^\circ_V)`$ and $`U=\omega_{V_0}(1,g)`$. Since [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md) of $`\mathcal S(V)`$, the first assertion of [the fact that the finite zero-term operator preserves finite parts](grh_zero_term_fin_spec.md) puts $`f_0`$ in the finite part of $`\mathcal S(V_0)`$.

For $`x\in\widehat{\mathcal O}_E^{n_0}`$, the vector $`Bx=I(gx)+K(cx)`$ is the identity-frame vector $`\mathrm{fr}_{D,f}(1,1)(0,gx,cx)`$ in the argument order $`(a,w,b)`$ of the [finite frame vector](../definitions/grh_fin_frame_vector.md). Since [the finite zero term intertwines Heisenberg operators along the splitting](grh_zero_term_fin_fin_heis_op_fin_frame_vector.md),

```math
T_{V_0}(gx)f_0=Z^{\mathrm{fin}}_D\bigl(T_V(Bx)\varphi^\circ_V\bigr)=f_0.
```

The second equality holds because $`Bx`$ is integral, as matrix–vector multiplication preserves entries in a subring, and integral translations fix $`\varphi^\circ_V`$ since [the standard finite adelic lattice fixes the vacuum](grh_fin_heis_op_vac_elem.md). Now [the description of vectors fixed by finite Heisenberg operators on a translated lattice](grh_exists_eq_smul_omega_vac_elem.md) applies to $`f_0`$ and gives $`C\in\mathbb C`$ with $`f_0=C\,U \varphi^\circ_{V_0}`$. Fix this $`C`$ before choosing $`y`$.

For vectors $`x,t`$ in the same finite adelic coordinate space, let $`q(x,t)=\psi_0(\overline{\tau_{\mathcal W}}\,t^\dagger x)`$, where $`\tau_{\mathcal W}`$ is the finite adelic image of the [trace-one element](../definitions/grh_trace_one.md) of the Weil data and $`\psi_0(u)=\psi_f(j\alpha\overline\alpha\,u)`$ is viewed as complex-valued. The [composition law for finite adelic Heisenberg operators](grh_fin_heis_op_fin_heis_op.md) reads

```math
T_W(x)T_W(t)=q(x,t)T_W(x+t).
```

Every value of $`\psi_f`$ is a root of unity: any finite adele $`v\in A_f`$ is non-integral at only finitely many places, so $`mv\in\widehat{\mathcal O}_E`$ for some positive integer $`m`$, and since $`\psi_f`$ is an additive character trivial on $`\widehat{\mathcal O}_E`$, $`\psi_f(v)^m=\psi_f(mv)=1`$. In particular, every $`q(x,t)`$ is a root of unity.

Fix $`y\in A_f^n`$. If $`Z^{\mathrm{fin}}_D(T_V(y)\varphi^\circ_V)=0`$, take $`\zeta=0`$. Otherwise, apply the [support of the finite zero term under Heisenberg lattice invariance](grh_zero_term_fin_support.md) with both matrices equal to the identity and with input $`\varphi^\circ_V`$. Its invariance hypothesis holds because integral translations fix the vacuum. It yields $`\lambda\in\widehat{\mathcal O}_E^n`$ with $`K^\dagger(y-\lambda)=0`$. Set $`z=y-\lambda`$. Let $`F=[L\ K\ I]`$ be the finite frame at the two identity parameters, and let $`P(a,b,w)=(b,a,w)`$. At these parameters the [adjoint identity](grh_adjoint_mul_vec_fin_frame_vector.md) gives $`F^\dagger Fv=Pv`$ for every block vector $`v`$. Since $`P^2=1`$, the map $`FP`$ is a right inverse of $`F^\dagger`$. Thus $`F^\dagger`$ is surjective. Its source and target are free modules over the commutative ring $`A_f`$ of the same finite rank, since $`|n|=2|p|+|n_0|`$. A surjection between such modules is injective. Now $`F^\dagger(FPF^\dagger z)=F^\dagger z`$, so $`z=FPF^\dagger z`$. Writing $`(a,b,w)=PF^\dagger z`$ gives $`z=La+Kb+Iw`$ and $`F^\dagger z=(b,a,w)`$. Consequently $`a=K^\dagger z=0`$ and $`I^\dagger z=w`$. In particular,

```math
B^\dagger z=g^\dagger I^\dagger z+c^\dagger K^\dagger z=g^\dagger w.
```

Put $`u=B^\dagger z`$. Since the inverse of a unitary matrix is its conjugate transpose, $`g^\dagger=g^{-1}`$, and so $`gu=w`$. Also, $`B^\dagger`$ has integral entries, since conjugate transpose preserves entries in an involution-stable subring and $`\widehat{\mathcal O}_E`$ is stable under conjugation. Hence $`d=B^\dagger\lambda`$ is integral, and $`u+d=B^\dagger y`$.

Because $`-\lambda`$ is integral, $`T_V(-\lambda)\varphi^\circ_V=\varphi^\circ_V`$. Compose $`T_V(y)`$ with $`T_V(-\lambda)`$, use the linearity of $`Z^{\mathrm{fin}}_D`$, and apply the intertwining property of the finite zero term to $`z=Iw+Kb`$. This gives

```math
Z^{\mathrm{fin}}_D\bigl(T_V(y)\varphi^\circ_V\bigr)=q(y,-\lambda)T_{V_0}(w)f_0.
```

Next we verify the covariance identity $`T_{V_0}(w)\bigl(U\varphi^\circ_{V_0}\bigr)=U\bigl(T_{V_0}(u)\varphi^\circ_{V_0}\bigr)`$. By definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`T_{V_0}(v)=\mathrm{sc}(v)\,\varrho_{V_0}(\lambda_f(v))`$ for every $`v\in A_f^{n_0}`$, where $`\mathrm{sc}`$ is the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}(v)=\psi_0(\tfrac12\tau_{\mathcal W}\,v^\dagger v)`$, $`\lambda_f(v)`$ is the [scaled finite embedding](../definitions/grh_fin_vec_2.md) with coordinates $`(0,\alpha v_i)`$, and $`\varrho_{V_0}`$ is the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md). Viewing $`(1,g)`$ through its [adelic matrix](../definitions/grh_g_mat.md), whose finite component is $`g`$, complex linearity of $`U=\omega_{V_0}(1,g)`$ and [the intertwining of the adelic Weil and Heisenberg operators](grh_space_omega_u3f1.md) give

```math
U\bigl(T_{V_0}(u)\varphi^\circ_{V_0}\bigr)
=\mathrm{sc}(u)\,\omega_{V_0}(1,g)\bigl(\varrho_{V_0}(\lambda_f(u))\varphi^\circ_{V_0}\bigr)
=\mathrm{sc}(u)\,\varrho_{V_0}\bigl((1,g)\,\lambda_f(u)\bigr)\bigl(U\varphi^\circ_{V_0}\bigr).
```

By [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md) and $`gu=w`$, we have $`(1,g)\,\lambda_f(u)=\lambda_f(gu)=\lambda_f(w)`$. Moreover, $`g^\dagger g=1`$ gives

```math
w^\dagger w=(gu)^\dagger(gu)=u^\dagger(g^\dagger g)u=u^\dagger u,
```

so $`\mathrm{sc}(u)=\mathrm{sc}(w)`$. Hence $`U\bigl(T_{V_0}(u)\varphi^\circ_{V_0}\bigr)=\mathrm{sc}(w)\,\varrho_{V_0}(\lambda_f(w))\bigl(U\varphi^\circ_{V_0}\bigr)=T_{V_0}(w)\bigl(U\varphi^\circ_{V_0}\bigr)`$. Since $`f_0=C\,U\varphi^\circ_{V_0}`$ and $`T_{V_0}(w)`$ is complex linear, it follows that

```math
T_{V_0}(w)f_0=C\,T_{V_0}(w)\bigl(U\varphi^\circ_{V_0}\bigr)=C\,U\bigl(T_{V_0}(u)\varphi^\circ_{V_0}\bigr).
```

Since $`d`$ is integral, $`T_{V_0}(d)\varphi^\circ_{V_0}=\varphi^\circ_{V_0}`$. Applying the composition law to $`T_{V_0}(u)T_{V_0}(d)\varphi^\circ_{V_0}`$ gives

```math
T_{V_0}(u)\varphi^\circ_{V_0}=q(u,d)T_{V_0}(B^\dagger y)\varphi^\circ_{V_0}.
```

Substitution and complex linearity of $`U`$ give the claimed equality with $`\zeta=q(y,-\lambda)q(u,d)`$. The product is a root of unity because each factor has finite multiplicative order.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L58-L75)

```lean
/-- If B = ig + kc is integral (i, k the frames of the splitting), some C makes, for all y, the zero
term of the vacuum translated by y equal to ζC·ω(g)ϱ_f(Bᴴy)vac, with ζ zero or a root of unity. -/
lemma zeroTermFin_finHeisOp_vacElem g (c : Matrix p _ (𝔸f E)) {B} (e : B =
  D.iAdelic.map snd * g.1.1 + D.kAdelic.map snd * c) (hB : IsIntMatrix (Ô E) B) : ∃ C, ∀ y, ∃ ζ,
  (ζ = 0 ∨ IsOfFinOrder ζ) ∧ zeroTermFin D (V.finHeisOp y V.vacElem) = (ζ * C : ℂ) • V₀.ω (1,
  g) (V₀.finHeisOp (Bᴴ *ᵥ y) V₀.vacElem) := .imp (fun C hC y ↦ by_contra fun H ↦ by
  choose l hx o using by simpa using zeroTermFin_support D 1 1 (H ⟨0, by simpa using ·⟩) (by simp)
                           (by simp_all)
  choose a w b e' using D.exists_eq_finFrameVector 1 1 (y - l)
  obtain ⟨⟨-, rfl⟩, a₂⟩ := by simpa [Sum.elim_eq_iff, o] using
    (e' ▸ Splitting.adjoint_mulVec_finFrameVector .. :)
  exact H ⟨_, .inr ((isOfFinOrder_ψf _).mul (isOfFinOrder_ψf _)), by
    nth_rw 1 [← finHeisOp_vacElem (neg_mem hx), finHeisOp_finHeisOp, map_smul, ← sub_eq_add_neg,
      zeroTermFin_finHeisOp_finFrameVector D _ e', hC, map_smul, ← show g *ᵥ Bᴴ *ᵥ (y - l) =
      w by simp [e, ← mulVec_mulVec, o, a₂]; simp [← U.inv_val_eq_conjTranspose], ← omega_finHeisOp
      _ (1, g), ← finHeisOp_vacElem (hB.isInt_conjTranspose.mulVec hx), finHeisOp_finHeisOp]
    simp [mulVec_sub, smul_comm C, mul_smul]; rfl⟩)
  (exists_eq_smul_omega_vacElem ((zeroTermFin_spec D).1 _ vacElem_mem_finitePart) fun x
  hx ↦ by rw [← zeroTermFin_finHeisOp_finFrameVector D (c *ᵥ x),
  finHeisOp_vacElem (hB.mulVec hx)]; simp [e, add_comm])
```
