---
type: lemma
title: "Joint moderate growth of a theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_exists_rat_norm_le_height]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_space_height, grh_theta_kernel_swap, grh_space_gamma]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.moderate_growth"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "56-62"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, with [adelic unitary groups](../definitions/grh_g.md) $`G(E,s)`$ and $`G(E,t)`$. Let $`X`$ be a complex Banach space and let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md) with representation $`\omega_K`$ and functional $`\theta`$. Then there exist $`C\in\mathbb R`$ and $`A\in\mathbb N`$ such that for every $`g\in G(E,s)`$, every $`h\in G(E,t)`$ and every $`\phi\in X`$,

```math
\bigl|\theta\bigl(\omega_K(g,h)\phi\bigr)\bigr|\le C\,\|\phi\|\,\bigl(\mathrm{ht}_S(g)\,\mathrm{ht}_T(h)\bigr)^A,
```

where $`\mathrm{ht}_S`$ and $`\mathrm{ht}_T`$ are the [heights](../definitions/grh_space_height.md) attached to $`S`$ and $`T`$.

## Proof

The idea: a polynomial bound is already known for the operator norm of $`\omega_K`$ at a suitable rational translate, separately in each group variable. Rational invariance of the scalar kernel lets us pass to these translates in both variables at once, and the two operator bounds multiply.

Write $`\Gamma_S\le G(E,s)`$ and $`\Gamma_T\le G(E,t)`$ for the [images of the rational unitary groups](../definitions/grh_space_gamma.md), and write $`\|\cdot\|`$ for the norm of $`X`$ and for operator norms (on $`\mathcal L_{\mathbb C}(X,X)`$, and on the dual space for $`\theta`$).

**Claim 1 (the swapped kernel).** Define $`\omega'\colon G(E,t)\times G(E,s)\to\mathcal L_{\mathbb C}(X,X)`$ by $`\omega'(h,g)=\omega_K(g,h)`$. Then $`K^{\mathrm{swap}}=(\omega',\theta)`$ is a theta kernel in $`\mathcal K^{T,S}(X)`$; this is the [swapped kernel](../definitions/grh_theta_kernel_swap.md).

*Proof.* We check the four requirements of a [theta kernel](../definitions/grh_theta_kernel.md). (1) Let $`\sigma\colon G(E,t)\times G(E,s)\to G(E,s)\times G(E,t)`$, $`(h,g)\mapsto(g,h)`$. It is a group isomorphism, since multiplication in a product group is componentwise. Then $`\omega'=\omega_K\circ\sigma`$ is a composite of monoid homomorphisms, hence a monoid homomorphism. (2) $`\theta`$ is unchanged, so it is a continuous complex-linear functional. (3) The evaluation map $`((h,g),\phi)\mapsto\omega'(h,g)\phi=\omega_K(g,h)\phi`$ is the jointly continuous evaluation map of $`K`$ composed with the continuous map $`((h,g),\phi)\mapsto((g,h),\phi)`$. So it is continuous. (4) Let $`\eta\in\Gamma_T`$, $`\gamma\in\Gamma_S`$, $`h\in G(E,t)`$, $`g\in G(E,s)`$ and $`\phi\in X`$. By requirement 4 for $`K`$, applied to $`\gamma,\eta,g,h,\phi`$,
```math
\theta\bigl(\omega'(\eta h,\gamma g)\phi\bigr)=\theta\bigl(\omega_K(\gamma g,\eta h)\phi\bigr)=\theta\bigl(\omega_K(g,h)\phi\bigr)=\theta\bigl(\omega'(h,g)\phi\bigr).
```
The roles of the two spaces are exchanged: $`K^{\mathrm{swap}}`$ is a kernel for the pair $`(T,S)`$. Its first group is $`G(E,t)`$ with rational subgroup $`\Gamma_T`$, and its second group is $`G(E,s)`$ with rational subgroup $`\Gamma_S`$. $`\square`$

**Claim 2 (operator bounds in each variable, with one exponent).** There is $`A\in\mathbb N`$ with the following two properties.

(a) For every $`g\in G(E,s)`$ there is $`\gamma\in\Gamma_S`$ with $`\|\omega_K(\gamma g,1)\|\le2^A\mathrm{ht}_S(g)^A`$.

(b) For every $`h\in G(E,t)`$ there is $`\delta\in\Gamma_T`$ with $`\|\omega_K(1,\delta h)\|\le2^A\mathrm{ht}_T(h)^A`$.

*Proof.* Apply the [polynomial operator bound at a rational translate](grh_exists_rat_norm_le_height.md) to the kernel $`K^{\mathrm{swap}}\in\mathcal K^{T,S}(X)`$ of Claim 1, with fixed element $`g_0=1\in G(E,t)`$. The space whose height and rational subgroup appear in that lemma is the second space of the pair, here $`S`$, with group $`G(E,s)`$. The lemma gives $`a_1\in\mathbb N`$ such that for every $`a\ge a_1`$ and every $`g\in G(E,s)`$ there is $`\gamma\in\Gamma_S`$ with $`\|\omega'(1,\gamma g)\|\le2^a\mathrm{ht}_S(g)^a`$. Here $`\omega'(1,\gamma g)=\omega_K(\gamma g,1)`$.

Apply the same lemma to $`K\in\mathcal K^{S,T}(X)`$ itself, with $`g_0=1\in G(E,s)`$. The second space is $`T`$. The lemma gives $`a_2\in\mathbb N`$ such that for every $`a\ge a_2`$ and every $`h\in G(E,t)`$ there is $`\delta\in\Gamma_T`$ with $`\|\omega_K(1,\delta h)\|\le2^a\mathrm{ht}_T(h)^a`$.

Put $`A=\max(a_1,a_2)\in\mathbb N`$. Then $`A\ge a_1`$ and $`A\ge a_2`$, so both conclusions hold with $`a=A`$. $`\square`$

Fix $`A`$ as in Claim 2 and put $`C=\|\theta\|\,4^A\in\mathbb R`$. These constants do not depend on $`g`$, $`h`$ or $`\phi`$. Now let $`g\in G(E,s)`$, $`h\in G(E,t)`$ and $`\phi\in X`$ be arbitrary. Choose $`\gamma\in\Gamma_S`$ for $`g`$ as in Claim 2(a) and $`\delta\in\Gamma_T`$ for $`h`$ as in Claim 2(b).

**Claim 3 (passing to the rational translates).** With $`P=\omega_K(\gamma g,1)`$ and $`Q=\omega_K(1,\delta h)`$,
```math
\theta\bigl(\omega_K(g,h)\phi\bigr)=\theta\bigl(P(Q\phi)\bigr).
```

*Proof.* Requirement 4 of a theta kernel, applied to $`\gamma\in\Gamma_S`$, $`\delta\in\Gamma_T`$ and $`g,h,\phi`$, gives $`\theta(\omega_K(\gamma g,\delta h)\phi)=\theta(\omega_K(g,h)\phi)`$. In the product group, $`(\gamma g,\delta h)=(\gamma g,1)\,(1,\delta h)`$. Since $`\omega_K`$ is a monoid homomorphism into operators under composition (requirement 1), $`\omega_K(\gamma g,\delta h)=P\circ Q`$, so $`\omega_K(\gamma g,\delta h)\phi=P(Q\phi)`$. $`\square`$

**Conclusion.** For a continuous linear map $`L`$ between normed spaces and a vector $`v`$ we have $`\|Lv\|\le\|L\|\,\|v\|`$, by definition of the operator norm. Applying this to $`\theta`$, then to $`P`$, then to $`Q`$, Claim 3 gives
```math
\bigl|\theta\bigl(\omega_K(g,h)\phi\bigr)\bigr|=\bigl|\theta(P(Q\phi))\bigr|\le\|\theta\|\,\|P(Q\phi)\|\le\|\theta\|\,\|P\|\,\|Q\phi\|\le\|\theta\|\,\|P\|\,\|Q\|\,\|\phi\|,
```
where each step multiplies an inequality by a nonnegative number ($`\|\theta\|\ge0`$, $`\|P\|\ge0`$). By Claim 2 we have $`0\le\|P\|\le2^A\mathrm{ht}_S(g)^A`$ and $`0\le\|Q\|\le2^A\mathrm{ht}_T(h)^A`$. In particular both upper bounds are nonnegative, so the two inequalities can be multiplied: $`\|P\|\,\|Q\|\le2^A\mathrm{ht}_S(g)^A\cdot2^A\mathrm{ht}_T(h)^A`$. Multiplying by $`\|\theta\|\,\|\phi\|\ge0`$ and regrouping with commutativity of real multiplication and $`2^A\cdot2^A=4^A`$, $`\mathrm{ht}_S(g)^A\mathrm{ht}_T(h)^A=(\mathrm{ht}_S(g)\mathrm{ht}_T(h))^A`$, we obtain
```math
\bigl|\theta\bigl(\omega_K(g,h)\phi\bigr)\bigr|\le\|\theta\|\,4^A\,\|\phi\|\,\bigl(\mathrm{ht}_S(g)\mathrm{ht}_T(h)\bigr)^A=C\,\|\phi\|\,\bigl(\mathrm{ht}_S(g)\mathrm{ht}_T(h)\bigr)^A.
```
Since $`g`$, $`h`$ and $`\phi`$ were arbitrary and $`C`$, $`A`$ were fixed beforehand, this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L56-L62)

```lean
/-- Moderate growth of a theta kernel for S, T on a Banach space X: there are a real C and a
natural number A with |θ(ω(g, h)φ)| ≤ C‖φ‖(ht(g)·ht(h))^A for all g, h and all φ in X.

Known result: Theta kernels of unitary dual pairs: functoriality, seesaw, growth, rapid decay. -/
lemma moderate_growth : ∃ C A, ∀ g h φ, ‖K.θ (K.ω (g, h) φ)‖ ≤
  C * ‖φ‖ * (S.height g * T.height h) ^ A := by
  choose A a _ _ b using
    ((K.swap.exists_rat_norm_le_height 1).and (K.exists_rat_norm_le_height 1)).exists
  choose _ _ a using a
  exact ⟨_ * (2 * 2) ^ A, _, fun g h φ ↦ by simpa [*, mul_right_comm, K.4] using
    (K.θ.le_opNorm_of_le ((_ ∘L _).le_of_opNorm_le (norm_mul_le_of_le (a g) (b h)) φ))⟩
```
