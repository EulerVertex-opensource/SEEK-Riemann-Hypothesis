---
type: lemma
title: "The squared adelic Heisenberg pairing gives a dual family for the rational vectors"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual, grh_beta_vec_at_point_eq_one, grh_mem_rat_vectors_iff, grh_vec_at_point_injective, grh_j_ne_zero, grh_map_j_inv]
uses_definitions: [grh_is_dual_family_2, grh_space_rat_vectors, grh_vec_at_point, grh_std_form_2, grh_to_adele_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_std_add_char]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.isDualFamily_beta_sq"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "206-217"
  statement_hash: "833d4256c42f"
  proof_hash: "8e12251e3bef"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ has a matrix $`J`$ over $`E`$ and a frame $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x_V^*\iota(J) x_V=D`$, where the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota:E\to\mathbb A_E`$ is applied entrywise, $`*`$ denotes conjugate transpose, and $`D=J_{s,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md), diagonal with entries $`s_i`$ at every infinite place and the identity at the finite adeles.

Put $`B=\mathbb A_E^n`$, write $`v(\gamma)=x_V^{-1}\gamma`$ for the [adelic coordinates](../definitions/grh_vec_at_point.md) of $`\gamma\in E^n`$, and let $`R_V=v(E^n)`$ be the [subgroup of rational vectors](../definitions/grh_space_rat_vectors.md). Let $`\beta`$ be the complex-valued bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. The functions $`\chi_\gamma:B\to\mathbb C`$ defined by $`\chi_\gamma(y)=\beta(y,v(\gamma))^2`$ satisfy: $`(\chi_\gamma)_{\gamma\in E^n}`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`R_V`$. Explicitly, for every $`\gamma\in E^n`$, $`\chi_\gamma`$ is continuous and $`\chi_\gamma(b+y)=\chi_\gamma(y)`$ for every $`b\in R_V`$ and $`y\in B`$. For all $`\gamma,\delta\in E^n`$ and $`y\in B`$, one has $`\chi_{\gamma+\delta}(y)=\chi_\gamma(y)\chi_\delta(y)`$. For all $`\gamma\in E^n`$ and $`y,y'\in B`$, one has $`\chi_\gamma(y+y')=\chi_\gamma(y)\chi_\gamma(y')`$ and $`|\chi_\gamma(y)|=1`$. Moreover,

```math
\begin{aligned}
&\forall y\in B,\quad (\forall\gamma\in E^n,\ \chi_\gamma(y)=1)\ \Longrightarrow\ y\in R_V,\\
&\forall\gamma\in E^n,\quad (\forall y\in B,\ \chi_\gamma(y)=1)\ \Longrightarrow\ \gamma=0.
\end{aligned}
```

## Proof

The cited [self-duality of the adele ring](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) is stated for the character $`\prod_v\psi_v`$ of $`\mathbb A_K`$. For $`K=E`$, which has only complex places, its archimedean factor is $`\exp(-2\pi i\mathrm{Tr}_{\mathbb C/\mathbb R}z_w)=\exp(-2\pi i\cdot2\mathrm{Re}z_w)`$, so it is the project's [standard character](../definitions/grh_std_add_char.md) $`\psi_E`$ on $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. In this normalization, parts 2 and 3 of the cited result are [nondegeneracy](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) of $`\psi_E`$ and [the annihilator](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) of $`E`$. We use these two facts to compute the left and right kernels of the pairing $`(y,\gamma)\mapsto\psi_E(\iota(j)\,v(\gamma)^*Dy)`$.

Since $`\beta(y,z)=\psi_E(\iota(j/2)\,z^*Dy)`$ and $`\psi_E`$ is additive, $`\chi_\gamma(y)=\psi_E(\iota(j)\,v(\gamma)^*Dy)`$. From $`x_V^*\iota(J)x_V=D`$ we get that $`\iota(J)=x_V^{-*}Dx_V^{-1}`$ is invertible and Hermitian, so $`J`$ is invertible with $`J^*=J`$, and $`x_V^{-*}D=\iota(J)x_V`$; hence

```math
\chi_\gamma(y)=\psi_E\bigl(\iota(j)\,\iota(\gamma)^*\iota(J)\,(x_Vy)\bigr).
```

Conditions 2, 3 and 4 hold because $`v`$ is additive, $`\beta`$ is multiplicative in each variable, and $`|\beta|=1`$. For condition 1, $`\chi_\gamma`$ is continuous since $`\beta`$ is, and for $`b=v(\delta)\in R_V`$ we have $`\chi_\gamma(b+y)=\chi_\gamma(b)\chi_\gamma(y)`$ with $`\chi_\gamma(b)=\beta(v(\delta),v(\gamma))^2=1`$ by [triviality](grh_beta_vec_at_point_eq_one.md) of $`\beta`$ on rational vectors.

Condition 5: suppose $`\chi_\gamma(y)=1`$ for all $`\gamma`$. Fix $`i\in n`$ and $`a\in E`$, and take $`\gamma=J^{-1}e_i\,\overline{j^{-1}a}`$, with $`e_i`$ the $`i`$th unit vector. Then $`\gamma^*J=j^{-1}a\,e_i^{\mathsf T}`$, and the formula above gives $`\chi_\gamma(y)=\psi_E(\iota(a)(x_Vy)_i)`$. As this is $`1`$ for every $`a\in E`$, the annihilator statement gives $`(x_Vy)_i\in\iota(E)`$. So $`x_Vy\in\iota(E^n)`$, and $`y\in R_V`$ by [the description of rational vectors](grh_mem_rat_vectors_iff.md).

Condition 6: suppose $`\chi_\gamma(y)=1`$ for all $`y`$. For $`u\in\mathbb A_E`$ and $`i\in n`$ take $`y=\iota(j^{-1})\,u\,De_i`$. Since $`D^2=1`$, $`\chi_\gamma(y)=\psi_E\bigl(u\,\overline{v(\gamma)_i}\bigr)`$, which is $`1`$ for every $`u`$; nondegeneracy gives $`v(\gamma)_i=0`$. Hence $`v(\gamma)=0`$, and $`\gamma=0`$ by [injectivity of adelic coordinates](grh_vec_at_point_injective.md).

Triviality on rational vectors and condition 5 identify the left kernel with $`R_V`$. By periodicity the pairing descends to $`(B/R_V)\times E^n`$, where its left kernel is trivial. Condition 6 gives triviality of its right kernel as well, so the induced pairing is nondegenerate.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L206-L217)

```lean
lemma isDualFamily_beta_sq : IsDualFamily V.ratVectors fun γ x ↦
  (adelicHeis E s).β x (V.vecAtPoint γ) ^ 2 := by
  use fun _ ↦ ⟨(adelicHeis E s).6.curry_left.pow 2, ?_⟩, ?_, ?_, ?_, fun x h ↦
    V.mem_ratVectors_iff.2 (mem_ratVectors.2 fun i ↦ mem_ratAdeles_of_psi fun a ↦
    cast ?_ (h (V.J⁻¹ *ᵥ Pi.single i (star (j⁻¹ * a))))), fun x h ↦ V.vecAtPoint_injective
    (star_injective (.trans (dotProduct_eq_zero _ fun w ↦ eq_zero_of_forall_stdAddChar_eq_one
    fun u ↦ cast ?_ (h (stdForm E s *ᵥ toAdele (j⁻¹ : E) • u • w))) (by simp)))
  iterate 4 simp [ratVectors, beta_vecAtPoint_eq_one, mul_pow]
  repeat simp [-Pi.single_apply, adelicHeis, sq, vecAtPoint, comp_def, Circle.ext_iff, ← map_add,
    ← Circle.coe_mul, ← AddChar.map_add_eq_mul, ← add_mul, ← map_mul, ← mul_assoc (toAdele j),
    j_ne_zero, mul_assoc, map_J_inv, star_mulVec_dotProduct, RingHom.map_mulVec,
    -mulVec_single, -single_vecMul, Pi.apply_single fun _ ↦ @toAdele E ..]
```
