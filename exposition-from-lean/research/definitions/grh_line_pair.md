---
type: definition
title: "Definition (the three line pairs and their Hecke value product)"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_pair, grh_lift_index, grh_data_mu_0, grh_data_chi, grh_data_omega, grh_data_w, grh_data_t, grh_data_k, grh_upsilon_u1, grh_data_twist, grh_is_chosen, grh_l_value_prod, grh_aut_char]
uses_definitions: []
tags: [lean, grh-lean, native]
formal:
  system: lean4
  decl: "Data.linePair"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "43-65"
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md), $`D`$ [admissible data](grh_data_2.md), and $`j`$ in the [lift index set](grh_lift_index.md), so $`1\le j\le m`$. Write $`m`$ for the number of lifts, $`t=5r`$ for [the auxiliary rank parameter](grh_data_t.md), $`k`$ for [the rank](grh_data_k.md), $`w_j(\tau)`$ for [the stage weight](grh_data_w.md) at each [infinite place](grh_data_phi.md) $`\tau`$ of the CM field attached to $`D`$, $`\mu_j^0`$ for [the indexed norm-one character](grh_data_mu_0.md), $`\chi`$ for [the chosen weight-zero character](grh_data_chi.md), $`\omega`$ for [its tame residue family](grh_data_omega.md), and $`\upsilon=\upsilon_{U(1)}`$ for [the restricted splitting character](grh_upsilon_u1.md).

Natural-number subtraction in the following formulas is truncated at zero. Put

```math
n_j=j+\left\lfloor\frac{\max(t-11m-1,0)}2\right\rfloor,
\qquad d_0=7\left\lfloor\frac m2\right\rfloor+\left\lfloor\frac k2\right\rfloor,
\qquad e_{+1}=m,\quad e_{-1}=\left\lfloor\frac m2\right\rfloor.
```

The three line [pairs](grh_data_pair.md) of $`D`$ at $`j`$, indexed by $`\{\varnothing,+1,-1\}`$ (equivalently $`\mathrm{Option}(\mathbb Z^\times)`$), are $`p_i=(\nu_i,c_i,\psi_i,z_i)`$ defined by

```math
\begin{aligned}
\nu_\varnothing&=\mu_j^0\upsilon^{n_j},&
c_\varnothing(\tau)&=\max(w_j(\tau)-n_j,0),&
\psi_\varnothing&=\omega^j,&z_\varnothing&=d_0,\\
\nu_s&=\upsilon^{-e_s}\chi^{sj},&
c_s(\tau)&=e_s,&
\psi_s&=\omega^{sj},&z_s&=e_s\qquad(s\in\{+1,-1\}).
\end{aligned}
```

Products and powers of characters and residue families are pointwise. The exponents $`n_j,j`$ may be viewed as integers; $`-e_s`$ and $`sj`$ are integer exponents. Each residue-field character is extended by zero at zero, as in the pair definition. These formulas specify the pairs selected by the pinned declaration; their pair conditions are the admissible-data construction of that declaration, rather than additional hypotheses in this notation.

For a [twist](grh_data_twist.md) $`\vartheta`$ with underlying character $`\mu_\vartheta`$ and support $`Q_\vartheta`$, put $`\epsilon_\varnothing=\epsilon_{+1}=1`$ and $`\epsilon_{-1}=-1`$. With $`M`$ the set of [chosen places](grh_is_chosen.md), the associated Hecke value product is the notation

```math
J_j(\vartheta)=\prod_{i\in\{\varnothing,+1,-1\}}
\mathcal L\bigl(M\cup Q_\vartheta,(\nu_i\mu_\vartheta^{\epsilon_i})^{-1},z_i\bigr)\in\mathbb C,
```

where $`\mathcal L`$ is the $`L`$-value [product](grh_l_value_prod.md). This is the source's associated product of the three line pairs, with inverse twist only in the negative-sign factor. It introduces no assertion of nonvanishing.

## Formalization

The pinned source defines the two index functions at lines 43–47, the line pairs at lines 49–59, and their associated product at lines 61–65. In particular the product uses the exponent of the sign $`i`$ when $`i`$ is present and exponent $`+1`$ for the unsigned index.

```lean
def Data.eSign {P} (D : Data P) (s : ℤˣ) := ite (s = 1) D.m (D.m / 2)

def Data.heckeCount {P} (D : Data P) := 7 * (D.m / 2) + D.k / 2
```
