---
type: definition
title: "Chain of Theta Lifts Between Spaces of Algebraic Forms"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_weyl_index, grh_weight_rep, grh_std_space_2, grh_conj_weyl_rep, grh_alg_form, grh_kernel_lift, grh_class_integral, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chain"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "269-269"
  statement_hash: "95fa0662bf28"
  proof_hash: "60b6edb4ef7c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`\tau`$, of a complex embedding inducing $`\tau`$. Write $`V_E^\infty`$ for its set of infinite places. For each $`i\in\mathbb N`$, let $`n_i`$ be a finite index set and $`S_i`$ a complex vector space. Fix a common weight parameter $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and a family of integer weight parameters $`e_i\colon V_E^\infty\to\mathbb Z`$.

Write $`G_i=G_f(E,n_i)`$ for the [group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible matrices indexed by $`n_i`$ over the finite adeles of $`E`$ satisfying $`g^\dagger g=1`$. Let $`U_i(E)`$ be the corresponding unitary group over $`E`$ for the identity Hermitian form, let $`\iota_i\colon U_i(E)\to G_i`$ be its finite adelic embedding, and let $`\Gamma_i`$ be the image of $`\iota_i`$. Put $`W_i=\mathbb C^{I_{n_i,\kappa}}`$, where $`I_{n_i,\kappa}`$ is the [index set of families of standard fillings](grh_weyl_index.md) over the infinite places with row set $`n_i`$ and multiplicities given by $`\kappa`$. Let $`\rho_i=\rho^{I_{n_i}}_{\kappa,e_i}`$ be the [weight representation](grh_weight_rep.md) for the [standard definite space](grh_std_space_2.md) $`I_{n_i}`$ and weight $`(\kappa,e_i)`$. It acts on $`W_i`$ through the infinite component of the rational embedding and the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e_i}`$. The space $`A_i=\mathcal A^{\mathrm{sm}}_{\kappa,e_i}(n_i)`$ of [algebraic forms](grh_alg_form.md) consists of the functions $`\varphi\colon G_i\to W_i`$ with open right stabilizer and with $`\varphi(\iota_i(\gamma)g)=\rho_i(\gamma)\varphi(g)`$ for every $`\gamma\in U_i(E)`$ and $`g\in G_i`$.

Fix a family of subgroups $`K_i\le G_i`$. For every $`i`$, give a kernel $`k_i`$ from stage $`i`$ to stage $`i+1`$ at level $`K_i`$ on $`S_i`$. Its data are a complex-linear representation $`\omega_i`$ of $`G_i\times G_{i+1}`$ on $`S_i`$ and a complex-linear map $`J_i=\mathcal J_{k_i}\colon S_i\to\mathrm{Hom}_{\mathbb C}(W_i,W_{i+1})`$, the jet matrix of $`k_i`$. The kernel requires that for every $`\gamma\in U_i(E)`$, $`\delta\in U_{i+1}(E)`$, $`s\in S_i`$, and $`v\in W_i`$,

```math
J_i\bigl(\omega_i(\iota_i(\gamma),\iota_{i+1}(\delta))s\bigr)\bigl(\rho_i(\gamma)v\bigr)
=\rho_{i+1}(\delta)\bigl(J_i(s)(v)\bigr).
```

It also requires that for each $`s\in S_i`$, the orbit map $`x\mapsto\omega_i(x)s`$ have open right stabilizer in $`G_i\times G_{i+1}`$. Assume each $`K_i`$ is open in $`G_i`$ and contained in $`K_f(E,n_i)`$, the [stabilizer of the standard integral adelic lattice](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Choose a datum $`\Phi_i\in S_i`$ for every $`i`$.

Let $`L_i=\Theta_{k_i}(\Phi_i)\colon A_i\to A_{i+1}`$ be the [theta lift](grh_kernel_lift.md), the complex-linear map defined, for $`\varphi\in A_i`$ and $`h\in G_{i+1}`$, by

```math
(L_i\varphi)(h)=\int_{\Gamma_i\backslash G_i}f_{i,\varphi,h}(g)\,dg_{K_i},
\qquad f_{i,\varphi,h}(g)=J_i\bigl(\omega_i(g,h)\Phi_i\bigr)\bigl(\varphi(g)\bigr)\quad(g\in G_i).
```

Here $`\int_{\Gamma_i\backslash G_i}\cdot\,dg_{K_i}`$ is the [class integral](grh_class_integral.md) on $`\Gamma_i\backslash G_i`$ with $`K_i`$ of volume one. For an integrand $`f`$, let $`R_f=\{r\in G_i\mid f(gr)=f(g)\text{ for every }g\in G_i\}`$. The defining formula is

```math
\int_{\Gamma_i\backslash G_i}f(g)\,dg_{K_i}
=[K_i:R_f\cap K_i]^{-1}\cdot\Sigma_{\Gamma_i\backslash G_i/(R_f\cap K_i)}(f).
```

The factor is the index of $`R_f\cap K_i`$ in $`K_i`$, taken to be $`0`$ when this index is infinite, viewed in $`\mathbb Q`$ and inverted there, with $`0^{-1}=0`$. It acts by rational scalar multiplication on the [class sum](grh_class_sum.md) $`\Sigma_{\Gamma_i\backslash G_i/(R_f\cap K_i)}(f)`$.

The chain of theta lifts sends the kernel and datum families to the family of complex-linear maps $`C_j\colon A_0\to A_j`$ for $`j\in\mathbb N`$ given by

```math
C_0=\mathrm{id}_{A_0},\qquad C_{j+1}=L_j\circ C_j\quad(j\in\mathbb N).
```

Thus for $`j\ge1`$, $`C_j=L_{j-1}\circ\cdots\circ L_0`$, with $`L_0`$ applied first.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L269-L269)

```lean
/-- The chain of j theta lifts with data Φ_0, …, Φ_{j−1}: the composite linear map from smooth
forms of stage 0 to smooth forms of stage j. -/
def chain := compUpTo (k · |>.lift (Φ _))
```
