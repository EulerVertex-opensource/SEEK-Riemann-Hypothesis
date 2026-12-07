---
type: lemma
title: "Global crystalline relations are imposed by restriction to the local decomposition groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_obeying, grh_crys_rels, grh_relations_on, grh_zf_at, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "obeying_crysRels"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "50-52"
  statement_hash: "42ebe41c369b"
  proof_hash: "ada44d0a6555"
---

## Statement

Let $`\ell`$ be a prime, let $`n`$ be a finite index set, and let $`E`$ be a CM number field with a chosen embedding into a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$. Let $`G=\mathrm{Gal}(\Omega/E)`$, let $`u\colon G\to\mathrm{Mat}_n(O)`$ be a monoid homomorphism for matrix multiplication, and let $`a\in O`$. Put $`B=O/aO`$.

For each finite place $`v\mid\ell`$ of $`E`$, let $`D_v`$ be the decomposition subgroup of the chosen valuation subring of $`\Omega`$ above $`v`$, and write $`i_v\colon D_v\hookrightarrow G`$ for inclusion. Let $`Z^1_f(D_v,u)`$ be the module of [crystalline cocycles](../definitions/grh_zf_at.md) at $`v`$, a submodule of the functions $`D_v\to O^n`$, for the action through $`u\circ i_v`$, formed using the local chart at $`v`$. Let $`Z^1_f(D_v,u)^\perp`$ be the set of [relations on](../definitions/grh_relations_on.md) it: the finitely supported functions $`f\colon D_v\to\mathrm{Mat}_n(O)`$ satisfying $`\sum_{h\in D_v} f(h)z(h)=0`$ for every $`z\in Z^1_f(D_v,u)`$. For such an $`f`$, write $`(i_v)_*f`$ for its extension by zero to $`G`$, so that the set of [global crystalline relations](../definitions/grh_crys_rels.md) is $`\mathrm{Rel}_f(u)=\bigcup_{v\mid\ell}(i_v)_*Z^1_f(D_v,u)^\perp`$.

For a set $`S`$ of finitely supported matrix-valued relations on a group $`H`$, write $`S^\perp_B`$ for the $`O`$-submodule of all functions $`c\colon H\to B^n`$ [obeying every relation](../definitions/grh_obeying.md) in $`S`$, that is, satisfying $`\sum_{h\in H}f(h)c(h)=0`$ for every $`f\in S`$, where matrix entries act through $`O\to B`$ and each sum is over the finite support of $`f`$. If $`\mathrm{res}_v(c)=c\circ i_v`$, then as $`O`$-submodules of the functions $`G\to B^n`$,
```math
\mathrm{Rel}_f(u)^\perp_B=\bigcap_{v\mid\ell}\mathrm{res}_v^{-1}\bigl((Z^1_f(D_v,u)^\perp)^\perp_B\bigr).
```

## Proof

Fix $`c\colon G\to B^n`$, a place $`v\mid\ell`$, and $`f\in Z^1_f(D_v,u)^\perp`$. Since $`i_v`$ is injective, the support of $`(i_v)_*f`$ is exactly the image of the support of $`f`$. At $`i_v(h)`$ the extended relation has coefficient $`f(h)`$. Reindexing the finite sum along this bijection of supports gives
```math
\sum_{\gamma\in G}((i_v)_*f)(\gamma)c(\gamma)
=\sum_{h\in D_v}f(h)c(i_v(h))
=\sum_{h\in D_v}f(h)\mathrm{res}_v(c)(h).
```
By the union defining $`\mathrm{Rel}_f(u)`$, vanishing of the evaluation at $`c`$ for every relation in $`\mathrm{Rel}_f(u)`$ is equivalent to vanishing of the left-hand side for every $`v\mid\ell`$ and every $`f\in Z^1_f(D_v,u)^\perp`$. By the displayed equality, this is equivalent to $`\mathrm{res}_v(c)\in(Z^1_f(D_v,u)^\perp)^\perp_B`$ for every $`v\mid\ell`$. Each restriction map is $`O`$-linear by pointwise addition and scalar multiplication, so the inverse images are submodules. The membership equivalence for arbitrary $`c`$ proves the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L50-L52)

```lean
lemma obeying_crysRels {a : ↑O} : obeying (crysRels u) (QuotSpan a) = ⨅ v : placesDividing E ℓ,
  (obeying (relationsOn (ZfAt v u))
  _).comap (.funLeft O _ (↑)) := by ext; simp [crysRels, obeying, @forall_comm (_ →₀ _)]; rfl
```
