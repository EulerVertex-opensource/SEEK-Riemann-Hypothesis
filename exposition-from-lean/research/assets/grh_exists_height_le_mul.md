---
type: lemma
title: "Uniform height comparison on a compact subset of the adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_exists_smul_mul_vec_mem_lattice_ball, grh_first_minimum_le, grh_le_first_minimum_iff, grh_first_minimum_pos]
uses_definitions: [grh_rat_embed, grh_space_height, grh_base_lattice, grh_space_move, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_height_le_mul"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "32-39"
  statement_hash: "c1e07b05d20b"
  proof_hash: "c44d1df1b8d2"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a sign function. Write $`G=G_\infty\times G_f`$, where $`G_\infty`$ has one copy of the complex unitary group of $`\mathrm{diag}(s)`$ at each infinite place and $`G_f`$ is the unitary group of the identity form over the finite adeles of $`E`$. Fix a Hermitian space $`V=(J,x)`$ with a chosen adelic point, for $`(E,n,s)`$. Thus $`J`$ is a matrix over $`E`$, $`x`$ is an invertible adelic matrix, and $`x^*Jx`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, with $`J`$ embedded entrywise in the adeles. Let $`U(J)(E)`$ be the group of invertible matrices $`\gamma`$ over $`E`$ satisfying $`\gamma^*J\gamma=J`$, and write $`\gamma\mapsto x^{-1}\gamma x\in G`$ for the [rational unitary homomorphism](../definitions/grh_rat_embed.md).

For $`a\in G`$, let $`L_{V\cdot a}`$ be the [base lattice](../definitions/grh_base_lattice.md) of the [translate](../definitions/grh_space_move.md) $`V\cdot a`$, the set of $`y\in E^n`$ for which $`(xa)^{-1}y`$ is integral in every coordinate at every finite place, and let $`\ell_a(y)`$ be the Euclidean norm of the archimedean coordinates of $`(xa)^{-1}y`$. Set
```math
\lambda_{V\cdot a}=\inf\bigl(\{1\}\cup\{\ell_a(y):y\in L_{V\cdot a},\ y\ne0\}\bigr),\qquad \mathrm{ht}_V(a)=\lambda_{V\cdot a}^{-1},
```
the [first minimum](../definitions/grh_first_minimum.md) capped at one and the [height](../definitions/grh_space_height.md). In particular, the infimum is $`1`$ when $`L_{V\cdot a}`$ has no nonzero vector. If $`K\subseteq G`$ is compact, then there exists a real constant $`C\ge1`$ such that for every $`\gamma\in U(J)(E)`$ and every $`g,k\in G`$,
```math
g^{-1}(x^{-1}\gamma x)k\in K\quad\Longrightarrow\quad \mathrm{ht}_V(k)\le C\mathrm{ht}_V(g).
```

## Proof

Since $`K\subseteq G=G_\infty\times G_f`$ is compact and the projection $`G\to G_f`$ is continuous, the image of $`K`$ in $`G_f`$ is compact, so [uniform denominator clearing for moved lattices](grh_exists_smul_mul_vec_mem_lattice_ball.md) yields a nonzero $`c\in\mathbb N`$. Likewise, the map sending $`b\in G`$ to the tuple of its archimedean matrix components $`(b_w)_{w\mid\infty}`$ is continuous, so by compactness of $`K`$ there is $`R\in\mathbb R`$ such that $`\|b_w\|_{2\to 2}\le R`$ for all $`b\in K`$ and every infinite place $`w`$. Set $`C=\max(1,cR)\ge 1`$.

Now let $`\gamma\in U(J)(E)`$ and $`g,k\in G`$ satisfy $`b=g^{-1}(x^{-1}\gamma x)k\in K`$. Write $`H`$ for the standard adelic form ($`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places); for $`a\in\{g,k\}`$, we have $`(xa)^*J(xa)=a^*(x^*Jx)a=a^*Ha=H`$ because $`a\in G`$ preserves $`H`$, so the [translate](../definitions/grh_space_move.md) $`V\cdot a=(J,xa)`$ is again a Hermitian space with a chosen adelic point for $`(E,n,s)`$. For every $`y\in L_{V\cdot k}`$ with $`y\ne 0`$, the uniform denominator clearing result gives $`c\gamma y\in L_{V\cdot g}`$ and $`\ell_g(c\gamma y)\le cR\,\ell_k(y)\le C\,\ell_k(y)`$ (using $`cR\le C`$ and $`\ell_k(y)\ge 0`$). Moreover, $`c\gamma y\ne 0`$ because $`c\in\mathbb N`$ is nonzero in the characteristic-zero field $`E`$ and $`\gamma\in U(J)(E)`$ is invertible. Applying the [upper bound on the first minimum by any nonzero lattice vector](grh_first_minimum_le.md) to $`V\cdot g`$ gives $`\lambda_{V\cdot g}\le \ell_g(c\gamma y)\le C\,\ell_k(y)`$, so $`C^{-1}\lambda_{V\cdot g}\le \ell_k(y)`$ since $`C\ge 1>0`$. Since $`\lambda_{V\cdot g}\le 1`$ by definition of the capped infimum and $`C\ge 1`$, we also have $`C^{-1}\lambda_{V\cdot g}\le C^{-1}\le 1`$. By the [characterization of lower bounds for the capped first minimum](grh_le_first_minimum_iff.md) applied to $`V\cdot k`$, it follows that $`C^{-1}\lambda_{V\cdot g}\le \lambda_{V\cdot k}`$, i.e., $`\lambda_{V\cdot g}\le C\lambda_{V\cdot k}`$. Finally, applying [positivity of the first minimum capped at one](grh_first_minimum_pos.md) to both pointed spaces $`V\cdot g`$ and $`V\cdot k`$ yields $`\lambda_{V\cdot g}>0`$ and $`\lambda_{V\cdot k}>0`$, so dividing $`\lambda_{V\cdot g}\le C\lambda_{V\cdot k}`$ by $`\lambda_{V\cdot g}\lambda_{V\cdot k}>0`$ gives $`\mathrm{ht}_V(k)=\lambda_{V\cdot k}^{-1}\le C\lambda_{V\cdot g}^{-1}=C\mathrm{ht}_V(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L32-L39)

```lean
/-- For compact K ⊆ G there is C ≥ 1 with ht(k) ≤ C·ht(g) whenever g⁻¹γk ∈ K for some γ ∈ Γ. -/
lemma exists_height_le_mul (h : IsCompact K) :
    ∃ C ≥ 1, ∀ γ g k, g⁻¹ * V.ratEmbed γ * k ∈ K → V.height k ≤ C * V.height g := by
  obtain ⟨⟨c, hc, H⟩, R, hR⟩ := V.exists_smul_mulVec_mem_latticeBall (h.image_auto (·.2)),
    h.exists_bound_of_continuousOn (f := (·.1 · |>.1.1)) (by fun_prop)
  use 1 ⊔ c * R, by simp, fun γ g k m ↦ inv_le_of_inv_le₀ (by simp) ?_
  simp [le_firstMinimum_iff, height, field]
  use (H ⟨_, m, rfl⟩ (norm_le_pi_norm _) · · |>.elim fun p q b ↦ by grw [firstMinimum_le p (by
    simpa [*] using! (smul_ne_zero_iff_ne γ).2 b), q, hR _ m, ← le_max_right])
```
