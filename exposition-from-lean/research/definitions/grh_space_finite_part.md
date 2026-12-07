---
type: definition
title: "Finite part spanned by Heisenberg translates of the vacuum"
status: draft
depends_on: [grh_space_2, grh_fin_heis_op, grh_vac_elem, lib_standard_additive_character_adeles, grh_weil_data, grh_std_form_2, grh_trace_one, grh_vacuum_measure, grh_std_add_char, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "18-18"
  statement_hash: "bfd3eef8cbb5"
  proof_hash: "e35cab1979eb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set and $`s:I\to\mathbb Z^\times=\{1,-1\}`$. Write $`A_f=\mathbb A_{E,f}`$ for the finite adele ring and $`A=\mathbb A_E`$ for the adele ring. Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Its data are a matrix $`J\in M_I(E)`$, a point $`g\in\mathrm{GL}_I(A)`$, and the identity $`g^*J_Ag=J_{s,\mathbb A}`$, where $`J_A`$ is the entrywise image of $`J`$ in $`A`$. The right-hand side is the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$, which is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

The Weil data include an element $`j\in E`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. They also include a finite idele $`\alpha\in A_f^\times`$ satisfying the self-duality condition: at each finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the element $`\mathrm{exp}(m_w)`$ of the multiplicative copy of $`\mathbb Z`$, where $`m_w`$ is the multiplicity of $`\mathfrak p_w`$ in the different $`\mathfrak D_{E/\mathbb Q}`$. The data require a primitive $`5040`$th root of unity in $`E`$ and include a continuous unitary idele character $`\upsilon`$ trivial on $`E^\times`$. This character satisfies $`\upsilon(\bar a)=\upsilon(a)^{-1}`$ for every idele $`a`$, equals $`\prod_{w\mid\infty}a_w/|a_w|`$ when the finite part of $`a`$ is an integral adelic unit, and takes the value $`-1`$ on the local idele of the chosen uniformizer at each conjugation-fixed finite place.

Let $`e`$ be the vacuum function on $`A^I`$, and let $`\varphi^\circ_V`$ be that function viewed as an element of $`\mathcal S(V)`$, the [vacuum vector](grh_vac_elem.md). With $`c_0=\tau_{\mathcal W}=(1-j^{-1})/2`$ the [trace-one element](grh_trace_one.md) of the Weil data, $`\psi_f`$ the [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), and $`\widehat{\mathcal O}_E`$ the integral finite adeles, the vacuum is given by

```math
e(t)=\exp\!\left(-\pi\sum_{i\in I}\sum_{w\mid\infty}\mathrm{Im}(\Phi_w(j))\,|t_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in I}\overline{t_{i,f}}\,t_{i,f}\right),&t_f\in\alpha\widehat{\mathcal O}_E^{\,I},\\
0,&\text{otherwise}.
\end{cases}
```

Here $`\mathcal S(V)`$ is the complex Banach space of integrable functions $`c`$ on $`A^I`$ satisfying $`c(t)=\int c(u)\beta(u,t)e(t-u)\,d\mu_{\mathbb A}(u)`$ for every $`t\in A^I`$, with the $`L^1`$ norm and the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. The bicharacter is $`\beta(u,t)=\psi_E\bigl((j/2)_A\,t^*J_{s,\mathbb A}u\bigr)`$, where $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$ and $`(j/2)_A`$ denotes the adelic image of $`j/2`$.

For $`x\in A_f^I`$, let $`\widetilde x\in A^I`$ have coordinates $`\widetilde x_i=(0,\alpha x_i)`$. Let $`\mathrm{sc}(x)`$ be the [semicharacter](grh_semichar.md) of the standard lattice, the scalar $`\psi_f\bigl((c_0j/2)\alpha\bar\alpha\sum_{i\in I}\bar x_i x_i\bigr)`$. The [finite Heisenberg operator](grh_fin_heis_op.md) is $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\widetilde x)`$, where $`(\varrho_V(y)c)(t)=\beta(y,t)c(t-y)`$ for $`y,t\in A^I`$ and $`c\in\mathcal S(V)`$. We write $`\mathcal W_f(V)`$ for the finite part, the complex subspace

```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\bigl\{\varrho_f(x)\varphi^\circ_V\mid x\in A_f^I\bigr\}\subseteq\mathcal S(V).
```

The span consists of all finite complex linear combinations of the indicated vacuum translates, including the empty sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L18-L18)

```lean
/-- The finite part 𝒲_f: the subspace of 𝒮(V) spanned by the translates of the vacuum under the
finite Heisenberg operators `Space.finHeisOp`. -/
noncomputable def finitePart (V : Space E n s) := span ℂ (.range (V.finHeisOp · V.vacElem))
```
