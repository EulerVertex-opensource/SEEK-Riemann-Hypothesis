---
type: lemma
title: "Weight bound for nonzero K-highest vectors from the Casimir lower bound"
status: draft
source:
  kind: note
depends_on: [grh_inner_casimir, grh_gap_casimir_k_eq_smul]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_casimir_ge, grh_lowest_k_type, grh_casimir_value]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.casimir_bound"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "174-185"
---

## Statement

Let $`n`$ be a finite index set, let $`H`$ be a complex inner product space, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be signs, let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and let $`\rho`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`H`$ with matrix-unit actions $`E_{ab}`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`g`$ for some real $`g`$ and that $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) for $`l`$. Let $`\nu\colon n\to\mathbb Z`$ and let $`x\ne0`$ be a $`K`$-highest weight vector of weight $`\Lambda+\nu`$ for $`l`$, where $`\Lambda`$ is the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$. Then

```math
0\le\sum_{a\in n}\bigl(|n|^2+\nu_a(\nu_a+l_a)\bigr).
```

## Proof

Put $`N=|n|`$ and $`m=\Lambda+\nu`$. As in the definition of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type, write $`A_a=2\rho_\top(a)`$ and $`C_a=2\rho_{r_\varepsilon}(a)`$ for the signed counts of all indices and of the indices of the same sign, and put $`B_a=A_a-C_a`$, the signed count

```math
B_a=\#\{b:\varepsilon_b\ne\varepsilon_a,\ l_b< l_a\}-\#\{b:\varepsilon_b\ne\varepsilon_a,\ l_a< l_b\}.
```

Since $`l`$ is injective, $`\#\{b:l_b< l_a\}+\#\{b:l_a< l_b\}=N-1`$; hence $`|A_a|\le N-1`$ and $`A_a\equiv N-1\pmod 2`$. By the parity condition of the gap, $`l_a+A_a`$ is even, so the rounding in the definition of $`\Lambda`$ is exact and

```math
2\Lambda_a=l_a+A_a-2C_a=l_a+B_a-C_a.
```

**Splitting the Casimir operator.** Let $`\Omega=\sum_{a,b}E_{ab}E_{ba}`$ be the operator in the definition of [infinitesimal unitarity](../definitions/grh_is_unitary_casimir_ge.md), so that $`\Omega=\rho(\mathrm{Cas}_{\mathfrak k})+\Omega_d`$ with $`\Omega_d=\sum_{\varepsilon_a\ne\varepsilon_b}E_{ab}E_{ba}`$. Let $`S`$ be the set of pairs $`(a,b)`$ with $`\varepsilon_a\ne\varepsilon_b`$ and $`l_b< l_a`$, and $`\Omega_S=\sum_{(a,b)\in S}E_{ab}E_{ba}`$. Since $`l`$ is injective, the pairs of unequal signs are the pairs $`(a,b)`$ and $`(b,a)`$ with $`(a,b)\in S`$, and $`E_{ba}E_{ab}=E_{ab}E_{ba}-E_{aa}+E_{bb}`$ because $`[e_{ab},e_{ba}]=e_{aa}-e_{bb}`$. Hence

```math
\Omega_d=2\Omega_S-\sum_{(a,b)\in S}(E_{aa}-E_{bb})=2\Omega_S-\sum_{a\in n}B_aE_{aa},
```

since $`E_{cc}`$ occurs with coefficient $`-\#\{b:(c,b)\in S\}+\#\{a:(a,c)\in S\}=-B_c`$.

**The estimate.** By [the quadratic form of the Casimir operator of a relation](grh_inner_casimir.md), $`\langle x,\Omega_Sx\rangle=\sum_{(a,b)\in S}\varepsilon_a\varepsilon_b\|E_{ba}x\|^2\le0`$, every sign product being $`-1`$ on $`S`$. The [compact Casimir acts](grh_gap_casimir_k_eq_smul.md) on the $`K`$-highest weight vector $`x`$ by $`\mathrm{cas}_{\mathfrak k,l}(m)=\sum_am_a(m_a+C_a)`$, and $`E_{aa}x=m_ax`$. The Casimir lower bound therefore gives

```math
\mathrm{cas}(l)\|x\|^2\le\mathrm{Re}\langle x,\Omega x\rangle\le\Bigl(\sum_{a\in n}m_a(m_a+C_a-B_a)\Bigr)\|x\|^2.
```

As $`x\ne0`$ we may divide by $`\|x\|^2`$. Put $`\delta_a=C_a-B_a`$, so that $`m_a=\nu_a+(l_a-\delta_a)/2`$ and

```math
m_a(m_a+\delta_a)=\Bigl(m_a+\frac{\delta_a}2\Bigr)^2-\frac{\delta_a^2}4=\nu_a(\nu_a+l_a)+\frac{l_a^2-\delta_a^2}4.
```

Since $`\mathrm{cas}(l)=\frac14\sum_a(l_a^2-A_a^2)`$ by the definition of the [Casimir value](../definitions/grh_casimir_value.md), subtracting yields

```math
0\le\sum_{a\in n}\Bigl(\nu_a(\nu_a+l_a)+\frac{A_a^2-\delta_a^2}4\Bigr)\le\sum_{a\in n}\bigl(N^2+\nu_a(\nu_a+l_a)\bigr),
```

because $`A_a^2-\delta_a^2\le A_a^2\le N^2\le4N^2`$. This is an inequality between integers, as claimed.

## Formalization

```lean
lemma HCParam.IsKHighest.casimir_bound [hg : l.HasGap g] (hw : l.IsKHighest ρ (l.lowestKType + ν) x)
  (o : x ≠ 0) : 0 ≤ ∑ a, (Fintype.card n ^ 2 + ν a * (ν a + l a)) :=
```
