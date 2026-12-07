---
type: lemma
title: "Vectors fixed by finite Heisenberg operators on a translated lattice"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_vac_elem_smul_vac_elem, grh_map_proj_on_eq_const, grh_omega_mem_finite_part, grh_space_omega_u3f1, grh_mul_vec_fin_vec, grh_proj_real_of_mem_finite_part]
uses_definitions: [grh_space_finite_part, grh_fin_heis_op, grh_space_omega, grh_vac_elem, grh_data_inner, grh_weil_data, grh_space_2, grh_std_lattice_2, grh_semichar, grh_fin_vec_2, grh_space_u3f1, grh_g_mat, grh_proj_on, grh_proj_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_eq_smul_omega_vacElem"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "57-61"
  statement_hash: "16838b8619f3"
  proof_hash: "d2aa303515a1"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`s`$. Write $`\varphi^\circ_V`$ for the [vacuum](../definitions/grh_vac_elem.md) in the complex Banach model $`\mathcal S(V)`$, $`\varrho_f(x)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`x\in\mathbb A_{E,f}^n`$, and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) of $`G_\infty(E,s)\times G_f(E,n)`$. The [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ is the complex linear span of the vectors $`\varrho_f(x)\varphi^\circ_V`$ for $`x\in\mathbb A_{E,f}^n`$. Let $`\widehat{\mathcal O}_E^{\,n}`$ be the [standard lattice](../definitions/grh_std_lattice_2.md) of vectors integral at every finite place.

Let $`f\in\mathcal S(V)`$ and $`g\in G_f(E,n)=\{a\in\mathrm{GL}_n(\mathbb A_{E,f}):a^*a=I\}`$, where $`a^*`$ is conjugate transpose. Suppose that $`f\in\mathcal W_f(V)`$ and that $`\varrho_f(gy)f=f`$ for every $`y\in \widehat{\mathcal O}_E^{\,n}`$, with $`gy`$ denoting matrix-vector multiplication. Then there exists $`c\in\mathbb C`$ such that

```math
f=c\,\omega_V(1,g)\varphi^\circ_V.
```

## Proof

Put $`k=(1,g^{-1})\in G_\infty(E,s)\times G_f(E,n)`$ and $`u=\omega_V(k)f`$. Since $`f\in\mathcal W_f(V)`$ and $`g^{-1}\in G_f(E,n)`$, [preservation of the finite part under the finite adelic unitary group](grh_omega_mem_finite_part.md) gives $`u\in\mathcal W_f(V)`$.

We next check that $`\varrho_f(y)u=u`$ for every $`y\in\widehat{\mathcal O}_E^{\,n}`$. By definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$ for every $`x\in\mathbb A_{E,f}^n`$, where $`\mathrm{sc}`$ is the [semicharacter](../definitions/grh_semichar.md), $`\lambda_f`$ is the [scaled finite embedding](../definitions/grh_fin_vec_2.md), and $`\varrho_V`$ is the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md). Viewing $`k`$ through its [adelic matrix](../definitions/grh_g_mat.md), whose finite component is $`g^{-1}`$, $`\mathbb C`$-linearity of $`\omega_V(k)`$ and [the intertwining of the adelic Weil and Heisenberg operators](grh_space_omega_u3f1.md) give, for every $`y\in\widehat{\mathcal O}_E^{\,n}`$,

```math
\omega_V(k)\bigl(\varrho_f(gy)f\bigr)
=\mathrm{sc}(gy)\,\omega_V(k)\bigl(\varrho_V(\lambda_f(gy))f\bigr)
=\mathrm{sc}(gy)\,\varrho_V\bigl(k\,\lambda_f(gy)\bigr)\bigl(\omega_V(k)f\bigr).
```

By [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md) applied to the adelic matrix of $`k`$, we have $`k\,\lambda_f(gy)=\lambda_f(g^{-1}(gy))=\lambda_f(y)`$. Moreover, since $`g\in G_f(E,n)`$ satisfies $`g^*g=I`$ and $`\mathbb A_{E,f}`$ is commutative with involution $`a\mapsto\overline a`$, we have

```math
\sum_{i\in n}\overline{(gy)_i}\,(gy)_i=(gy)^*(gy)=y^*(g^*g)y=y^*y=\sum_{i\in n}\overline{y_i}\,y_i,
```

so the defining formula for the [semicharacter](../definitions/grh_semichar.md) yields $`\mathrm{sc}(gy)=\mathrm{sc}(y)`$. Substituting these two identities into the display above gives $`\omega_V(k)(\varrho_f(gy)f)=\mathrm{sc}(y)\,\varrho_V(\lambda_f(y))u=\varrho_f(y)u`$. Applying $`\omega_V(k)`$ to the hypothesis $`\varrho_f(gy)f=f`$ therefore yields $`\varrho_f(y)u=u`$ for every $`y\in\widehat{\mathcal O}_E^{\,n}`$.

Let $`P^{\Sigma_f}_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md) for the set $`\Sigma_f`$ of all finite places, and let $`P^\infty_V`$ be the [real vacuum projection](../definitions/grh_proj_real.md). Because $`\Sigma_f`$ is closed under conjugation, its idempotent $`e_{\Sigma_f}`$ is $`1`$, so $`\varrho_f(e_{\Sigma_f}y)u=\varrho_f(y)u=u`$ for all $`y\in\widehat{\mathcal O}_E^{\,n}`$. Applying [averaging finite Heisenberg operators preserves a constant image](grh_map_proj_on_eq_const.md) with $`S=\Sigma_f`$ and the identity continuous $`\mathbb C`$-linear map on $`\mathcal S(V)`$ gives $`P^{\Sigma_f}_Vu=u`$. Since $`u\in\mathcal W_f(V)`$, [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md) gives $`P^\infty_Vu=u`$. Combining these with the [factorization of the adelic vacuum projection](grh_data_inner_vac_elem_smul_vac_elem.md) and setting $`c=\langle\varphi^\circ_V,u\rangle_V\in\mathbb C`$, using the [sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, we obtain

```math
c\,\varphi^\circ_V
=\langle\varphi^\circ_V,u\rangle_V\,\varphi^\circ_V
=P^\infty_V\bigl(P^{\Sigma_f}_Vu\bigr)
=P^\infty_Vu
=u.
```

Finally, since $`\omega_V`$ is a monoid homomorphism from $`G_\infty(E,s)\times G_f(E,n)`$ into the continuous $`\mathbb C`$-linear endomorphisms of $`\mathcal S(V)`$ and $`(1,g)\,k=(1,1)`$, applying $`\omega_V(1,g)`$ to $`u=c\,\varphi^\circ_V`$ yields

```math
f=\omega_V(1,1)f=\omega_V(1,g)\bigl(\omega_V(k)f\bigr)=\omega_V(1,g)u=c\,\omega_V(1,g)\varphi^\circ_V.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L57-L61)

```lean
/-- Let g be in G_f and f in the finite part 𝒲_f. If all operators `Space.finHeisOp` at gy, y in
Ô^n, fix f, then f is a complex multiple of ω(g)vac. -/
lemma exists_eq_smul_omega_vacElem {g} (hf : f ∈ V.finitePart) (h : ∀ y ∈ stdLattice E n,
  V.finHeisOp (g.1.1 *ᵥ y) f = f) : ∃ c : ℂ, f =
  c • V.ω (1, g) V.vacElem := ⟨V.dataInner V.vacElem (V.ω g⁻¹ f), by simp +contextual [← map_smul,
  dataInner_vacElem_smul_vacElem, hf, map_projOn_eq_const, omega_mem_finitePart,
  rep_apply_apply, by simpa using (congrArg (V.ω g⁻¹) <| h · ·)]⟩
```
