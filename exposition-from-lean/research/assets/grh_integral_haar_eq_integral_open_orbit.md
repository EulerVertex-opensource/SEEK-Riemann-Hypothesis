---
type: lemma
title: "Haar Integration on a Sign-Unitary Group via the Compact Open Orbit"
status: draft
source:
  kind: note
depends_on: [grh_is_open_open_orbit_and_lintegral_le, grh_integrable_of_compact_space]
uses_definitions: [grh_open_orbit_2, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_haar_eq_integral_openOrbit"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "93-107"
  statement_hash: "33af3a263bb4"
  proof_hash: "9a5a73b5f2db"
---

## Statement

Let $`I`$ be a finite index set, let $`o:I\to\mathbb Z`$ be injective, and let $`\varepsilon:I\to\mathbb Z^\times=\{1,-1\}`$ be a sign vector. For each sign vector $`\eta`$, write $`J_\eta=\mathrm{diag}(\eta)`$ and $`U(J_\eta)=\{g\in GL_I(\mathbb C):g^*J_\eta g=J_\eta\}`$, where $`g^*`$ denotes conjugate transpose. Equip $`U(J_\eta)`$ with the [Cayley-chart Haar measure](../definitions/grh_haar_u.md) $`\mu_{J_\eta}`$. Write $`\mathbf 1`$ for the all-ones sign vector, so that $`U(J_{\mathbf 1})`$ is the ordinary unitary group.

Let $`\mathsf B_o`$ consist of the invertible $`o`$-upper triangular complex matrices $`b`$, those with $`\det b\ne0`$ and $`b_{ij}=0`$ whenever $`o(j)< o(i)`$. Define the count difference for the full relation $`\top`$ and level $`o`$, the diagonal character, and the [open orbit](../definitions/grh_open_orbit_2.md) by

```math
2\rho_\top(i)=\#\{j\in I:o(j)< o(i)\}-\#\{j\in I:o(i)< o(j)\},\qquad
\mathrm{diag}(b)^{2\rho_\top}=\prod_{i\in I} b_{ii}^{2\rho_\top(i)},\qquad
U(J_\eta)\mathsf B_o=\{gb:g\in U(J_\eta),\ b\in \mathsf B_o\}.
```

The difference defining $`2\rho_\top(i)`$ is taken in $`\mathbb Z`$. Let $`F:\mathrm{Mat}_{I\times I}(\mathbb C)\to\mathbb C`$ satisfy

```math
F(yb)=\bigl|\mathrm{diag}(b)^{2\rho_\top}\bigr|^2F(y)\qquad\text{for every }y\in GL_I(\mathbb C)\text{ and every }b\in \mathsf B_o.
```

Assume that $`F|_{GL_I(\mathbb C)}`$ is continuous. Then $`F|_{U(J_\varepsilon)}`$ is $`\mu_{J_\varepsilon}`$-integrable and

```math
\int_{U(J_\varepsilon)}F(g)\,d\mu_{J_\varepsilon}(g)
=\int_{U(J_{\mathbf 1})}F(k)\,d\mu_{J_{\mathbf 1}}(k)-\int_{U(J_{\mathbf 1})\setminus U(J_\varepsilon)\mathsf B_o}F(k)\,d\mu_{J_{\mathbf 1}}(k).
```

## Proof

Put $`S=U(J_{\mathbf 1})\cap U(J_\varepsilon)\mathsf B_o`$. The openness assertion of [relative openness of triangular orbits](grh_is_open_open_orbit_and_lintegral_le.md) for $`(\varepsilon,\mathbf 1)`$ makes $`S`$ open in $`U(J_{\mathbf 1})`$, hence Borel measurable. The restrictions of $`F`$ to $`U(J_{\mathbf 1})`$ and $`U(J_\varepsilon)`$ are continuous by continuity on $`GL_I(\mathbb C)`$ and of the subgroup inclusions. They are strongly measurable since the measures are Borel and $`\mathbb C`$ is separable. The group $`U(J_{\mathbf 1})`$ is compact and its Haar measure is finite on compact sets, so integrability of continuous functions on a compact space gives integrability on $`U(J_{\mathbf 1})`$, which also gives integrability for $`\mu_{J_{\mathbf 1}}`$ restricted to $`S`$.

Every $`g\in U(J_\varepsilon)`$ lies in $`U(J_{\mathbf 1})\mathsf B_o`$. Its inverse is a left inverse, so orthonormalization by a block upper triangular change of columns supplies an invertible matrix $`b`$ upper triangular in the order induced by $`o`$ with $`(gb)^*(gb)=1`$. Thus $`gb\in U(J_{\mathbf 1})`$. Since inversion preserves block upper triangularity, we have $`b^{-1}\in \mathsf B_o`$, so $`g=(gb)b^{-1}\in U(J_{\mathbf 1})\mathsf B_o`$.

Let $`f:\mathrm{Mat}_{I\times I}(\mathbb C)\to\mathbb R`$ satisfy $`f(yb)=|\mathrm{diag}(b)^{2\rho_\top}|^2f(y)`$ on the same pairs $`(y,b)`$, and write $`f_+=\max(f,0)`$. The nonnegative integral inequality in [the Haar integral bound for triangular orbits](grh_is_open_open_orbit_and_lintegral_le.md) for $`(\varepsilon,\mathbf 1)`$ bounds the integral of $`\chi_{U(J_\varepsilon)\mathsf B_o}f_+`$ on $`U(J_{\mathbf 1})`$ by that of $`\chi_{U(J_{\mathbf 1})\mathsf B_o}f_+`$ on $`U(J_\varepsilon)`$, where $`\chi_A`$ denotes the indicator function of $`A`$. The pair $`(\mathbf 1,\varepsilon)`$ gives the reverse bound. The second indicator is identically one on $`U(J_\varepsilon)`$, and the first restricts to $`\chi_S`$ on $`U(J_{\mathbf 1})`$. Writing the integral of an indicator times $`f_+`$ as an integral over the set gives

```math
\int_{U(J_\varepsilon)} f_+(g)\,d\mu_{J_\varepsilon}(g)
=\int_S f_+(k)\,d\mu_{J_{\mathbf 1}}(k),
```

where both sides are extended nonnegative integrals. Take $`f=|F|`$, which satisfies the covariance law by homogeneity of the norm and nonnegativity of $`|\mathrm{diag}(b)^{2\rho_\top}|^2`$. The right-hand side is finite by integrability on $`U(J_{\mathbf 1})`$. The resulting finite norm integral and strong measurability on $`U(J_\varepsilon)`$ give the asserted integrability there.

For any continuous real-linear functional $`\varphi:\mathbb C\to\mathbb R`$, the functions $`\varphi\circ F`$ and $`-\varphi\circ F`$ also satisfy the real covariance law. Both are integrable over $`U(J_\varepsilon)`$ and $`S`$ by the bound $`|\varphi(F)|\leq\|\varphi\|\,|F|`$. Applying the nonnegative integral identity to these two functions equates the positive-part integrals and the negative-part integrals of $`\varphi\circ F`$ over the two domains. Subtracting the finite negative-part integrals from the positive-part integrals gives equality of the real integrals. Continuous real-linear functionals commute with Bochner integration and separate points of $`\mathbb C`$. Hence the complex integrals of $`F`$ over $`U(J_\varepsilon)`$ and $`S`$ are equal. Finally, additivity of the integral over $`S`$ and its complement, applied to the integrable restriction of $`F`$ to $`U(J_{\mathbf 1})`$, expresses the integral over $`S`$ as the full integral over $`U(J_{\mathbf 1})`$ minus the integral over $`U(J_{\mathbf 1})\setminus S=U(J_{\mathbf 1})\setminus U(J_\varepsilon)\mathsf B_o`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L93-L107)

```lean
/-- Let o be injective, F continuous on GL_n(ℂ) with F(yb) = |∏ b_ii^{r_i}|²F(y) for o-triangular b,
r_i = #{j : o_j<o_i} − #{j : o_i<o_j}. Then F is integrable on G = U(diag ε), and ∫_G F is ∫_{U(n)}
F minus the part outside `openOrbit ε o`. -/
lemma integral_haar_eq_integral_openOrbit {F : _ → ℂ} (hB : ∀ (y : GL n ℂ) b, IsBorelMatrix o b →
  F (y * b) = ‖diagChar (twoRho o ⊤)
  b‖ ^ 2 * F y) (c : Continuous (F · : GL n ℂ → ℂ)) : Integrable (F · : USign ε → ℂ) ∧ ∫ g :
  USign ε, F g = (∫ k : USign 1, F k.1.1) - ∫ k in {k : USign 1 | k.1.1 ∈ openOrbit ε o}ᶜ, F k := by
  have ⟨S, L⟩ := (isOpen_openOrbit_and_lintegral_le ho ε 1).imp_left (·.measurableSet)
  have K := integrable_of_compactSpace (X := USign 1) (ν := volume) (c.comp' continuous_subtype_val)
  have E f h := (((isOpen_openOrbit_and_lintegral_le ho ..).2 f h).antisymm (L f h)).trans
    (lintegral_indicator S _)
  simp [fun g : USign ε ↦ (exists_orthonormal_mul o ⟨_, g.1.4⟩).elim (b := ↑g ∈ openOrbit 1 o)
    (⟨⟨g * ·, by simp_all [U]⟩, _, .inv ⟨·.1, by simp⟩, by simp⟩)] at E
  refine (fun i ↦ ⟨i, (SeparatingDual.eq_iff_forall_dual_eq (R := ℝ)).2 fun φ ↦ ?_⟩)
    ⟨c.comp_aestronglyMeasurable (by fun_prop), by simpa [E (‖F ·‖) (by aesop), ← ofReal_norm,
    HasFiniteIntegral] using K.restrict.2⟩; simp [← φ.integral_comp_comm, φ.integrable_comp,
    integral_eq_lintegral_pos_part_sub_lintegral_neg_part, K.restrict, setIntegral_compl, *]
  erw [E (φ ∘ F), E (-φ ∘ F)] <;> simp_all [← ofReal_pow, ← real_smul]
```
