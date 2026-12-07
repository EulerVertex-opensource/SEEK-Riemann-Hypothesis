---
type: definition
title: "Complex Conjugates of the Finite Places Induced by the CM Type"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_parameters_k, grh_data_n1, grh_data_e, grh_parameters_e, grh_data_phi, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nonInducedPlaces"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "55-55"
  statement_hash: "3ec281ccd59b"
  proof_hash: "a6aa2c5dae6a"
---

## Statement

Let $`P=(N_0,d)`$ be an [admissible parameter record](grh_parameters_2.md) (so $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$) and let $`D`$ be an [admissible datum](grh_data_2.md) for $`P`$, with exponent $`s\in\mathbb N`$. Write $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ for the [imaginary quadratic field](grh_parameters_k.md) attached to $`P`$ (where $`\sqrt d`$ is the nonnegative real square root of $`d`$), equipped with its fixed inclusion $`K\hookrightarrow\mathbb C`$, and write

```math
N_1(P,s)=N_0\,3^{\ell_3(s)+5}\,2^s
```

for the [cyclotomic order](grh_data_n1.md) attached to $`D`$, where $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$ and $`\ell_3(0)=0`$. Let $`E=K(\zeta_{N_1(P,s)})`$ be the [CM field attached](grh_data_e.md) to $`D`$, constructed as the [splitting field](grh_parameters_e.md) of the $`N_1(P,s)`$-th cyclotomic polynomial over $`K`$ together with its structural embedding $`K\hookrightarrow E`$, and let $`\mathcal O_E`$ be its ring of integers. Let $`p\in\mathbb N`$ be prime, let $`\mathbb C_p`$ be the completion of an algebraic closure of $`\mathbb Q_p`$ equipped with its extended $`p`$-adic norm $`\lVert\cdot\rVert_p`$ normalized by $`\lVert p\rVert_p=p^{-1}`$, and fix a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$ as the chosen $`p`$-adic place of $`\mathbb C`$.

Let $`V_E^\infty`$ be the [set of infinite places](grh_data_phi.md) of $`E`$. Because $`E`$ is totally complex and the fixed inclusion $`K\hookrightarrow\mathbb C`$ differs from its complex conjugate (as $`i\sqrt d\notin\mathbb R`$), each infinite place $`\tau\in V_E^\infty`$ is induced by a conjugate pair of embeddings $`E\hookrightarrow\mathbb C`$ of which exactly one restricts on $`K`$ (via $`K\hookrightarrow E`$) to the fixed inclusion $`K\hookrightarrow\mathbb C`$. For each $`\tau\in V_E^\infty`$, let $`\sigma_\tau\colon E\hookrightarrow\mathbb C`$ be this unique embedding inducing $`\tau`$ whose restriction to $`K`$ is the fixed inclusion $`K\hookrightarrow\mathbb C`$; the family $`\{\sigma_\tau:\tau\in V_E^\infty\}`$ is the chosen CM type of $`E`$. The [finite place](grh_fin_place.md) of $`E`$ induced by $`\tau`$ is the nonzero prime ideal of $`\mathcal O_E`$ above $`p`$ given by

```math
\mathfrak P_\tau=\{a\in\mathcal O_E:\lVert\iota_p(\sigma_\tau(a))\rVert_p<1\},
```

where $`a\in\mathcal O_E`$ is viewed in $`E`$ before applying $`\sigma_\tau`$. Since every $`a\in\mathcal O_E`$ is integral over $`\mathbb Z`$, one has $`\lVert\iota_p(\sigma_\tau(a))\rVert_p\le 1`$, so $`\mathfrak P_\tau`$ is the contraction to $`\mathcal O_E`$ of the maximal ideal of $`\{z\in\mathbb C_p:\lVert z\rVert_p\le 1\}`$; it is nonzero and lies above $`p`$ because $`\lVert\iota_p(\sigma_\tau(p))\rVert_p=\lVert p\rVert_p=p^{-1}<1`$.

Let $`c_E\colon\mathcal O_E\to\mathcal O_E`$ be the restriction to $`\mathcal O_E`$ of the intrinsic complex conjugation involution of the CM field $`E`$ (the unique automorphism of $`E`$ satisfying $`\sigma(c_E(x))=\overline{\sigma(x)}`$ for every embedding $`\sigma\colon E\hookrightarrow\mathbb C`$). We write $`S_p`$ for the finite subset of the [finite places](grh_fin_place.md) of $`E`$ (nonzero prime ideals of $`\mathcal O_E`$) defined by

```math
S_p=\{c_E^{-1}(\mathfrak P_\tau):\tau\in V_E^\infty\}.
```

Here $`c_E^{-1}(\mathfrak P_\tau)=\{a\in\mathcal O_E:c_E(a)\in\mathfrak P_\tau\}`$ is the ideal preimage of $`\mathfrak P_\tau`$ under complex conjugation (which is again a nonzero prime ideal of $`\mathcal O_E`$ above $`p`$, equal to $`c_E(\mathfrak P_\tau)`$ because $`c_E`$ is an involution). Every infinite place in the finite set $`V_E^\infty`$ is included in the indexing set, and repeated image ideals occur only once.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L55-L55)

```lean
/-- The set of complex conjugates of the primes `Data.inducedPlace` τ of E above p, as τ runs over
the embeddings in the CM type Φ. -/
noncomputable def Data.nonInducedPlaces := univ.image fun τ ↦ star (D.inducedPlace τ)
```
