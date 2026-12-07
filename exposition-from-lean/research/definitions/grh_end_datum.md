---
type: definition
title: "Scaled vacuum datum for a terminal-row grid edge"
status: draft
depends_on: [grh_vacuum_scale, grh_end_index, grh_vacuum_datum, grh_std_space_2, grh_row_edge, grh_grid_modulus, grh_node_index, grh_grid_index, grh_name, grh_schrodinger_comb, grh_heisenberg_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endDatum"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "227-228"
  statement_hash: "ed06e8a6cb6d"
  proof_hash: "0fe36b6e2952"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`\vartheta`$ an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`E`$ be the CM field of $`D`$, let $`\mathfrak m=\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, the modulus of $`D`$ attached to $`\vartheta`$ with the exponent $`b_1`$ of $`D`$, and put $`R=\mathcal O_E/\mathfrak m`$, where $`\mathfrak m`$ also denotes the underlying ideal. Let $`S`$ be an edge tuple for $`\vartheta`$. Thus for every ordered pair of nodes $`e=(p,q)`$, the matrix $`S(e)`$ has rows indexed by the [basis index set](grh_node_index.md) $`I_q`$ and columns indexed by $`I_p`$, with entries in $`R`$.

For $`z\in\{\mathrm{false},\mathrm{true}\}`$ and any $`j\in\mathbb N`$, set $`e=((z,j,m),(z,j+1,m))`$, the [row edge](grh_row_edge.md) at $`(z,j,m)`$, $`I=I_z(j,m)`$, and $`I'=I_z(j+1,m)`$. These are the basis index sets of the source and target nodes, respectively, where $`I_z(a,m)`$ is the [index set of the terminal grid node](grh_end_index.md) $`(z,a,m)`$, that is, the [index set](grh_grid_index.md) of that grid node. Let $`U`$ and $`T`$ be the [standard definite Hermitian spaces](grh_std_space_2.md) over $`E`$ on $`I`$ and $`I'`$ with identity Gram matrices and identity adelic frames. Write $`W=\mathrm{Hom}(U,T)`$ for the resulting Hermitian Hom space, indexed by $`I'\times I`$.

Let $`\Psi\colon\mathrm{Mat}_{I'\times I}(R)\to\mathbb C`$ take the value $`1`$ at $`S(e)`$ and $`0`$ at every other matrix. Lift $`\Psi`$ to a function $`\widetilde\Psi`$ on finite adelic vectors indexed by $`I'\times I`$. If every entry is integral at all finite places dividing $`\mathfrak m`$, reduce the entries at those places modulo $`\mathfrak m`$, arrange them as a matrix with the target index first, and apply $`\Psi`$. Otherwise set $`\widetilde\Psi=0`$. Let $`v_W`$ be the vacuum vector of $`W`$, and write $`\mathcal N_A(f)`$ for the [naming operator](grh_name.md) on the Weil model of $`W`$ attached to a function $`f`$ on finite adelic vectors and a set $`A`$ of finite places. The operation uses the fixed chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_A`$ to assign coefficients to $`f`$ and then applies the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm{H}}_{W,A}`$ to those coefficients.

Let $`\kappa_0=c_{\mathrm{vac}}`$ be the [vacuum scaling factor](grh_vacuum_scale.md), the complex scalar selected from the first existential statement in [the existence of uniform vacuum bounds and a generator with conjugate jets](../assets/grh_exists_is_jet_conjugate_generator.md), at the exponent $`s`$ of $`D`$ and for the rank-one standard space, using the witnesses selected in that theorem. We write $`d^{\mathrm{end}}_{z,j}(S)`$ for the edge datum, the vector
```math
d^{\mathrm{end}}_{z,j}(S)
=\kappa_0^{\lvert I'\times I\rvert}\,\mathcal N_{\mathrm{places}(\mathfrak m)}(\widetilde\Psi)\,v_W
\in\mathcal W_f(W).
```
Here $`\mathrm{places}(\mathfrak m)`$ is the set of finite places dividing $`\mathfrak m`$, and $`\mathcal W_f(W)`$ is the complex span of the finite Heisenberg translates of $`v_W`$. The exponent is the product of the two endpoint ranks. As an element of that subspace, the datum consists of the displayed vector together with its membership in $`\mathcal W_f(W)`$, supplied by the fact that [the naming operator preserves the finite part](../assets/grh_name_mem_finite_part.md), applied to the named vacuum, and closure under complex scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L227-L228)

```lean
/-- The datum of the lift from node (j, m) to (j+1, m): the indicator of the matrix of S on that
edge, on κ₀^(nn′)·vacuum, n, n′ the ranks, κ₀ = `Parameters.vacuumScale`. -/
def endDatum j := P.vacuumScale D.s ^ Fintype.card (D.EndIndex z j.succ × D.EndIndex z j) •
  vacuumDatum (stdSpace ..) (stdSpace ..) _ (Pi.single (S (rowEdge z j D.m)) 1)
```
