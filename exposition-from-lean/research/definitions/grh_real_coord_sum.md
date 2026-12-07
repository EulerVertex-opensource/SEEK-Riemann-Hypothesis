---
type: definition
title: "Orthogonal sum for a sign-compatible coordinate bijection"
status: draft
depends_on: [grh_real_heis, grh_heisenberg_is_vacuum, grh_orthogonal_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realCoordSum"
  module: "Lib.Weil.Fock.FockAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockAction.lean"
  lines: "19-23"
  statement_hash: "f9fd50dd3ef4"
  proof_hash: "de283d22ea40"
uses_definitions: []
---

## Statement

Let $`I`$, $`I_1`$, and $`I_2`$ be finite index sets. Let $`\varepsilon\colon I\to\mathbb Z^\times`$ and $`\varepsilon_j\colon I_j\to\mathbb Z^\times`$ for $`j=1,2`$, where $`\mathbb Z^\times=\{-1,1\}`$. Let $`e\colon I_1\sqcup I_2\to I`$ be a bijection satisfying $`\varepsilon\circ e=\varepsilon_1\sqcup\varepsilon_2`$, where the function on the right restricts to $`\varepsilon_j`$ on the $`j`$th summand.

For a finite index set $`J`$ and sign function $`\eta\colon J\to\mathbb Z^\times`$, use the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\eta`$ on $`\mathbb C^J`$, with bicharacter $`\beta_\eta=\beta_{\mathrm{Heis}_\eta}`$, and the Gaussian vacuum $`\varphi^\circ_\infty`$ on $`\mathbb C^J`$. They are given by

```math
\beta_\eta(u,w)=\exp\!\left(\frac12\sum_{a\in J}\eta(a)\bigl(\overline{w(a)}u(a)-\overline{u(a)}w(a)\bigr)\right),
\qquad
\varphi^\circ_\infty(u)=\exp\!\left(-\frac12\sum_{a\in J}|u(a)|^2\right).
```

On each factor, $`\varphi^\circ_\infty`$ is a [vacuum](grh_heisenberg_is_vacuum.md) for $`(\mathrm{Heis}_{\varepsilon_j},\mu_{I_j})`$, where $`\mu_J=\pi^{-|J|}\mathrm{vol}_{\mathbb C^J}`$.

We write $`\Sigma^\infty_e`$ for the [orthogonal sum](grh_orthogonal_sum.md) of $`\mathrm{Heis}_{\varepsilon_1}`$ and $`\mathrm{Heis}_{\varepsilon_2}`$ into $`\mathrm{Heis}_\varepsilon`$, with vacuum $`\varphi^\circ_\infty`$, defined as follows.

- Its isomorphism is the continuous additive isomorphism $`\Phi\colon\mathbb C^{I_1}\times\mathbb C^{I_2}\to\mathbb C^I`$ given by $`\Phi(x_1,x_2)=(x_1\sqcup x_2)\circ e^{-1}`$. Here $`x_1\sqcup x_2`$ restricts to $`x_j`$ on the $`j`$th summand. The inverse sends $`z`$ to the pair of restrictions of $`z\circ e`$ to the two summands.
- It is required that for all $`x=(x_1,x_2)`$ and $`y=(y_1,y_2)`$ in $`\mathbb C^{I_1}\times\mathbb C^{I_2}`$,

  $`\displaystyle \beta_\varepsilon(\Phi(x),\Phi(y))=\beta_{\varepsilon_1}(x_1,y_1)\,\beta_{\varepsilon_2}(x_2,y_2).`$

- It is required that for all $`x=(x_1,x_2)`$ in the same product,

  $`\displaystyle \varphi^\circ_\infty(\Phi(x))=\varphi^\circ_\infty(x_1)\,\varphi^\circ_\infty(x_2),`$

  where each $`\varphi^\circ_\infty`$ is the Gaussian vacuum on the coordinate space containing its argument.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockAction.lean#L19-L23)

```lean
/-- For a bijection e: ι₁ ⊔ ι₂ → ι compatible with signs, the isomorphism ℂ^ι₁ × ℂ^ι₂ ≅ ℂ^ι
under which β of ε is the product of those of ε₁, ε₂. -/
noncomputable def realCoordSum {ι₁ ι₂ : Type*} [Fintype ι₁] [Fintype ι₂] {ε ε₁ ε₂} {e :
  ι₁ ⊕ ι₂ ≃ ι} (he : ε ∘ e = ε₁ ⊕ᵥ ε₂) : (realHeis ε).OrthogonalSum (realHeis ε₁) (realHeis ε₂)
  realVac := by use { (.funCongrLeft ℂ ℂ e ≪≫ₗ
  .sumArrowLequivProdArrow ..).symm.toContinuousLinearEquiv with toFun x := (x.1 ⊕ᵥ x.2) ∘
  e.symm } <;> simp_all [← exp_add, ← e.sum_comp, funext_iff, dotProduct, signMatrix] <;> grind
```
