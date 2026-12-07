---
type: definition
title: "A CM type on an extension compatible with the chosen embeddings of the base field"
status: draft
depends_on: [grh_place_embedding, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMOver"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "70-72"
  statement_hash: "9c525664791b"
  proof_hash: "4c791d5e589b"
---

## Statement

Let $`K`$ and $`L`$ be fields with a $`K`$-algebra structure on $`L`$, and write $`i\colon K\to L`$ for its structure map. Suppose that for each infinite place $`v`$ of $`K`$ an embedding $`\Phi_K(v)\colon K\hookrightarrow\mathbb C`$ inducing $`v`$ has been chosen. For an embedding $`\tau`$ into $`\mathbb C`$, write $`[\tau]`$ for the infinite place it induces. For an infinite place $`w`$ of $`L`$, write $`i^*w`$ for its pullback to $`K`$.

A CM type $`\Phi_L`$ on $`L`$ over $`K`$, compatible with $`\Phi_K`$, consists of a number field structure on $`L`$ for which $`L`$ is a CM field, together with a choice, for every infinite place $`w`$ of $`L`$, of an embedding $`\Phi_L(w)\colon L\hookrightarrow\mathbb C`$ satisfying $`[\Phi_L(w)]=w`$. It is required that for every embedding $`\sigma\colon L\hookrightarrow\mathbb C`$,

```math
\sigma=\Phi_L([\sigma])
\quad\Longleftrightarrow\quad
\sigma\circ i=\Phi_K\bigl(i^*[\sigma]\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L70-L72)

```lean
/-- A CM type of L that restricts to the given CM type of K: the embedding chosen at a place
extends the one chosen at the place below. -/
class CMOver K L [Field K] [Field L] [Algebra K L] [PlaceEmbedding K] extends CMType L where
  mem_type_iff σ : σ = Φ (.mk σ) ↔ σ.comp (algebraMap K L) =
    PlaceEmbedding.Φ (.comap (.mk σ) (algebraMap ..))
```
