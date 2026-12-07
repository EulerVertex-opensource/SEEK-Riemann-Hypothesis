---
type: definition
title: "Labelling a polynomial at a finite place by tame exponents"
status: draft
depends_on: [grh_the_prime, grh_padic_iso, grh_is_tame_exponent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLabelledAt"
  module: "Lib.GaloisRep.LocalGlobal.TameExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/TameExponent.lean"
  lines: "30-31"
  statement_hash: "4a51644e7efe"
  proof_hash: "1bfa18956094"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a number field with a chosen embedding into $`\Omega`$. Fix a finite place $`w`$ of $`E`$, let $`k_w`$ be the residue field of the completion $`E_w`$, and let $`K`$ be a field with a specified $`k_w`$-algebra structure. Let $`\ell`$ be a [fixed prime](grh_the_prime.md) with a [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Take a valuation subring $`A`$ of $`\Omega`$, a multiplicative character $`T\colon K\to\mathbb C`$, a natural number $`f`$, a predicate $`P`$ on pairs in $`\mathrm{Gal}(\Omega/E)\times\overline{\mathbb Q}_\ell[X]`$, and a polynomial $`c\in k_w[X]`$.

We say that $`c`$ is tamely labelled at $`w`$ for $`P`$ (with respect to $`A`$, $`T`$ and $`f`$) if, for every $`s\in\mathrm{Gal}(\Omega/E)`$ and every $`a\in\mathbb N`$ such that $`a`$ is a [tame exponent](grh_is_tame_exponent.md) of $`s`$ at $`A`$ (for $`T`$ and $`f`$), the following holds:

```math
P\!\left(s,\prod_{x\in\mathcal R_K(c)}\left(X-\iota_\ell\bigl((T^a)(x)\bigr)\right)\right).
```

Here $`\mathcal R_K(c)`$ is the multiset of roots in $`K`$ of the image of $`c`$ under the coefficient map $`k_w\to K`$. Each root contributes a factor with its multiplicity. By convention the zero polynomial has the empty root multiset, and an empty product is $`1`$. The value $`(T^a)(x)`$ is obtained by taking the power in the multiplicative character monoid before evaluating at $`x`$. For $`x\ne 0`$ it equals $`T(x)^a`$, and at $`x=0`$ it is $`0`$, including when $`a=0`$. Each $`\iota_\ell((T^a)(x))`$ is used as a constant polynomial.

In the hypothesis, $`a`$ being a tame exponent of $`s`$ at $`A`$ requires that $`A`$ lie over $`w`$, that $`f\ne 0`$, and that $`s`$ belong to the inertia group $`I_A`$ at $`A`$. Writing $`v_A`$ for the multiplicative valuation of $`A`$, lying over $`w`$ means that $`v_A(y)<1`$ is equivalent to $`y\in w`$ for every $`y\in\mathcal O_E`$, viewed in $`\Omega`$ through the chosen embedding. The inertia group consists of the automorphisms that stabilize $`A`$ and act trivially on its residue field. The hypothesis further requires the existence of a ring homomorphism $`\phi\colon\mathcal O_\Omega\to K`$, an element $`\varpi\in E`$, an element $`z\in\Omega`$, and an element $`t\in\mathcal O_\Omega`$ satisfying all of the following. The centre $`\mathfrak m_A\cap\mathcal O_\Omega`$ of $`A`$ on $`\mathcal O_\Omega`$, consisting of the integers in the maximal ideal of $`A`$, is contained in $`\ker\phi`$. For every $`y\in\mathcal O_E`$, the value $`\phi(y)`$ equals its canonical image under $`\mathcal O_E\to k_w\to K`$. For every $`y\in E`$, one has $`v_A(y)<1`$ if and only if $`v_A(y)\le v_A(\varpi)`$. Finally, writing $`q_w=\#k_w`$ and $`Q=q_w^f`$, the witnesses satisfy

```math
z^{Q-1}=\varpi,\qquad t=\frac{s(z)}{z},\qquad T(\phi(t))=\left(\exp\!\left(\frac{2\pi i}{Q-1}\right)\right)^a.
```

The first two equalities are in $`\Omega`$, using the embeddings of $`E`$ and $`\mathcal O_\Omega`$ into $`\Omega`$. The quotient uses the convention that division by zero gives zero. Since $`q_w\ge 2`$ and $`f\ne 0`$ in the hypothesis, the natural exponent $`Q-1`$ involves no truncation and the complex denominator $`Q-1`$ is nonzero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/TameExponent.lean#L30-L31)

```lean
/-- Whenever `IsTameExponent` relates s to the exponent a, P holds for s and ∏_x (X −
ι(T(x)^a)), over the roots x of c in K with multiplicity. -/
def IsLabelledAt {ℓ} [ThePrime ℓ] [PadicIso ℓ] A T f (P : _ → _ → Prop) (c : (ResField w)[X]) :=
  ∀ ⦃s a⦄, IsTameExponent w A T f s a → P s ((c.aroots K).map fun x ↦ X - C (ιℓ ((T ^ a) x))).prod
```
