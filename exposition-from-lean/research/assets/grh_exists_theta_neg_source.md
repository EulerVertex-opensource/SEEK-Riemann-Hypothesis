---
type: lemma
title: "A unimodular phase makes the theta value of the negation transport the conjugate theta value"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_theta_omega_map, grh_norm_neg_one_inv, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_space_neg, grh_norm_neg_one_idele, grh_std_map, grh_space_theta, grh_std, grh_space_rat_vectors, grh_space_omega, grh_to_adele_2, grh_hom_signs, grh_norm_neg_one, grh_adelic_sum, grh_real_heis, grh_std_lattice_psi0, grh_std_lattice_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_theta_negSource"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "219-221"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$. Let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$ (Gram matrix $`-J_S`$, signs $`-s`$, frame $`\varepsilon_{\mathbb A}x_S`$ with $`\varepsilon_{\mathbb A}`$ the [chosen idele with finite part of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$). Let $`\theta_{\mathrm{Hom}(S,T)}`$ and $`\theta_{\mathrm{Hom}(S^-,T)}`$ be the [theta functionals](../definitions/grh_space_theta.md) of the [Hom spaces](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ and $`\mathrm{Hom}(S^-,T)`$, and let

```math
N\colon\mathcal S(\mathrm{Hom}(S,T))\to\mathcal S(\mathrm{Hom}(S^-,T)),\qquad (N\varphi)(X)=\overline{\varphi\bigl(\varepsilon_{\mathbb A}^{-1}X\bigr)},
```

be the negation transport, the [semilinear transport](../definitions/grh_std_map.md) for complex conjugation along multiplication of the adelic coordinates by $`\varepsilon_{\mathbb A}^{-1}`$ (identity on the archimedean coordinates and multiplication by $`\varepsilon^{-1}`$ on the finite coordinates).

Then there is a complex number $`c`$ with $`|c|=1`$ such that for every $`f\in\mathcal S(\mathrm{Hom}(S,T))`$,

```math
\theta_{\mathrm{Hom}(S^-,T)}\bigl(c\,Nf\bigr)=\overline{\theta_{\mathrm{Hom}(S,T)}(f)}.
```

## Proof

Write $`H=\mathrm{Hom}(S,T)`$ and $`H^-=\mathrm{Hom}(S^-,T)`$. If $`X_S,X_T`$ are the adelic frames of $`S,T`$, the [Hom-frame formula](../definitions/grh_space_hom.md) gives

```math
X_H=X_T\otimes(X_S^{-1})^{\mathsf T}.
```

The [frame](../definitions/grh_space_neg.md) of $`S^-`$ is $`\varepsilon_{\mathbb A}X_S`$, so the same formula gives

```math
X_{H^-}=\varepsilon_{\mathbb A}^{-1}X_H,
\qquad X_{H^-}^{-1}=\varepsilon_{\mathbb A}X_H^{-1}.
```

Let $`I=n'\times n`$, and let $`\iota:E^I\to\mathbb A_E^I`$ be the [coordinatewise diagonal embedding](../definitions/grh_to_adele_2.md). By the [definition of rational vectors](../definitions/grh_space_rat_vectors.md),

```math
R_H=X_H^{-1}\iota(E^I),\qquad
R_{H^-}=\varepsilon_{\mathbb A}X_H^{-1}\iota(E^I).
```

By the [definition of the Hom space](../definitions/grh_space_hom.md) and the [product sign vector](../definitions/grh_hom_signs.md), $`H`$ has sign function $`s_H=s'\otimes s`$ on $`I`$, while $`H^-`$ has sign function $`s_{H^-}=s'\otimes(-s)=-s_H`$, since $`(s'\otimes(-s))(i,j)=s'(i)(-s(j))=-s'(i)s(j)`$. Let $`\sigma\colon\mathbb C\to\mathbb C`$ be complex conjugation, which is an isometric, involutive unital ring homomorphism, and let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so that $`\varepsilon_{\mathbb A}=((1)_{w\mid\infty},\varepsilon)`$ is the [chosen idele](../definitions/grh_norm_neg_one_idele.md). Write $`V_E^\infty`$ for the set of infinite places of $`E`$. We verify that the maps $`\phi\colon\mathbb A_E^I\to\mathbb A_E^I`$ given by $`\phi(x)=\varepsilon_{\mathbb A}^{-1}x`$, $`\phi_\infty=\mathrm{id}`$ on $`\mathbb C^{V_E^\infty\times I}`$, and $`\phi_f\colon\mathbb A_{E,f}^I\to\mathbb A_{E,f}^I`$ given by $`\phi_f(z)=\varepsilon^{-1}z`$ define an [adelic coordinate change](../definitions/grh_std.md) $`D\in\mathrm{Std}_\sigma(s_H,s_{H^-})`$ from the coordinates for $`H^-`$ to those for $`H`$.

First, $`\phi_\infty=\mathrm{id}`$ is a topological additive isomorphism, and because $`\varepsilon_{\mathbb A}\in\mathbb A_E^\times`$ and $`\varepsilon\in\widehat{\mathcal O}_E^\times\subseteq\mathbb A_{E,f}^\times`$ are units in topological rings, coordinatewise multiplication by $`\varepsilon_{\mathbb A}^{-1}`$ and by $`\varepsilon^{-1}`$ are continuous additive isomorphisms with continuous inverses given by multiplication by $`\varepsilon_{\mathbb A}`$ and by $`\varepsilon`$. We check the six defining conditions of $`\mathrm{Std}_\sigma(s_H,s_{H^-})`$:

1. In the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md), $`\Sigma_t(u,v)_k=\kappa\cdot((u_{w,k})_{w\in V_E^\infty},v_k)`$ uses the same scaling idele $`\kappa`$ for every sign vector $`t`$. Since $`\varepsilon_{\mathbb A}^{-1}=((1)_{w\in V_E^\infty},\varepsilon^{-1})`$ and multiplication in $`\mathbb A_E`$ is commutative and componentwise, $`\phi(\Sigma_{s_{H^-}}(u,v))=\Sigma_{s_H}(\phi_\infty u,\phi_f v)`$ for all $`(u,v)\in\mathbb C^{V_E^\infty\times I}\times\mathbb A_{E,f}^I`$.
2. For $`x,y\in\mathbb C^{V_E^\infty\times I}`$, the bicharacter $`\beta_t`$ of the [real Heisenberg datum](../definitions/grh_real_heis.md) has purely imaginary exponent $`\frac12\sum_{(w,k)\in V_E^\infty\times I}t(k)(\overline{y_{w,k}}x_{w,k}-\overline{x_{w,k}}y_{w,k})`$, whose complex conjugate is its negative. Since $`\phi_\infty=\mathrm{id}`$ and $`s_{H^-}=-s_H`$,

   $`\displaystyle \overline{\beta_{s_H}(\phi_\infty x,\phi_\infty y)} =\overline{\beta_{s_H}(x,y)} =\beta_{-s_H}(x,y) =\beta_{s_{H^-}}(x,y).`$

3. Because $`\phi_\infty=\mathrm{id}`$, the archimedean Gaussian satisfies $`\varphi^\circ_\infty(\phi_\infty x)=\varphi^\circ_\infty(x)`$ for every $`x\in\mathbb C^{V_E^\infty\times I}`$.
4. By [the inverse of the chosen norm-minus-one unit](grh_norm_neg_one_inv.md), $`\varepsilon^{-1}=-\overline{\varepsilon}`$ in $`\mathbb A_{E,f}`$. Since CM conjugation is an involutive ring automorphism of $`\mathbb A_{E,f}`$, $`\overline{\varepsilon^{-1}}=-\varepsilon`$. Because the Weil datum ensures that $`E`$ contains a primitive $`5040`$th root of unity, [the norm identity](grh_star_norm_neg_one_mul_self.md) for $`\varepsilon`$ gives $`\overline{\varepsilon}\varepsilon=-1`$ in $`\mathbb A_{E,f}`$, so $`\overline{\varepsilon^{-1}}\varepsilon^{-1}=(-\varepsilon)(-\overline{\varepsilon})=\overline{\varepsilon}\varepsilon=-1`$. Hence for all $`x,y\in\mathbb A_{E,f}^I`$, the finite Hermitian pairing $`h_I(y,x)=\sum_{k\in I}\overline{y_k}x_k`$ satisfies

   $`\displaystyle h_I(\phi_f y,\phi_f x) =\overline{\varepsilon^{-1}}\varepsilon^{-1}\,h_I(y,x) =-h_I(y,x).`$

   The [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md) $`\psi_0\colon\mathbb A_{E,f}\to\mathbb C`$ takes values on the complex unit circle, so $`\psi_0(-u)=\psi_0(u)^{-1}=\overline{\psi_0(u)}`$ and hence $`\overline{\psi_0(-u)}=\psi_0(u)`$ for every $`u\in\mathbb A_{E,f}`$. Applying this to $`u=\tfrac12 h_I(y,x)`$ gives

   $`\displaystyle \overline{\psi_0\!\left(\tfrac12 h_I(\phi_f y,\phi_f x)\right)} =\overline{\psi_0\!\left(-\tfrac12 h_I(y,x)\right)} =\psi_0\!\left(\tfrac12 h_I(y,x)\right).`$

5. Setting $`y=x`$ in the pairing identity above gives the Hermitian-square condition $`h_I(\phi_f x,\phi_f x)=-h_I(x,x)`$ for every $`x\in\mathbb A_{E,f}^I`$.
6. Since $`\varepsilon\in\widehat{\mathcal O}_E^\times`$, both $`\varepsilon`$ and $`\varepsilon^{-1}`$ belong to the subring $`\widehat{\mathcal O}_E`$. Thus for every $`x\in\mathbb A_{E,f}^I`$ and each $`k\in I`$, $`x_k\in\widehat{\mathcal O}_E`$ implies $`\varepsilon^{-1}x_k\in\widehat{\mathcal O}_E`$, and conversely $`\varepsilon^{-1}x_k\in\widehat{\mathcal O}_E`$ implies $`x_k=\varepsilon(\varepsilon^{-1}x_k)\in\widehat{\mathcal O}_E`$. By definition of the [standard lattice](../definitions/grh_std_lattice_2.md), $`\phi_f(x)\in\widehat{\mathcal O}_E^I`$ if and only if $`x\in\widehat{\mathcal O}_E^I`$.

Thus $`D\in\mathrm{Std}_\sigma(s_H,s_{H^-})`$, and its semilinear transport is the stated map $`N`$. Moreover, $`\phi(x)=\varepsilon_{\mathbb A}^{-1}x\in R_H`$ implies $`x=\varepsilon_{\mathbb A}\phi(x)\in R_{H^-}`$. This checks the rational-vector hypothesis of [the theta comparison under a vacuum-preserving coordinate change](grh_gap_exists_theta_omega_map.md), with $`V=H^-`$, $`V_1=H`$, coordinate change $`D`$, $`\sigma`$ complex conjugation, and group element $`g=1`$ (which acts as the identity on $`\mathbb A_E^I`$). Since the [Weil representation](../definitions/grh_space_omega.md) sends $`1`$ to the identity operator, that theorem supplies a single $`d\in\mathbb C`$, $`|d|=1`$, such that for every $`f\in\mathcal S(H)`$,

```math
\theta_H(f)=d\,\overline{\theta_{H^-}(Nf)}.
```

Conjugate this equality and put $`c=\overline d`$. Then $`|c|=1`$ and, by complex linearity of the [theta functional](../definitions/grh_space_theta.md),

```math
\overline{\theta_H(f)}
=\overline d\,\theta_{H^-}(Nf)
=\theta_{H^-}(c\,Nf)
```

for every $`f`$. This is the required identity, with a scalar independent of $`f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L219-L221)

```lean
lemma exists_theta_negSource : ∃ c : ℂ, ‖c‖ = 1 ∧ ∀ f, (S.neg.hom T).θ (c • negSource.map f) =
    conj ((S.hom T).θ f) := .imp' _ (by aesop) (negSource.exists_theta_omega_map (S.hom T) _ 1 (by
  simp_intro .. [Space.neg]; rwa [← smul_mul, ← T.x.1.mul_smul]))
```

The section variables supply `{E : Type} [Field E] [CMType E] [WeilData E] {n n' : Type} [Fintype n] [Fintype n'] {s : n → ℤˣ} {s' : n' → ℤˣ}` and the explicit spaces `(S : Space E n s) (T : Space E n' s')`. The map `negSource` is defined at line 194 of the same file.
