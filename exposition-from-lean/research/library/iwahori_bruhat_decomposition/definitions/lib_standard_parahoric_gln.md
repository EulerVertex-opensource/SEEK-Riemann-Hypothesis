---
type: definition
title: "Parahoric subgroups $\\mathcal P_b$ of $\\mathrm{GL}_n$"
status: draft
source:
  kind: paper
  paper_id: iwahori_bruhat_decomposition
  location: "Parabolic subgroups containing B (Tits sense): §2.4 after Theorem 2.22, p. 38 (PDF p. 35); subgroups of G containing B: §2.5 and Theorem 2.27, p. 38-39 (PDF p. 35-36); B = ρ^{-1}(B_k) and U = ⊔_{w∈W} BwB: Proposition 2.4 and Theorem 2.5, p. 29-31 (PDF p. 26-28). The inverse-image description r^{-1}(P_b(k)) for GL_n and the word 'parahoric' do not occur."
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a discrete valuation, valuation ring $`\mathcal O`$, maximal ideal $`\mathfrak p`$ and residue field $`k=\mathcal O/\mathfrak p`$, let $`n\ge1`$, and let $`r\colon\mathrm{GL}_n(\mathcal O)\to\mathrm{GL}_n(k)`$ be reduction modulo $`\mathfrak p`$.

Let $`b\colon\{1,\dots,n\}\to\mathbb Z`$ be a function (a level function, equivalently an ordered partition of the index set into blocks $`b^{-1}(\ell)`$). The associated parabolic subgroup $`P_b(k)\subseteq\mathrm{GL}_n(k)`$ is

```math
P_b(k)=\{\bar g\in\mathrm{GL}_n(k):\ \bar g_{ij}=0\ \text{whenever}\ b(j)< b(i)\}.
```

For every $`b`$ it is the stabilizer of the partial flag of coordinate subspaces $`V_\ell=\mathrm{span}\{e_j:b(j)\le\ell\}`$, $`\ell\in\mathbb Z`$, where $`e_1,\dots,e_n`$ is the standard basis of $`k^n`$, hence a subgroup containing the diagonal matrices. If $`w`$ is a permutation of $`\{1,\dots,n\}`$ with $`b\circ w`$ weakly increasing and $`M_w`$ is the permutation matrix with $`M_we_j=e_{w(j)}`$, then $`P_b(k)=M_w\,P_{b\circ w}(k)\,M_w^{-1}`$. The group $`P_b(k)`$ is block upper triangular, that is, contains the upper triangular Borel subgroup $`B(k)`$ of $`\mathrm{GL}_n(k)`$, if and only if $`b`$ is weakly increasing; it is then the standard parabolic subgroup whose diagonal blocks are the intervals $`b^{-1}(\ell)`$. For example, for $`n=2`$, $`b(1)=2`$ and $`b(2)=1`$, $`P_b(k)`$ is the lower triangular Borel subgroup.

The associated parahoric subgroup of $`\mathrm{GL}_n(F)`$ is its inverse image

```math
\mathcal P_b=r^{-1}\bigl(P_b(k)\bigr)=\{g\in\mathrm{GL}_n(\mathcal O):\ g_{ij}\in\mathfrak p\ \text{whenever}\ b(j)< b(i)\}.
```

With $`w`$ as above, $`\mathcal P_b=M_w\,\mathcal P_{b\circ w}\,M_w^{-1}`$, and $`\mathcal P_b`$ is a standard parahoric subgroup, that is, contains the Iwahori subgroup $`r^{-1}\bigl(B(k)\bigr)`$, if and only if $`b`$ is weakly increasing. For $`b`$ constant, $`\mathcal P_b=\mathrm{GL}_n(\mathcal O)`$; for $`b`$ injective and increasing, $`\mathcal P_b`$ is the Iwahori subgroup.
