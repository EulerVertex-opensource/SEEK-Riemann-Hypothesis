---
type: definition
title: "Abstract theta kernel for a pair of finite adelic unitary groups"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_weyl_index, grh_std_space_2, grh_std_tableau, grh_rank_at, grh_weight_rep, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kernel"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "47-52"
  statement_hash: "f0012af7eeb0"
  proof_hash: "6cf798789b5e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`V_E^\infty`$ for the set of infinite places. Let $`n,n'`$ be finite index sets, let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, and let $`e,e_a:V_E^\infty\to\mathbb Z`$.

For $`m=n,n'`$, write $`U_m(R)`$ for the group of invertible $`m`$-indexed matrices over $`R`$ satisfying $`g^*g=I`$, where $`R`$ is $`E`$ or its finite adele ring $`\mathbb A_{E,f}`$ and $`g^*`$ is conjugate transpose for the respective involution. Put $`G_f(E,m)=U_m(\mathbb A_{E,f})`$, the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), with its finite adelic topology. Let $`\iota_m:U_m(E)\to G_f(E,m)`$, $`\iota_m(\gamma)=\gamma_f`$, be the homomorphism induced by the entrywise map to the finite adeles.

Let $`I_{m,\kappa}`$ be the [Weyl index set](grh_weyl_index.md) and let $`V_m=\mathbb C^{I_{m,\kappa}}`$ be the complex vector space of all functions $`I_{m,\kappa}\to\mathbb C`$. An element of $`I_{m,\kappa}`$ chooses, at each place $`\tau`$, a standard filling in $`\mathcal T^{\mathrm{std}}(m,|m|,\kappa(\tau))`$, the [chosen standard tableaux](grh_std_tableau.md) with row set $`m`$ and [rank](grh_rank_at.md) $`|m|`$ at every place. For a function $`d:V_E^\infty\to\mathbb Z`$, write $`\rho^{I_m}_{\kappa,d}`$ for the [weight representation](grh_weight_rep.md) on $`V_m`$ for the [standard space](grh_std_space_2.md) $`I_m`$, whose Gram matrix and adelic coordinate matrix are both the identity. It acts via the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,d}`$ on the components of a rational unitary matrix at the chosen infinite-place embeddings.

Fix a subgroup $`K\le G_f(E,n)`$ and a complex vector space $`S`$. Give $`H=G_f(E,n)\times G_f(E,n')`$ the product topology. We write $`\mathcal K^{n,n'}_{\kappa,e,e_a}(K,S)`$ for the set of abstract theta kernels with these parameters. An abstract theta kernel $`k`$ consists of the following data, and it is required that the following conditions hold.

1. A complex-linear representation $`\omega`$ of $`H`$ on $`S`$, given by a unital monoid homomorphism $`H\to\mathrm{End}_{\mathbb C}(S)`$ with composition as multiplication.
2. A complex-linear map $`\mathcal J_k:S\to\mathrm{Hom}_{\mathbb C}(V_n,V_{n'})`$, called the jet matrix of $`k`$.
3. It is required that the kernel be equivariant: for every $`\gamma\in U_n(E)`$, every $`\delta\in U_{n'}(E)`$, every $`\Phi\in S`$, and every $`v\in V_n`$, in that order,

   $`\displaystyle \mathcal J_k\bigl(\omega((\iota_n(\gamma),\iota_{n'}(\delta)))\Phi\bigr)\bigl(\rho^{I_n}_{\kappa,e}(\gamma)v\bigr) =\rho^{I_{n'}}_{\kappa,e_a}(\delta)\bigl(\mathcal J_k(\Phi)(v)\bigr).`$

4. It is required that, for every $`\Phi\in S`$, the right stabilizer $`\mathrm{Stab}_R`$ of the function $`g\mapsto\omega(g)\Phi`$ be an open subgroup of $`H`$. This subgroup is

   $`\displaystyle \{k'\in H\mid \forall g\in H,\ \omega(gk')\Phi=\omega(g)\Phi\}.`$

The subgroup $`K`$ is a parameter of the structure, and the data and conditions above do not depend on $`K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L47-L52)

```lean
/-- An abstract theta kernel: a smooth representation ω of G × G' on data S and a linear map
from S to Hom(V, V') equivariant for the rational points Γ × Γ'. -/
structure Kernel (K : Subgroup (Gf E n)) S [AddCommGroup S] [Module ℂ S] where
  ω : Representation ℂ (Gf E n × Gf E n') S
  jetMatrix : S →ₗ[ℂ] (WeylIndex n κ → ℂ) →ₗ[ℂ] WeylIndex n' κ → ℂ
  equivariant γ δ Φ v : jetMatrix (ω (stdEmbFin γ, stdEmbFin δ) Φ) ((stdSpace ..).weightRep κ e γ
    v) = (stdSpace ..).weightRep κ ea δ (jetMatrix Φ v)
  isOpen_stab Φ : (rightStab (ω · Φ)).IsOpen
```
