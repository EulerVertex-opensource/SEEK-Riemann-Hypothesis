---
type: lemma
title: "Evaluation of the local section on functions supported on primitive matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_local_section, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localSection_of_primitive"
  module: "New.Exchange.BlockPartners"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/BlockPartners.lean"
  lines: "55-58"
  statement_hash: "4fb968cc5080"
  proof_hash: "edff654248f4"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), with underlying commutative ring $`F`$ and distinguished subring $`O`$. Let $`b`$ and $`n`$ be finite index sets, let $`\chi`$ be a multiplicative character of $`F`$ with values in $`\mathbb C`$, and let $`y\in\mathrm{Mat}_{n\times b}(F)`$. Suppose there is an $`L\in\mathrm{Mat}_{b\times n}(F)`$ with $`Ly=I_b`$. Call an $`n\times b`$ matrix primitive over $`O`$ if its entries lie in $`O`$ and it has a left inverse whose entries lie in $`O`$.

Then there exists a $`g\in\mathrm{GL}_b(F)`$ such that $`yg`$ is primitive over $`O`$ and, for every function $`\Psi:\mathrm{Mat}_{n\times b}(F)\to\mathbb C`$ satisfying $`\Psi(x)\ne0\Rightarrow x`$ is primitive over $`O`$ for every $`x\in\mathrm{Mat}_{n\times b}(F)`$, one has

```math
\mathsf L_{\chi,y}(\Psi)=\chi(\det g)\,\Psi(yg),
```

where $`\mathsf L_{\chi,y}`$ is the [local section functional](../definitions/grh_local_section.md).

## Proof

Let $`Q=\mathrm{GL}_b(F)/\mathrm{GL}_b(O)`$ be the coset set, where $`\mathrm{GL}_b(O)`$ is the image of the integral general linear group in $`\mathrm{GL}_b(F)`$. Use the pair consisting of the linear functional $`\ell`$ and the map $`r:Q\to\mathrm{GL}_b(F)`$ chosen from the common coset representatives for primitive matrix products in the definition of $`\mathsf L_{\chi,y}`$. By that theorem and the left-invertibility of $`y`$, there is a unique $`p\in Q`$ such that $`yr(p)`$ is primitive over $`O`$. Set $`g=r(p)`$.

Fix a function $`\Psi`$ satisfying the stated condition and put $`f(h)=\chi(\det h)\Psi(yh)`$ for $`h\in\mathrm{GL}_b(F)`$. If $`f(r(q))\ne0`$ for some $`q\in Q`$, then $`\Psi(yr(q))\ne0`$, since a zero second factor would make the product zero. The condition on $`\Psi`$ makes $`yr(q)`$ primitive over $`O`$, so uniqueness gives $`q=p`$. Thus the singleton $`\{p\}`$ contains every $`q`$ with $`f(r(q))\ne0`$. The finite-sum property of the same chosen pair applies to this singleton. Expanding the definition of $`\mathsf L_{\chi,y}`$ and evaluating the singleton sum gives

```math
\mathsf L_{\chi,y}(\Psi)
=\ell(f)
=\sum_{q\in\{p\}} f(r(q))
=f(r(p))
=\chi(\det g)\,\Psi(yg).
```

The choice of $`g`$ preceded the choice of $`\Psi`$, so it works for every function satisfying the condition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/BlockPartners.lean#L55-L58)

```lean
/-- For left invertible y there is g in GL_b(F) with yg primitive such that `localSection` χ y Ψ =
χ(det g)Ψ(yg) for every Ψ supported on primitive matrices. -/
lemma localSection_of_primitive (hy : HasLeftInv y) : ∃ g : GL b F, IsPrimitiveMatrix O (y * g.1) ∧
  ∀ Ψ, (∀ x, Ψ x ≠ 0 → IsPrimitiveMatrix O x) → localSection χ y Ψ = χ g.1.det * Ψ (y * g.1) :=
  exists_common_coset_reps.choose_spec.elim fun _ ⟨S,
  R⟩ ↦ (R y hy).1.imp' _ fun p ↦ .imp_right (by intros; erw [S {p}] <;> aesop)
```
