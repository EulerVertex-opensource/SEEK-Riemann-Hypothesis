---
type: definition
title: "Injectivity and Frobenius compatibility of an inverse invariant map"
status: draft
depends_on: [grh_h2, grh_ord_rat, grh_cyclic_class, grh_frac_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsClassOfInv"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "72-74"
  statement_hash: "25edcc82b43c"
  proof_hash: "53e2f8311745"
uses_definitions: [grh_is_frob_2]
---

## Statement

Let $`\Gamma`$ be a group equipped with a topology, let $`K`$ and $`\Omega`$ be fields with a $`K`$-algebra structure on $`\Omega`$, and let $`\Gamma`$ act on $`\Omega`$ by ring automorphisms. Let $`A`$ be a valuation subring of $`\Omega`$ with associated multiplicative valuation $`\lvert\cdot\rvert_A`$. Write $`M`$ for $`\Omega^\times`$ written additively and equipped with the discrete topology, and let $`\rho_{\Omega^\times}`$ be the induced $`\mathbb Z`$-linear action on $`M`$. Write $`H^2(\Gamma,M)`$ for the [second continuous cohomology](grh_h2.md): the continuous $`2`$-cocycles for this action modulo the coboundaries of continuous $`1`$-cochains that lie in the cocycle group.

Let $`q_A`$ be the cardinality of the residue field of the valuation subring of $`K`$ induced by $`A`$, with $`q_A=0`$ when that residue field is infinite. For $`r\in\mathbb N`$ and $`\sigma\in\Gamma`$, $`\sigma`$ is an $`r`$-Frobenius at $`A`$ when $`\sigma`$ maps $`A`$ onto itself and $`\lvert\sigma\cdot x-x^r\rvert_A<1`$ for every $`x\in\Omega`$ with $`\lvert x\rvert_A\le 1`$. Here $`x^0=1`$ for every $`x`$. The inertia subgroup $`I_A`$ consists of the elements $`\sigma`$ that are $`1`$-Frobenius at $`A`$.

For $`y\in K`$, write $`\lvert y\rvert_A`$ for the valuation of $`A`$ restricted to $`K`$, that is, the valuation of the image of $`y`$ in $`\Omega`$. A unit $`\pi\in K^\times`$ qualifies as a uniformiser in the order formula if, for every $`y\in K`$, $`\lvert y\rvert_A<1`$ if and only if $`\lvert y\rvert_A\le \lvert\pi\rvert_A`$. The [rational order](grh_ord_rat.md) $`\mathrm{ord}_A\colon M\to\mathbb Q`$ is a chosen additive homomorphism with the following specification for every such $`\pi`$, every $`x\in M`$, every $`m\in\mathbb N`$, and every $`a\in\mathbb Z`$, where $`x^\times`$ denotes the underlying unit of $`\Omega`$.

```math
\lvert x^\times\rvert_A^m=\lvert\pi\rvert_A^a\quad\Longleftrightarrow\quad m\,\mathrm{ord}_A(x)=a.
```

If the specification has no solution, $`\mathrm{ord}_A`$ is an unspecified additive homomorphism $`M\to\mathbb Q`$.

For a continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ with discrete target and a fixed element $`w\in M^\Gamma`$, let $`\delta\chi\cup w`$ denote the [cyclic class](grh_cyclic_class.md) in $`H^2(\Gamma,M)`$ of the cocycle

```math
(g,h)\longmapsto\big\lfloor \{\chi(g)\}+\{\chi(h)\}\big\rfloor\cdot w,
```

where $`\{t\}`$ is the unique [rational representative](grh_frac_rep.md) of $`t`$ in $`[0,1)`$ and the dot denotes integer scalar multiplication in the additive group.

For an additive homomorphism $`b\colon\mathbb Q/\mathbb Z\to H^2(\Gamma,M)`$, we say that $`b`$ is an inverse invariant map at $`A`$ exactly when $`b`$ is injective and the following condition holds. For every continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$, if $`\chi(g)=0`$ for every $`g\in I_A`$, then for every $`\phi\in\Gamma`$, if $`\phi`$ is a $`q_A`$-Frobenius at $`A`$, then for every $`w\in M^\Gamma`$ and every $`n\in\mathbb Z`$,

```math
\mathrm{ord}_A(w)=n\text{ in }\mathbb Q
\quad\Longrightarrow\quad
\delta\chi\cup w=n\cdot b(\chi(\phi)).
```

The order map takes the underlying element of $`M`$ of the invariant $`w`$, and the right-hand side uses integer scalar multiplication in $`H^2(\Gamma,M)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L72-L74)

```lean
/-- Property of an additive b: ℚ/ℤ → H²(Γ, Ω^×): it is injective, and (χ, w) = n·b(χ(φ)) for
unramified χ, Frobenius φ and invariant w of integer order n. -/
def IsClassOfInv (b : QZ →+ H2 (@unitsRep Γ Ω _ _ _)) := (⇑b).Injective ∧ ∀ χ,
  (∀ g ∈ inertiaGroup Γ A, χ.1 g = 0) → ∀ φ, IsFrob A (residueCard K A) φ → ∀ w (n : ℤ),
  ordRat K A w.1 = n → cyclicClass _ χ w = n • b (χ.1 φ)
```
