---
type: theorem
title: "Decomposition and inertia groups of a place of $\\overline{K}$"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Neukirch, Ch. II, §9, Props. (9.5)–(9.6), p. 170 (PDF p. 185), Def. (9.7) and Prop. (9.8), pp. 171–172 (PDF pp. 186–187), and Prop. (9.9), p. 172 (PDF p. 187); §8, pp. 160–162 (PDF pp. 175–177), and p. 165 (PDF p. 180); §9, Props./Defs. (9.1)–(9.3), pp. 167–168 (PDF pp. 182–183); §6, Thms. (6.2), (6.6), pp. 144, 147 (PDF pp. 159, 162), Prop. (6.8), p. 150 (PDF p. 165), and Exercises 1–2, p. 152 (PDF p. 167); Ch. I, §9, Props. (9.3), (9.6), pp. 55–57 (PDF pp. 71–73); Ch. IV, §2, Example 5, p. 272 (PDF p. 286); Ch. V, §1, p. 320 (PDF p. 333)"
depends_on: [lib_infinite_galois_theory, lib_conjugacy_of_extended_valuations, lib_decomposition_group_onto_residue_automorphisms, lib_galois_group_finite_field_zhat, lib_embedding_into_padic_field_completion, lib_decomposition_group_local_galois_group, lib_decomposition_inertia_in_subextension]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, $`\overline K`$ an algebraic closure, and $`G_K=\mathrm{Gal}(\overline K/K)`$ with the Krull topology. Let $`\mathfrak p`$ be a nonzero prime ideal of $`\mathcal O_K`$, with residue field of $`q=\mathfrak N(\mathfrak p)`$ elements and residue characteristic $`\ell`$. Let $`\mathcal O_w`$ be a valuation ring of $`\overline K`$ lying over $`\mathfrak p`$, meaning that its maximal ideal $`\mathfrak m_w`$ satisfies $`\mathfrak m_w\cap\mathcal O_K=\mathfrak p`$. Such valuation rings exist and are conjugate under $`G_K`$. Put

```math
G_w=\{\sigma\in G_K:\sigma\mathcal O_w=\mathcal O_w\},\qquad I_w=\{\sigma\in G_w:\sigma x\equiv x\ (\mathrm{mod}\ \mathfrak m_w)\text{ for all }x\in\mathcal O_w\},
```

the decomposition and inertia groups, which are closed subgroups of $`G_K`$, and let $`Z_w=\overline K^{\,G_w}`$ be the decomposition field. Then:

1. **(Local Galois group.)** Let $`\overline{\mathbb Q}_\ell`$ be an algebraic closure of $`\mathbb Q_\ell`$ and $`\tau\colon\overline K\to\overline{\mathbb Q}_\ell`$ a field embedding with $`\tau^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})=\mathcal O_w`$; such $`\tau`$ exist. Let $`K_{\mathfrak p}=\mathbb Q_\ell\,\tau(K)`$ be the closure of $`\tau(K)`$, a completion of $`K`$ at $`\mathfrak p`$. There is a unique map $`j\colon G_w\to\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ with

   $`\displaystyle j(\sigma)(\tau x)=\tau(\sigma x)\qquad(\sigma\in G_w,\ x\in\overline K).`$

   It is an injective continuous homomorphism and a homeomorphism onto its image. The image is the open subgroup $`\mathrm{Gal}(\overline{\mathbb Q}_\ell/K_{\mathfrak p})`$, that is, the set of $`\rho\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ fixing $`\tau(K)`$ pointwise. In particular $`G_w\cong\mathrm{Gal}(\overline{K_{\mathfrak p}}/K_{\mathfrak p})`$.
2. **(Decomposition field.)** $`G_w=\mathrm{Gal}(\overline K/Z_w)`$. The ring $`\mathcal O_w\cap Z_w`$ is a discrete valuation ring with residue field of $`q`$ elements, and every uniformizer of $`\mathcal O_{K,\mathfrak p}`$ is a uniformizer of $`\mathcal O_w\cap Z_w`$; that is, $`e=f=1`$ for $`Z_w/K`$ at $`w`$. Moreover $`\mathcal O_w`$ is the only valuation ring of $`\overline K`$ lying over $`\mathcal O_w\cap Z_w`$, and it is the integral closure of $`\mathcal O_w\cap Z_w`$ in $`\overline K`$.
3. **(Inertia and Frobenius.)** The residue field $`\kappa_w=\mathcal O_w/\mathfrak m_w`$ is an algebraic closure of $`\mathbb F_q`$. The map sending $`\sigma\in G_w`$ to the automorphism $`x\bmod\mathfrak m_w\mapsto\sigma x\bmod\mathfrak m_w`$ is a continuous surjection $`G_w\to\mathrm{Gal}(\kappa_w/\mathbb F_q)\cong\widehat{\mathbb Z}`$ with kernel $`I_w`$. Hence arithmetic Frobenius elements, the $`\varphi\in G_w`$ with $`\varphi x\equiv x^q\pmod{\mathfrak m_w}`$ for all $`x\in\mathcal O_w`$, exist and form one coset $`\varphi I_w`$. For each of them the set $`\{\varphi^n\iota:n\ge0,\ \iota\in I_w\}`$ is dense in $`G_w`$.
4. **(Finite subextensions.)** Let $`L\subseteq\overline K`$ be a finite extension of $`K`$, let $`U=\mathrm{Gal}(\overline K/L)`$, let $`\mathfrak P=\mathfrak m_w\cap\mathcal O_L`$, and let $`e=e(\mathfrak P|\mathfrak p)`$ and $`f=f(\mathfrak P|\mathfrak p)`$. Then $`G_w\cap U`$ and $`I_w\cap U`$ are the decomposition and inertia groups of $`\mathcal O_w`$ over $`L`$, and

   $`\displaystyle [G_w:G_w\cap U]=ef,\qquad[I_w:I_w\cap U]=e.`$

   In particular $`I_w\subseteq U`$ implies $`e=1`$, and $`G_w\subseteq U`$ implies $`e=f=1`$. In the latter case $`\mathfrak N(\mathfrak P)=q`$, and the normalized valuation of $`L`$ at $`\mathfrak P`$ restricts to the normalized valuation of $`K`$ at $`\mathfrak p`$.
