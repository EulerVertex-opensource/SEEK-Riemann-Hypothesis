---
type: definition
title: "Joint harmonicity for a Fock dual pair"
status: draft
depends_on: [grh_is_match_2, grh_is_joint_highest, grh_lowest_k_type, grh_fock_dual_pair, grh_centred_param, grh_is_matched_pair, grh_osc_rows, grh_fock_dual_pair_swap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsJointHarmonic"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "132-133"
  statement_hash: "dfcd7daf233b"
  proof_hash: "71e97d838cff"
uses_definitions: []
---

## Statement

Let $`R`$ and $`C`$ be finite row and column index sets, let $`\iota`$ be a set of variable indices, and let $`\varepsilon:R\to\mathbb Z^\times`$ and $`\varepsilon':C\to\mathbb Z^\times`$ be sign functions. A [Fock dual pair](grh_fock_dual_pair.md) $`T`$ consists of a sign $`\sigma\in\mathbb Z^\times=\{1,-1\}`$, integers $`\gamma,\gamma'`$, and a bijection $`v_T:R\times C\to\iota`$. Write $`X_{rc}`$ for the variable indexed by $`v_T(r,c)`$. Take integer parameters $`l:R\to\mathbb Z`$ and $`l':C\to\mathbb Z`$ and a polynomial $`\Phi\in\mathbb C[X_i]_{i\in\iota}`$.

We say that $`\Phi`$ is jointly harmonic for $`(T,l,l')`$ if two conditions hold: the parameters $`(l,l')`$ are [matched](grh_is_match_2.md) for $`T`$, and $`\Phi`$ is a [joint highest weight vector](grh_is_joint_highest.md) of the weights $`(\Lambda,\Lambda')`$ defined below.

The matching condition consists of four requirements. Write $`m=|R|`$ and $`n=|C|`$, and put $`\xi_r=l_r-2\gamma+n`$ and $`\xi'_c=l'_c-2\gamma'+m`$ (the [centred parameters](grh_centred_param.md) of $`T`$ and of $`T^{\mathrm{swap}}`$). A row $`r`$ and column $`c`$ are [matched](grh_is_matched_pair.md) when $`\xi_r=-\xi'_c`$ and $`|m-n|<\sigma\varepsilon_r\varepsilon'_c \xi_r`$. Cardinality differences in the matching conditions are taken in $`\mathbb Z`$.

- (Row gap.) $`l`$ is injective, $`l_r+m-1`$ is even for every $`r\in R`$, and for all $`a,b\in R`$ with $`\varepsilon_a\ne\varepsilon_b`$ one has $`|l_a-l_b|\ge 2\cdot500(m+n)^3`$.
- (Column gap.) $`l'`$ is injective, $`l'_c+n-1`$ is even for every $`c\in C`$, and for all $`a,b\in C`$ with $`\varepsilon'_a\ne\varepsilon'_b`$ one has $`|l'_a-l'_b|\ge 2\cdot500(n+m)^3`$.
- (Rows.) For every $`r\in R`$, there exists $`c\in C`$ such that $`r`$ and $`c`$ are matched, or $`|\xi_r|< m-n`$.
- (Columns.) For every $`c\in C`$, there exists $`r\in R`$ such that $`r`$ and $`c`$ are matched, or $`|\xi'_c|< n-m`$.

To specify the weights for the second condition, let $`p:I\to\mathbb Z`$ be either parameter and $`s:I\to\mathbb Z^\times`$ its corresponding sign function. For a relation $`Q`$ on $`I`$, define the integer

```math
D_{p,Q}(i)=\#\{j\in I:Q(i,j),\ p_j< p_i\}-\#\{j\in I:Q(i,j),\ p_i< p_j\}.
```

The [lowest](grh_lowest_k_type.md) $`K`$-type of $`p`$ for the signs $`s`$ is the integer vector

```math
\Lambda(p,s)_i=\left\lfloor\frac{p_i+D_{p,\top}(i)}2\right\rfloor-D_{p,Q_s}(i),\qquad Q_s(i,j)\iff s_i=s_j,
```

where $`\top`$ is the relation that holds for all pairs. Put $`\Lambda=\Lambda(l,\varepsilon)`$ and $`\Lambda'=\Lambda(l',\varepsilon')`$. Write $`E^R_{ab}`$ for the action $`\rho_T(E_{ab})`$ of the matrix unit $`E_{ab}`$ under the [row oscillator action](grh_osc_rows.md) of $`T`$, and $`E^C_{ab}`$ for its action $`\rho_{T^{\mathrm{swap}}}(E_{ab})`$ under that of the [swapped pair](grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$. The swapped data have sign $`-\sigma`$, shifts $`\gamma',\gamma`$ in that order, and variable bijection $`(c,r)\mapsto v_T(r,c)`$.

The joint highest weight condition requires the following five conjuncts, in order.

1. $`\Phi\ne0`$.
2. For every $`a\in C`$, $`E^C_{aa}\Phi=\Lambda'_a\Phi`$, and for all $`a,b\in C`$, if $`\varepsilon'_a=\varepsilon'_b`$ and $`l'_b< l'_a`$, then $`E^C_{ab}\Phi=0`$.
3. For all $`a,b\in R`$ and $`c\in C`$, if $`\varepsilon_a\ne\varepsilon_b`$, then $`\partial_{X_{ac}}\partial_{X_{bc}}\Phi=0`$.
4. For every $`a\in R`$, $`E^R_{aa}\Phi=\Lambda_a\Phi`$, and for all $`a,b\in R`$, if $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$, then $`E^R_{ab}\Phi=0`$.
5. For all $`a,b\in C`$ and $`r\in R`$, if $`\varepsilon'_a\ne\varepsilon'_b`$, then $`\partial_{X_{ra}}\partial_{X_{rb}}\Phi=0`$.

The diagonal weight entries act as complex scalars, and the partial derivatives are formal polynomial derivatives.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L132-L133)

```lean
/-- Joint harmonic: l, l' match and Φ ≠ 0 is highest of weights Λ, Λ' for the row and column
actions and satisfies `IsHarmonic` along columns and along rows. -/
structure IsJointHarmonic extends IsMatch T l l' where
  isJointHighest : T.IsJointHighest l l' Φ l.lowestKType l'.lowestKType
```
