---
type: lemma
title: "The box product of named vacuum vectors"
status: draft
source:
  kind: note
depends_on: [grh_exists_schrodinger_comb_eq, grh_box_prod_rho, grh_name_schrodinger_act_box_indicator, grh_proj_on_vac_elem, grh_box_prod_vac_elem]
uses_definitions: [grh_is_schwartz_bruhat_2, grh_box_prod, grh_name, grh_vac_elem, grh_schrodinger_act, grh_weil_data, grh_space_2, grh_std_lattice_psi0, grh_fin_vec_2, grh_proj_on, grh_schrodinger_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.boxProd_name"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "142-150"
  statement_hash: "3625ec1f8cc9"
  proof_hash: "a7e389e095f3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`A_f=\mathbb A_{E,f}`$ for its finite adele ring. Let $`n,n_1,n_2`$ be finite coordinate sets with sign functions $`s,s_1,s_2`$ taking values in $`\mathbb Z^\times`$. Take a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$ and $`V_i`$ for $`(E,n_i,s_i)`$, $`i=1,2`$. Let $`S`$ be a subset of the finite places of $`E`$, and let $`\Psi\colon A_f^{n_1}\to\mathbb C`$ and $`\Psi'\colon A_f^{n_2}\to\mathbb C`$. Fix a bijection $`\tau\colon n_1\sqcup n_2\to n`$ satisfying $`s\circ\tau=s_1\sqcup s_2`$, and let $`\Theta\colon A_f^n\to\mathbb C`$. Write $`\mathrm{inl}\colon n_1\to n_1\sqcup n_2`$ and $`\mathrm{inr}\colon n_2\to n_1\sqcup n_2`$ for the canonical inclusions.

Assume $`S\cap\overline S=\varnothing`$ and that $`\Psi`$ and $`\Psi'`$ are [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. This means that each function is locally constant, is unchanged on zeroing all coordinates at places outside $`S`$, and has the $`S`$-parts of the vectors where it is nonzero contained in some compact subset of its finite adelic vector space. If

```math
\Theta(x)=\Psi(x\circ\tau\circ\mathrm{inl})\,\Psi'(x\circ\tau\circ\mathrm{inr})\qquad(x\in A_f^n),
```

then in $`\mathcal S(V)`$ one has

```math
\bigl(\mathcal N_{V_1,S}(\Psi)\,\varphi^\circ_{V_1}\bigr)\boxtimes\bigl(\mathcal N_{V_2,S}(\Psi')\,\varphi^\circ_{V_2}\bigr)
=\mathcal N_{V,S}(\Theta)\,\varphi^\circ_{V}.
```

Here $`\mathcal S(W)`$ is the adelic Weil model of $`W`$, $`\varphi^\circ_W`$ is its [vacuum vector](../definitions/grh_vac_elem.md), and $`\mathcal N_{W,S}(F)`$ is the bounded operator on $`\mathcal S(W)`$ assigned to $`F`$ by the [naming map](../definitions/grh_name.md) $`\mathcal N_S`$ of $`W`$. The map $`\boxtimes`$ is the [box product](../definitions/grh_box_prod.md), the complex bilinear map of the three models associated with the sign-compatible splitting $`\tau`$.

## Proof

For a coordinate set $`m`$ and $`y\in A_f^m`$, put $`B_{m,y}=\sigma_S(y)\mathbf 1_{\Lambda_S}`$, where $`\sigma_S`$ is the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`S`$ and $`\mathbf 1_{\Lambda_S}`$ is the indicator on $`A_f^m`$ of the vectors integral in every coordinate at every place in $`S`$. Write $`e_T`$ for the finite adelic idempotent that equals $`1`$ at places in $`T`$ and $`0`$ elsewhere, and let $`\psi_0`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). The definition of $`\sigma_S`$ gives

```math
B_{m,y}(x)=\psi_0\left(\tfrac12\sum_{i\in m}\overline{y(i)}\,e_S\bigl(x(i)+(x(i)+y(i))\bigr)\right) \mathbf 1_{\Lambda_S}(x+y).
```

Take $`y_1\in A_f^{n_1}`$ and $`y_2\in A_f^{n_2}`$ and put $`y=(y_1\sqcup y_2)\circ\tau^{-1}`$. For $`x\in A_f^n`$ write $`x_1=x\circ\tau\circ\mathrm{inl}`$ and $`x_2=x\circ\tau\circ\mathrm{inr}`$. The restrictions of $`x+y`$ to the two blocks are $`x_1+y_1`$ and $`x_2+y_2`$, so the integrality indicator of $`x+y`$ is the product of the two block indicators. Reindexing the sum in the character along $`\tau`$ splits it into the corresponding sums for $`(x_1,y_1)`$ and $`(x_2,y_2)`$. Since $`\psi_0`$ is an additive character, the character of that sum is the product of the two character values. Thus

```math
B_{n,y}(x)=B_{n_1,y_1}(x_1)B_{n_2,y_2}(x_2).
```

Write $`N_W(F)=\mathcal N_{W,S}(F)\,\varphi^\circ_W`$, which is linear in $`F`$ since the naming map is linear and evaluation at the fixed vacuum is linear. For $`u\in A_f^m`$ put $`t_m(u)=\lambda_f(e_{S\cup\overline S}\,u)`$, where $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). By [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), the vector $`N_W(B_{m,u})`$ is $`\varrho_W(t_m(u))`$ applied to $`P^S_W\varphi^\circ_W`$, where $`P^S_W`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md). The latter [projection fixes the vacuum](grh_proj_on_vac_elem.md), so

```math
N_W(B_{m,u})=\varrho_W(t_m(u))\,\varphi^\circ_W.
```

The map $`t_m`$ acts coordinate by coordinate, giving zero infinite part and finite part $`\alpha e_{S\cup\overline S}u(i)`$ at coordinate $`i`$. Hence $`t_n(y)=(t_{n_1}(y_1)\sqcup t_{n_2}(y_2))\circ\tau^{-1}`$. Applying the [compatibility of the box product with Heisenberg operators](grh_box_prod_rho.md) and then the fact that [the box product of vacuum vectors is the vacuum vector](grh_box_prod_vac_elem.md) gives

```math
\begin{aligned}
N_{V_1}(B_{n_1,y_1})\boxtimes N_{V_2}(B_{n_2,y_2})
&=\varrho_V(t_n(y))\,\bigl(\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2}\bigr)\\
&=\varrho_V(t_n(y))\,\varphi^\circ_V\\
&=N_V(B_{n,y}).
\end{aligned}
```

By the [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md), both $`\Psi`$ and $`\Psi'`$ are in the range of their respective [Schrödinger combination maps](../definitions/grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S`$. By the definition of those maps, there are finitely supported complex coefficient families $`a_{y_1}`$ and $`b_{y_2}`$ such that

```math
\Psi=\sum_{y_1}a_{y_1}B_{n_1,y_1},\qquad
\Psi'=\sum_{y_2}b_{y_2}B_{n_2,y_2},
```

where each sum is over its coefficient support. Multiplying these finite sums at $`x_1`$ and $`x_2`$ and using the pointwise identity for the $`B_{m,u}`$ gives

```math
\Theta=\sum_{y_1,y_2}a_{y_1}b_{y_2}B_{n,(y_1\sqcup y_2)\circ\tau^{-1}},
```

with the double sum over the product of the two supports. By linearity of $`N_V`$, this expresses $`N_V(\Theta)`$ as the same combination of the vectors $`N_V(B_{n,(y_1\sqcup y_2)\circ\tau^{-1}})`$. By linearity of $`N_{V_1}`$ and $`N_{V_2}`$ and bilinearity of the box product, the left-hand side of the claimed equality expands with the same coefficients. Its term for each pair $`(y_1,y_2)`$ agrees with the corresponding term for $`N_V(\Theta)`$ by the displayed identity for the box product of two generators.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L142-L150)

```lean
/-- Names multiply on vacua: for S disjoint from S̄ and Ψ, Ψ′ Schwartz–Bruhat above S, (Ψ⊗vac) ⊠
(Ψ′⊗vac) = Θ⊗vac, where Θ(x) = Ψ(x₁)Ψ′(x₂) for the two blocks x₁, x₂ of coordinates. -/
lemma Space.boxProd_name {Θ} (hS : S.IsConjDisjoint) [hΨ : IsSchwartzBruhat S Ψ] [hΨ' :
  IsSchwartzBruhat S Ψ'] (h : Θ = fun x ↦ Ψ (x ∘ e ∘ .inl) * Ψ' (x ∘ e ∘ .inr)) :
  V.boxProd hs (V₁.name S Ψ V₁.vacElem) (V₂.name S Ψ' V₂.vacElem) = V.name S Θ V.vacElem := by
  obtain ⟨⟨_, ⟨⟩⟩, _, ⟨⟩⟩ := exists_schrodingerComb_eq hS hΨ, exists_schrodingerComb_eq hS hΨ'
  simp [*, ← sum_fn, boxProd_rho, sum_mul, mul_sum, -smul_eq_mul, ← Pi.smul_def]
  congr! 4
  convert ← V.name_schrodingerAct_boxIndicator hS ((‹_› ⊕ᵥ ‹_›) ∘ e.symm) _ |>.symm <;>
  simp [reindex_equiv e, dotProduct, ← e.sum_comp, AddChar.map_add_eq_mul, schrodingerAct,
    mul_add]; grind
```
