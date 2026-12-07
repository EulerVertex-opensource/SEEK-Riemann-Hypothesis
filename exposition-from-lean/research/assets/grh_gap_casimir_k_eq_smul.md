---
type: lemma
title: "The compact Casimir acts on a K-highest vector by the compact Casimir value"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_casimir_k_value]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.casimirK_eq_smul"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "163-165"
---

## Statement

Let $`n`$ be a finite index set, let $`M`$ be a complex vector space, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be signs, let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and let $`\sigma`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`M`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`g`$ for some real $`g`$, and let $`x\in M`$ be a $`K`$-highest [weight vector](../definitions/grh_hc_param_is_k_highest.md) of weight $`\nu\colon n\to\mathbb Z`$ for $`l`$. The compact Casimir endomorphism $`\sigma(\mathrm{Cas}_{\mathfrak k})=\sum_{\substack{a,b\in n\\ \varepsilon_a=\varepsilon_b}}\sigma(e_{ab})\sigma(e_{ba})`$, where $`e_{ab}`$ is the $`(a,b)`$ matrix unit, acts on $`x`$ by the [compact Casimir value](../definitions/grh_casimir_k_value.md).

```math
\sigma(\mathrm{Cas}_{\mathfrak k})\,x=\mathrm{cas}_{\mathfrak k,l}(\nu)\,x.
```

## Proof

Write $`E_{ab}=\sigma(e_{ab})`$. Recall that $`x`$ is $`K`$-highest of weight $`\nu`$ for $`l`$ when $`E_{aa}x=\nu_ax`$ for every $`a`$ and $`E_{ab}x=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$, and that

```math
\sigma(\mathrm{Cas}_{\mathfrak k})=\sum_{\substack{a,b\in n\\ \varepsilon_a=\varepsilon_b}}E_{ab}E_{ba}.
```

The diagonal terms give $`\sum_aE_{aa}^2x=\sum_a\nu_a^2x`$. Since $`l`$ is injective (it has a gap), the off-diagonal terms with $`\varepsilon_a=\varepsilon_b`$ group into the unordered pairs $`\{a,b\}`$ with $`l_b< l_a`$, and such a pair contributes

```math
E_{ab}E_{ba}x+E_{ba}E_{ab}x=[E_{ab},E_{ba}]x+2E_{ba}E_{ab}x=(E_{aa}-E_{bb})x=(\nu_a-\nu_b)x,
```

because $`\sigma`$ preserves commutators, $`[e_{ab},e_{ba}]=e_{aa}-e_{bb}`$, and $`E_{ab}x=0`$. Summing over these pairs, each index $`a`$ contributes $`+\nu_a`$ once for every $`b`$ with $`\varepsilon_b=\varepsilon_a`$ and $`l_b< l_a`$, and $`-\nu_a`$ once for every $`b`$ with $`\varepsilon_b=\varepsilon_a`$ and $`l_a< l_b`$. The off-diagonal part is therefore $`\sum_ad_a\nu_a\,x`$, with $`d_a`$ the signed count in the definition of the [compact Casimir value](../definitions/grh_casimir_k_value.md), and altogether

```math
\sigma(\mathrm{Cas}_{\mathfrak k})\,x=\sum_{a\in n}\nu_a(\nu_a+d_a)\,x=\mathrm{cas}_{\mathfrak k,l}(\nu)\,x.
```

## Formalization

```lean
lemma HCParam.IsKHighest.casimirK_eq_smul [hg : l.HasGap g] (hx : l.IsKHighest σ ν x) : σ.casimirK ε
  x = (l.casimirKValue ν : ℂ) • x :=
```
