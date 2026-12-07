---
type: lemma
title: "Extension of Weil data to a stably unramified CM field"
status: draft
source:
  kind: note
depends_on: [grh_j_ne_zero, grh_exists_eq_principal_idele_mul_norm, lib_finite_adele_character_annihilator_inverse_different]
uses_definitions: [grh_cm_type_2, grh_cm_over, grh_weil_data, grh_stably_unram, grh_splitting_char, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "nonempty_weilData_of_unramified"
  module: "Lib.GaloisRep.BaseChange.WeilDataExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/WeilDataExtension.lean"
  lines: "102-135"
  statement_hash: "e2ef828e9375"
  proof_hash: "3d9ff31fd204"
---

## Statement

Let $`i:E\hookrightarrow L`$ be an extension of CM number fields with chosen embeddings $`\Phi_E(w)`$ and $`\Phi_L(u)`$ at their respective infinite places. Assume the CM types are compatible in the following sense. For every embedding $`\sigma:L\hookrightarrow\mathbb C`$, if $`u`$ is the infinite place induced by $`\sigma`$ and $`w`$ is the place of $`E`$ below $`u`$, then $`\sigma=\Phi_L(u)`$ if and only if $`\sigma\circ i=\Phi_E(w)`$. Suppose $`E`$ carries a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and $`L`$ contains a primitive root of unity of order $`5040`$. For every finite place $`u`$ of $`L`$ fixed by complex conjugation, assume that the nonzero prime ideal corresponding to $`u`$ does not divide the relative different $`\mathfrak D_{L/E}`$. Then $`L`$, with its given CM type, carries a Weil datum $`\mathcal W_L`$.

For a CM field $`F`$ with chosen CM type, a Weil datum $`\mathcal W_F`$ consists of the property of containing a primitive root of unity of order $`5040`$, a continuous circle-valued character $`\upsilon`$ of the full ideles trivial on principal ideles, an element $`j\in F`$, and a finite idele $`\alpha`$. The character satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idele $`x`$, and $`\upsilon(x)=\prod_w x_w/|x_w|`$ over the infinite places whenever the finite component of $`x`$ is a unit of the ring of everywhere integral finite adeles. At each conjugation-fixed finite place, $`\upsilon`$ takes the value $`-1`$ on the idele given by the chosen local uniformizer at that place and $`1`$ elsewhere. The element $`j`$ satisfies $`\bar j=-j`$, $`\mathrm{Im}\Phi_F(w)(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. Finally, for every finite place $`v`$, with additive valuation normalized to take value $`1`$ on a uniformizer, one has

```math
\mathrm{ord}_v\bigl((j\alpha\bar\alpha)_v\bigr)=-\mathrm{ord}_v(\mathfrak D_{F/\mathbb Q}).
```

Here the valuation on the different denotes its prime-ideal exponent, and $`j`$ is embedded diagonally in the finite adeles.

## Proof

Write $`(\upsilon_E,j,\alpha)`$ for the character, element and finite idele of $`\mathcal W_E`$, and put $`j_L=i(j)`$. The [distinguished element of a Weil datum is nonzero](grh_j_ne_zero.md), so $`j\ne0`$. Since embeddings of CM fields commute with conjugation, we have $`\bar j_L=-j_L`$. At each infinite place $`u`$ of $`L`$ above $`w`$, compatibility gives $`\Phi_L(u)(j_L)=\Phi_E(w)(j)`$, so this value has positive imaginary part. Also $`(1-j_L^{-1})/2=i((1-j^{-1})/2)`$ is integral over $`\mathbb Z`$, since a ring homomorphism fixes the integer coefficients of a monic equation for the element.

Define a map $`\mathcal N`$ from the full ideles of $`L`$ to those of $`E`$ by taking the finite adelic norm $`\mathrm{N}_{\mathbb A_L/\mathbb A_E}`$ on the finite component and sending the infinite component $`(x_u)_u`$ to $`(\prod_{u\mid w}x_u)_w`$, where these products range over infinite places above $`w`$. This is a continuous homomorphism. The infinite component uses finite products and the finite norm is continuous. The induced map on finite idele units is continuous because both the finite component and its inverse are sent by the same continuous norm. Put $`\upsilon_L=\upsilon_E\circ\mathcal N`$.

For a principal idele arising from $`a\in L^\times`$, the finite part of $`\mathcal N(a)`$ is the diagonal image of $`\mathrm{N}_{L/E}(a)`$. At an infinite place $`w`$ of $`E`$, the embeddings $`L\hookrightarrow\mathbb C`$ extending $`\Phi_E(w)`$ are precisely the $`\Phi_L(u)`$ for $`u\mid w`$. Indeed, an extending embedding induces a place above $`w`$ and must equal the chosen embedding there by the compatibility of the CM types. Conversely, the chosen embedding at each such place extends $`\Phi_E(w)`$, and the induced place distinguishes these embeddings. The formula for the field norm as a product over embeddings thus gives

```math
\Phi_E(w)\bigl(\mathrm{N}_{L/E}(a)\bigr)=\prod_{u\mid w}\Phi_L(u)(a).
```

Consequently $`\mathcal N(a)`$ is principal and $`\upsilon_L(a)=1`$. If the finite part of $`x`$ is an integral adelic unit, integrality of the finite adele norm, applied to it and its inverse, shows that the finite part of $`\mathcal N(x)`$ is also an integral adelic unit. The formula for $`\upsilon_E`$ on such ideles then gives $`\upsilon_L(x)=\prod_u x_u/|x_u|`$ by multiplicativity of complex absolute value and because the fibers over $`w`$ partition the infinite places of $`L`$. Conjugation commutes with the infinite products and with the finite norm, so $`\upsilon_L(\bar x)=\upsilon_L(x)^{-1}`$. This gives a [splitting character](../definitions/grh_splitting_char.md) $`\upsilon_L`$ of $`L`$. The third assertion of [finite idele norm factorizations and splitting characters](grh_exists_eq_principal_idele_mul_norm.md) now gives its value $`-1`$ at the chosen uniformizer idele of every conjugation-fixed finite place of $`L`$.

It remains to construct the finite idele for the valuation condition. For a finite place $`u`$ of $`L`$, set $`d_u=\mathrm{ord}_u(\mathfrak D_{L/\mathbb Q})`$ and $`k_u=\mathrm{ord}_u(j_L)`$. Applying reduction modulo a nonzero ideal and its finite idelic generator to the nonzero absolute different of $`L`$ gives a finite idele $`g`$ with $`\mathrm{ord}_u(g_u)=d_u`$. Its generator property and [the relation between the finite adelic character and the different](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) show that for every finite adele $`y`$, the equality $`\psi_f(xy)=1`$ for every everywhere integral finite adele $`x`$ is equivalent to $`gy`$ being everywhere integral. The equality for all $`x`$ holds at $`y=g^{-1}`$. It also holds at $`y=\overline{g^{-1}}`$, since conjugation preserves the integral finite adeles and the invariance of $`\psi_f`$ under conjugation gives $`\psi_f(x\overline{g^{-1}})=\psi_f(\bar x g^{-1})`$. Thus $`g\overline{g^{-1}}`$ is integral. Conjugation transports the component at $`\bar u`$ to the component at $`u`$ and preserves normalized valuations, so $`d_u-d_{\bar u}\ge0`$. The same inequality at $`\bar u`$ gives $`d_u=d_{\bar u}`$. Also $`k_u=k_{\bar u}`$ by the behaviour of finite-place valuations under conjugation and $`\bar j_L=-j_L`$.

Choose a total order on the finite places of $`L`$ and let $`\epsilon_u`$ be $`1`$ if $`u<\bar u`$ and $`0`$ otherwise. Set

```math
b_u=\left\lfloor\frac{\epsilon_u+k_u+d_u}{2}\right\rfloor.
```

The finite idele $`s=(j_L)_f\,g`$, the principal finite idele of $`j_L`$ times $`g`$, has valuation $`k_u+d_u`$ at $`u`$. Outside a finite set of places, $`s_u`$ is a local unit, so $`\mathrm{ord}_u(s_u)=k_u+d_u=0`$. At each such place, $`b_u=\lfloor\epsilon_u/2\rfloor=0`$ since $`\epsilon_u\in\{0,1\}`$. Therefore the existence of a finite idele with prescribed powers of uniformizers gives a finite idele $`\beta`$ with component $`\pi_u^{-b_u}`$ at $`u`$, where $`\pi_u`$ is the chosen uniformizer.

If $`u\ne\bar u`$, exactly one of $`\epsilon_u`$ and $`\epsilon_{\bar u}`$ is $`1`$. Setting $`m=k_u+d_u=k_{\bar u}+d_{\bar u}`$, we get $`b_u+b_{\bar u}=\lfloor m/2\rfloor+\lfloor(m+1)/2\rfloor=m`$ for every integer $`m`$. If $`u=\bar u`$, the finite place $`w`$ of $`E`$ below $`u`$ satisfies $`w=\bar w`$, since contraction of finite places commutes with conjugation. Write $`e=e(u/w)`$ for the ramification index. Restricting the normalized valuation to $`E`$ multiplies it by $`e`$, and extending an ideal of $`\mathcal O_E`$ multiplies its exponent at $`w`$ by $`e`$ at $`u`$, since a uniformizer at $`w`$ has valuation $`e`$ at $`u`$. The tower formula for differents gives

```math
k_u+d_u=e\bigl(\mathrm{ord}_w(j)+\mathrm{ord}_w(\mathfrak D_{E/\mathbb Q})\bigr)+\mathrm{ord}_u(\mathfrak D_{L/E}).
```

The last exponent is zero by the hypothesis on $`u`$. The valuation condition for the given Weil data on $`E`$ at the fixed place $`w`$ gives

```math
\mathrm{ord}_w(j)+\mathrm{ord}_w(\mathfrak D_{E/\mathbb Q})=-2\mathrm{ord}_w(\alpha_w).
```

Hence $`k_u+d_u`$ is even. Since $`\epsilon_u=0`$, we have $`b_u+b_{\bar u}=2b_u=k_u+d_u`$ in this case as well. At every finite place $`u`$, it follows that

```math
\mathrm{ord}_u\bigl((j_L\beta\bar\beta)_u\bigr)=k_u-b_u-b_{\bar u}=-d_u.
```

The assumed primitive-root property of $`L`$, the character $`\upsilon_L`$, the element $`j_L`$, and the finite idele $`\beta`$ now satisfy all the conditions of a Weil datum $`\mathcal W_L`$ on $`L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/WeilDataExtension.lean#L102-L135)

```lean
/-- If E carries Weil data, so does every stably unramified CM extension L with compatible CM
type such that no place v = v̄ of L divides the relative different. -/
lemma nonempty_weilData_of_unramified {E L : Type} [Field E] [CMType E] [Field L] [Algebra E L]
    [h : CMOver E L] [WeilData E] [StablyUnram L]
  (hu : ∀ v : FinPlace L, star v = v → ¬v.1 ∣ differentIdeal (𝓞 E) _) : Nonempty (WeilData L) := by
  obtain ⟨⟨_, -, -, g, -, _, H⟩, ⟨⟩, _⟩ :=
    @exists_reduction_and_idele_generator L _ _ (differentIdeal ℤ _) (by simp),
    exists_wellFoundedLT (FinPlace L), (by simpa [RingHom.ext_iff] using h.2 <| Φ ·)
  let i := algebraMap E L
  let s := principalIdele (.map i.1 (.mk0 j j_ne_zero)) * g
  have ⟨β, _⟩ := exists_idele_eq_uniformizer_zpow (fun u ↦
    (ite (u < star u) 1 0 - (v (s.1 u)).log) / 2) ((finite_idele_val_ne_one s).subset (by aesop))
  refine have : SplittingChar L := ⟨⟨υ.1.comp ⟨_, .units_map (.prodMap (.pi (∏ u with u.comap i = ·,
    Pi.evalMonoidHom _ u)) (adeleNorm ..)) (by simp [MonoidHom.pi]; and_intros <;> fun_prop)⟩,
    fun _ ⟨x, e⟩ ↦ υ.2 _ ⟨norm E x, ?_⟩⟩, fun _ _ ↦ by
    erw [υ_unit] <;> simp_all [prod_fiberwise, adeleNorm_mem_Ohat, Submonoid.mem_units_iff], fun _ ↦
    congr(υ.1 $(by bound)).trans (υ_star _)⟩; ⟨⟨i j, by simp [← map_star_CM], by aesop, β,
    fun u ↦ ?_, by simpa [map_ofNat] using map_isIntegral_int i isIntegral_traceOne,
      exists_eq_principalIdele_mul_norm.2.2⟩⟩
  ext w <;> simp [← e]
  algebraize [Φ w]
  erw [norm_eq_prod_embeddings]
  refine' prod_bij' (fun σ _ ↦ .mk σ) (fun u _ ↦ ⟨Φ u, _⟩) .. <;>
    simp [algebraMap_toAlgebra, i, ← (h.2 _).2] <;> aesop
  let w := FinPlace.below E u
  rcases valuation_star u (i j), self_dual w ▸ log_exp _, (H (star ↑g⁻¹)).1 (forall_ψf_mul_eq_one.1
    (by simp_all [↓ψf_star (_ * _), mem_Ô, forall_ψf_mul_eq_one.2 ∘ (H _).2])),
    self_dual w ▸ exp_ne_zero,
    differentIdeal_eq_differentIdeal_mul_differentIdeal ℤ (𝓞 E) (𝓞 L) ▸ emultiplicity_mul u.prime
  rw [← exp_log (x := v _), exp_inj] <;> simp_all [s, i, ← w.valuation_liesOver L, mem_Ô,
    ← map_star_CM, v_inv, ← log_le_log, emultiplicity_eq_multiplicity, irreducible,
    emultiplicity_map_eq_ramificationIdx'_mul (v := w.1), ← eq_sub_iff_add_eq, ne_bot,
    w.1.ramificationIdx'_eq_ramificationIdx _ w.ne_bot]
  norm_cast at *
  grind [multiplicity_eq_zero_of_not_dvd, star_star, below_star,
    @congrArg _ _ (star w) w (v <| α.1 ·)]
```
