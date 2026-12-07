---
type: lemma
title: "Discriminant of a CM field containing a primitive 5040th root of unity"
status: draft
source:
  kind: note
depends_on: [lib_cyclotomic_cm_extension_unramified]
uses_definitions: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "abs_discr_eq_discr_sq"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "152-154"
  statement_hash: "9fb847165b9a"
  proof_hash: "7a489926044b"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, and let $`F`$ be its maximal real subfield. Then the integer discriminants satisfy

```math
|\mathrm{disc}(E)|=\mathrm{disc}(F)^2.
```

## Proof

By the tower formula for discriminants,
```math
|\mathrm{disc}(E)|=\mathrm{N}_{F/\mathbb Q}(\mathfrak d_{E/F})\,|\mathrm{disc}(F)|^{[E:F]},
```
where $`\mathfrak d_{E/F}`$ is the relative discriminant ideal and $`\mathrm{N}_{F/\mathbb Q}`$ the absolute norm of ideals. Here $`[E:F]=2`$ because $`E`$ is a CM field, so it suffices to show that $`E/F`$ is unramified at every finite prime, since then $`\mathfrak d_{E/F}=\mathcal O_F`$.

Let $`\zeta\in E`$ be a primitive $`5040`$th root of unity. Complex conjugation on the CM field $`E`$ sends $`\zeta`$ to $`\zeta^{-1}`$, so $`\zeta+\zeta^{-1}\in F`$, that is, $`\mathbb Q(\zeta)^+\subseteq F`$. Since $`\zeta`$ is not real, $`\zeta\notin F`$, and as $`[E:F]=2`$ we get $`E=F(\zeta)`$, the compositum of $`F`$ and $`\mathbb Q(\zeta)`$ over $`\mathbb Q(\zeta)^+`$. The level $`5040=2^4\cdot3^2\cdot5\cdot7`$ is divisible by $`4`$ and is not a prime power, so by [the cyclotomic CM extension at a level that is not a prime power](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_cm_extension_unramified.md) the extension $`\mathbb Q(\zeta)/\mathbb Q(\zeta)^+`$ is unramified at all finite primes. This is where the cited result enters; it is stated for the cyclotomic field itself, and we transport it to $`E/F`$ by base change. Unramifiedness at finite primes is preserved under base change, so its base change $`E=F\cdot\mathbb Q(\zeta)`$ over $`F`$ is unramified at all finite primes as well. Hence $`|\mathrm{disc}(E)|=|\mathrm{disc}(F)|^2=\mathrm{disc}(F)^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L152-L154)

```lean
lemma abs_discr_eq_discr_sq [StablyUnram E] : |discr E| = discr (maximalRealSubfield E) ^ 2 :=
  Int.abs_eq_natAbs _ ▸ by simp [natAbs_discr_eq_absNorm_differentIdeal_mul_natAbs_discr_pow
  (maximalRealSubfield E) (𝓞 (maximalRealSubfield E)) E (𝓞 E), (isQuadraticExtension E).2]
```
