---
type: definition
title: "Central action of norm-one finite adeles on algebraic forms"
status: draft
depends_on: [grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "algFormCentralRep"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "151-153"
  statement_hash: "07cd895b8354"
  proof_hash: "46f815844920"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles, with involution $`\nu\mapsto\bar\nu`$ induced by CM conjugation. Put $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$, where $`g^*`$ is the conjugate transpose. Take weights $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$ on the set $`V_E^\infty`$ of infinite places of $`E`$, a subgroup $`J\le G_f`$, and a unital multiplicative map $`\chi:J\to\mathbb C`$.

Let $`W=\mathbb C^{I_{n,\kappa}}`$ be the space of complex coordinate vectors indexed by the set $`I_{n,\kappa}`$ of [families of chosen standard tableaux](grh_weyl_index.md) for $`n`$ and $`\kappa`$. Let $`\Gamma=\{\gamma\in\mathrm{GL}_n(E):\gamma^*\gamma=I_n\}`$, let $`\iota_f:\Gamma\to G_f`$ be the finite adelic map, and let $`\rho^{V}_{\kappa,e}`$ be the [weight representation](grh_weight_rep.md) on $`W`$ for the standard Hermitian space $`V`$. It acts via the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ on the components of $`\gamma`$ at the chosen infinite embeddings. The algebraic forms of weight $`(\kappa,e)`$ are functions $`F:G_f\to W`$ whose stabilizer under right translation is open and for which $`F(\iota_f(\gamma)g)=\rho^{V}_{\kappa,e}(\gamma)F(g)`$ for all $`\gamma\in\Gamma`$ and $`g\in G_f`$. Let $`\mathcal A^{J,\chi}`$ be the complex subspace of these forms satisfying $`F(gj)=\chi(j)F(g)`$ for all $`j\in J`$ and $`g\in G_f`$, the level space of $`J`$ and $`\chi`$.

We write $`\rho^{\mathrm{cen}}_{\kappa,e}`$ for the complex-linear representation of $`\{\nu\in\mathbb A_{E,f}:\bar\nu\nu=1\}`$ on $`\mathcal A^{J,\chi}`$ given by
```math
(\rho^{\mathrm{cen}}_{\kappa,e}(\nu)F)(g)=F\bigl(g(\nu I_n)\bigr).
```
It is obtained by precomposing the right-translation representation $`R_{\kappa,e}`$ with the scalar-matrix homomorphism $`\nu\mapsto\nu\,1_n`$ and restricting to $`\mathcal A^{J,\chi}`$. The scalar matrix commutes with every element of $`J`$, so its right-translation operator preserves the defining $`\chi`$-equivariance.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L151-L153)

```lean
/-- The representation of the norm-one finite adeles, acting by translation by scalar matrices,
on algebraic forms of weight (κ, e) on which J acts through χ. -/
noncomputable def algFormCentralRep {J χ} := subrepresentation ((algFormRep ..).comp (scalarFin n))
    (levelSpace (algFormRep κ e) J χ) fun _ _ ↦
  (map_mem_levelSpace_of_commute · fun _ ↦ (commute_scalarFin _).symm.map _)
```
