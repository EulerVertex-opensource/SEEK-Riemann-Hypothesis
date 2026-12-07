---
type: definition
title: "Ratio of the conjugated finite Weil multiplier to the original multiplier"
status: draft
depends_on: [grh_fin_multiplier, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "multiplierRatio"
  module: "Lib.CM.Reciprocity.SemilinearWeilLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Reciprocity/SemilinearWeilLaw.lean"
  lines: "18-18"
  statement_hash: "557b90cb8d33"
  proof_hash: "7eb343a88b0c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and equip $`E`$ with Weil data. These data consist of the existence of a primitive $`5040`$th root of unity in $`E`$, a splitting Hecke character $`\upsilon`$, an element $`j\in E`$, and a finite idele $`\alpha\in\mathbb A_{E,f}^\times`$. The character $`\upsilon`$ is continuous and unitary on the ideles of $`E`$, is trivial on $`E^\times`$, and satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. For an idele $`x`$ with integral-unit finite part, $`\upsilon(x)=\prod_{w\mid\infty}x_w/|x_w|`$. For a finite idele $`a`$, write $`\upsilon_f(a)=\upsilon((1,a))`$, where $`(1,a)`$ extends $`a`$ by $`1`$ at every infinite place. At every finite place fixed by conjugation, $`\upsilon_f`$ takes the value $`-1`$ on the local idele of the chosen uniformizer. The element $`j`$ satisfies $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. At each finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the element $`\exp(m_w)`$ of the value group, the exponent $`m_w`$ written multiplicatively, where $`m_w`$ is the multiplicity of $`w`$ in the different ideal of $`E/\mathbb Q`$.

Let $`n`$ be a finite index set, let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism, and let $`g\in G_f(E,n)`$. Here $`G_f(E,n)`$ consists of the invertible $`n\times n`$ matrices over the finite adele ring $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_n`$, with $`g^*`$ the conjugate transpose for the CM involution. Write $`\Delta_f(g)`$ for the [finite multiplier](grh_fin_multiplier.md) of $`g`$, the multiplier of the underlying invertible matrix. It is given by $`\chi_f(\det u_g)=\upsilon_f(\det u_g)|\det u_g|_f^{-1/2}`$ for the [chosen saturating matrix](grh_saturating_elem.md) $`u_g`$, an invertible matrix with $`u_g`$ and $`gu_g`$ integral and $`Lu_g+M(gu_g)=I_n`$ for integral matrices $`L,M`$. Here $`|\cdot|_f`$ is the product of the local factors of the [idele norm](grh_chi_adelic.md) over the finite places. Here $`|\cdot|_f`$ is the product of the local factors of the [idele norm](grh_chi_adelic.md) over the finite places.

We write $`\delta_\sigma(g)`$ for the complex number

```math
\delta_\sigma(g)=\frac{\sigma\bigl(\Delta_f(g)\bigr)}{\Delta_f(g)}.
```

With the convention $`z/0=0`$ for complex division, the formula gives $`0`$ if the denominator is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Reciprocity/SemilinearWeilLaw.lean#L18-L18)

```lean
/-- The ratio σ(Δ(g))/Δ(g) for a finite unitary point g, with Δ = `finMultiplier`. -/
noncomputable def multiplierRatio := σ (finMultiplier g) / finMultiplier g
```
