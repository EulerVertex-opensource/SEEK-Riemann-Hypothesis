---
type: definition
title: "The finite place induced by a complex embedding and a chosen p-adic isomorphism"
status: draft
depends_on: [grh_padic_iso]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inducedPrime"
  module: "Lib.ClassField.Places.UnramifiedCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/UnramifiedCharacters.lean"
  lines: "48-48"
  statement_hash: "ffd0d07d4520"
  proof_hash: "01ed81836ee0"
uses_definitions: []
---

## Statement

Let $`E`$ be a number field and let $`p\in\mathbb N`$ be prime. Fix a ring isomorphism $`\iota_p\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_p`$, where $`\overline{\mathbb Q}_p`$ is the algebraic closure of $`\mathbb Q_p`$ equipped with its extended $`p`$-adic norm. This isomorphism is the [chosen isomorphism between](grh_padic_iso.md) $`\mathbb C`$ and $`\overline{\mathbb Q}_p`$. For a unital ring homomorphism $`\sigma\colon E\to\mathbb C`$, we write $`w_{\sigma,p}`$ for the finite place induced by the embedding $`\iota_p\circ\sigma`$, that is, $`w_{\sigma,p}=w_{\iota_p\circ\sigma}`$. Its underlying ideal in the ring of integers $`\mathcal O_E`$ is

```math
\mathfrak p_\sigma=\{a\in\mathcal O_E : \|\iota_p(\sigma(a))\|_p<1\},
```

where $`a`$ is viewed in $`E`$ before applying $`\sigma`$. More generally, for any unital ring homomorphism $`\eta\colon E\to F`$ into an ultrametric normed field $`F`$ over $`\mathbb Q_p`$ (such as $`\overline{\mathbb Q}_p`$ or its completion $`\mathbb C_p`$), the induced finite place $`w_\eta`$ is an element of the set $`\Sigma_f`$ of finite places of $`E`$, with underlying ideal $`\mathfrak p_\eta=\{a\in\mathcal O_E : \|\eta(a)\|_p<1\}`$; this applies in particular to $`\eta=\iota_p\circ\sigma`$ for any unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, as well as to the chosen isomorphism $`\iota_p\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_p`$ (viewed in $`\overline{\mathbb Q}_p`$ or composed with $`\overline{\mathbb Q}_p\hookrightarrow\mathbb C_p`$). For every $`a\in\mathcal O_E`$, choose a monic polynomial $`P\in\mathbb Z[X]`$ with $`P(a)=0`$. Since $`\eta`$ fixes $`\mathbb Z`$, we have $`P(\eta(a))=0`$ in $`F`$, where the coefficients of $`P`$ lie in $`\mathbb Z_p`$, and hence $`\|\eta(a)\|_p\le 1`$. Thus $`\eta(\mathcal O_E)`$ lies in the closed unit ball $`\{y\in F : \|y\|_p\le 1\}`$, and $`\mathfrak p_\eta`$ is the inverse image of its maximal ideal $`\{y\in F : \|y\|_p<1\}`$ under $`\eta|_{\mathcal O_E}`$. The ideal $`\mathfrak p_\eta`$ is therefore prime, and nonzero because $`p\in\mathfrak p_\eta`$ (as $`\|\eta(p)\|_p=\|p\|_p<1`$) and $`p\ne 0`$ in $`\mathcal O_E`$. Its contraction to $`\mathbb Z`$ is $`(p)`$, since that contraction is a proper prime ideal containing $`p`$. Specializing to $`\eta=\iota_p\circ\sigma`$ gives $`w_{\sigma,p}=w_\eta\in\Sigma_f`$ with underlying nonzero prime ideal $`\mathfrak p_\sigma=\mathfrak p_{\iota_p\circ\sigma}`$ contracting to $`(p)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/UnramifiedCharacters.lean#L48-L48)

```lean
/-- The prime of E above p induced by the complex embedding σ followed by the isomorphism ιℓ
from ℂ to the algebraic closure of ℚ_p. -/
noncomputable abbrev inducedPrime [PadicIso p] (σ : E →+* ℂ) := placeOfEmb (ιℓ.toRingHom.comp σ)
```
