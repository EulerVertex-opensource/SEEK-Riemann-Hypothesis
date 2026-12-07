---
type: lemma
title: "Holomorphicity of an intertwining image follows from its highest vector"
status: draft
source:
  kind: note
depends_on: [grh_star_highest_vector, grh_scalar_of_commute_schur, grh_schur_conj_transpose_weyl_gram_schur, grh_weyl_gram_pos_def, grh_weyl_norm_sq_weyl_eval_perm_array, grh_is_hol_of_weight_sum, grh_rep_apply_apply]
uses_definitions: [grh_real_pair_weil, grh_conj_weyl_rep, grh_highest_vector, grh_holomorphic_data, grh_is_hol_of_weight, grh_pair_fock, grh_u_sign, grh_weyl_index, grh_cm_type_2, grh_g_inf_2, grh_alg_form_coeff]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "mem_holomorphicData_of_highestVector"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "72-78"
  statement_hash: "7ade787712c0"
  proof_hash: "f3acaf5896fb"
---

## Statement

Let $`E`$ be a field equipped with a CM type, and let $`n,n'`$ be finite types. Put $`\Phi=V^{\infty}(E)`$. Fix

```math
s:n\to\mathbb Z^\times,\quad o:n\to\mathbb Z,\quad u:\Phi\to n\to\mathbb Z,\quad \gamma,e:\Phi\to\mathbb Z,
```

and

```math
\kappa:\Phi\to\mathbb N\to\mathbb N,\quad e':\Phi\to\mathbb Z,\quad l:\Phi\to n'\to\mathbb Z.
```

Set $`W=(I^{\mathrm{Weyl}}(n',\kappa)\to\mathbb C)`$, where $`I^{\mathrm{Weyl}}(n',\kappa)`$ is the Weyl index set of families of chosen standard fillings over $`\Phi`$ ([Definition A.162](../definitions/grh_alg_form_coeff.md)), and $`\mathcal F=\mathcal F_{s,1}`$ over $`E`$, where $`1:n'\to\mathbb Z^\times`$ is the constant positive sign. Write

```math
G=G_\infty(E,s),\qquad K=\Phi\to U(\mathrm{diag}(1)),\qquad
\Omega=\omega^{\infty,\mathrm{pair}}(\gamma,e),\qquad
\rho=\overline{\rho}_{\kappa,e'}.
```

Here $`\rho`$ acts on $`W`$, $`\Omega`$ acts on $`\mathcal F`$ through $`G\times K`$, and $`\bar\eta`$ denotes coordinatewise complex conjugation of $`\eta\in W`$. Let $`v=v^+(\kappa,l)\in W`$.

For $`z\in\mathcal F`$, write $`z\in H`$ if, for every continuous complex-linear functional $`\ell:\mathcal F\to\mathbb C`$, the function

```math
x\longmapsto\ell\bigl(\Omega(x,1)z\bigr)
```

is holomorphic of weight $`u`$ for the sign tuple $`s`$ and order parameter $`o`$. Thus $`H=\mathcal F^{\mathrm{hol}}(s,1,o,u,\gamma,e)`$, with precisely this holomorphic-weight condition.

For every $`\xi\in W`$ and every complex-linear map $`f:W\to\mathcal F`$, assume that $`l(w):n'\to\mathbb Z`$ is injective for every $`w\in\Phi`$, that

```math
\forall y\in K\ \forall\eta\in W,\qquad
\Omega(1,y)f(\bar\eta)=f\bigl(\overline{\rho(y)\eta}\bigr),
```

and that $`f(v)\in H`$. Then $`f(\xi)\in H`$. No continuity assumption on $`f`$ is imposed.

## Proof

Let $`S`$ be the complex-linear span in $`W`$ of $`\{\rho(y)v:y\in K\}`$. Since $`\rho`$ is a representation, $`S`$ is invariant under $`\rho(K)`$ and contains $`v=\rho(1)v`$.

Put $`N=|n'|`$. For each $`w\in\Phi`$, the decreasing-rank map

```math
p_w(a)=\#\{b\in n':l(w)(b)>l(w)(a)\}
```

is a bijection from $`n'`$ to $`\{0,\ldots,N-1\}`$. Indeed, the ranks lie between $`0`$ and $`N-1`$, and the distinct values of $`l(w)`$ have distinct ranks. For $`N=0`$ this is the empty bijection. By [Definition A.130](../definitions/grh_highest_vector.md), $`v`$ is the Weyl evaluation vector at the indicator array of $`(p_w)_{w\in\Phi}`$. The [norm identity for a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md) gives $`\mathrm{Re}(v^*Qv)=1`$ for the complex Weyl Gram matrix $`Q`$, so $`v\ne0`$.

By [Definition A.153](../definitions/grh_conj_weyl_rep.md), the matrix of $`\rho(y)`$ for $`y\in K`$ is $`\chi(y)S_\kappa(\bar y)`$, where $`S_\kappa`$ is the Schur matrix and

```math
\chi(y)=\prod_{w\in\Phi}\det(\bar y_w)^{e'(w)}\ne0.
```

Entrywise conjugation is a bijection of $`K`$ onto itself. Hence $`S`$ is invariant under $`S_\kappa(g)`$ for every $`g\in K`$. The matrix formula at the identity gives $`S_\kappa(1)=\mathrm{id}_W`$. For $`g\in K`$, apply the [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md) with both row families constant at $`n'`$ and both matrix arguments equal to $`g`$. The Schur determinant exponents are zero and $`g_w^*g_w=1`$ for every $`w`$, so

```math
S_\kappa(g)^*Q S_\kappa(g)=Q.
```

By [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md), each $`S_\kappa(g)`$ is unitary for the inner product $`\langle a,b\rangle_Q=a^*Qb`$. In finite dimension it maps $`S`$ onto $`S`$, so it also preserves $`S^{\perp_Q}`$. Thus the $`Q`$-orthogonal projection $`P`$ onto $`S`$ commutes with all $`S_\kappa(g)`$. The [Schur commutant lemma for unitary matrices](grh_scalar_of_commute_schur.md) gives $`P=c\,\mathrm{id}_W`$ for some $`c\in\mathbb C`$. Since $`Pv=v\ne0`$, one has $`c=1`$. Therefore $`S=W`$ and $`\bar\xi\in S`$.

Choose a finitely supported $`c:K\to\mathbb C`$ with support $`T`$ such that

```math
\bar\xi=\sum_{y\in T}c_y\rho(y)v.
```

Coordinatewise conjugation is conjugate-linear and involutive, so

```math
\xi=\sum_{y\in T}\overline{c_y}\,\overline{\rho(y)v}.
```

The highest vector is fixed by complex conjugation, so $`\bar v=v`$. The intertwining hypothesis at $`\eta=v`$ and the linearity of $`f`$ give

```math
f(\xi)=\sum_{y\in T}\overline{c_y}\,\Omega(1,y)f(v).
```

Fix a continuous complex-linear functional $`\ell:\mathcal F\to\mathbb C`$. For each $`y\in K`$, the functional $`\ell_y=\ell\circ\Omega(1,y)`$ is continuous and complex-linear because the pair Weil action is by continuous complex-linear operators ([Definition A.255](../definitions/grh_real_pair_weil.md)). Since $`f(v)\in H`$, each function

```math
F_y(x)=\ell_y\bigl(\Omega(x,1)f(v)\bigr),\qquad x\in G,
```

is holomorphic of weight $`u`$ for the sign tuple $`s`$ and order parameter $`o`$.

The elements $`(x,1)`$ and $`(1,y)`$ commute in $`G\times K`$, so the representation composition law gives

```math
\Omega(x,1)\Omega(1,y)=\Omega(x,y)=\Omega(1,y)\Omega(x,1).
```

Applying $`\ell\circ\Omega(x,1)`$ to the expression for $`f(\xi)`$ yields

```math
\ell\bigl(\Omega(x,1)f(\xi)\bigr)=\sum_{y\in T}\overline{c_y}\,F_y(x).
```

The result on finite complex linear combinations of holomorphic functions of a fixed weight gives the required holomorphicity of weight $`u`$ for this orbit function, with the same $`s`$ and $`o`$. Since $`\ell`$ was arbitrary, $`f(\xi)\in H`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L72-L78)

```lean
lemma mem_holomorphicData_of_highestVector {κ e' l ξ} (f : _ →ₗ[ℂ] _) (hl : ∀ w, (l w).Injective)
  (law : ∀ y ξ, realPairWeil γ e (1, y) (f (star ξ)) = f (star (conjWeylRep (n := n') κ e' y ξ)))
  (h : f (highestVector κ l) ∈ holomorphicData s 1 o u γ e) : f ξ ∈ holomorphicData s 1 o u γ e :=
  (Finsupp.mem_span_range_iff_exists_finsupp.1 (Not.imp_symm Submodule.exists_le_ker_of_notMem
  fun ⟨φ, a, k⟩ ↦ a (highestVector_cyclic hl e' φ (star ξ) (.inr (Submodule.span_le.1 k ⟨·,
  rfl⟩))))).elim fun c q ℓ ↦ by simpa [eq_star_of_eq_star q, Finsupp.sum, ← law, rep_apply_apply,
  star_highestVector] using (IsHolOfWeight.sum _ (h <| ℓ ∘L realPairWeil γ e ⟨1, ·⟩))
```
