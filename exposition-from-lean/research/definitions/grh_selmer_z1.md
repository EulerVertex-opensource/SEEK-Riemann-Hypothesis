---
type: definition
title: "Selmer submodule of continuous 1-cocycles"
status: draft
depends_on: [grh_z1, grh_is_complex_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selmerZ1"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "52-53"
  statement_hash: "ba9371a3098c"
  proof_hash: "e90405fecc93"
uses_definitions: [grh_closure_place, grh_inertia_above]
---

## Statement

Fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`K`$ be a number field with a chosen embedding into $`\Omega`$, let $`\Gamma=\mathrm{Gal}(\Omega/K)`$ with its Galois topology, and let $`R`$ be a commutative ring. Let $`V`$ be a discrete $`R`$-module with a continuous $`R`$-linear action $`\rho`$ of $`\Gamma`$.

Let $`S`$ and $`P`$ be arbitrary subsets of $`\Sigma_f(K)`$, the set of finite places of $`K`$, that is, of nonzero prime ideals of the ring of integers $`\mathcal O_K`$. For each finite place $`v`$, choose a valuation subring $`A(v)\in\mathrm{Spv}(\Omega)`$ (see valuation subrings of $`\Omega`$). The choices may include $`\Omega`$ itself and are unrestricted by the relation of lying over $`v`$. Write $`D_{A(v)}=\{g\in\Gamma:g(A(v))=A(v)\}`$ for its decomposition group and choose an arbitrary $`R`$-submodule $`L_v`$ of the module of all functions $`D_{A(v)}\to V`$. Write $`\mathcal L`$ for the local data $`(S,P,A,(L_v)_v)`$.

We write $`Z^1_{\mathcal L}(V)`$ for the Selmer submodule of the module of all functions $`\Gamma\to V`$, with pointwise operations, consisting exactly of the continuous functions $`f\colon\Gamma\to V`$ satisfying all of the following conditions.

- For every $`g,h\in\Gamma`$, $`f(gh)=f(g)+\rho(g)f(h)`$; that is, $`f`$ is a [continuous](grh_z1.md) $`1`$-cocycle.
- For every finite place $`v\notin S\cup P`$ and every valuation subring $`B`$ of $`\Omega`$ lying over $`v`$, $`f(g)=0`$ for every $`g`$ in the inertia group $`I_B`$. Here $`B`$ lies over $`v`$ if, for every $`x\in\mathcal O_K`$, the valuation of the image of $`x`$ in $`\Omega`$ is less than $`1`$ exactly when $`x\in v`$. The inertia group $`I_B`$ consists of the $`g\in\Gamma`$ that stabilize $`B`$ and satisfy $`g(b)-b\in\mathfrak m_B`$ for every $`b\in B`$, where $`\mathfrak m_B`$ is its maximal ideal.
- For every $`v\in S`$, the restriction $`f|_{D_{A(v)}}`$ belongs to $`L_v`$.
- For every $`c\in\Gamma`$ that is a [complex conjugation](grh_is_complex_conj.md), that is, for which there exists a field embedding $`j\colon\Omega\hookrightarrow\mathbb C`$ satisfying $`j(c(x))=\overline{j(x)}`$ for every $`x\in\Omega`$, one has $`f(c)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L52-L53)

```lean
/-- The continuous 1-cocycles of ρ restricting into L_v on Dec(A_v) for v in S, and vanishing on
complex conjugations and on inertia groups above primes outside S ∪ P. -/
def selmerZ1 S (A : _ → ClosurePlace) L P := Z1 V.ρ ⊓ .pi (inertiaAbove (S ∪ P)ᶜ) ⊥ ⊓ (.comap
  (.pi fun v ↦ .funLeft R V (decompGroup _ (A v)).subtype) (.pi S L) ⊓ .pi {c | IsComplexConj c} ⊥)
```
