---
type: definition
title: "Tame exponent of a Galois automorphism"
status: draft
depends_on: []
uses_definitions: [grh_inertia_group, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameExponent"
  module: "Lib.GaloisRep.LocalGlobal.TameExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/TameExponent.lean"
  lines: "21-23"
  statement_hash: "b56ac35fc1ce"
  proof_hash: "0212ed38e21f"
---

## Statement

Let $`\Omega`$ be a fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a number field with a chosen embedding $`\iota:E\hookrightarrow\Omega`$. Let $`w`$ be a finite place of $`E`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$. Write $`k_w`$ for the residue field of the completion of $`E`$ at $`w`$, and set $`q_w=|k_w|`$, the residue field cardinality. Let $`A`$ be a valuation subring of $`\Omega`$ with multiplicative valuation $`v_A`$ and maximal ideal $`\mathfrak m_A`$. Let $`K`$ be a field with a $`k_w`$-algebra structure, let $`T:K\to\mathbb C`$ be a multiplicative character, and fix $`f\in\mathbb N`$, $`s\in\mathrm{Gal}(\Omega/E)`$, and $`a\in\mathbb N`$. Put $`Q=q_w^f`$.

We say that $`a`$ is a tame exponent of $`s`$ at $`A`$ (for $`T`$ and $`f`$) if all of the following conditions hold.

- The valuation subring $`A`$ lies over $`w`$. For every $`x\in\mathcal O_E`$, one has $`v_A(\iota(x))<1`$ if and only if $`x\in w`$.
- One has $`f\ne0`$.
- The automorphism $`s`$ lies in the inertia group $`I_A`$ at $`A`$. That is, $`s(A)=A`$ and $`s(x)-x\in\mathfrak m_A`$ for every $`x\in A`$.
- There exist a unital ring homomorphism $`\varphi:\mathcal O_\Omega\to K`$ and elements $`\varpi\in E`$, $`z\in\Omega`$, and $`t\in\mathcal O_\Omega`$ satisfying all of the following conditions.
  - The centre $`\mathfrak m_A\cap\mathcal O_\Omega`$ of $`A`$, the pullback of $`\mathfrak m_A`$ along $`\mathcal O_\Omega\hookrightarrow A`$, is contained in $`\ker\varphi`$. Here $`\mathcal O_\Omega`$ is the ring of integers of $`\Omega`$.
  - For every $`x\in\mathcal O_E`$, $`\varphi(\iota(x))`$ equals the image in $`K`$ of the canonical residue of $`x`$ in $`k_w`$.
  - The element $`\varpi`$ is a uniformizer for the restricted valuation on $`E`$. Explicitly, for every $`x\in E`$, one has $`v_A(\iota(x))<1`$ if and only if $`v_A(\iota(x))\le v_A(\iota(\varpi))`$.
  - The witness equations are

    $`\displaystyle z^{Q-1}=\iota(\varpi),\qquad t=\frac{s(z)}{z},\qquad T(\varphi(t))=\left(\exp\!\left(\frac{2\pi\mathrm i}{Q-1}\right)\right)^a.`$

In the middle equation, $`t`$ is viewed in $`\Omega`$, and division in $`\Omega`$ gives $`0`$ when $`z=0`$. The exponent on $`z`$ uses natural-number subtraction, which truncates at zero. Since $`q_w\ge2`$ and $`f\ne0`$, one has $`Q>1`$, and the complex denominator equals the image of the positive integer $`Q-1`$ in $`\mathbb C`$. In the complex exponential, $`\pi`$ is the usual real constant viewed in $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/TameExponent.lean#L21-L23)

```lean
/-- With Q = q_w^f > 1: s lies in inertia at A and T(residue in K of sz/z) = exp(2πi/(Q−1))^a,
for some z with z^{Q−1} in E a uniformiser. -/
def IsTameExponent := IsPlaceOver A w ∧ f ≠ 0 ∧ s ∈ inertiaGroup _ A ∧ ∃ (φ : 𝓞 Ω →+* K) (π : E)
  (z : Ω) (t : 𝓞 Ω), centrePrime Ω A ≤ ker φ ∧ (∀ x : 𝓞 E, φ x = (x : ResField w)) ∧ IsUniformiser A
  π ∧ z ^ (w.q ^ f - 1) = π ∧ t = s z / z ∧ T (φ t) = .exp (2 * Real.pi * .I / (w.q ^ f - 1 :)) ^ a
```
