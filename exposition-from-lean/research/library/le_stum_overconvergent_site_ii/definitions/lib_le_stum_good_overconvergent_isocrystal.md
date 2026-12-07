---
type: definition
title: "Definition (good overconvergent isocrystal setting)"
status: draft
source:
  kind: paper
  paper_id: le_stum_overconvergent_site_ii
  location: "Conventions, p. 3; §0.1–0.2, p. 4–5; §0.3–0.5, pp. 5–7; §0.7, p. 8; §5 opening (Char K = 0), p. 19; Proposition 5.7, p. 22 (pages are PDF pages; contents numbering agrees) (checked 2026-12-01)"
depends_on: []
tags: [published_premise, batch13_source_registration]
---

## Statement

Let $`K`$ be a nontrivially valued complete ultrametric field, with valuation ring $`\mathcal V`$, maximal ideal $`\mathfrak m`$ and residue field $`k`$, as in le Stum's own conventions. Analytic varieties are strictly $`K`$-analytic Berkovich varieties, and complexes are bounded below. These definitions impose no characteristic assumption on $`K`$; the comparison theorem of §5 assumes $`\mathrm{Char}K=0`$ (p. 19). A formal $`\mathcal V`$-scheme $`P`$ is locally of the source's finite-type form: its affine models are defined by ideals $`\mathfrak a\mathcal V\{T_1,\ldots,T_n\}+I`$, with $`I`$ finitely generated and $`\mathfrak a`$ an ideal of $`\mathcal V`$; braces denote restricted power series. Write $`P_k`$ and $`P_K`$ for its special and analytic generic fibres.

A formal embedding $`X\subset P_k`$ is good when each point of its tube has an affinoid neighbourhood in $`P_K`$. For such a locally closed embedding and an analytic map $`\lambda\colon V\to P_K`$, put $`]X[_V=\lambda^{-1}(\mathrm{sp}^{-1}(X))`$, where $`\mathrm{sp}\colon P_K\to P_k`$ is specialization. A strict neighbourhood is an analytic domain in $`V`$ containing a neighbourhood of this tube. The source's good overconvergent site has these pairs $`(X,V)`$ as its good analytic objects. A morphism is represented by an algebraic map on $`X`$ and an analytic map from a strict neighbourhood in the source analytic space to the target, compatible with specialization on tubes after every isometric extension of $`K`$. Coverings are analytic open families covering a neighbourhood of the tube. The site over $`X/\mathcal V`$ is the restriction to pairs $`(U,V)`$ equipped with a map $`U\to X`$; this is the absolute instance of the restricted sites of §0.3–0.5.

In the comparison theorem an overconvergent isocrystal is its corresponding module of finite presentation on this ringed site; $`H^i((X/\mathcal V)_{\mathrm{AN}^\dagger},E)`$ denotes site cohomology.

## Source scope

The base and site are stated from le Stum's own source, without identifying its general base with Zureick-Brown's characteristic-zero convention. The good-formal-embedding condition above is retained exactly. In §0.2, p.4, the additional sentence about a good analytic pair refers to affinoid neighbourhoods of points of $`]X[_V`$ "in $`P_K`$"; that printed ambient-space phrase is ambiguous when $`\lambda\colon V\to P_K`$ is arbitrary. Its wording is not silently repaired here. Source-faithfulness and approval remain pending.

Corrected in place (citation check round 9, 2026-12-01; tools/citation-check/NODE_ISSUES.md): the sentence on the characteristic now says that these definitions impose no characteristic assumption, while the comparison theorem of §5 assumes $`\mathrm{Char}K=0`$ (p. 19).
