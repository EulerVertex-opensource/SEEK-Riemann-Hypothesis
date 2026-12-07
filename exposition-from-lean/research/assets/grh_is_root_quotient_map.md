---
type: lemma
title: "Preservation of the root quotient relation under a star-preserving ring homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_root_quotient]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.isRootQuotient_map"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "133-134"
  statement_hash: "1a648e86ec0d"
  proof_hash: "d60d0283ac0a"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings with involution, and let $`n`$ be a finite index set. For $`T=R,S`$, write $`I_T`$ for the identity matrix and $`U_T(I_T)`$ for the group of invertible $`n\times n`$ matrices $`g`$ over $`T`$ satisfying $`g^*I_Tg=I_T`$, where $`g^*`$ is the conjugate transpose. Fix $`\gamma,a\in U_R(I_R)`$ and $`z\in R[X]`$. Let $`f\colon R\to S`$ be a unital ring homomorphism satisfying $`f(x^*)=f(x)^*`$ for every $`x\in R`$. Write $`f(M)`$ for entrywise application of $`f`$ to a matrix and $`z_f\in S[X]`$ for coefficientwise application of $`f`$ to $`z`$. Evaluate polynomials at matrices by sending each scalar coefficient $`c`$ to the scalar matrix $`cI_T`$. If
```math
a\,z(\gamma)^*=z(\gamma),
```
then the entrywise images $`f(\gamma),f(a)\in U_S(I_S)`$ satisfy
```math
f(a)\,z_f(f(\gamma))^*=z_f(f(\gamma)).
```

## Proof

Entrywise application of $`f`$ is a unital ring homomorphism of matrix rings that commutes with conjugate transpose, because $`f(x^*)=f(x)^*`$, and it sends $`z(\gamma)`$ to $`z_f(f(\gamma))`$. In particular it maps $`U_R(I_R)`$ into $`U_S(I_S)`$, and applying it to $`a\,z(\gamma)^*=z(\gamma)`$ gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/UnitaryRoots.lean#L133-L134)

```lean
lemma U.isRootQuotient_map {f : R →+* S} hf (h : IsRootQuotient γ z a) : IsRootQuotient ((map f hf)
  γ) (z.map f) ((map f hf) a : U 1) := by simpa [conjTranspose_map _ hf] using! congr(($h).map f)
```
