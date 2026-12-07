---
type: theorem
title: "Galois representations attached to regular algebraic conjugate self-dual cuspidal representations"
status: draft
source:
  kind: paper
  paper_id: chenevier_automorphic_galois_representations
  location: "Theorem 3.2.3, §3.2, pp. 66-67 (PDF pp. 14-15), with the Theorem of the Introduction, pp. 53-54 (PDF pp. 1-2), which covers every n; hypotheses 1.1, p. 57 (PDF p. 5); LLC normalization, p. 58 (PDF p. 6); Hodge-Tate recipe (1.6), §1.5, p. 61 (PDF p. 9); relation ≺, pp. 62-63 (PDF pp. 10-11). Item 1 (ρ^c ≅ ρ^∨ε^{1−n}) is not stated: it follows from item 2, Π^∨ ≅ Π∘c, Chebotarev density and Brauer–Nesbitt; item 2 follows from (a′) and ≺ (rechecked 2026-12-01)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E`$ be a CM field with complex conjugation $`c`$, let $`n\ge1`$, and let $`\Pi`$ be a cuspidal automorphic representation of $`\mathrm{GL}_n(\mathbb A_E)`$ that is conjugate self-dual, $`\Pi^\vee\cong\Pi\circ c`$, and regular algebraic: $`\Pi_\infty`$ has the same infinitesimal character as an irreducible algebraic representation of $`\prod_{\tau\colon E\to\mathbb C}\mathrm{GL}_n(\mathbb C)`$, whose dual has highest weight $`a=(a_{\tau,1}\ge\dots\ge a_{\tau,n})_\tau`$ with $`a_{\tau,i}\in\mathbb Z`$. Let $`\ell`$ be a prime and $`\iota\colon\overline{\mathbb Q}_\ell\to\mathbb C`$ a field isomorphism. Then there is a continuous semisimple representation

```math
\rho=\rho_{\ell,\iota}(\Pi)\colon\mathrm{Gal}(\overline E/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)
```

with the following properties.

1. $`\rho^c\cong\rho^\vee\otimes\varepsilon_\ell^{1-n}`$, where $`\rho^c(g)=\rho(\tilde c g\tilde c)`$ for a complex conjugation $`\tilde c`$ on $`\overline E`$ extending $`c`$, and $`\varepsilon_\ell`$ is the $`\ell`$-adic cyclotomic character. The isomorphism follows from item 2 (in its notation), since $`\Pi^\vee\cong\Pi\circ c`$ gives $`\{\alpha_{w^c,i}\}=\{\alpha_{w,i}^{-1}\}`$, where $`w^c=w\circ c`$ is the conjugate place, with $`q_{w^c}=q_w`$ and $`\varepsilon_\ell(\mathrm{Frob}_w)=q_w^{-1}`$ for a geometric Frobenius element $`\mathrm{Frob}_w`$ at $`w`$, by Chebotarev density and Brauer–Nesbitt (it is also recalled in Barnet-Lamb–Gee–Geraghty–Taylor, Local-global compatibility for $`l=p`$, I, §1, from Barnet-Lamb–Geraghty–Harris–Taylor, Thm 1.2).
2. Let $`w`$ be a finite place of $`E`$ not above $`\ell`$ at which $`\Pi_w`$ is unramified, with residue field of $`q_w`$ elements, and let $`\alpha_{w,1},\dots,\alpha_{w,n}`$ be the Satake parameters of $`\Pi_w`$, so that $`\Pi_w`$ is a subquotient of the representation normalized-induced from the unramified characters $`\chi_{w,i}`$ of $`E_w^\times`$ with $`\chi_{w,i}(\varpi_w)=\alpha_{w,i}`$ for a uniformizer $`\varpi_w`$ of $`E_w`$. Then $`\rho`$ is unramified at $`w`$, and for a geometric Frobenius element $`\mathrm{Frob}_w`$ at $`w`$,

   $`\displaystyle \iota\Bigl(\det\bigl(X-\rho(\mathrm{Frob}_w)\bigr)\Bigr)=\prod_{i=1}^n\bigl(X-q_w^{(n-1)/2}\alpha_{w,i}\bigr),`$

   with $`\iota`$ applied to the coefficients. This is the source's $`(\rho|_{\mathrm{Gal}(\overline{E_w}/E_w)})^{F\text{-ss}}\prec\mathcal L(\Pi_w\otimes|\cdot|_w^{(1-n)/2})`$ at such $`w`$, where $`(\cdot)^{F\text{-ss}}`$ is Frobenius semisimplification, $`\prec`$ means that the semisimplifications agree and the monodromy of the left side is dominated by that of the right (at unramified $`w`$ this gives equality of Frobenius characteristic polynomials), and $`\mathcal L`$ is the local Langlands correspondence, which sends uniformizers to geometric Frobenius; since $`|\varpi_w|_w=q_w^{-1}`$, the twist multiplies each $`\alpha_{w,i}`$ by $`q_w^{(n-1)/2}`$.
3. For every place $`w`$ of $`E`$ above $`\ell`$, $`\rho|_{\mathrm{Gal}(\overline{E_w}/E_w)}`$ is de Rham, and for every embedding $`\tau\colon E\to\overline{\mathbb Q}_\ell`$ inducing $`w`$ its $`\tau`$-Hodge–Tate weights are

```math
\{a_{\iota\tau,1}+n-1,\ a_{\iota\tau,2}+n-2,\ \dots,\ a_{\iota\tau,n}\},
```

with the convention that $`\varepsilon_\ell`$ has Hodge–Tate weight $`-1`$.
