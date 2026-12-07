---
type: definition
title: "The vacuum datum attached to a function on residue matrices"
status: draft
depends_on: [grh_space_hom, grh_modulus_lift_fn, grh_vec_to_mat, grh_vac_elem, grh_space_finite_part, grh_weil_data, grh_trace_one, grh_heisenberg_comb, grh_name, grh_schrodinger_comb, grh_fin_vec_2, grh_proj_on, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumDatum"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "44-45"
  statement_hash: "e9cc97898d0c"
  proof_hash: "5cff126e1555"
uses_definitions: [grh_modulus_places]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`N,N'`$ be finite index sets with sign vectors $`s:N\to\mathbb Z^\times`$ and $`s':N'\to\mathbb Z^\times`$. Let $`S,T`$ be spaces with these respective indices and signs. Each space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A}x`$ is the diagonal sign matrix at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ prime to its conjugate, and let $`\Psi:\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ be any function. Put $`I=N'\times N`$ and $`H=\mathrm{Hom}(S,T)`$, the [Hom space](grh_space_hom.md), with Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and signs $`(i,j)\mapsto s'(i)s(j)`$.

Let $`A=\mathrm{places}(\mathfrak m)=\{w\text{ finite}:\mathfrak m\subseteq w\}`$ be the set of finite places dividing the modulus. Write $`\epsilon_A`$ for the finite adele equal to $`1`$ on $`A`$ and $`0`$ elsewhere, and $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ for the chosen reduction map from the ring of integral finite adeles. Define $`g:(\mathbb A_{E,f})^I\to\mathbb C`$ by

```math
g(y)=\begin{cases}
\Psi\bigl((\mathrm{red}_{\mathfrak m}(\epsilon_A y_{ij}))_{i\in N',\,j\in N}\bigr),&y_{ij}\text{ is integral at every }w\in A\text{ for every }(i,j)\in I,\\
0,&\text{otherwise}.
\end{cases}
```

Let $`\varphi^\circ_H`$ be the [vacuum element](grh_vac_elem.md) in the adelic Heisenberg model $`\mathcal S(H)`$. Its underlying function is the Gaussian $`\exp(-\pi\sum_{k\in I}\sum_{w\mid\infty}\mathrm{Im}(\Phi_w(j))|z_{k,w}|^2)`$ multiplied by the finite factor $`\psi_f\bigl((\tau_{\mathcal W}j/2)\sum_{k\in I}\overline{z_{k,f}}z_{k,f}\bigr)`$ when every $`z_{k,f}`$ belongs to $`\alpha\widehat{\mathcal O}_E`$, and by $`0`$ otherwise. Here $`j,\alpha`$ come from the Weil data, $`\tau_{\mathcal W}`$ is the [trace-one element](grh_trace_one.md) of the Weil data, and $`\psi_f`$ is the finite additive character.

The naming operator $`\mathcal N_A(g)`$ is the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{H,A}`$ applied to $`L_Ag`$, where $`L_A`$ is the fixed generalized inverse chosen in the [naming map](grh_name.md) for the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_A`$. Thus $`C^{\mathrm{Sch}}_A L_A C^{\mathrm{Sch}}_A=C^{\mathrm{Sch}}_A`$. The map $`C^{\mathrm{Sch}}_A`$ sends finitely supported coefficients to the corresponding sum of Schrödinger translates of the indicator of vectors integral on $`A`$. The Heisenberg combination uses the same coefficients and the operators $`\varrho_H(\lambda_f(\epsilon_{A\cup\bar A}y))\circ P^A_H`$ indexed by finite adelic vectors $`y`$, with the cutoff acting coordinatewise. Here $`\lambda_f`$ is the [finite-place vector embedding](grh_fin_vec_2.md) and $`P^A_H`$ is the [finite-place averaging operator](grh_proj_on.md).

We write $`\Psi\otimes\varphi^\circ`$ for the vacuum datum, the element of the [finite part](grh_space_finite_part.md) $`\mathcal W_f(H)\subseteq\mathcal S(H)`$ whose underlying vector is

```math
\mathcal N_A(g)(\varphi^\circ_H).
```

Its membership in $`\mathcal W_f(H)`$, the complex span of $`\varrho_f(y)\varphi^\circ_H`$ over all finite adelic vectors $`y`$ with $`\varrho_f`$ the [finite Heisenberg operator](grh_fin_heis_op.md), is required and holds. The vacuum belongs to this span by taking $`y=0`$, and [the naming operator preserves the finite part](../assets/grh_name_mem_finite_part.md), which gives membership after applying the naming operator.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L44-L45)

```lean
/-- The datum Ψ ⊗ vac on Hom(S,T), as an element of 𝒲_f: Ψ, a function on matrices modulo 𝔪,
named at the places dividing 𝔪 and applied to the vacuum. -/
def vacuumDatum Ψ := (⟨(S.hom T).name 𝔪.places (𝔪.liftFn (Ψ ∘ vecToMat)) (vacElem _),
  name_mem_finitePart ..⟩ : finitePart _)
```
