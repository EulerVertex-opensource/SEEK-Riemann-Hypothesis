---
type: lemma
title: "Positivity of the first minimum capped at one"
status: draft
source:
  kind: note
depends_on: [grh_first_minimum_le, grh_le_first_minimum_iff, grh_one_le_first_minimum, grh_mem_and_norm_le_of_vec_at_point, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_first_minimum, grh_std_space_2, grh_vec_at_point, grh_cm_type_2, grh_space_2, grh_base_lattice, grh_arch_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.firstMinimum_pos"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "85-90"
  statement_hash: "a4c00f051bcc"
  proof_hash: "10c34b41e127"
---

## Statement

Let $`E`$ be a CM number field with a [CM type structure](../definitions/grh_cm_type_2.md), a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, possibly empty, and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_E`$ for the product of the complex factors at the infinite places and the finite adele ring. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md): a matrix $`J\in M_n(E)`$ and an invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*\iota(J)x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`\iota`$ is the diagonal embedding, applied entrywise, and $`x^*`$ is the adelic conjugate transpose.

Let $`L_V\subseteq E^n`$ be the [base lattice](../definitions/grh_base_lattice.md), consisting of the vectors $`y`$ for which every finite component of $`x^{-1}\iota(y)`$ is integral. Let $`(x_V^{-1}y)_\infty`$ be the vector of all [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x^{-1}\iota(y)`$, with its Euclidean norm. Then the [first minimum capped at one](../definitions/grh_first_minimum.md) satisfies

```math
\lambda_V=\inf\bigl(\{1\}\cup\{\|(x_V^{-1}y)_\infty\|_2:y\in L_V,\ y\ne0\}\bigr)>0.
```

## Proof

Let $`K`$ be the finite set of entries of $`x_{V,f}`$, the finite component of $`x`$. Since $`E`$ is a number field, its [ring of integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md) $`R=\prod_{v\nmid\infty}\mathcal O_v`$ is compact and open. For each $`a\in K`$, multiplication by $`a`$ is continuous and sends $`0`$ to $`0`$. Thus $`U=\{t\in R:ta\in R\text{ for every }a\in K\}`$ is an open additive subgroup of $`R`$, being a finite intersection of open preimages in $`R`$. By compactness, the cosets of $`U`$ in $`R`$ admit a finite subcover. Hence two distinct nonnegative multiples of $`1`$ lie in the same coset, and their index difference $`N>0`$ satisfies $`N\cdot 1\in U`$. It follows that every entry of $`Nx_{V,f}`$ is integral at every finite place.

Since $`E`$ is a number field, it has finitely many (and at least one) infinite places; let $`c=\max_{w\mid\infty}\|x_w\|_{2\to 2}\ge 0`$ be the maximum of the operator norms of the archimedean components of $`x`$. For any $`y\in L_V`$ with $`y\ne 0`$, set $`z=Ny`$; since $`N\ne 0`$ and $`E`$ has characteristic $`0`$, we have $`z\ne 0`$. Because the [standard definite space](../definitions/grh_std_space_2.md) $`I_n`$ has chosen adelic point $`1\in\mathrm{GL}_n(\mathbb A_E)`$, the [adelic coordinates](../definitions/grh_vec_at_point.md) of $`z`$ in $`I_n`$ satisfy $`\iota(z)=N\bigl(x\,(x^{-1}\iota(y))\bigr)`$. Applying [lattice membership and a norm bound from adelic coordinates](grh_mem_and_norm_le_of_vec_at_point.md) to $`I_n`$ and $`V`$ with $`k=x`$, $`N`$, and $`c`$—whose hypotheses hold because $`\|x_w\|_{2\to 2}\le c`$ for every infinite place $`w`$, every entry of $`Nx_{V,f}`$ is integral, and $`y\in L_V`$—shows that $`z\in L_{I_n}`$ and $`\|z_\infty\|_2\le Nc\|(x_V^{-1}y)_\infty\|_2`$, where $`z_\infty`$ denotes the archimedean coordinates of $`z`$ in $`I_n`$.

All signs of $`I_n`$ are $`+1`$, so the [lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) gives $`1\le\lambda_{I_n}`$. Since $`z\in L_{I_n}`$ is nonzero, the [upper bound by any nonzero lattice vector](grh_first_minimum_le.md) gives $`\lambda_{I_n}\le\|z_\infty\|_2`$. Combining this with $`Nc\le\max(1,Nc)`$ and $`\|(x_V^{-1}y)_\infty\|_2\ge 0`$ yields

```math
1\le\lambda_{I_n}\le\|z_\infty\|_2\le Nc\|(x_V^{-1}y)_\infty\|_2\le\max(1,Nc)\,\|(x_V^{-1}y)_\infty\|_2,
```

so $`\|(x_V^{-1}y)_\infty\|_2\ge 1/\max(1,Nc)`$ because $`\max(1,Nc)\ge 1>0`$. Since $`1/\max(1,Nc)\le 1`$ as well, the [characterization of lower bounds for the capped first minimum](grh_le_first_minimum_iff.md) implies $`\lambda_V\ge 1/\max(1,Nc)>0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L85-L90)

```lean
/-- For every space V, λ > 0, where λ is the first minimum of the lattice of V cut off at 1
(`Space.firstMinimum`). -/
lemma firstMinimum_pos : 0 <
  V.firstMinimum := let ⟨N, _⟩ := exists_forall_mul_mem_Ô V.xFin.1.uncurry
  .trans_le (by simp) (le_firstMinimum_iff.2 ⟨div_le_self zero_le_one le_sup_left, fun y _ _ ↦
    let ⟨_, q⟩ := (stdSpace ..).mem_and_norm_le_of_vecAtPoint (N • y) V y V.x N (norm_le_pi_norm _)
      (by simp [vecAtPoint])
    by grw [div_le_iff₀', ← le_max_right, ← q, ← firstMinimum_le, ← one_le_firstMinimum] <;> aesop⟩)
```
