---
type: lemma
title: "Equivariant maps intertwine the linear Frobenius operators"
status: draft
source:
  kind: note
depends_on: [grh_linear_frob_apply]
uses_definitions: [grh_the_prime, grh_is_pot_crys, grh_linear_frob, grh_dpcris]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "baseChange_linearFrob"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "153-156"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Let $`R`$ and $`R'`$ be commutative $`\mathbb Z_p`$-algebras. Let $`T`$ be an $`R`$-module and $`T'`$ an $`R'`$-module, each also carrying a $`\mathbb Z_p`$-module structure compatible with the scalar towers $`\mathbb Z_p\to R`$ and $`\mathbb Z_p\to R'`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$ and $`\rho'`$ an $`R'`$-linear representation of $`\Gamma`$ on $`T'`$. Write $`B=B_{\mathrm{cris}}`$ (Colmez's $`B_{\max}`$) and take tensor products over $`\mathbb Z_p`$.

Let $`s\in\Gamma`$ and $`m\in\mathbb N`$ be such that $`(j(s),m)`$ is a Weil pair, that is, $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts on its residue field as the $`p^m`$-power map. Assume that $`\rho`$ and $`\rho'`$ are [potentially crystalline](../definitions/grh_is_pot_crys.md). Let $`f\colon T\to T'`$ be a $`\mathbb Z_p`$-linear map for which there is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that

```math
f(\rho(g)x)=\rho'(g)f(x)\qquad\text{for all }x\in T\text{ and all }g\in\{s\}\cup j^{-1}(U).
```

Let $`\beta_{s,m}`$ and $`\beta'_{s,m}`$ be the [linear Frobenius operators](../definitions/grh_linear_frob.md) of $`\rho`$ on $`B\otimes T`$ and of $`\rho'`$ on $`B\otimes T'`$. Then for every $`x\in B\otimes T`$,

```math
(1\otimes f)\bigl(\beta_{s,m}(x)\bigr)=\beta'_{s,m}\bigl((1\otimes f)(x)\bigr),
```

where $`1\otimes f\colon B\otimes T\to B\otimes T'`$ is the $`B`$-linear base change of $`f`$.

## Proof

Put $`V=B\otimes T`$, $`V'=B\otimes T'`$ and $`L=1\otimes f\colon V\to V'`$. This map is well defined because $`f`$ is $`\mathbb Z_p`$-linear, and it sends $`b\otimes t`$ to $`b\otimes f(t)`$. It is $`B`$-linear for the $`B`$-module structures given by multiplication in the first factor, since $`L(c\,b\otimes t)=c\,b\otimes f(t)=c\cdot L(b\otimes t)`$ on pure tensors, and both sides are additive in the tensor. Write $`A_{s,m}`$ and $`A'_{s,m}`$ for the $`\mathbb Z_p`$-linear endomorphisms of $`V`$ and $`V'`$ given on pure tensors by $`b\otimes t\mapsto\varphi^m(j(s)(b))\otimes\rho(s)(t)`$ and $`b\otimes t'\mapsto\varphi^m(j(s)(b))\otimes\rho'(s)(t')`$. These are the operators in the definition of the [linear Frobenius](../definitions/grh_linear_frob.md) for $`\rho`$ and for $`\rho'`$.

**Claim 1 (the two equivariance hypotheses).** There is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that $`f\circ\rho(g)=\rho'(g)\circ f`$ for every $`g\in\Gamma`$ with $`j(g)\in U`$. Moreover $`f\circ\rho(s)=\rho'(s)\circ f`$.

*Proof.* Both statements are part of the hypothesis on $`f`$, which asks for equivariance for all $`g\in\{s\}\cup j^{-1}(U)`$. (In the Lean formulation the hypothesis holds eventually along the supremum of the filter $`\mathrm{nearOne}\Gamma=j^{*}\mathcal N_{G_p}(1)`$ and the principal filter at $`s`$. A property holds eventually along a supremum of filters exactly when it holds eventually along each of them. For $`j^*\mathcal N_{G_p}(1)`$ this means it holds on $`j^{-1}(U)`$ for some neighborhood $`U`$ of $`1`$, and for the principal filter at $`s`$ it means it holds at $`s`$.) $`\square`$

**Claim 2 (base change intertwines tensor actions).** Let $`g\in\Gamma`$ satisfy $`f\circ\rho(g)=\rho'(g)\circ f`$, and let $`\alpha\colon B\to B`$ be a map. Suppose $`P\colon V\to V`$ and $`P'\colon V'\to V'`$ are additive maps with $`P(b\otimes t)=\alpha(b)\otimes\rho(g)(t)`$ and $`P'(b\otimes t')=\alpha(b)\otimes\rho'(g)(t')`$ for all $`b\in B`$, $`t\in T`$, $`t'\in T'`$. Then $`L\circ P=P'\circ L`$.

*Proof.* On a pure tensor,

```math
L(P(b\otimes t))=L(\alpha(b)\otimes\rho(g)(t))=\alpha(b)\otimes f(\rho(g)(t))=\alpha(b)\otimes\rho'(g)(f(t))=P'(b\otimes f(t))=P'(L(b\otimes t)).
```

The maps $`L\circ P`$ and $`P'\circ L`$ are additive, and every element of $`V=B\otimes_{\mathbb Z_p}T`$ is a finite sum of pure tensors. So the two maps agree on all of $`V`$. $`\square`$

**Claim 3 (periods go to periods).** If $`d\in D_{\mathrm{pcris}}(\rho)`$, then $`L(d)\in D_{\mathrm{pcris}}(\rho')`$, where these are the sets of [potentially crystalline periods](../definitions/grh_dpcris.md) of $`\rho`$ and $`\rho'`$.

*Proof.* By definition there is a neighborhood $`U_d`$ of $`1`$ in $`G_p`$ such that $`(j(g)\otimes\rho(g))(d)=d`$ whenever $`j(g)\in U_d`$. Let $`U`$ be as in Claim 1. Then $`U\cap U_d`$ is a neighborhood of $`1`$. Let $`g\in\Gamma`$ with $`j(g)\in U\cap U_d`$. Since $`j(g)\in U`$, $`g`$ satisfies the hypothesis of Claim 2. Apply Claim 2 with $`\alpha`$ the action of $`j(g)`$ on $`B`$, $`P=j(g)\otimes\rho(g)`$ and $`P'=j(g)\otimes\rho'(g)`$. This gives

```math
(j(g)\otimes\rho'(g))(L(d))=L\bigl((j(g)\otimes\rho(g))(d)\bigr)=L(d),
```

where the last step uses $`j(g)\in U_d`$. Hence $`L(d)`$ is fixed by $`j(g)\otimes\rho'(g)`$ for all $`g`$ with $`j(g)`$ in the neighborhood $`U\cap U_d`$, so $`L(d)\in D_{\mathrm{pcris}}(\rho')`$. $`\square`$

**Claim 4 (the identity on periods).** For every $`d\in D_{\mathrm{pcris}}(\rho)`$, $`L(\beta_{s,m}(d))=\beta'_{s,m}(L(d))`$.

*Proof.* The representation $`\rho`$ is potentially crystalline and $`(j(s),m)`$ is a Weil pair. So [the linear Frobenius on periods](grh_linear_frob_apply.md), applied to $`\rho`$ and $`d`$, gives $`\beta_{s,m}(d)=A_{s,m}(d)`$. By Claim 3, $`L(d)\in D_{\mathrm{pcris}}(\rho')`$. The representation $`\rho'`$ is also potentially crystalline, so the same lemma applied to $`\rho'`$ and $`L(d)`$ gives $`\beta'_{s,m}(L(d))=A'_{s,m}(L(d))`$. By Claim 1, $`g=s`$ satisfies the hypothesis of Claim 2. Apply Claim 2 with $`\alpha=\varphi^m\circ j(s)`$, $`P=A_{s,m}`$ and $`P'=A'_{s,m}`$ to get $`L\circ A_{s,m}=A'_{s,m}\circ L`$. Therefore

```math
L(\beta_{s,m}(d))=L(A_{s,m}(d))=A'_{s,m}(L(d))=\beta'_{s,m}(L(d)).\qquad\square
```

**Claim 5 (extension to all of $`V`$).** For every $`x\in V`$, $`L(\beta_{s,m}(x))=\beta'_{s,m}(L(x))`$.

*Proof.* The maps $`\beta_{s,m}\in\mathrm{End}_B(V)`$, $`\beta'_{s,m}\in\mathrm{End}_B(V')`$ and $`L`$ are $`B`$-linear. So $`\Phi=L\circ\beta_{s,m}`$ and $`\Phi'=\beta'_{s,m}\circ L`$ are $`B`$-linear maps $`V\to V'`$, and their agreement set $`E=\{x\in V\mid \Phi(x)=\Phi'(x)\}`$ is the kernel of $`\Phi-\Phi'`$. In particular $`E`$ is a $`B`$-submodule of $`V`$. By Claim 4, $`D_{\mathrm{pcris}}(\rho)\subseteq E`$, so the $`B`$-span of $`D_{\mathrm{pcris}}(\rho)`$ lies in $`E`$. Since $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md), that span is all of $`V`$. Hence $`E=V`$. $`\square`$

Claim 5 is the assertion of the lemma.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L153-L156)

```lean
/-- Let T, T' be potentially crystalline, (j(s), m) a Weil pair, f: T → T' Z_p-linear and
equivariant for s and for all g near 1. Then 1⊗f: B⊗T → B⊗T' intertwines the operators
β_{s,m} of T and T'. -/
lemma baseChange_linearFrob (h' : IsPotCrys ρ') (f : T →ₗ[_] _) (hf : ∀ᶠ g in nearOne Γ ⊔ pure s,
  ∀ x, f (ρ g x) = ρ' g (f x)) x : f.baseChange _ (linearFrob ρ s m x) = linearFrob ρ' s m
  (f.baseChange _ x) := by induction eq_top_iff'.1 h x using span_induction <;> simp_all
  [fixedPeriods.map hf.1, tensorAction_periodTensorMap hf.2, baseChange_eq_periodTensorMap]
```

In this section the variables `(h : IsPotCrys ρ)` and `(hs : IsWeilPair (𝒥.toGp s) m)` are included as hypotheses.
