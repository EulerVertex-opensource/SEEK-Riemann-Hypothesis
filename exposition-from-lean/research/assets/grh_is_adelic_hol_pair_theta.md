---
type: lemma
title: "Adelic holomorphicity of the paired theta function of a holomorphic Fock vector"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_integrated]
uses_definitions: [grh_weil_data, grh_has_weight, grh_holomorphic_data, grh_is_adelic_hol, grh_pair_theta, grh_integrated, grh_pair_weil, grh_aut_char, grh_cm_type_2, grh_fin_place, grh_is_hol_of_weight, grh_pair_fock, grh_real_pair_weil, grh_space_2, grh_space_hom, grh_space_theta, grh_u1d4ae]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "isAdelicHol_pairTheta"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "80-84"
  statement_hash: "e64a6280c7ba"
  proof_hash: "f0815eb6fa52"
---

## Statement

Let $`E`$ be a field equipped with a [CM type structure](../definitions/grh_cm_type_2.md) and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. Write $`V^\infty(E)`$ for the set of infinite places of $`E`$ and fix
```math
o:n\to\mathbb Z,\qquad u:V^\infty(E)\to(n\to\mathbb Z),\qquad \gamma,e:V^\infty(E)\to\mathbb Z.
```
Let $`a,b\in\widehat{[U(1)]}(E)`$ be [automorphic characters](../definitions/grh_aut_char.md). For each [finite place](../definitions/grh_fin_place.md) $`w`$, let $`\varphi_w`$ and $`\psi_w`$ be complex-valued multiplicative characters of its residue field $`\kappa(w)`$. Assume that $`a`$ has [weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame residue characters $`\varphi`$ and that $`b`$ has weight $`e`$ with tame residue characters $`\psi`$.

Write $`H=\mathrm{Hom}_S(T)`$ for the [Hermitian Hom space](../definitions/grh_space_hom.md), $`\mathcal F=\mathcal F_{s,s'}`$ for the [paired Fock space](../definitions/grh_pair_fock.md) over $`E`$, and $`\Omega=\omega^{\infty,\mathrm{pair}}(\gamma,e)`$ for the [determinant-twisted archimedean Weil representation of the pair](../definitions/grh_real_pair_weil.md). Let $`\rho`$ be the [Weil representation of the pair](../definitions/grh_pair_weil.md) $`(S,T)`$ twisted by the determinant characters from $`a,b`$, and let $`I=I_H^{\mathrm{int}}`$ be the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on the [adelic vacuum model](../definitions/grh_u1d4ae.md) $`\mathcal S(H)`$. Write $`G_\infty(E,s)`$ for the [archimedean unitary group](../definitions/grh_g_inf_2.md). Suppose $`v\in\mathcal F`$ satisfies the following condition. For every continuous complex-linear functional $`\ell:\mathcal F\to\mathbb C`$, the function
```math
x\longmapsto\ell\bigl(\Omega(x,1)v\bigr),\qquad x\in G_\infty(E,s),
```
is [holomorphic of order](../definitions/grh_is_hol_of_weight.md) $`o`$ and weight $`u`$ for $`s`$. This is precisely membership in the [space of holomorphic Fock vectors](../definitions/grh_holomorphic_data.md) $`\mathcal F^{\mathrm{hol}}(s,s',o,u,\gamma,e)`$.

Let $`\theta^{S,T}_{a,b}`$ denote the [paired theta function](../definitions/grh_pair_theta.md), let $`\theta_H`$ denote the [theta functional](../definitions/grh_space_theta.md) of $`H`$, and write $`G(E,s)`$ and $`G(E,s')`$ for the two [adelic unitary groups](../definitions/grh_g.md). Then, for every $`f\in\mathcal S(H)`$ and every $`k\in G(E,s')`$, the function
```math
F(g)=\theta^{S,T}_{a,b}(I(v)f)(g,k)
     =\theta_H\bigl(\rho(g,k)(I(v)f)\bigr),\qquad g\in G(E,s),
```
is [adelically holomorphic of order](../definitions/grh_is_adelic_hol.md) $`o`$ and weight $`u`$. That is, for every $`g\in G(E,s)`$, the function
```math
x\longmapsto F\bigl(g\,\iota(x)\bigr),\qquad x\in G_\infty(E,s),\qquad \iota(x)=(x,1),
```
is holomorphic of order $`o`$ and weight $`u`$ for $`s`$. The finite component of $`\iota(x)`$ is the identity. The auxiliary sign function in the holomorphic weight condition is identically $`1`$, and $`o`$ is an arbitrary integer-valued function on $`n`$.

## Proof

Fix $`f\in\mathcal S(H)`$ and $`k\in G(E,s')`$. To verify adelic holomorphicity, fix an arbitrary $`g\in G(E,s)`$ and define
```math
\ell_g(w)=\theta_H\bigl(\rho(g,k)(I(w)f)\bigr),\qquad w\in\mathcal F.
```
The integrated action $`I`$ makes $`w\mapsto I(w)f`$ continuous and complex-linear. The paired Weil representation $`\rho`$ takes values in continuous complex-linear operators, so $`\rho(g,k)`$ is such an operator. The theta functional $`\theta_H`$ is itself a composition of continuous complex-linear maps. Thus $`\ell_g`$ is the continuous complex-linear functional
```math
\theta_H\circ\rho(g,k)\circ\bigl(w\mapsto I(w)f\bigr).
```
The hypothesis on $`v`$, applied to $`\ell_g`$, says that $`x\mapsto\ell_g(\Omega(x,1)v)`$ is holomorphic of order $`o`$ and weight $`u`$ for $`s`$.

For every $`x\in G_\infty(E,s)`$, apply the [identity for the archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) with the two character-weight hypotheses and with the second archimedean argument equal to the identity. This gives
```math
I\bigl(\Omega(x,1)v\bigr)f
=\rho\bigl(\iota(x),1\bigr)(I(v)f).
```
Consequently,
```math
\begin{aligned}
\ell_g\bigl(\Omega(x,1)v\bigr)
&=\theta_H\!\left(\rho(g,k)\left(\rho(\iota(x),1)(I(v)f)\right)\right)\\
&=\theta_H\!\left(\rho\bigl((g,k)(\iota(x),1)\bigr)(I(v)f)\right)\\
&=\theta_H\!\left(\rho(g\iota(x),k)(I(v)f)\right)\\
&=F(g\iota(x)).
\end{aligned}
```
The second equality uses the [composition law for a monoid representation by bounded linear operators](grh_rep_apply_apply.md). The third uses componentwise multiplication in the product group and $`k\cdot1=k`$. The last follows from the definition of the paired theta function $`\theta^{S,T}_{a,b}`$. Thus $`x\mapsto F(g\iota(x))`$ is holomorphic of order $`o`$ and weight $`u`$ for $`s`$. Since $`g`$ was arbitrary, $`F`$ is adelically holomorphic of order $`o`$ and weight $`u`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L80-L84)

```lean
lemma isAdelicHol_pairTheta {s' : n' → _} [WeilData E] {S T a b φ ψ v f k} [AutChar.HasWeight a γ φ]
    (h : v ∈ holomorphicData s s' o u γ e) [AutChar.HasWeight b e ψ] :
  IsAdelicHol o u (pairTheta S T a b (integrated _ v f) ⟨·, k⟩) := (by
  simpa [← pairWeil_integrated S T a b, rep_apply_apply] using! h <|
    θ _ ∘L pairWeil _ _ a b ⟨·, k⟩ ∘L (integrated _).flip f)
```
