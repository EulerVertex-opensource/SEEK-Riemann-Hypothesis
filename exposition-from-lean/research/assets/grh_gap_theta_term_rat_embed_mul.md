---
type: lemma
title: "Covariance of the theta kernel term under rational unitary elements"
status: draft
source:
  kind: note
depends_on: [grh_gap_source_term_levi, grh_pair_weil_of_mem_gamma]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_g, grh_theta_term, grh_rat_embed]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.thetaTerm_ratEmbed_mul"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "91-94"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md). Let $`S`$, $`S_0`$ and $`T=(J_T,x_T)`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_0,s_0)`$ and $`(E,n',s')`$, let $`D\in\mathrm{Spl}_p(S,S_0)`$ be a [splitting](../definitions/grh_splitting.md), let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md), and let $`f\in\mathcal S(\mathrm{Hom}(S,T))`$. Write $`\theta^D(x;g,h)`$ for the [theta kernel term](../definitions/grh_theta_term.md) attached to $`T,a,b,f`$. Then for every $`g\in G(E,s)`$, every $`h\in G(E,s')`$ (the [adelic unitary groups](../definitions/grh_g.md)), every rational matrix $`x\in\mathrm{Mat}_{n'\times p}(E)`$ and every $`\gamma\in U(J_T)(E)`$,

```math
\theta^D\bigl(\gamma x;\ g,\ (x_T^{-1}\gamma x_T)\,h\bigr)=\theta^D(x;g,h),
```

where $`\gamma\mapsto x_T^{-1}\gamma x_T`$ is the [rational embedding](../definitions/grh_rat_embed.md) of $`U(J_T)(E)`$ into $`G(E,s')`$.

## Proof

In the notation for [embedded rational unitary subgroups](../definitions/grh_space_gamma.md), write $`\hat\gamma=x_T^{-1}\gamma_{\mathbb A}x_T\in\Gamma_T`$ and $`F=\omega_{a,b}(g,h)f`$, so that by the definition of the [theta kernel term](../definitions/grh_theta_term.md), $`\theta^D(x;g,h)=\theta_{H_0}(F[x_T^{-1}x_{\mathbb A}]_{D,T})`$, with $`H_0=\mathrm{Hom}(S_0,T)`$. Since $`\omega_{a,b}`$ is a representation of $`G(E,s)\times G(E,s')`$, $`\omega_{a,b}(g,\hat\gamma h)f=\omega_{a,b}(1,\hat\gamma)F`$.

Using the [restricted splitting character](../definitions/grh_upsilon_u1.md), put $`a'=a\,\upsilon_{U(1)}^{-|p|}`$, again a character of the norm-one adeles trivial on rational points, so that $`a=a'\upsilon_{U(1)}^{|p|}`$. Since the [Levi homomorphism of the splitting](../definitions/grh_splitting_levi.md) satisfies $`m_D(1,1)=1`$, [the source term along the Levi factor](grh_gap_source_term_levi.md) with $`m=1`$, $`g_0=1`$ gives, for every adelic $`Y`$,

```math
\bigl(\omega_{a,b}(1,\hat\gamma)F\bigr)[Y]_{D,T}=\omega_{a',b}(1,\hat\gamma)\bigl(F[\hat\gamma^{-1}Y]_{D,T}\bigr),
```

the scalar factor being $`1`$. For $`Y=x_T^{-1}(\gamma x)_{\mathbb A}`$ we get $`\hat\gamma^{-1}Y=x_T^{-1}\gamma_{\mathbb A}^{-1}\gamma_{\mathbb A}x_{\mathbb A}=x_T^{-1}x_{\mathbb A}`$. Finally, $`1\in\Gamma_{S_0}`$ and $`\hat\gamma\in\Gamma_T`$, so [the action of rational points on theta values](grh_pair_weil_of_mem_gamma.md), for the pair $`(S_0,T)`$ evaluated at $`0`$, gives $`\theta_{H_0}(\omega_{a',b}(1,\hat\gamma)G)=\theta_{H_0}(G)`$ for every $`G\in\mathcal S(H_0)`$. Combining,

```math
\theta^D(\gamma x;g,\hat\gamma h)=\theta_{H_0}\bigl(F[x_T^{-1}x_{\mathbb A}]_{D,T}\bigr)=\theta^D(x;g,h).
```

## Formalization

```lean
lemma thetaTerm_ratEmbed_mul : (delta% D.thetaTerm T a b f g (γ.1.1 * x)
  (T.ratEmbed γ * h)) = delta% D.thetaTerm T a b f g x h :=
```
