---
type: definition
title: "Definition (overconvergent site and structure sheaf)"
status: draft
source:
  kind: paper
  paper_id: zureick_brown_overconvergent_descent
  location: "§2 Notation and conventions, p. 3 (PDF p. 3); §4.1, Definitions 4.2, 4.3, 4.5, 4.6, 4.8, 4.12, pp. 11–13 (PDF pp. 11–13), arXiv v4; good site: Definition 4.22, p. 15 (checked 2026-12-01)"
depends_on: ["lib_zb_overconvergent_base"]
tags: [published_premise, batch13_source_registration]
---

## Statement

Use the [Zureick-Brown base and variety conventions](lib_zb_overconvergent_base.md), with coefficient field $`K`$, valuation ring $`\mathcal V`$ and residue field $`k`$. A formal $`\mathcal V`$-scheme $`P`$ is locally topologically finitely presented over $`\mathrm{Spf}\mathcal V`$ as in the source: it has a locally finite affine cover with rings of the form $`\mathcal V\{T_1,\ldots,T_n\}/(I+\mathfrak a\mathcal V\{T_1,\ldots,T_n\})`$, where $`I`$ is finitely generated and $`\mathfrak a`$ is an ideal of $`\mathcal V`$. Here braces denote restricted convergent power series. Write $`P_k`$ for its special fibre and $`P_K`$ for its Berkovich generic fibre. Analytic varieties are locally Hausdorff strictly $`K`$-analytic spaces, with charts from quotients of Tate algebras $`K\{T_1,\ldots,T_n\}`$.

Objects are locally closed formal embeddings $`X\hookrightarrow P_k`$ with analytic maps $`V\to P_K`$. Formal morphisms are compatible algebraic, formal and analytic maps between these data. The tube $`]X[_V`$ is the inverse image of $`X`$ by the composite specialization map $`V\to P_K\to P_k`$. Localize formal morphisms by strict neighbourhoods, namely maps inducing isomorphisms on $`X`$ and its tube and identifying an analytic neighbourhood of the tube. Coverings are analytic open covers of neighbourhoods of the tube. Restriction to objects over a fixed $`k`$-variety $`X`$ gives $`\mathrm{AN}^\dagger(X)`$: such an object $`(U,V)`$ also carries an algebraic map $`U\to X`$. Its structure sheaf has value $`\Gamma(]U[_V,i_U^{-1}\mathcal O_V)`$, where $`i_U\colon]U[_V\hookrightarrow V`$ is the tube inclusion and $`\mathcal O_V`$ is the sheaf of analytic functions.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.
