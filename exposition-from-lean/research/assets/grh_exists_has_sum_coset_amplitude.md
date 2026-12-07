---
type: lemma
title: "Decomposition of a nonzero link amplitude into limits of coset amplitudes"
status: draft
source:
  kind: note
depends_on: [grh_exists_big_cell_decomp, grh_link_bessel_u_mul, grh_link_big_cell_eq_iff, grh_frame_disc_frame_gram_bessel_u_mul, grh_leading_minor_frame_gram_bessel_u_mul, grh_frame_disc_weyl_elem_mul, grh_frame_gram_weyl_elem_mul, grh_big_cell_unique, grh_summable_amplitude, grh_term_position_floor_group_spec, grh_eventually_is_integral_off]
uses_definitions: [grh_weil_data, grh_filling_is_admissible, grh_side_2, grh_amplitude_sum, grh_terms_of_link, grh_terms_over, grh_frame_products, grh_filling_g_2, grh_shape_top, grh_link_2, grh_weyl_elem, grh_coset_amplitude, grh_pad_tuple, grh_term_disc, grh_term_position, grh_amplitude, grh_weyl_on, grh_shape_2, grh_filling_2, grh_bessel_u, grh_filling_classes, grh_g_res, grh_bessel_index, grh_rat_to_fin, grh_stably_unram, grh_filling_reduction, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_hasSum_cosetAmplitude"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "178-212"
  statement_hash: "1b93341de6f8"
  proof_hash: "d1fb6575c67e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Fix a [shape](../definitions/grh_shape_2.md) $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with level $`N`$. Assume that $`E`$ carries [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Fix a [side](../definitions/grh_side_2.md) $`\pi\in\{\mathrm{full},\mathrm{cut}\}`$, and write $`\bar x`$ for CM conjugation.

Let $`G=G_S(E)`$ be the [unitary group of the filling form](../definitions/grh_filling_g_2.md), the unitary group of the Hermitian form $`h`$ with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$, indexed by $`0\le i<\varrho`$, and middle space $`X_0\oplus Ez`$ with Gram matrix $`T_N=\mathrm{diag}(I_\kappa,-N)`$. Let $`H_\varrho`$ be the subgroup fixing every $`e_i`$ and $`e_i^*`$, and let $`\mathsf U`$ be the rational [Bessel unipotent subgroup](../definitions/grh_bessel_u.md). Put $`M=\kappa\sqcup\{z\}`$. For $`\gamma\in G`$, write $`D_j(\gamma)=\Delta_{< j}(Z(\gamma))`$ for the leading principal minor of size $`j`$ of the [frame products](../definitions/grh_frame_products.md) $`Z(\gamma)=(h(f_i,\gamma f_l))_{i,l}`$, where $`f=(e_0,\ldots,e_{\varrho-1},z)`$ and $`D_0=1`$. Define the [frame discriminant](../definitions/grh_term_disc.md)
```math
\mathfrak d_S(\gamma)=D_{\varrho+1}(\gamma)\overline{D_{\varrho+1}(\gamma)}-N^2D_\varrho(\gamma)\overline{D_\varrho(\gamma)}.
```
For $`X=\mathrm{span}_E\{e_i:0\le i<\varrho\}`$, the [link](../definitions/grh_link_2.md) $`\mathrm{link}(\gamma)=\mathrm{link}_{T_N}(\gamma)`$ of $`\gamma`$ is the subspace of $`E^{M\sqcup M}`$ consisting of the pairs of classes of $`y`$ and $`\gamma^{-1}y`$ in $`X^\perp/X`$, in middle coordinates, as $`y`$ ranges over $`X^\perp\cap(\gamma X)^\perp`$.

Fix $`c,c'\in \mathcal C_S`$, the [double cosets](../definitions/grh_filling_classes.md) of the finite adelic unitary group of $`X_0`$ by the rational subgroup on the left and the column level $`K_c`$ of $`S`$ on the right. Let $`K=K^{\mathrm{lat}}`$ be the lattice stabilizer, the integral subgroup of the finite adelic unitary group in the lattice basis. Fix $`s\in \mathsf G_S`$, the [finite residue group](../definitions/grh_g_res.md): the product, over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, of the general linear groups indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ over the residue fields at $`w`$. Let $`\mathrm{red}:K\to \mathsf G_S`$ be the reduction map. Write $`P_{c,c'}(\gamma)=h_c^{-1}\gamma_fh_{c'}`$ for the [finite adelic position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)`$ determined by the chosen class representatives, where $`\gamma_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`\gamma`$ in lattice coordinates. Put
```math
\mathcal O=\{\gamma\in G:P_{c,c'}(\gamma)\in K\text{ and }\mathrm{red}(P_{c,c'}(\gamma))=s\}.
```
Fix an $`E`$-linear subspace $`\Lambda\subseteq E^{M\sqcup M}`$ and put $`B=\{\gamma\in\mathcal O:\mathfrak d_S(\gamma)\ne0,\ \mathrm{link}(\gamma)=\Lambda\}`$. Write $`a(\gamma)=A_{S,\pi}(c,c',\gamma)`$ for the [Bessel amplitude](../definitions/grh_amplitude.md) over $`c,c'`$ on side $`\pi`$. Its values lie in the complex Euclidean space $`V=\mathbb C^{I\times I}`$, where $`I=\prod_{v\mid\infty}I_v`$ and $`I_v`$ is the index set of the local Bessel system $`S_v`$. Set $`A=\sum_{\gamma\in B}a(\gamma)`$. For any finite set $`T`$ of finite places of $`E`$ and $`g\in G`$, define the [coset amplitude](../definitions/grh_coset_amplitude.md) $`C_T(g)=A^{\mathrm{cos}}_{S,T,\pi}(c,s,c',g)`$ by
```math
C_T(g)=\sum_{(u,u')\in \mathsf U\times \mathsf U}\mathbf 1_{\{P_{c,c}(u)\text{ is integral off }T,\; ug(u')^{-1}\in\mathcal O\}}\,a\bigl(ug(u')^{-1}\bigr).
```
Here integral off $`T`$ means that the matrix and its inverse have integral entries at every finite place outside $`T`$. The sums are unordered, with the convention that a nonsummable family has sum zero.

Suppose $`A\ne0`$ and that for every $`\gamma\in\mathcal O`$ and every $`j\in\{0,\ldots,\varrho+1\}`$ one has $`D_j(\gamma)\ne0`$. Then there exist, in order, $`t\in E^\times`$, $`\sigma\in G`$, and $`k\in K`$ such that $`\sigma\in H_\varrho`$, $`h(z,\sigma z)=t`$, $`N^2<|\Phi_v(t)|^2`$ for every infinite place $`v`$, $`\mathrm{red}(k)=s`$, and $`\Lambda=\mathrm{link}(w_{\mathbf 1}\sigma)`$. Here $`w_\alpha=w_{T_N,\varrho}(\alpha)`$ is the [Weyl element](../definitions/grh_weyl_elem.md) for a sequence $`\alpha:\mathbb N\to E^\times`$. It sends $`e_i`$ to $`\alpha_i e_i^*`$ and $`e_i^*`$ to $`e_i/\overline{\alpha_i}`$ for $`i<\varrho`$ and fixes the middle basis vectors. The sequence $`\mathbf 1`$ is constantly $`1`$.

For these same witnesses there is a family $`L`$ from the tuples $`\{0,\ldots,\varrho-1\}\to E^\times`$ to $`V`$ whose unordered sum converges to $`A`$ and such that, for every $`p:\{0,\ldots,\varrho-1\}\to E^\times`$,
```math
C_T\bigl(w_{(p,t,1,\ldots)}\sigma\bigr)\longrightarrow L(p)
```
as $`T`$ increases in the directed set of all finite sets of finite places ordered by inclusion. The [padded sequence](../definitions/grh_pad_tuple.md) $`(p,t,1,\ldots)`$ equals $`p`$ below $`\varrho`$, equals $`t`$ at $`\varrho`$, and equals $`1`$ above $`\varrho`$.

## Proof

Since the sum over an empty index set is zero, $`A\ne0`$ gives an element $`\gamma_0\in B`$. Its membership in $`\mathcal O`$ supplies $`k\in K`$ with $`\mathrm{red}(k)=s`$. Apply the [big Bruhat cell decomposition](grh_exists_big_cell_decomp.md) to $`\gamma_0`$, using the nonvanishing of its leading minors. The split Gram matrix is Hermitian and invertible because each hyperbolic block is invertible and the middle block is $`\mathrm{diag}(I_\kappa,-N)`$ with $`N>0`$. The trace-one element required by the decomposition is $`1/2`$ in the characteristic-zero field $`E`$. The decomposition at floor $`\varrho`$ gives $`v,v'\in \mathsf U`$, a sequence $`r:\mathbb N\to E^\times`$, and $`\sigma\in H_\varrho`$ with $`\gamma_0=v^{-1}w_r\sigma v'`$.

By [invariance of the link under Bessel unipotent multiplication](grh_link_bessel_u_mul.md), the link of $`w_r\sigma`$ is $`\Lambda`$. Since [the link of a full-length Weyl product determines its stabilizer factor](grh_link_big_cell_eq_iff.md), two elements $`w_\alpha\sigma_1`$ and $`w_\beta\sigma_2`$ with $`\sigma_1,\sigma_2\in H_\varrho`$ have the same link exactly when $`\sigma_1=\sigma_2`$. In particular $`\mathrm{link}(w_\alpha\sigma)=\Lambda`$ for every unit sequence $`\alpha`$, including $`\mathbf 1`$.

Put $`t=h(z,\sigma z)`$. By the [frame Gram matrix after multiplication by the full Weyl element](grh_frame_gram_weyl_elem_mul.md), the frame-products matrix for $`w_r\sigma`$ is diagonal with entries $`r_0,\ldots,r_{\varrho-1},t`$. Its determinant equals $`D_{\varrho+1}(\gamma_0)`$ by [invariance of the leading frame Gram minors under unipotent multiplication](grh_leading_minor_frame_gram_bessel_u_mul.md). The determinant and each $`r_i`$ are nonzero, so $`t`$ is a unit. For any sequence $`\alpha`$ of units, write $`d_\alpha=\prod_{i<\varrho}\alpha_i`$. The same diagonal formula gives the [frame discriminant of a Weyl element times a middle-space isometry](grh_frame_disc_weyl_elem_mul.md):
```math
\mathfrak d_S(w_\alpha\sigma)=d_\alpha\overline{d_\alpha}(t\bar t-N^2).
```
By [invariance of the frame discriminant under unipotent multiplication](grh_frame_disc_frame_gram_bessel_u_mul.md), $`\mathfrak d_S(w_r\sigma)=\mathfrak d_S(\gamma_0)\ne0`$. Consequently $`t\bar t-N^2\ne0`$.

If $`\omega_j`$ is the $`j`$th $`X_0`$ coordinate of $`\sigma z`$, the [last frame coordinates of the term position](grh_term_position_floor_group_spec.md) give the identity
```math
t\bar t-N^2=N\sum_{j\in\kappa}\overline{\omega_j}\omega_j.
```
Apply $`\Phi_v`$ at any infinite place. Since complex embeddings preserve CM conjugation, $`\Phi_v`$ sends CM conjugation to complex conjugation, so the identity becomes
```math
|\Phi_v(t)|^2-N^2=N\sum_{j\in\kappa}|\Phi_v(\omega_j)|^2.
```
The right-hand side is a nonnegative real number. The left-hand side is nonzero by injectivity of $`\Phi_v`$ and the nonvanishing of $`t\bar t-N^2`$. This proves the strict inequality at every $`v`$.

For a tuple $`p:\{0,\ldots,\varrho-1\}\to E^\times`$, set $`g_p=w_{(p,t,1,\ldots)}\sigma`$, and define $`\delta(p,u,u')=ug_p(u')^{-1}`$ on the product of the tuple set with $`\mathsf U\times \mathsf U`$. The link and discriminant are invariant under left and right multiplication by elements of $`\mathsf U`$. Thus every $`\delta(p,u,u')`$ has link $`\Lambda`$ and nonzero discriminant, since $`d_\alpha\overline{d_\alpha}\ne0`$ for any sequence of units. The map $`\delta`$ is injective by [uniqueness of the big-cell parameters and unipotent factors](grh_big_cell_unique.md). Equality of two images forces equality of the two unipotent pairs and of the Weyl parameters in every position below $`\varrho`$, which gives equality of the tuples.

Every $`\gamma\in B`$ is in the image of $`\delta`$. Indeed, its leading minors give a decomposition $`\gamma=w^{-1}w_\beta\tau w'`$ with $`w,w'\in \mathsf U`$ and $`\tau\in H_\varrho`$. Link invariance gives $`\mathrm{link}(w_\beta\tau)=\Lambda=\mathrm{link}(w_{\mathbf 1}\sigma)`$, so the stabilizer factor is determined by the link and $`\tau=\sigma`$. Let $`p`$ be the restriction of $`\beta`$ to the first $`\varrho`$ entries. The Weyl element uses only those entries, hence $`w_\beta=w_{(p,t,1,\ldots)}`$ and $`\gamma=\delta(p,w^{-1},(w')^{-1})`$. Therefore $`\delta`$ restricts to a bijection from the triples with image in $`\mathcal O`$ onto $`B`$.

Define $`F(p,u,u')`$ to be $`a(\delta(p,u,u'))`$ if $`\delta(p,u,u')\in\mathcal O`$, and zero otherwise. The Weil data make $`E`$ [stably unramified](../definitions/grh_stably_unram.md), the hypothesis of [absolute summability of Bessel amplitudes over a reduction fiber](grh_summable_amplitude.md), which gives summability of the amplitude family on $`B`$. Reindexing by the bijection and inserting zeros shows that $`F`$ has unordered sum $`A`$. In the finite-dimensional space $`V`$, this also gives $`\sum_{p,u,u'}\|F(p,u,u')\|<\infty`$. Indeed, each real and imaginary coordinate has a convergent unordered sum. Its positive and negative parts have bounded finite subsums by the Cauchy criterion, so its absolute values are summable. The vector norm is bounded by the sum of the absolute values of these finitely many scalar coordinates.

For each $`p`$ put $`L(p)=\sum_{(u,u')\in \mathsf U\times \mathsf U}F(p,u,u')`$. The absolute convergence on the product gives absolute convergence on every fiber and bounds $`\sum_p\|L(p)\|`$ by $`\sum_{p,u,u'}\|F(p,u,u')\|`$. Fubini for absolutely summable families, regrouping by fibers, gives the unordered sum $`\sum_p L(p)=A`$.

Fix $`p`$. The summand defining $`C_T(g_p)`$ is $`F(p,u,u')`$ multiplied by the indicator that $`P_{c,c}(u)`$ is integral off $`T`$. Its norm is bounded by $`\|F(p,u,u')\|`$, so the truncated family is summable for every $`T`$. By [eventual integrality of a finite adelic unitary element and its inverse](./grh_eventually_is_integral_off.md), for each fixed pair $`(u,u')`$ the indicator is eventually $`1`$. Given $`\varepsilon>0`$, choose a finite set of pairs outside which the sum of $`\|F(p,u,u')\|`$ is less than $`\varepsilon`$. For all sufficiently large $`T`$, the integrality condition holds simultaneously on this finite set. The difference between $`C_T(g_p)`$ and $`L(p)`$ then has norm at most the sum of $`\|F(p,u,u')\|`$ outside that set, hence less than $`\varepsilon`$. This proves the required limit for every $`p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L178-L212)

```lean
/-- Suppose all terms over (c,s,c') have nonzero leading minors and the block `Filling.termsOfLink`
Λ is nonzero. Then s lifts to K, Λ = link(w₁σ) with σ fixing all e_a, e*_a, t = h(z,σz) ≠ 0,
|t|_v > N at every infinite place v, and the block is ∑_p lim_T `Filling.cosetAmplitude`(w_pσ). -/
lemma exists_hasSum_cosetAmplitude [WeilData E] [S.IsAdmissible] {π : Side} {c s c' Λ} (h :
  S.amplitudeSum (S.termsOfLink Λ) c s c' ≠ 0) (hs : ∀ γ ∈ S.termsOver c s c', ∀ l, leadingMinor
  (S.frameProducts γ) l ≠ 0) : ∃ (t : Eˣ) (σ : S.G E), ∃ k, (σ ∈ GT 𝔰.ϱ ∧ S.frameProducts σ 𝔰.top
  𝔰.top = t ∧ (∀ v, S.N ^ 2 < ‖Φ v t.1‖ ^ 2) ∧ S.reduction k = s ∧ Λ = link (weylElem 𝔰.ϱ 1 * σ)) ∧
  ∃ L, HasSum L (S.amplitudeSum (S.termsOfLink Λ) c s c') ∧ ∀ p : Fin 𝔰.ϱ → _, Filter.Tendsto
  (fun T ↦ S.cosetAmplitude T c s c' (weylElem 𝔰.ϱ (padTuple p t) * σ)) .atTop (nhds (L p)) := by
  obtain ⟨γ₀, ⟨h₀, l⟩, h⟩ := not_isEmpty_iff.1 (h ∘ by apply @tsum_empty)
  obtain ⟨v, m, v', n, r, σ, hσ, e⟩ := exists_big_cell_decomp (hs _ h)
  have L p : Λ = link (weylElem 𝔰.ϱ p * σ) :=
    l ▸ by simp [link_besselU_mul, link_big_cell_eq_iff, *]
  have T := e ▸ hs _ h ⊤
  simp [-sub_eq_zero, frameDisc_frameGram_besselU_mul, ↓leadingMinor_frameGram_besselU_mul,
    ↓frameDisc_weylElem_mul hσ, ↓frameGram_weylElem_mul hσ, leadingMinor, *] at T h₀
  let t := Units.mk0 _ T.2
  let δ (i : (Fin 𝔰.ϱ → _) × besselU × besselU) :=
    i.2.1.1 * (weylElem 𝔰.ϱ (padTuple i.1 t) * σ) * i.2.2.1⁻¹
  have A : HasSum ((S.termsOfLink Λ ∩ S.termsOver c s c').indicator (S.amplitude c c') ∘ δ) _ :=
    (Injective.hasSum_iff (fun _ _ ↦
    (by simpa [Prod.ext_iff, funext_iff, padTuple] using big_cell_unique hσ ·))
    fun γ n ↦ ite_eq_right fun o ↦ ?_).2 (hasSum_subtype_iff_indicator.1
      (summable_amplitude ..).hasSum)
  · have D i : δ i ∈ S.termsOfLink Λ := by simp [δ, termsOfLink]; rw [← inv_inv i.2.1.1, termDisc,
      frameDisc_frameGram_besselU_mul, link_besselU_mul,
      frameDisc_weylElem_mul] <;> simp [Finset.prod_eq_zero_iff, ← L, *]
    refine ⟨t, σ, _, ⟨hσ, rfl, fun v ↦ by simpa [mul_conj', sq] using! (((map_ne_zero (Φ v)).2
      h₀.2).lt_of_le' ((termPosition_floorGroup_spec hσ c
      c').2.2.1 ▸ by simp [dotProduct, conj_mul']; positivity)).1,
      h.choose_spec.1, L _⟩, _, A.prod_fiberwise (A.summable.prod_factor · |>.hasSum), fun p ↦
      tendsto_tsum_of_dominated_convergence (A.summable.prod_factor p).norm (fun q ↦
      tendsto_const_nhds.congr' ((S.eventually_isIntegralOff (S.termPosition c c q.1)).mono ?_))
      (.of_forall fun _ q ↦ ?_)⟩ <;> clear * - D <;> grind -ac [indicator, D (p, q), norm_zero]
  obtain ⟨w, hw, w', hw', p, τ, hτ, rfl⟩ := exists_big_cell_decomp (hs _ o.2)
  cases (link_big_cell_eq_iff hτ hσ).1 (L 1 ▸ link_besselU_mul hw hw' ▸ o.1.2)
  exact n ⟨((p ·), ⟨w, hw⟩⁻¹,
    ⟨w', hw'⟩⁻¹), by simp [δ]; ext; simp [weylElem, weylOn, padTuple]; grind⟩
```
