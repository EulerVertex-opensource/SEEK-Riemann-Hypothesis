---
type: proposition
title: "Proposition G3 (Sha_l(Q,e) vanishes when an eigenspace of the class group vanishes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.9 §5 (illustration), Proposition G3 and Corollaries (a)–(c), pp. 161–163"
depends_on: [class_number_real_quadratic_g4]
uses_definitions: [sha_groups_and_lengths]
tags: [part-iii, galois-cohomology, illustration]
---

# Proposition G3 (Sha_l(Q,e) vanishes when an eigenspace of the class group vanishes)

Let $\ell$ be an odd prime, $A$ the $\ell$-part of the class group of $\mathbb Q(\zeta_\ell)$, $\omega$ the Teichmüller character and $A^{(i)}$ the $\omega^i$-eigenspace. Let $e\ne0$. If $A^{(i)}=0$ for $i\equiv-e\bmod\ell-1$, then $\mathrm{Sha}_\ell(\mathbb Q,e)=0$.

Corollaries: (a) for odd $e\ge1$, if $\ell\nmid$ the numerator of $B_{e+1}/(e+1)$ then $\mathrm{Sha}_\ell(\mathbb Q,e)=0$ (Herbrand); (b) for even $e\ge2$ with $(\ell-1)\mid2e$, $\mathrm{Sha}_\ell(\mathbb Q,e)=0$; (c) for even $e\ge2$, if $\ell\nmid h(\mathbb Q(\zeta_\ell+\zeta_\ell^{-1}))$ (Vandiver) then $\mathrm{Sha}_\ell(\mathbb Q,e)=0$.

Not used in the proof (illustration).

## Proof

Transcribed from the source:

*Proof.* Let $F_\infty$ be the field generated over $\mathbb Q$ by all roots of unity of $\ell$-power order, and let $H_\infty\subset G_{\mathbb Q,\ell}$ be the subgroup fixing $F_\infty$; then $\chi_\ell$ identifies $G_{\mathbb Q,\ell}/H_\infty$ with $\mathbb Z_\ell^\times$, and $H_\infty$ acts trivially on $W_e$. The sequence of inflation and restriction reads
$$
0\to H^1(\mathbb Z_\ell^\times,W_e)\to H^1(G_{\mathbb Q,\ell},W_e)\to\mathrm{Hom}(H_\infty,W_e). \tag{III.265}
$$
 The group $\mathbb Z_\ell^\times$ has a topological generator $\gamma_0$, so $H^1(\mathbb Z_\ell^\times,W_e)=W_e/(\gamma_0^{-e}-1)W_e$. This is $0$: $\gamma_0^{-e}-1$ is a nonzero element of $\mathbb Z_\ell$ and $\mathbb Q_\ell/\mathbb Z_\ell$ is divisible. So a class $z$ in $\mathrm{Sha}_\ell(\mathbb Q,e)$ is determined by its restriction $\phi\colon H_\infty\to W_e$, a continuous homomorphism with $\phi(\sigma\sigma'\sigma^{-1})=\chi_\ell(\sigma)^{-e}\phi(\sigma')$ for $\sigma\in G_{\mathbb Q,\ell}$, $\sigma'\in H_\infty$. Since $z$ is trivial on a decomposition group $G_\ell$ at $\ell$, $\phi$ vanishes on $G_\ell\cap H_\infty$, and by the last formula on its conjugates. In particular $\phi$ is unramified at the primes above $\ell$; it is unramified elsewhere by definition of $G_{\mathbb Q,\ell}$. So $\phi$ factors through $X_\infty$, the Galois group over $F_\infty$ of its largest unramified abelian extension of $\ell$-power order. Restricted to $\Pi\subset\mathbb Z_\ell^\times$ the formula says $\phi(\varpi\cdot z')=\omega(\varpi)^{-e}\phi(z')$, so $\phi$ factors through the part $X_\infty^{(i)}$ on which $\Pi$ acts by $\omega^{i}$, $i\equiv-e$. Let $\Gamma=\mathrm{Gal}(F_\infty/\mathbb Q(\zeta_\ell))$, with generator $\gamma$. One prime of $\mathbb Q(\zeta_\ell)$ ramifies in $F_\infty$, and it ramifies totally; hence $X_\infty/(\gamma-1)X_\infty\cong A$ [Was82, Prop. 13.22, at the bottom level]. The proposition does not state that the isomorphism commutes with $\Pi$. It does. Let $H$ be the largest unramified abelian extension of $\mathbb Q(\zeta_\ell)$ of $\ell$-power degree. The isomorphism is the restriction $X_\infty\to\mathrm{Gal}(H/\mathbb Q(\zeta_\ell))$, which has kernel $(\gamma-1)X_\infty$, followed by the inverse of the Artin map $A\to\mathrm{Gal}(H/\mathbb Q(\zeta_\ell))$. An element $\varpi$ of $\mathrm{Gal}(F_\infty/\mathbb Q)=\mathbb Z_\ell^\times$ acts on both Galois groups by conjugation with a lift of $\varpi$, and restriction commutes with this. The Artin map sends $\varpi\mathfrak a$ to the conjugate by $\varpi$ of the image of $\mathfrak a$. So $X^{(i)}_\infty/(\gamma-1)=A^{(i)}=0$, and $X^{(i)}_\infty=0$ by Nakayama's lemma for compact modules over $\mathbb Z_\ell[[\Gamma]]$ [Was82, Lemma 13.16]. Hence $\phi=0$.

*Proof.* We use this fact: if $F\subset\mathbb Q(\zeta_\ell)$ is a subfield, then the $\ell$-part of the class group of $F$ is the part of $A$ fixed by $\mathrm{Gal}(\mathbb Q(\zeta_\ell)/F)$. Indeed, write $L=\mathbb Q(\zeta_\ell)$ in this proof, let $j\colon\mathrm{Cl}(F)\to\mathrm{Cl}(L)$ be the map that extends ideals, and $N\colon\mathrm{Cl}(L)\to\mathrm{Cl}(F)$ the norm. Then
$$
N\circ j=[L:F]\ \text{ on }\mathrm{Cl}(F),\qquad j\circ N=\sum_{\sigma\in\mathrm{Gal}(L/F)}\sigma\ \text{ on }\mathrm{Cl}(L). \tag{III.268}
$$
 The degree $[L:F]$ is prime to $\ell$. By the first identity $j$ is injective on the $\ell$-part. By the second, a class $z$ of $A$ fixed by $\mathrm{Gal}(L/F)$ satisfies $j(N(z))=[L:F]\,z$, so it lies in the image of $j$; and the image of $j$ is fixed by $\mathrm{Gal}(L/F)$. (a) Here $i\equiv-e$ is odd. If $(\ell-1)\mid(e+1)$ then $i\equiv1$ and $A^{(1)}=0$ [Was82, Prop. 6.16]. Otherwise take $3\le i\le\ell-2$. By Herbrand's theorem [Was82, Thm. 6.17], $A^{(i)}=0$ unless $\ell\mid B_{\ell-i}$; and $B_{\ell-i}/(\ell-i)\equiv B_{e+1}/(e+1)\pmod\ell$ by Kummer's congruence [Was82, Cor. 5.14], since $\ell-i\equiv e+1\not\equiv0\pmod{\ell-1}$. (b) If $(\ell-1)\mid e$ then $i\equiv0$ and $A^{(0)}$ is the $\ell$-part of the class group of $\mathbb Q$, by the fact above. Otherwise $(\ell-1)/2$ divides $e$ and is even, so $\ell\equiv1\pmod4$ and $i\equiv(\ell-1)/2$. The part of $A$ fixed by the squares in $\Pi$ is $A^{(0)}\oplus A^{((\ell-1)/2)}$, and the field fixed by the squares is $\mathbb Q(\sqrt\ell)$. So $A^{((\ell-1)/2)}$ is the $\ell$-part of the class group of $\mathbb Q(\sqrt\ell)$. It is $0$, because the class number is less than $\ell$ (Lemma G4). (c) For even $e$, $A^{(i)}$ lies in the part of $A$ fixed by complex conjugation, which is the $\ell$-part of the class group of the real subfield.
