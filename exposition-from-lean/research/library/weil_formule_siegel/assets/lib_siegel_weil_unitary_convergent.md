---
type: theorem
title: "Siegel–Weil formula for an anisotropic hermitian space and U(1,1) in the convergent range"
status: draft
source:
  kind: paper
  paper_id: weil_formule_siegel
  location: "Théorème 5, Ch. VI n° 52, pp. 76-77 (PDF pp. 76-77) [Siegel formula I = E]; Théorème 1, Ch. IV n° 40, p. 57 [convergence of E]; Proposition 8, Ch. VI n° 51, p. 75 [convergence of I, compactness in the anisotropic case]; E(Φ) defined by (30), n° 39, pp. 55-56; condition (B), n° 38, p. 55; type (I_2), ε = 1/2, n° 27, p. 41; Ps(X/A) for type (I), n° 20, pp. 31-32"
depends_on: []
uses_definitions: [lib_standard_additive_character_adeles]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E/F`$ be a CM extension of number fields, write $`a\mapsto\bar a`$ for the nontrivial automorphism of $`E/F`$ and also for its extension to $`\mathbb A_E=E\otimes_F\mathbb A_F`$, and let $`\mathrm{tr}=\mathrm{tr}_{E/F}\colon\mathbb A_E\to\mathbb A_F`$, $`\mathrm{tr}(x)=x+\bar x`$. Let $`\psi_F`$ be the standard additive character of $`\mathbb A_F`$, trivial on $`F`$. Write $`\mathbb A`$ for $`\mathbb A_F`$.

Let $`V`$ be an $`E`$-vector space of dimension $`m\ge3`$ with a nondegenerate hermitian form $`\langle\ ,\ \rangle`$ (conjugate-linear in the first variable), and assume that $`V`$ is anisotropic: $`\langle x,x\rangle\ne0`$ for all $`x\in V\smallsetminus\{0\}`$. Let $`G=U(V)`$, an algebraic group over $`F`$, put $`V(\mathbb A)=V\otimes_E\mathbb A_E`$, and let $`dx`$ be the Haar measure on $`V(\mathbb A)`$ that is self-dual for the pairing $`(x,y)\mapsto\psi_F(\mathrm{tr}\langle x,y\rangle)`$: with $`\widehat\varphi(y)=\int_{V(\mathbb A)}\varphi(x)\psi_F(\mathrm{tr}\langle x,y\rangle)\,dx`$ one has $`\widehat{\widehat\varphi}(x)=\varphi(-x)`$. Let $`\mathcal S(V(\mathbb A))`$ be the Schwartz–Bruhat space.

Let $`G'=U(1,1)`$ be the unitary group of $`J=\begin{pmatrix}0&1\\-1&0\end{pmatrix}`$, so $`G'(R)=\{g\in\mathrm{GL}_2(E\otimes_FR):g^*Jg=J\}`$ for every commutative $`F`$-algebra $`R`$. Let $`P\subset G'`$ be the subgroup of upper triangular elements, and put $`n(b)=\begin{pmatrix}1&b\\0&1\end{pmatrix}`$ for $`b\in\mathbb A_F`$ and $`w=J`$.

Then there is a representation $`\omega`$ of $`G'(\mathbb A)\times G(\mathbb A)`$ on $`\mathcal S(V(\mathbb A))`$, the Weil representation attached to $`\psi_F`$ and to a character $`\chi`$ of $`\mathbb A_E^\times/E^\times`$ whose restriction to $`\mathbb A_F^\times`$ is the $`m`$-th power of the quadratic character of $`E/F`$ (the splitting of Kudla). It has the following properties for all $`\varphi\in\mathcal S(V(\mathbb A))`$, $`x\in V(\mathbb A)`$, $`b\in\mathbb A_F`$ and $`h\in G(\mathbb A)`$; the actions of $`G'(\mathbb A)`$ and $`G(\mathbb A)`$ commute, and $`\omega(g,h)=\omega(g)\omega(h)`$.

1. $`(\omega(h)\varphi)(x)=\varphi(h^{-1}x)`$.
2. $`(\omega(n(b))\varphi)(x)=\psi_F(b\langle x,x\rangle)\varphi(x)`$.
3. $`(\omega(w)\varphi)(0)=\int_{V(\mathbb A)}\varphi(x)\,dx`$. (This holds because the product of the local Weil constants is $`1`$.)
4. The function $`\Phi_\varphi(g)=(\omega(g)\varphi)(0)`$ on $`G'(\mathbb A)`$ is continuous and satisfies $`\Phi_\varphi(pg)=\Phi_\varphi(g)`$ for $`p\in P(F)`$.

   Moreover:

5. The theta function $`\theta(g,h;\varphi)=\sum_{\xi\in V}(\omega(g,h)\varphi)(\xi)`$ converges absolutely, is continuous on $`G'(\mathbb A)\times G(\mathbb A)`$, and is invariant under left translation of $`h`$ by $`G(F)`$.
6. The Eisenstein series $`\mathcal E(g,\varphi)=\sum_{\gamma\in P(F)\backslash G'(F)}\Phi_\varphi(\gamma g)`$ converges absolutely, and $`\sum_{\gamma}|\Phi_\varphi(\gamma g)|`$ converges uniformly for $`g`$ in compact subsets of $`G'(\mathbb A)`$.
7. (Siegel–Weil formula.) The group $`G(\mathbb A)`$ is unimodular and $`G(F)\backslash G(\mathbb A)`$ is compact. For every nonzero $`G(\mathbb A)`$-invariant finite Radon measure $`dh`$ on $`G(F)\backslash G(\mathbb A)`$, of total mass $`\mathrm{vol}`$, and all $`g\in G'(\mathbb A)`$ and $`\varphi\in\mathcal S(V(\mathbb A))`$,

```math
\int_{G(F)\backslash G(\mathbb A)}\theta(g,h;\varphi)\,dh=\mathrm{vol}\cdot \mathcal E(g,\varphi).
```
