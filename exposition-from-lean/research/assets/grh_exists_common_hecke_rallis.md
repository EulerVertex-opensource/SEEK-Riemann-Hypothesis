---
type: lemma
title: "A common Hecke operator for two Rallis sums"
status: draft
source:
  kind: note
depends_on: [grh_is_open_level_of, grh_places_level_modulus, grh_finite_level_space, grh_inner_form_rep, grh_card_row_index, grh_is_cusp_kernel_param_w, grh_principal_forms_finite_dim, grh_sum_out_mul]
uses_definitions: [grh_rallis_term, grh_data_hecke_algebra, grh_principal_forms, grh_chosen_level, grh_coset_rep, grh_data_level_places, grh_coset_term, grh_row_index, grh_param_w, grh_space_2, grh_hc_param_has_gap, grh_data_tame_char, grh_type_kernel, grh_level_modulus, grh_local_level, grh_data_y, grh_aux_pair, grh_fin_multiplier, grh_form_rep, grh_formalization_conventions, grh_modulus_2, grh_data_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_common_hecke_rallis"
  module: "New.Trace.GoodFormTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodFormTransfer.lean"
  lines: "27-47"
  statement_hash: "403eea1417e7"
  proof_hash: "519a91c511e5"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ admissible data for $`P`$. Write $`E`$ for the CM field of $`D`$, $`I=I_Y`$ for its [row index set](../definitions/grh_row_index.md), and $`\ell_v=l_W(v)\colon I\to\mathbb Z`$ for the [doubled row parameter](../definitions/grh_param_w.md) at each infinite place $`v`$ of $`E`$. Let $`s,s'\colon I\to\{1,-1\}`$ and let $`V`$ and $`V'`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,I,s)`$ and $`(E,I,s')`$. Assume that at every infinite place $`v`$, the doubled parameter $`\ell_v`$ has [gap](../definitions/grh_hc_param_has_gap.md) $`h`$, the weight gap of $`D`$, for each of $`s`$ and $`s'`$. This means that $`\ell_v`$ is injective, that $`\ell_v(i)+|I|-1`$ is even for every $`i\in I`$, and that $`|\ell_v(i)-\ell_v(k)|\ge 2h`$ whenever the signs at $`i,k`$ differ for the signature in question.

Let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$, $`j\in\mathbb N`$, and $`a,a'\in\mathbb C`$. Write $`F_W=\mathcal F_D(W)`$ for the [principal forms](../definitions/grh_principal_forms.md) on $`W`$: the forms of archimedean type $`e_{l_W,s_W}`$, the [type kernel](../definitions/grh_type_kernel.md) for $`l_W`$ and the signature $`s_W`$ of $`W`$, fixed by the [principal congruence subgroup](../definitions/grh_chosen_level.md) $`K=K_{\mathrm{chosen}}`$ in $`G_f=G_f(E,I)`$. Let $`\mathfrak m=\mathfrak m_{\mathsf P_\vartheta}(1)`$ be the [level modulus](../definitions/grh_level_modulus.md) with exponent $`1`$ of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$, and let $`A`$ be the complement of the conjugation closure of the finite places dividing $`\mathfrak m`$. Let $`K_A`$ be the [local level subgroup](../definitions/grh_local_level.md) at $`A`$, the subgroup of $`G_f`$ integral at every place in $`A`$. The common index set of the two sums is $`\Gamma=G_f/K_A`$, with cosets $`gK_A`$.

For $`W=V,V'`$, let $`R_W=R_{W,e}`$ be the finite-adelic right translation on the ambient space of forms of the indicated type, and let $`\langle\cdot,\cdot\rangle_W`$ be the Petersson inner product, linear in the second argument. For $`\gamma\in\Gamma`$, use the specified [coset representative](../definitions/grh_coset_rep.md) $`r_\gamma`$. The [normalized Rallis term](../definitions/grh_rallis_term.md) $`R_{\vartheta,j}`$ on $`W`$ is
```math
T_W(z,y;\gamma)=\frac{\rho(r_\gamma)}{L}\,\langle z,R_W(r_\gamma)y\rangle_W,
\qquad L=\bigl| (Y_1\times I)\to\mathcal O_E/\mathfrak m\bigr|,
```
where $`Y_1`$ is the [block index set](../definitions/grh_data_y.md) at stage $`1`$ and, with $`b=b_O`$ the rank-twisted character of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O=O_{\vartheta,j}`$,
```math
\rho(g)=\bigl(b(\det_f g)\,\Delta_f(g)^{|Y_1|}\bigr)^{-1}.
```
Here $`\det_f g`$ is the determinant of the adelic element $`(1,g)`$, $`\Delta_f`$ is the [finite multiplier](../definitions/grh_fin_multiplier.md), and the inverse in $`\rho`$ uses item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Let $`B\colon F_V\times F_V\to\mathbb C`$ and $`B'\colon F_{V'}\times F_{V'}\to\mathbb C`$. Suppose the net of finite subsums of $`(aT_V(z,y;\gamma))_{\gamma\in\Gamma}`$ converges to $`B(z,y)`$ for every $`z,y\in F_V`$, and the net of finite subsums of $`(a'T_{V'}(z,y;\gamma))_{\gamma\in\Gamma}`$ converges to $`B'(z,y)`$ for every $`z,y\in F_{V'}`$. Then there is a single $`p`$ in the [Hecke algebra away from the chosen places](../definitions/grh_data_hecke_algebra.md) $`\mathcal H_D`$ such that
```math
B(z,y)=a\langle z,p_Vy\rangle_V\quad(z,y\in F_V),
\qquad B'(z,y)=a'\langle z,p_{V'}y\rangle_{V'}\quad(z,y\in F_{V'}).
```
An element of $`\mathcal H_D`$ is a family of endomorphisms of the principal-form spaces, over all signatures and spaces $`W`$, induced on every $`F_W`$ by one element of the complex group algebra of the subgroup of $`G_f`$ whose local components are the identity at the chosen places.

## Proof

Let $`C`$ be the set of chosen places and $`G_C\subseteq G_f`$ the subgroup with identity component at each place in $`C`$. Fix $`\gamma\in\Gamma`$ and put $`r=r_\gamma`$. Every place in $`C`$ divides $`\mathfrak m`$ by [the description of the finite places of the level modulus](grh_places_level_modulus.md). The set $`A`$ is conjugation-stable, and the coset representative is supported on $`A`$. Thus $`r_w=1`$ at each $`w\in C`$. Since each local component map is a group homomorphism, every $`q r q^{-1}`$ with $`q\in K`$ belongs to $`G_C`$.

Put $`H=K\cap rKr^{-1}`$. The subgroup $`K`$ is open by [the openness of level subgroups defined by finitely many reductions](grh_is_open_level_of.md) and compact because an open subgroup of the standard compact level is compact. Conjugation is a homeomorphism, so $`rKr^{-1}`$ is open. Consequently $`H`$ is open in $`K`$, and compactness of $`K`$ makes the discrete coset space $`K/H`$ finite, as in the nonvanishing of the relative index of an open subgroup in a compact subgroup. Let $`m=[K:H]>0`$ and choose a representative $`q`$ of each coset $`qH`$. The [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$ is nonzero, so its residue ring is finite. The function set on the finite index set $`Y_1\times I`$ is therefore finite and contains the zero function, giving $`L>0`$. Form the group-algebra element
```math
u_\gamma=\frac{\rho(r)}{Lm}\sum_{qH\in K/H}[q r q^{-1}]\in\mathbb C[G_C],
```
where $`[g]`$ denotes the basis element at $`g`$.

For any signature and any space $`W`$ of that signature, let $`y\in F_W`$. Since $`K`$ fixes $`y`$, the action of $`[q r q^{-1}]`$ on $`y`$ is $`R_W(qr)y`$. Moreover, for $`x\in K`$ and $`h\in H`$, we have $`r^{-1}hr\in K`$, so
```math
R_W(xhr)y=R_W(xr)R_W(r^{-1}hr)y=R_W(xr)y.
```
Hence $`x\mapsto R_W(xr)y`$ is constant on the cosets $`xH`$. Left multiplication by any $`k\in K`$ permutes these cosets, so $`\sum_{qH} R_W(qr)y`$ is fixed by $`R_W(k)`$. This is the invariance of a coset representative sum under left translation. It follows that the action of $`u_\gamma`$ preserves $`F_W`$ for every $`W`$, giving a family $`p_\gamma\in\mathcal H_D`$ with witness $`u_\gamma`$.

For $`z,y\in F_W`$, both $`z`$ and $`R_W(r)y`$ are ambient forms of the same type on $`W`$. Applying [Petersson invariance under finite-adelic right translation](grh_inner_form_rep.md) to these forms and using $`R_W(q)z=z`$ gives
```math
\langle z,R_W(qr)y\rangle_W
=\langle R_W(q)z,R_W(q)R_W(r)y\rangle_W
=\langle z,R_W(r)y\rangle_W.
```
The $`m`$ summands therefore have the same matrix coefficient. By linearity in the second argument and the normalization of $`u_\gamma`$, $`\langle z,(p_\gamma)_W y\rangle_W=T_W(z,y;\gamma)`$ for $`W=V,V'`$.

Equip $`X=\mathbb C^{F_V\times F_V}\times\mathbb C^{F_{V'}\times F_{V'}}`$ with the product topology. Consider the linear map from $`\mathcal H_D`$ to $`X`$ sending $`p`$ to the pair of functions $`(a\langle z,p_Vy\rangle_V,\ a'\langle z,p_{V'}y\rangle_{V'})`$ on their respective domains. The map factors through $`\mathrm{End}_{\mathbb C}(F_V)\times\mathrm{End}_{\mathbb C}(F_{V'})`$. The row rank of $`D`$ is $`|I|`$ by the [row-index cardinality formula](grh_card_row_index.md), so its [weight gap](../definitions/grh_data_h.md) is $`h=2|I|^8`$. For each of $`s`$ and $`s'`$, the gap hypothesis at every infinite place gives a [cusp kernel from the doubled row parameter](grh_is_cusp_kernel_param_w.md) of order $`|I|^8`$ for the corresponding type. Applying [finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md) to each kernel at the open subgroup $`K`$ gives finite-dimensionality of $`F_V`$ and $`F_{V'}`$ as in [part 3 of the principal-form finiteness result](grh_principal_forms_finite_dim.md). Thus the image of the map is a finite-dimensional linear subspace of the Hausdorff topological vector space $`X`$, and is closed, as every finite-dimensional subspace of such a space is.

For each $`\gamma`$, the pair of scaled Rallis terms lies in this image by the construction of $`p_\gamma`$. Every finite subsum lies there as well. By coordinatewise convergence in the product topology, the net of these finite subsums converges to $`(B,B')`$. Closedness puts $`(B,B')`$ in the image, so a single preimage $`p\in\mathcal H_D`$ gives both identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodFormTransfer.lean#L27-L47)

```lean
/-- Assume `HasGap` for the signatures s, s' of V, V'. If a, a' times the series with terms
`Data.rallisTerm` converge to B(z, y) on V and B'(z, y) on V' for all z, y, one p in
`Data.heckeAlgebra` has B = a⟨z, py⟩ and B' = a'⟨z, py⟩. -/
lemma exists_common_hecke_rallis ϑ j {a a'} {B B' : _ → _ → ℂ} (h : ∀ z y,
  HasSum (a * D.rallisTerm ϑ j V z y ·) (B z y))
  (h' : ∀ z y, HasSum (a' * D.rallisTerm ϑ j _ z y ·) (B' z y)) : ∃ p : D.heckeAlgebra,
  (∀ z y, B z y = a * inner ℂ z (p.1 V y)) ∧ ∀ z y, B' z y = a' * inner ℂ z (p.1 V' y) := by
  let Φ {s} V : End ℂ (@D.principalForms _ s V) →ₗ[ℂ] _ := .pi fun z ↦ .pi (innerₛₗ ℂ z ∘ₗ applyₗ ·)
  simp_rw [← Pi.hasSum] at *
  refine ((h.prodMk h').tsum_eq ▸ tsum_mem (((proj V ∘ₗ proj s).prod (proj V' ∘ₗ proj s') ∘ₗ
    D.heckeAlgebra.val.toLinearMap).range.map ((a • Φ V).prodMap
    (a' • Φ V'))).closed_of_finiteDimensional fun i ↦ ?_).elim (by rintro _ ⟨⟨p, ⟨⟩⟩, ⟨⟩⟩; tauto)
  have f {s V} (y : @D.principalForms _ s V) := by simpa using (y.2 ·)
  let r := cosetRep i
  let H := (D.chosenLevel.comap (MulAut.conj r.1⁻¹).toMonoidHom).subgroupOf D.chosenLevel
  have := H.fintypeOfIndexNeZero (IsLevel.isCompact.relIndex_ne_zero
    ((IsTopologicalGroup.continuous_conj _).1 _ isOpen_levelOf))
  exact ⟨_, ⟨(_ / _ / this.card : ℂ) • ⟨fun V ↦ .restrict _ fun y hy ↦ by
    simpa [f ⟨y, hy⟩] using sum_out_mul H (fun k ↦ V.formRep _ (k * r) y) (fun k _ h ↦ by
    simpa using congr(V.formRep _ (k * r) $(f ⟨y, hy⟩ _ h))), ∑ q : _ ⧸ H, .single ⟨q.out * r *
    q.out⁻¹, mem_trivialOn.2 fun _ ⟨x, e⟩ ↦ by simp [mem_supportedOn.1 r.2,
    places_levelModulus (S := D.levelPlaces ϑ).ge ⟨.inl x, e⟩]⟩ 1, fun _ _ _ ↦ rfl⟩,
    rfl⟩, by ext <;> simp [Φ, f, rallisTerm, cosetTerm, inner_sum, fun s
    V ↦ (@f s V · · · ▸ V.inner_formRep _ _), mul_comm_div, mul_div_assoc] <;> apply mul_left_comm⟩
```
