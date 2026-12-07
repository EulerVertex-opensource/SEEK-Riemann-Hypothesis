---
type: definition
title: "Inducing a place and identifying its decomposition group"
status: draft
depends_on: [grh_is_completion_group]
uses_definitions: [grh_closure_place, grh_int_qp_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "InducesPlace"
  module: "Lib.ClassField.Places.PadicDecomposition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/PadicDecomposition.lean"
  lines: "116-118"
  statement_hash: "9a8c45488e40"
  proof_hash: "8dea283dd0db"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`\overline{\mathbb Q}_p`$ be the fixed algebraic closure of $`\mathbb Q_p`$. Let $`\Gamma`$ be a group equipped with a topology and an action on $`\Omega`$ by ring automorphisms. Let $`K`$ be a field equipped with a $`K`$-algebra structure on $`\Omega`$, with structure map $`\iota\colon K\to\Omega`$. Let $`A\in\mathrm{Spv}(\Omega)`$ be a valuation subring of $`\Omega`$, allowing $`A=\Omega`$ for the trivial valuation. Write $`D_A=\{g\in\Gamma:g\cdot A=A\}`$ for its decomposition group, with the subspace topology from $`\Gamma`$, and write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ for the absolute Galois group of $`\mathbb Q_p`$. Let $`\mathcal O_{\overline{\mathbb Q}_p}`$ be the valuation ring of $`\overline{\mathbb Q}_p`$.

Let $`e\colon\Omega\to\overline{\mathbb Q}_p`$ be a unital ring homomorphism and $`j\colon D_A\to G_p`$ a group homomorphism. We say that $`(e,j)`$ induces $`A`$ and identifies $`D_A`$ with a decomposition group in $`G_p`$ if all four conditions hold.

1. The inverse image $`e^{-1}(\mathcal O_{\overline{\mathbb Q}_p})`$ equals $`A`$ as a valuation subring of $`\Omega`$.
2. For every $`g\in D_A`$ and every $`x\in\Omega`$, one has $`j(g)(e(x))=e(g\cdot x)`$, where the action on the right is that of $`g`$ as an element of $`\Gamma`$.
3. The map $`j`$ is an open embedding into $`G_p`$, meaning it is a homeomorphism onto its image and that image is open in $`G_p`$.
4. For every $`\sigma\in G_p`$, one has $`\sigma\in\mathrm{im}(j)`$ if and only if $`\sigma(e(\iota(a)))=e(\iota(a))`$ for every $`a\in K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/PadicDecomposition.lean#L116-L118)

```lean
/-- e : Ω → ℚ̄_p induces A, and j embeds the decomposition group of A openly in Gal(ℚ̄_p over
ℚ_p), compatibly with e, onto the elements fixing e(K) pointwise. -/
def InducesPlace [MulSemiringAction Γ Ω] K [Field K] [Algebra K Ω] (A : ClosurePlace) e (j :
  decompGroup Γ A →* Gp p) := ((intQpBar p).comap e = A ∧ ∀ g x, j g (e x) = e (g.1 • x)) ∧
  IsCompletionGroup (e.comp (algebraMap K Ω)) j
```
