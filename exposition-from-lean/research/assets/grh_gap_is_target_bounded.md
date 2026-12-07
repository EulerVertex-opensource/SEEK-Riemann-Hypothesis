---
type: lemma
title: "Local data with left-invertible Schwartz–Bruhat support are target-bounded"
status: draft
source:
  kind: note
depends_on: [grh_reads_at_is_schwartz_bruhat, grh_pair_theta_decay_of_onto]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_semilocal_field, grh_reads_at_2, grh_is_rapid_datum, grh_local_datum, grh_is_target_bounded, grh_is_schwartz_bruhat_2, grh_pair_weil]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ReadsAt.isTargetBounded"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "81-84"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. Let $`F`$ be a nontrivial [semilocal field](../definitions/grh_semilocal_field.md), let $`A`$ be a set of finite places of $`E`$, and let $`\pi\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism that [reads the components](../definitions/grh_reads_at_2.md) at $`A`$. Let $`v`$ be a [rapid](../definitions/grh_is_rapid_datum.md) element of the archimedean vacuum model of $`\mathrm{Hom}(S,T)`$, and let $`\Psi\colon\mathrm{Mat}_{n',n}(F)\to\mathbb C`$ belong to the Schwartz–Bruhat module of the set of matrices $`M`$ whose transpose $`M^{\mathsf T}`$ has a left inverse. Then the [local datum](../definitions/grh_local_datum.md) $`\varphi_{v,\Psi}`$ is [target-bounded](../definitions/grh_is_target_bounded.md) for $`S`$ and $`T`$.

## Proof

Put $`\Psi_\pi(x)=\Psi\bigl((\pi(x_{ij}))_{i\in n',\,j\in n}\bigr)`$ on $`(\mathbb A_{E,f})^{n'\times n}`$. Since $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`A`$, $`A\cap\overline A=\varnothing`$ and $`\Psi_\pi`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`A`$ by [the transfer of Schwartz–Bruhat functions along](grh_reads_at_is_schwartz_bruhat.md) $`\pi`$. Since $`\Psi`$ lies in the Schwartz–Bruhat module of the set of matrices whose transpose has a left inverse, $`\Psi_\pi(y)\ne0`$ implies that the transpose of $`\pi(\mathrm{vec}^{-1}(y))`$ has a left inverse over $`F`$, and $`F`$ is a nontrivial commutative ring. By the definition of the [local datum](../definitions/grh_local_datum.md), $`\varphi_{v,\Psi}=I_V(v)(\mathcal N_A(\Psi_\pi)\varphi^\circ_V)`$ with $`V=\mathrm{Hom}(S,T)`$.

Apply [the decay of the pair theta kernel](grh_pair_theta_decay_of_onto.md) with $`R=F`$, $`\phi=\pi`$, $`P=A`$, the function $`\Psi_\pi`$, trivial characters, and $`N=0`$. It gives $`B,M\in\mathbb N`$ and $`C\in\mathbb R`$ with $`|\theta^{S,T}_{1,1}(\varphi_{v,\Psi})(g,h)|\le C\|v\|_{(M)}\mathrm{ht}_S(g)^B`$ for all $`g,h`$, since $`\|v\|_{(M)}<\infty`$ because $`v`$ is [rapid](../definitions/grh_is_rapid_datum.md). For arbitrary characters $`\alpha,\beta`$, the [pair Weil representation](../definitions/grh_pair_weil.md) differs from the one with trivial characters by the unimodular scalar $`\alpha(\det h)\beta(\det g)^{-1}`$, so $`|\theta^{S,T}_{\alpha,\beta}(\varphi_{v,\Psi})(g,h)|=|\theta^{S,T}_{1,1}(\varphi_{v,\Psi})(g,h)|`$. Thus $`B`$ and the constant $`C\|v\|_{(M)}`$ satisfy the definition of [target-bounded](../definitions/grh_is_target_bounded.md), uniformly in $`\alpha,\beta,g,h`$.

## Formalization

```lean
lemma ReadsAt.isTargetBounded [Nontrivial F] (hv : IsRapidDatum v) (hφ :
  φ ∈ schwartzBruhat (HasLeftInv ·ᵀ)) : IsTargetBounded S T (localDatum S T v φ r) :=
```
