---
type: proposition
title: "Continuity of the Galois action on the tilt of $\\mathbb C_p$"
status: draft
source:
  kind: textbook
  paper_id: fontaine_padic_galois_representations
  location: "Theorem 5.5 and its proof, §5.1.2, p. 115-116 (PDF p. 125-126); opening paragraph of §5.2, p. 119 (PDF p. 129); Definition 5.4, p. 115; ring operations (5.6)-(5.7), p. 115 (PDF p. 125) [numbering of the authors' 2022 manuscript]"
depends_on: []
uses_definitions: [lib_tilt_oc]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with its profinite topology, let $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_{\mathbb C_p}/p`$ be the [tilt](../../fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) of the ring of integers of $`\mathbb C_p`$, with valuation $`v^\flat(x)=v(x^\sharp)`$, where $`v`$ is the p-adic valuation on $`\mathbb C_p`$, and let $`C^\flat=\mathrm{Frac}\mathcal O^\flat`$, with the topology defined by $`v^\flat`$. The group $`G_p`$ acts on $`\mathcal O^\flat`$ coordinatewise, $`\sigma\bigl((x_n)_n\bigr)=(\sigma(x_n))_n`$, and this action extends uniquely to an action on $`C^\flat`$. Then:

1. each $`\sigma\in G_p`$ acts on $`C^\flat`$ by a field automorphism preserving $`v^\flat`$, so that $`\sigma(\mathcal O^\flat)=\mathcal O^\flat`$ and $`\sigma(\mathfrak m^\flat)=\mathfrak m^\flat`$, where $`\mathfrak m^\flat=\{x:v^\flat(x)>0\}`$;
2. for every $`x\in C^\flat`$ the orbit map $`G_p\to C^\flat`$, $`\sigma\mapsto\sigma(x)`$, is continuous.
