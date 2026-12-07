---
type: lemma
title: "Covering-radius bound for the archimedean image of the scaled base lattice"
status: draft
source:
  kind: note
depends_on: [grh_weak_transference_covering_radius, grh_first_minimum_pos, grh_is_unit_j, grh_exists_smul_mem_base_lattice, grh_first_minimum_le, grh_map_j, lib_finite_adele_character_annihilator_inverse_different, lib_strong_approximation, grh_std_form_vec_at_point]
uses_definitions: [lib_standard_additive_character_adeles, grh_base_lattice, grh_arch_coords, grh_first_minimum, grh_to_adele_2, grh_vec_at_point, grh_space_2, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_norm_sub_archCoords_le"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "33-61"
  statement_hash: "0ebb4c1a56e6"
  proof_hash: "7a0fdb0fb747"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w\in W=V_E^\infty`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times`$, and let $`V=(J,X)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$, with point $`x_V=X`$. Thus $`J\in M_I(E)`$ and $`X\in\mathrm{GL}_I(\mathbb A_E)`$, where $`\mathbb A_E=\mathbb C^W\times\mathbb A_{E,f}`$ and the diagonal embedding uses the $`\Phi_w`$ at infinity. Writing $`X_w`$ and $`X_f`$ for the archimedean and finite components of $`X`$, the Gram identities are $`X_w^*\Phi_w(J)X_w=\mathrm{diag}(s)`$ at every $`w`$ and $`X_f^*\iota_f(J)X_f=1`$ at the finite part. Here $`\iota_f:E\to\mathbb A_{E,f}`$ is the diagonal embedding into the finite adeles, matrix and vector embeddings act entrywise, and $`*`$ on matrices denotes conjugate transpose for the relevant involution.

Let $`\widehat{\mathcal O}_E`$ be the ring of finite adeles integral at every finite place. Write $`L_V=\{a\in E^I\mid X_f^{-1}\iota_f(a)\in\widehat{\mathcal O}_E^{\,I}\}`$ for the [base lattice](../definitions/grh_base_lattice.md) of $`V`$, and $`C(a)=(x_V^{-1}a)_\infty=(X_w^{-1}\Phi_w(a))_{w\in W}`$ for the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`a\in E^I`$, with values in $`H=\mathbb C^{W\times I}`$ with its Euclidean norm. Put $`\lambda_V=\inf\bigl(\{1\}\cup\{\|C(y)\|\mid y\in L_V,\ y\ne0\}\bigr)`$, the [first minimum capped](../definitions/grh_first_minimum.md) at $`1`$.

For every nonzero $`d\in\mathcal O_E`$ belonging to the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$, and every $`u\in H`$, there exists $`a\in L_V`$ such that

```math
\left\|u-C\left(\frac{2}{d}a\right)\right\|\le \frac{(2|W|\,|I|)^2}{\lambda_V}.
```

The scalar $`2/d`$ is taken in $`E`$ using the image of $`d`$ in $`E`$.

## Proof

Regard $`H`$ as a real inner product space with $`\langle x,y\rangle_{\mathbb R}=\mathrm{Re}\sum_{w\in W} y_w^*x_w`$, where $`x_w`$ and $`y_w`$ are column vectors. Its real dimension is $`2|W|\,|I|`$. The set $`\Lambda=\{C((2/d)\xi)\mid\xi\in L_V\}`$ is a $`\mathbb Z`$-submodule of $`H`$, since $`L_V`$ is an additive subgroup and the map defining the image is additive. By [positivity of the capped first minimum](grh_first_minimum_pos.md), $`\lambda_V>0`$. The [weak transference bound for the covering radius](grh_weak_transference_covering_radius.md) gives the asserted bound once every nonzero $`x\in H`$ satisfying $`\langle x,\Lambda\rangle_{\mathbb R}\subseteq\mathbb Z`$ has norm at least $`\lambda_V`$.

Fix such an $`x`$. For each $`w\in W`$ set

```math
z_w=(X_w^{-1})^*\frac{x_w}{\overline{\Phi_w(d)}}.
```

The denominator is nonzero since $`d\ne0`$ and $`\Phi_w`$ is an embedding. For every $`\xi\in E^I`$, take the conjugate transpose of $`C((2/d)\xi)_w=(2/\Phi_w(d))X_w^{-1}\Phi_w(\xi)`$. Substitution in the real inner product gives

```math
\left\langle x,C\left(\frac{2}{d}\xi\right)\right\rangle_{\mathbb R}
=\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(\xi)^*z_w\bigr).
```

For each $`i\in I`$ and $`b\in E`$, use the [existence of a nonzero multiple in the base lattice](grh_exists_smul_mem_base_lattice.md) to choose a nonzero integer multiplier $`M`$ with $`M e_i\bar b\in L_V`$, where $`e_i c`$ is the vector supported at $`i`$ with value $`c`$ and $`\bar b`$ denotes CM conjugation. Since $`\Phi_w(\bar b)=\overline{\Phi_w(b)}`$ since complex embeddings preserve CM conjugation, the preceding identity and the duality condition give

```math
M\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(b)(z_w)_i\bigr)\in\mathbb Z.
```

Dividing by $`M`$ shows that $`\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(b)(z_w)_i\bigr)\in\mathbb Q`$ for every $`b\in E`$. We deduce that each $`((z_w)_i)_{w\in W}`$ is the embedded image of an element of $`E`$. Since the CM field $`E`$ is totally complex, its complex embeddings partition into the conjugate pairs $`\{\Phi_w,\overline{\Phi_w}\}`$ ($`w\in W`$), so for every $`y\in E`$ we have

```math
\mathrm{Tr}_{E/\mathbb Q}(y)=\sum_{w\in W}\bigl(\Phi_w(y)+\overline{\Phi_w(y)}\bigr)=\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(y)\bigr).
```

Moreover, the diagonal embedding $`y\mapsto(\Phi_w(y))_{w\in W}`$ corresponds via an $`\mathbb R`$-linear isomorphism to the Minkowski embedding of $`E`$ and induces an $`\mathbb R`$-linear isomorphism $`E\otimes_{\mathbb Q}\mathbb R\cong\mathbb C^W`$. Let $`(\omega_j)_{j=1}^m`$ be an integral basis of $`\mathcal O_E`$ over $`\mathbb Z`$ (hence a $`\mathbb Q`$-basis of $`E`$, with $`m=[E:\mathbb Q]`$); then the vectors $`\bigl(\Phi_w(\omega_j)\bigr)_{w\in W}`$ ($`1\le j\le m`$) form an $`\mathbb R`$-basis of $`\mathbb C^W`$. For a fixed $`i\in I`$, expand $`((z_w)_i)_{w\in W}`$ in this basis as

```math
(z_w)_i=\sum_{j=1}^m\alpha_j\Phi_w(\omega_j)\qquad(w\in W),
```

with real coefficients $`\alpha_1,\dots,\alpha_m\in\mathbb R`$. Because $`E/\mathbb Q`$ is finite and separable, the trace form $`(y_1,y_2)\mapsto\mathrm{Tr}_{E/\mathbb Q}(y_1y_2)`$ is nondegenerate, so $`(\omega_j)_{j=1}^m`$ admits a trace-dual $`\mathbb Q`$-basis $`(\omega_k^\vee)_{k=1}^m`$ of $`E`$ satisfying $`\mathrm{Tr}_{E/\mathbb Q}(\omega_k^\vee\omega_j)=\delta_{kj}`$. Applying the rationality condition to $`b=\omega_k^\vee`$ produces $`q_k\in\mathbb Q`$ such that

```math
q_k=\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(\omega_k^\vee)(z_w)_i\bigr)=\sum_{j=1}^m\alpha_j\sum_{w\in W}2\mathrm{Re}\bigl(\Phi_w(\omega_k^\vee\omega_j)\bigr)=\sum_{j=1}^m\alpha_j\mathrm{Tr}_{E/\mathbb Q}(\omega_k^\vee\omega_j)=\alpha_k,
```

using the basis expansion of $`(z_w)_i`$, $`\mathbb R`$-linearity of $`\mathrm{Re}`$, and multiplicativity of $`\Phi_w`$. Thus $`\alpha_k=q_k\in\mathbb Q`$ for every $`k`$. Setting $`c_i=\sum_{j=1}^m q_j\omega_j\in E`$, $`\mathbb Q`$-linearity of $`\Phi_w`$ gives $`\Phi_w(c_i)=\sum_{j=1}^m q_j\Phi_w(\omega_j)=(z_w)_i`$ for all $`w\in W`$. Doing this for each $`i\in I`$ yields a vector $`c\in E^I`$ with $`z_w=\Phi_w(c)`$ for all $`w\in W`$. By [invertibility of the Gram matrix](grh_is_unit_j.md), choose $`a\in E^I`$ with $`Ja=c`$.

To prove $`da\in L_V`$, put $`v=X_f^{-1}\iota_f(a)`$ and define the continuous character $`F(\eta)=\psi_{E,f}(\eta^*v)`$ on $`\mathbb A_{E,f}^{\,I}`$, where $`\psi_{E,f}`$ is the [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md). Continuity follows from continuous conjugation, finite sums and multiplication, and continuity of the standard additive character. For $`\xi\in L_V`$, put $`\eta=X_f^{-1}\iota_f(\xi)`$. The finite Gram identity gives $`\iota_f(J)=(X_f^{-1})^*X_f^{-1}`$, so $`\eta^*v=\iota_f(\xi^*Ja)`$, using compatibility of the diagonal embedding with conjugation. The inner-product identity above, $`z_w=\Phi_w(Ja)`$, and the expression of the trace as a sum over infinite places give

```math
\mathrm{Tr}_{E/\mathbb Q}(\xi^*Ja)
=\left\langle x,C\left(\frac{2}{d}\xi\right)\right\rangle_{\mathbb R}\in\mathbb Z.
```

By the formula for the finite adelic character on diagonally embedded elements and the fact that the real Fourier character equals one exactly at the integers, this yields $`F(\eta)=1`$. The diagonal image of $`E^I`$ is dense in $`\mathbb A_{E,f}^{\,I}`$ by the [density of a number field in its finite adeles](../library/cassels_global_fields/assets/lib_strong_approximation.md) and the finite product topology. Multiplication by $`X_f^{-1}`$ is a homeomorphism, with inverse multiplication by $`X_f`$. The integral subset $`\widehat{\mathcal O}_E^{\,I}`$ is open by openness of the everywhere integral finite adeles. Hence the transformed diagonal image intersects that subset in a dense subset of it, and by the definition of $`L_V`$ this intersection consists exactly of the vectors $`X_f^{-1}\iota_f(\xi)`$ with $`\xi\in L_V`$. Since $`F^{-1}(\{1\})`$ is closed, $`F`$ is $`1`$ on all of $`\widehat{\mathcal O}_E^{\,I}`$. For each $`i\in I`$ and each $`r\in\widehat{\mathcal O}_E`$, test this equality on $`e_i\bar r`$, which is integral since conjugation preserves everywhere-integral finite adeles. It follows that $`\psi_{E,f}(rv_i)=1`$ for every such $`r`$. Applying [the relation between the finite adelic character and the different](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) and using that $`d`$ belongs to the different gives $`\iota_f(d)v_i\in\widehat{\mathcal O}_E`$ for each $`i`$. This is exactly the condition $`da\in L_V`$.

Finally, write $`D=\mathrm{diag}(s)`$. The defining equality for $`z_w`$ and the archimedean Gram identity give

```math
\frac{x_w}{\overline{\Phi_w(d)}}=X_w^*z_w=X_w^*\Phi_w(J)\Phi_w(a)=D X_w^{-1}\Phi_w(a).
```

Each entry of $`s`$ has absolute value $`1`$, and $`\overline{\Phi_w(d)}`$ has the same absolute value as $`\Phi_w(d)`$. Thus $`x_w`$ and $`\Phi_w(d)X_w^{-1}\Phi_w(a)=C(da)_w`$ have equal coordinatewise absolute values. Summing squared absolute values gives $`\|x\|=\|C(da)\|`$. Since $`x\ne0`$, this equality implies $`da\ne0`$. Now the [bound of the capped first minimum by the length of a nonzero lattice vector](grh_first_minimum_le.md) gives $`\lambda_V\le\|C(da)\|=\|x\|`$.

The dual norm bound is therefore established, and the weak transference bound gives a point of $`\Lambda`$ within $`(2|W|\,|I|)^2/\lambda_V`$ of $`u`$. By the definition of $`\Lambda`$, that point is $`C((2/d)a)`$ for some $`a\in L_V`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L33-L61)

```lean
/-- Covering radius bound: for nonzero d in the different of E, every u in ℂ^{fn} is within
(2fn)²/λ of a point of 2d⁻¹L. Here L is the lattice of V, embedded by `Space.archCoords`, λ =
`Space.firstMinimum`, and f counts infinite places. -/
lemma exists_norm_sub_archCoords_le {d} (hd : d ≠ 0) (h : d ∈ differentIdeal ℤ (𝓞 E)) u :
    ∃ a ∈ V.baseLattice, ‖u - V.archCoords ((2 / d.val) • a)‖ ≤
  (2 * (numInfPlaces E * card n)) ^ 2 / V.firstMinimum := by
  simpa [← mem_toAddSubgroup] using
    weak_transference_covering_radius (V.baseLattice.map (.mk' (V.archCoords <| (2 / d.val) • ·)
    (by simp))).toIntSubmodule V.firstMinimum_pos (u := u) fun x hx o ↦ by
   let t := V.x⁻¹.1ᴴ *ᵥ (fun w ↦ x ⟨w, ·⟩ / star (Φ w d), 0)
   have l ξ : ⟪x, V.archCoords ((2 / d.val) • ξ)⟫ = ∑ w, 2 * ((star (toAdele ∘ ξ) ⬝ᵥ t).1
     w).re := by simp [archCoords, -vecAtPoint, -dotProduct]; simp [t, ↓← star_mulVec_dotProduct,
     inner, Finset.mul_sum, sum_prod_type, map_ofNat, division_def, -Finset.sum_add_distrib]; grind
   have ⟨a, c⟩ := (mulVec_surjective_iff_isUnit.2 V.isUnit_J).exists.1 (Classical.skolem.1 fun i ↦
     exists_eq_emb_of_trace_rat (z := (t i).1) fun b ↦
     (V.exists_smul_mem_baseLattice (Pi.single i (star b))).elim fun M
     h ↦ (hx _ ⟨_, h.2, map_nsmul ..⟩).imp' (↑· / M) (by simp +contextual [*, apply_ite]))
   refine have k : ‖x‖ = ‖V.archCoords (d.val • a)‖ := ?_; k ▸ V.firstMinimum_le ?_ (by aesop)
   simp [norm_eq_of_L2, archCoords, -vecAtPoint, -algebraMap_smul]; congr! with ⟨w, i⟩
   simpa [t, map_J, ← mul_assoc, ← conjTranspose_mul, ← (diagonal _).mulVec_mulVec, field, hd,
    abs_unit_intCast] using congrArg norm (by simp [mulVec, c] :
    ((V.x.1ᴴ *ᵥ t) i).1 w = ((V.x.1ᴴ *ᵥ V.J.map toAdele *ᵥ toAdele ∘ a) i).1 w)
   exact fun i ↦ by simpa [↓map_smulₛₗ] using forall_ψf_mul_eq_one.1 (fun u hu ↦ by
    simpa [apply_ite] using isClosed_property (by simpa [-coe_units_inv, mulVec] using!
      ((MulAction.surjective V.xFin⁻¹).denseRange.comp (.piMap fun _ ↦
      denseRange_algebraMap_finAdele) (by fun_prop)))
      (isClosed_imp (isOpen_set_pi Set.finite_univ fun _ _ ↦ isOpen_Ô) (isClosed_eq (f :=
      (ψf E <| star · ⬝ᵥ _ ∘ _)) (by fun_prop) continuous_one)) (fun ξ h ↦
      .trans (by simp [↓← toAdele_apply_snd, ↓← stdForm_vecAtPoint])
      ((ψf_eq (star ξ ⬝ᵥ V.J *ᵥ a)).trans (fourierChar_eq_one.2 ((hx _ ⟨ξ, (h · ⟨⟩), rfl⟩).imp (by
      simp [*, ↓trace_eq_sum_Φ, eq_comm]))))) (Pi.single i (star u)) (by
      simp [star_mem_Ô, apply_ite, *])) _ h
```
