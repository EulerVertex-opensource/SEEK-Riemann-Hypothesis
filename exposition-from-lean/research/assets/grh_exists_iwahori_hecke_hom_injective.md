---
type: lemma
title: "An injective strictly dominant Hecke operator on pro-$`p`$ Iwahori invariants"
status: draft
source:
  kind: note
depends_on: [lib_pro_p_iwahori_hecke_invertible]
uses_definitions: [lib_pro_p_iwahori_gln, grh_iwahori_hecke_hom, grh_compact_mean]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_iwahoriHeckeHom_injective"
  module: "Lib.LocalGL.Iwahori.IwahoriInjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/IwahoriInjective.lean"
  lines: "85-101"
  statement_hash: "3e850abea493"
  proof_hash: "80bbc8127b8a"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v`$ taking values in the ordered multiplicative copy of $`\mathbb Z`$ with zero adjoined. Write $`\exp(m)`$ for the value corresponding to $`m\in\mathbb Z`$, and assume that the valuation ring $`\mathcal O_F=\{x\in F:v(x)\le 1\}`$ is compact. Let $`N\in\mathbb N`$, let $`\varpi\in F^\times`$, and let $`\rho`$ be a smooth complex representation of $`G=\mathrm{GL}_N(F)`$ on $`V`$. Smoothness means that each vector is fixed by every element of some neighborhood of the identity. Suppose $`v(\varpi)=\exp(-1)`$.

Let $`I(1)`$ be the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), the subgroup of $`\mathrm{GL}_N(\mathcal O_F)`$ whose reduction modulo the maximal ideal is upper unitriangular. There exists a family $`t=(t_i)_{i\in\{0,\ldots,N-1\}}`$ of elements of $`F^\times`$ such that $`v(t_i)< v(t_j)`$ whenever $`i< j`$, and such that the [Hecke endomorphism](../definitions/grh_iwahori_hecke_hom.md)

```math
U_t\colon V^{I(1)}\longrightarrow V^{I(1)},\qquad U_t(x)=e_{I(1)}\bigl(\rho(\mathrm{diag}(t))x\bigr)
```

is injective. Here $`V^{I(1)}`$ is the space of $`I(1)`$-fixed vectors, $`\mathrm{diag}(t)`$ is the diagonal matrix with entries $`t_i`$, and $`e_{I(1)}`$ is the [mean operator](../definitions/grh_compact_mean.md) over $`I(1)`$, the normalized mean of $`\rho(a^{-1}b)x`$ over $`(a,b)\in I(1)\times I(1)`$.

## Proof

Since $`\mathcal O_F`$ is compact and the valuation is discrete, $`F`$ is complete with finite residue field, that is, a nonarchimedean local field, so [invertibility](../library/vigneras_pro_p_iwahori/assets/lib_pro_p_iwahori_hecke_invertible.md) in the pro-$`p`$ Iwahori Hecke algebra applies to $`G`$ and $`K=I(1)`$. Take $`t_i=\varpi^{-i}`$ for $`0\le i< N`$. Then $`v(t_i)=\exp(i)`$, so $`v(t_i)< v(t_j)`$ for $`i< j`$; in particular $`t`$ is dominant. Put $`a=\mathrm{diag}(t)`$.

The cited result concerns the convolution algebra $`\mathcal H(1)`$ of compactly supported $`K`$-biinvariant functions, normalized by $`\mathrm{vol}K=1`$, while $`U_t`$ is defined through the representation; the two are matched as follows. For $`f\in\mathcal H(1)\otimes\mathbb C`$ and $`x\in V^K`$, put $`\rho(f)x=\sum_{gK}f(g)\rho(g)x`$, a finite sum over left cosets. It is standard that this makes $`V^K`$ a module over $`\mathcal H(1)\otimes\mathbb C`$, that is, $`\rho(f_1*f_2)=\rho(f_1)\rho(f_2)`$ on $`V^K`$, and that the unit $`\mathbf 1_K`$ acts as the identity. Let $`T_a=\mathbf 1_{KaK}`$. Choose representatives $`k_1,\dots,k_m`$ of $`K/(K\cap aKa^{-1})`$, a finite set because $`K\cap aKa^{-1}`$ is open in the compact group $`K`$. Then $`KaK=\bigsqcup_ik_iaK`$, so for $`x\in V^K`$
```math
\rho(T_a)x=\sum_{i=1}^m\rho(k_i)\rho(a)x=m\,e_K\bigl(\rho(a)x\bigr)=m\,U_t(x).
```
Here we used that the [mean operator](../definitions/grh_compact_mean.md) $`e_K`$ is the average of $`\rho(h)`$ over $`h\in K`$, and that $`\rho(a)x`$ is fixed by $`K\cap aKa^{-1}`$. By the cited result $`T_a`$ has an inverse $`T'`$ in $`\mathcal H(1)\otimes\mathbb C`$, so $`\rho(T')\rho(T_a)`$ is the identity on $`V^K`$. Hence $`\rho(T_a)`$, and with it $`U_t=m^{-1}\rho(T_a)`$, is injective on $`V^K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/IwahoriInjective.lean#L85-L101)

```lean
/-- For F with a uniformiser and a smooth representation of GL_N(F), there is a strictly
dominant t such that U_t is injective on the vectors fixed by the pro-p Iwahori subgroup I₁. -/
lemma exists_iwahoriHeckeHom_injective (ρ : Rep ℂ (GL (Fin N) F)) [IsSmoothRep ρ.ρ] (hϖ : v ϖ.1 =
  exp (-1)) : ∃ t, ∃ h :
  StrictMono _, Injective (iwahoriHeckeHom ρ ⟨t, h.monotone⟩) := let s a : dominantTorus := ⟨(if a ≤
    · then ϖ⁻¹ else 1), by simp_all +decide [dominantTorus, Monotone, apply_ite, ite_apply]; lia⟩
  ⟨(∏ a, s a).1, by simp_all [StrictMono, prod_ite, filter_ge_eq_Iic, s], .of_ker _
    (((nonZeroSMulDivisors ..).comap (iwahoriHeckeHom ρ)).prod_mem fun a _ x h ↦ have := a.neZero
    let n := permGL (finCycle a)⁻¹ * diagGL (s a)
    have hy : ρ n x ∈ levelSpace _ _ := by simpa using fun k h ↦ x.2 ⟨n⁻¹ * k * n,
      mem_proIwahori_iff_blockParahoric.2 (conj_monomial_mem_blockParahoric _
      _ _ (mem_proIwahori_iff_blockParahoric.1 h)
      (by simp_all [s, @apply_ite Fˣ, apply_ite v, apply_ite log]; fin_omega))⟩
    by simpa [Perm.monotone_iff, *, (ρ.ρ.apply_bijective n).1] using (exists_antitone_of_swap toDual
      (fun σ ↦ compactMean ρ.ρ proIwahori (ρ (permGL σ⁻¹) (ρ n x)) = 0)
      ⟨(finCycle a)⁻¹, by simp [n]; injection h⟩ fun σ _ _ c e _ ↦ by simpa [*, -map_inv] using
      (quadratic_relation c 0 (fun _ ↦ compactMean_apply) (transvectionGL_apply_permGL_inv hy e)
      (by intros; rw [← map_compactMean_of_factor _ (⟨·, diagGL_conj_mem_proIwahori · fun _ ↦ _,
      _⟩)] <;> simp_all)).symm))⟩
```
