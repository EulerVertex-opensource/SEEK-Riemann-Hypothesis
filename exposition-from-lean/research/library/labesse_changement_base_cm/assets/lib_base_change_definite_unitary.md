---
type: theorem
title: "Weak base change from definite unitary groups to $\\mathrm{GL}_n$"
status: draft
source:
  kind: paper
  paper_id: labesse_changement_base_cm
  location: "Corollaire 5.3, §5.1, p. 43 (PDF p. 43), under the standing hypotheses of §5 (p. 41) and property (∗) (p. 42); weak base change defined in §4.10, p. 39 (PDF p. 39) [numbering of the 2009 preprint]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a totally real field with $`[F:\mathbb Q]\ge2`$ (the source excludes $`F=\mathbb Q`$), let $`E/F`$ be a totally imaginary quadratic extension with nontrivial automorphism $`c`$, let $`n\ge1`$, and let $`G`$ be the unitary group over $`F`$ of a nondegenerate Hermitian form on $`E^n`$ relative to $`E/F`$. Assume that $`G(F_v)`$ is compact for every infinite place $`v`$ of $`F`$ and that $`G`$ is quasi-split at every finite place of $`F`$. Let $`\pi`$ be an automorphic representation of $`G(\mathbb A_F)`$; its archimedean component $`\pi_\infty`$ is an irreducible algebraic representation of the compact group $`G(F\otimes_{\mathbb Q}\mathbb R)`$.

Then there exist a partition $`n=n_1+\dots+n_r`$ and discrete automorphic representations $`\Pi_i`$ of $`\mathrm{GL}_{n_i}(\mathbb A_E)`$ such that the isobaric sum $`\Pi=\Pi_1\boxplus\dots\boxplus\Pi_r`$ satisfies $`\Pi^\vee\cong\Pi\circ c`$ and is a weak base change of $`\pi`$: for every finite place $`v`$ of $`F`$ that splits in $`E`$ as $`v=w\,w^c`$, with $`w`$ a place of $`E`$ and $`w^c=w\circ c`$ the conjugate place, and at which $`\pi_v`$ is unramified, $`\Pi_w\cong\pi_v\circ\iota_w^{-1}`$, where $`\iota_w\colon G(F_v)\xrightarrow{\sim}\mathrm{GL}_n(E_w)`$ is the isomorphism determined by $`w`$. Moreover $`\Pi_\infty`$ has the regular infinitesimal character determined by $`\pi_\infty`$; the source states that the archimedean components $`\Pi_{i,\infty}`$ are cohomological, and cohomological representations are regular algebraic, so $`\Pi`$ is regular algebraic.
