---
type: lemma
title: "Factorization of the mixed-model inner product"
status: draft
source:
  kind: note
depends_on: [grh_name_schrodinger_comb, grh_data_inner_heisenberg_comb, grh_exists_schrodinger_comb_eq]
uses_definitions: [grh_is_schwartz_bruhat_2, grh_data_inner, grh_name, grh_local_inner, grh_proj_on, grh_weil_data, grh_space_2, grh_vacuum_fn, grh_vacuum_measure, grh_fin_heis_op, grh_schrodinger_comb, grh_heisenberg_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_name"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "103-105"
  statement_hash: "e94eb5da2367"
  proof_hash: "5cb67ead9e61"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`S`$ be a set of finite places of $`E`$ with $`S\cap\bar S=\varnothing`$, where $`\bar S`$ is the conjugate of $`S`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Its data are an $`n\times n`$ matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the adelic image of $`J`$.

Put $`X=(\mathbb A_{E,f})^n`$. For $`T`$ a set of finite places, write $`e_T`$ for the adele that is $`1`$ on $`T`$ and $`0`$ elsewhere. Let $`\Psi,\Psi':X\to\mathbb C`$ be [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. This means that each function $`\Phi`$ among $`\Psi,\Psi'`$ is locally constant, satisfies $`\Phi(e_Su)=\Phi(u)`$ for every $`u\in X`$, and admits a compact set $`C\subseteq X`$ containing $`e_Su`$ whenever $`\Phi(u)\ne0`$.

Write $`\mathcal S(V)`$ for the Banach model of the adelic Heisenberg datum of signs $`s`$ with vacuum the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and measure the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. Write $`\langle\cdot,\cdot\rangle_V`$ for its [adelic integral pairing](../definitions/grh_data_inner.md), conjugate-linear in the first variable. Let $`L=\widehat{\mathcal O}_E^{\,n}`$ and let $`\mu_f`$ be the additive Haar measure on $`X`$ giving $`L`$ mass one. The [local pairing](../definitions/grh_local_inner.md) is

```math
\langle\Psi,\Psi'\rangle_S
=\int_{\{u\in X:\ e_{S^c}u\in L\}}\overline{\Psi(u)}\,\Psi'(u)\,d\mu_f(u).
```

Let $`\mathcal N_S(\Phi)`$ be the operator assigned to $`\Phi`$ by the [naming map](../definitions/grh_name.md) of $`V`$. Let $`P^S_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md), defined as the strong integral with measure $`\mu_f|_L`$ of the family $`y\mapsto \varrho_f(e_{S\cup\bar S}y)`$ of [finite Heisenberg operators](../definitions/grh_fin_heis_op.md). Then for every $`f,f'\in\mathcal S(V)`$,

```math
\big\langle \mathcal N_S(\Psi)f,\,\mathcal N_S(\Psi')f'\big\rangle_V
=\langle\Psi,\Psi'\rangle_S\,\big\langle P^S_Vf,\,P^S_Vf'\big\rangle_V.
```

## Proof

Write $`C^{\mathrm{Sch}}_S`$ for the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) and $`C^{\mathrm H}_{V,S}`$ for the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md). Both take finitely supported complex coefficient families indexed by $`X`$. The first produces a function on $`X`$ and the second produces a continuous linear operator on $`\mathcal S(V)`$.

Apply the [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md) with $`S\cap\bar S=\varnothing`$ and the Schwartz–Bruhat hypothesis on $`\Psi`$. It gives $`\Psi\in\mathrm{range}(C^{\mathrm{Sch}}_S)`$. Apply the same result with the hypothesis on $`\Psi'`$ to obtain $`\Psi'\in\mathrm{range}(C^{\mathrm{Sch}}_S)`$. Choose finitely supported families $`c,c'`$ with $`C^{\mathrm{Sch}}_Sc=\Psi`$ and $`C^{\mathrm{Sch}}_Sc'=\Psi'`$. The fact that [the naming operator of a Schrödinger combination equals the Heisenberg combination](grh_name_schrodinger_comb.md), applied with the same disjointness hypothesis to $`(c,f)`$ and $`(c',f')`$, gives

```math
\mathcal N_S(\Psi)f=C^{\mathrm H}_{V,S}(c)f,\qquad \mathcal N_S(\Psi')f'=C^{\mathrm H}_{V,S}(c')f'.
```

Now apply the [factorization of the pairing of Heisenberg combinations](grh_data_inner_heisenberg_comb.md) to $`c,c',f,f'`$ under the same disjointness hypothesis. It yields

```math
\big\langle C^{\mathrm H}_{V,S}(c)f,\,C^{\mathrm H}_{V,S}(c')f'\big\rangle_V
=\langle C^{\mathrm{Sch}}_Sc,\,C^{\mathrm{Sch}}_Sc'\rangle_S\,\big\langle P^S_Vf,\,P^S_Vf'\big\rangle_V.
```

Substitute the two operator evaluations on the left and the two coefficient representations in the local pairing on the right. This gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L103-L105)

```lean
/-- For S disjoint from its conjugate and Ψ, Ψ′ Schwartz–Bruhat above S, ⟨Ψ ⊗ f, Ψ′ ⊗ f′⟩ equals the
inner product of Ψ and Ψ′ above S times ⟨P^S f, P^S f′⟩. -/
lemma dataInner_name [IsSchwartzBruhat S Ψ'] f f' : V.dataInner (V.name S Ψ f) (V.name S Ψ' f') =
  localInner S Ψ Ψ' * V.dataInner (V.projOn S f) (V.projOn S f') := by grind [name_schrodingerComb,
  dataInner_heisenbergComb, → exists_schrodingerComb_eq, LinearMap.mem_range]
```
