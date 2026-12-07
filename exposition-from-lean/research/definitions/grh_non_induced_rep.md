---
type: definition
title: "Right-translation representation on smooth algebraic forms at the non-induced places"
status: draft
depends_on: [grh_data_stage, grh_conj_embed_gl, grh_is_split_level, grh_last_entry, grh_weyl_index, grh_conj_weyl_rep, grh_diag_point_n, grh_is_split_level_diag_n, grh_pi_places, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_non_induced_places, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nonInducedRep"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "75-76"
  statement_hash: "e9934c4e25ae"
  proof_hash: "2efa9ddf2974"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) for $`P`$. Write $`E`$ for its [CM field](grh_data_e.md) and $`N`$ for its [chosen prime level](grh_data_n_2.md), namely the fixed prime selected for $`D`$ in its prescribed congruence class $`N\equiv 1\pmod{M_\omega^2}`$ and logarithmic window $`\lambda_N\le\log N\le\lambda_N+\sqrt{\log b}`$ (where $`M_\omega=(N_0 d)^{s+6}`$ is the residue-character order parameter, $`\log b`$ is the stored logarithm of the scale $`b`$, and $`\lambda_N`$ is the logarithmic level target of $`D`$). Fix an $`N`$-adic place of $`\mathbb C`$, given by a unital ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$ for this same prime $`N`$. For each infinite place $`\tau`$ of $`E`$, let $`\sigma_\tau\colon E\to\mathbb C`$ be the embedding chosen by the CM type and let $`w_\tau`$ be the finite place of $`E`$ above $`N`$ induced by $`\iota_N\circ\sigma_\tau`$. The set of [non-induced places](grh_non_induced_places.md) above $`N`$ is $`S=\{\overline{w_\tau}:\tau\text{ is an infinite place of }E\}`$, where the bar denotes conjugation of finite places. Assume that $`(S,N)`$ is a [split level](grh_is_split_level.md). This means that $`S`$ is disjoint from its conjugate, each $`w\in S`$ has residue field of order $`N`$ and satisfies $`v_w(N)=\mathrm{exp}(-1)`$ in the multiplicative valuation, and a finite place $`w`$ divides $`N`$ exactly when $`w\in S`$ or $`\bar w\in S`$.

For each $`j\in\mathbb N`$, set $`n_j=k+j(t+1)`$, with $`k`$ and $`t`$ attached to $`D`$, and $`X_j=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$, where $`\mathrm{Fin}(n_j-1)=\{0,\dots,n_j-2\}`$ (truncated subtraction) and $`*`$ indexes the last coordinate. Put $`H_j=\mathrm{GL}_{X_j}(\prod_{w\in S}E_w)`$, where $`E_w`$ is the completion of $`E`$ at $`w`$. Let $`G_j`$ be the finite adelic unitary group of the identity form on $`X_j`$. Its elements are the invertible $`X_j`$-indexed matrices $`g`$ over the finite adeles of $`E`$ with $`g^*g=1`$, where $`g^*`$ denotes conjugate transpose.

The underlying complex vector space is the space $`\mathcal A^{\mathrm{sm}}_j`$ of [smooth algebraic forms at stage](grh_data_stage.md) $`j`$, of weight $`(\kappa,e_j)`$ for the standard identity form, with $`\kappa`$ the weight column multiplicities of $`D`$ and $`e_j`$ the [determinant exponent](grh_last_entry.md). At each infinite place $`\tau`$, $`e_0(\tau)=0`$, and for $`j>0`$ one has $`e_j(\tau)=\lfloor n_{j-1}/2\rfloor-w_j(\tau)`$ with subtraction in $`\mathbb Z`$, where $`w`$ is the weight of $`D`$. The coefficient space $`W_j`$ is the space of complex-valued functions on $`I_{X_j,\kappa}`$, the set of [families of chosen standard tableaux](grh_weyl_index.md) at the infinite places with rows indexed by $`X_j`$ and column multiplicities prescribed by $`\kappa`$. Let $`\rho_j`$ be the representation of the rational unitary group of the identity form on $`W_j`$ obtained by applying the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e_j}`$ of weight $`(\kappa,e_j)`$ to the archimedean components. Then $`\mathcal A^{\mathrm{sm}}_j`$ consists of functions $`F\colon G_j\to W_j`$ with open right stabilizer $`\{a\in G_j:F(ga)=F(g)\text{ for all }g\in G_j\}`$ and satisfying $`F(\gamma_f g)=\rho_j(\gamma)F(g)`$ for every rational unitary element $`\gamma`$ and every $`g\in G_j`$, where $`\gamma_f`$ is the finite adelic image of $`\gamma`$. Vector space operations are pointwise.

Let $`\iota_S\colon H_j\to G_j`$ be the split-level homomorphism, placing each local matrix component at its place in $`S`$. Let $`\pi\in\mathcal O_E`$ be the [chosen algebraic integer](grh_data_pi.md) attached to $`D`$ for this same prime level $`N`$, satisfying $`\pi\overline{\pi}=N`$ in $`\mathcal O_E`$, where the bar denotes complex conjugation on $`\mathcal O_E`$. The conjugating element $`d_{N,j}`$ is the [diagonal finite adelic unitary element](grh_diag_point_n.md) at level $`N`$, the image under $`\iota_S`$ of the [local diagonal matrix](grh_is_split_level_diag_n.md) $`\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})`$, where $`\mathcal P_\pi`$ is the set of [finite places dividing](grh_pi_places.md) $`\pi`$. We write $`\pi^{\mathrm{nonind}}_j`$ for the complex representation of $`H_j`$ on $`\mathcal A^{\mathrm{sm}}_j`$ obtained by pulling back right translation along the [conjugated split-place homomorphism](grh_conj_embed_gl.md) $`h\mapsto d_{N,j}\iota_S(h)d_{N,j}^{-1}`$. Thus for every $`h\in H_j`$, $`F\in\mathcal A^{\mathrm{sm}}_j`$, and $`g\in G_j`$,

```math
(\pi^{\mathrm{nonind}}_j(h)F)(g)=F\bigl(g\,d_{N,j}\iota_S(h)d_{N,j}^{-1}\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L75-L76)

```lean
/-- The representation of the general linear group over ∏_{w∈S} E_w on smooth forms of stage j,
by right translation through the conjugated embedding `Data.conjEmbedGL`. -/
noncomputable abbrev Data.nonInducedRep j :=
  Rep.of (X := D.Stage j) ((smoothFormRep ..).comp (D.conjEmbedGL j))
```
