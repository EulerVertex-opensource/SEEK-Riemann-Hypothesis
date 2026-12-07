---
type: definition
title: "Finite adelic Weil representation of a unitary pair"
status: draft
depends_on: [grh_space_hom, grh_pair_weil, grh_space_finite_part, grh_weil_data, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeilFinite"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "39-42"
  statement_hash: "de30565a605d"
  proof_hash: "3ca03261b878"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. Let $`V`$ and $`T`$ be Hermitian spaces with adelic frames of the respective types $`(n,s)`$ and $`(n',s')`$. For each such space of type $`(m,t)`$, the data are a matrix $`J`$ over $`E`$ and a frame $`x\in\mathrm{GL}_m(\mathbb A_E)`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`*`$ is conjugate transpose. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on rational norm-one elements.

Write $`W=\mathrm{Hom}(V,T)`$ for the [Hom space](grh_space_hom.md) indexed by $`n'\times n`$ with signs $`s'(i)s(j)`$, Gram matrix $`J_T\otimes(J_V^{-1})^{\mathsf T}`$, and frame $`x_T\otimes(x_V^{-1})^{\mathsf T}`$. Its [finite part](grh_space_finite_part.md) $`\mathcal W_f(W)`$ is the complex linear span in the adelic Heisenberg model $`\mathcal S(W)`$ of the vectors $`\varrho_f(y)\varphi^\circ_W`$ for all $`y\in\mathbb A_{E,f}^{n'\times n}`$, where $`\varphi^\circ_W`$ is the vacuum vector and $`\varrho_f(y)`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) of $`W`$.

For a finite index set $`m`$, put $`G_f(E,m)=\{u\in\mathrm{GL}_m(\mathbb A_{E,f}):u^*u=I_m\}`$. We write $`\omega^f_{a,b}`$ for the finite adelic Weil representation of the pair $`(V,T)`$: it is the monoid homomorphism
```math
\omega^f_{a,b}:G_f(E,n)\times G_f(E,n')\longrightarrow\mathrm{End}_{\mathbb C}(\mathcal W_f(W)),
```
where multiplication in the target is composition. For a pair $`(g,h)`$ in the domain, let $`\widetilde g=(1,g)`$ and $`\widetilde h=(1,h)`$ be their adelic lifts with identity archimedean components. Let $`k_{g,h}\in G_f(E,n'\times n)`$ act on finite adelic $`n'\times n`$ matrices by $`X\mapsto hXg^{-1}`$. The operator $`\omega^f_{a,b}(g,h)`$ is the restriction to $`\mathcal W_f(W)`$ of the [determinant-twisted Weil operator](grh_pair_weil.md) $`\omega_{a,b}(\widetilde g,\widetilde h)`$ of the pair $`(V,T)`$. Explicitly, for every $`f\in\mathcal W_f(W)`$,
```math
\omega^f_{a,b}(g,h)f=a(\det\widetilde h)\,b(\det\widetilde g)^{-1}\,\omega_W(1,k_{g,h})f,
```
where $`\omega_W`$ is the adelic Weil representation of $`W`$ and the character values are viewed as complex scalars. The identity archimedean component holds because [the adelic Hom action sends finite inputs to a finite element](../assets/grh_on_hom_fin.md). The operator $`\omega_W(1,k_{g,h})`$ preserves $`\mathcal W_f(W)`$ because [the finite adelic unitary group preserves the finite part](../assets/grh_omega_mem_finite_part.md), and scalar multiplication preserves this subspace. The homomorphism sends $`(1,1)`$ to the identity and satisfies $`\omega^f_{a,b}(pq)=\omega^f_{a,b}(p)\circ\omega^f_{a,b}(q)`$ for all pairs $`p,q`$ in the domain, by the identity and composition laws for $`\omega_{a,b}`$ restricted to $`\mathcal W_f(W)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L39-L42)

```lean
/-- The representation of pairs (g, h) of finite adelic unitary elements on the finite part 𝒲_f
of Hom(V,T), by restriction of `pairWeil` with characters a, b. -/
@[simps! apply_apply_coe] def pairWeilFinite := MonoidHom.mk (N :=
  Module.End ℂ (V.hom T).finitePart) ⟨fun p ↦
  .restrict (pairWeil V T a b ((1, Prod.fst p), 1, p.2)) fun _ ↦ (finitePart _).smul_mem _ ∘ by
  rw [onHom_fin]; apply omega_mem_finitePart, by ext; simp⟩ (by intros; ext; simp [rep_apply_apply])
```
