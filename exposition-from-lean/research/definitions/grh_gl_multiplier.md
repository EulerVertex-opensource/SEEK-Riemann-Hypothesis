---
type: definition
title: "Finite adelic multiplier of an invertible matrix"
status: draft
depends_on: [grh_chi_fin, grh_saturating_elem, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "glMultiplier"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "83-83"
  statement_hash: "0ebb21d3dc10"
  proof_hash: "bc76681bbdf2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`\iota`$ be a finite index set and let $`g\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$. Equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ as described below. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place.

Let $`u_g`$ be the [chosen saturating matrix](grh_saturating_elem.md) of $`g`$. This is the chosen invertible matrix over $`\mathbb A_{E,f}`$ for which $`u_g`$ and $`gu_g`$ have entries in $`\widehat{\mathcal O}_E`$ and there exist matrices $`l,m`$ with entries in $`\widehat{\mathcal O}_E`$ satisfying $`u_g^{-1}=l+mg`$. [Such a matrix exists](../assets/grh_exists_saturating.md). Put $`x=(1,\det u_g)`$, the idele with finite component $`\det u_g\in\mathbb A_{E,f}^{\times}`$ and component $`1`$ at every infinite place. We write $`\Delta_{\mathrm{GL}}(g)`$ for the multiplier, the complex number

```math
\Delta_{\mathrm{GL}}(g)=\upsilon(x)\,\bigl(\sqrt{\lvert x\rvert_{\mathbb A}}\bigr)^{-1}.
```

Here $`\lvert\cdot\rvert_{\mathbb A}`$ is the idele norm. The square root is the real square root, embedded in $`\mathbb C`$ before taking the inverse. The inverse is taken with the convention $`0^{-1}=0`$. Thus $`\Delta_{\mathrm{GL}}(g)=\chi_f(\det u_g)`$, where $`\chi_f`$ is the [norm-normalized character of the finite ideles](grh_chi_fin.md).

The Weil datum requires that $`E`$ contain a primitive $`5040`$th root of unity. It includes a continuous unitary character $`\upsilon`$ of the ideles, trivial on the diagonal copy of $`E^\times`$. It satisfies $`\upsilon(\overline y)=\upsilon(y)^{-1}`$ for every idele $`y`$. Whenever the finite component of $`y`$ lies in $`\widehat{\mathcal O}_E^\times`$, one has $`\upsilon(y)=\prod_{w\mid\infty} y_w/|y_w|`$. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele with the chosen uniformizer at that place and $`1`$ at every other place.

The remaining Weil data are an element $`j\in E`$ and a finite idele $`\alpha\in\mathbb A_{E,f}^\times`$. They satisfy $`\overline j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. At every finite place $`w`$ the self-duality condition is

```math
v_w\bigl((j\alpha\overline\alpha)_w\bigr)=\mathrm{exp}\bigl(\mathrm{mult}_w(\mathfrak D_{E/\mathbb Q})\bigr),
```

where $`j`$ is embedded diagonally, $`v_w`$ is the multiplicative valuation on the completion at $`w`$, $`\mathrm{mult}_w`$ is the multiplicity of the prime corresponding to $`w`$ in the different ideal, and $`\mathrm{exp}(m)`$ denotes the integer $`m`$ written multiplicatively in the value group of $`v_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L83-L83)

```lean
/-- For g in GL_n(𝔸_f), Δ_f(g) = υ(det λ)|det λ|^(−1/2), λ a chosen invertible matrix with λ, gλ
integral and lλ + m·gλ = 1, l, m integral. -/
def glMultiplier := chiFin (det (saturatingElem g).1)
```
