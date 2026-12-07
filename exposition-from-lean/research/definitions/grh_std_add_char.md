---
type: definition
title: "Additive character on the ring attached to a number field"
status: draft
depends_on: [grh_a, lib_standard_additive_character_adeles, grh_psi_f]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "stdAddChar"
  module: "Lib.Adelic.Adeles.AdditiveCharDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharDefs.lean"
  lines: "32-33"
  statement_hash: "1de32f586a29"
  proof_hash: "fc3ea1a021a8"
---

## Statement

For a number field $`E`$, the formula below defines an additive character $`\psi_E`$ on the attached ring $`\mathbb{C}^{V^{\infty}(E)}\times\mathbb{A}_f(E)`$. When $`E`$ is totally complex, $`\psi_E`$ is the standard additive character of its adele ring.

**Scope and conventions.** $`E`$ is a number field. $`\mathbb{A}_E=\mathbb{A}(E)=(V^{\infty}(E)\to\mathbb{C})\times\mathbb{A}_f(E)`$, where $`\mathbb{A}_f(E)`$ is the finite adele ring of $`E`$, $`V^{\infty}(E)`$ is the set of infinite places of $`E`$, and the group law is componentwise addition. $`\mathbb{T}=\{z\in\mathbb{C}:|z|=1\}`$ is the unit circle, a multiplicative group. $`\mathbf{e}:\mathbb{R}\to\mathbb{T}`$ is an additive character, so $`\mathbf{e}(s+t)=\mathbf{e}(s)\mathbf{e}(t)`$. Its explicit formula is $`\mathbf{e}(t)=\exp(2\pi i t)`$. The underlying function of this additive character is given by the circle exponential at twice $`\pi`$ times its input. Here $`\psi_f:\mathbb{A}_f(E)\to\mathbb{T}`$ is the standard additive character of the finite adeles.

**Definition.** For $`x=(x_\infty,x_f)\in\mathbb{A}_E`$ with $`x_\infty:V^{\infty}(E)\to\mathbb{C}`$ and $`x_f\in\mathbb{A}_f(E)`$, define

```math
\psi_E(x)=\mathbf{e}\Big(-\sum_{w\in V^{\infty}(E)}2\,\mathrm{Re}\,x_\infty(w)\Big)\cdot\psi_f(x_f)\in\mathbb{T}.
```

This is an additive character $`\mathbb{A}_E\to\mathbb{T}`$. The definition satisfies two axioms:

- $`\psi_E(0)=1`$.
- $`\psi_E(x+y)=\psi_E(x)\,\psi_E(y)`$ for all $`x,y\in\mathbb{A}_E`$.

No extra normalization is imposed beyond the formula. With $`\mathbf{e}(t)=\exp(2\pi it)`$, the archimedean factor is $`\exp\big(-2\pi i\sum_w 2\,\mathrm{Re}\,x_\infty(w)\big)`$.

The proof in the formalization also uses the following results.

- The ring $`\mathbb{C}^{V^{\infty}(E)}\times\mathbb{A}_f(E)`$ attached to the number field $`E`$ [↗](grh_a.md)
- [The standard additive character of the finite adeles](grh_psi_f.md)

The character $`\psi_f`$ is the finite factor of Tate's standard additive character of the adele ring [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, Tate, §2.2, p. 309 (scan p. 163), definition of $`\lambda`$ before Lemma 2.2.2, definition of Λ after its proof, and Lemma 2.2.3; §4.1, p. 328 (scan p. 173), Definition 4.1.1, definition of Λ(x), and Theorem 4.1.1; Lemma 4.1.3 (1)–(2), p. 329 (scan p. 173); Lemma 4.1.5 and its proof, p. 331 (scan p. 174)]. When $`E`$ is totally complex, $`\psi_E`$ agrees with Tate's full adelic character. At a real place, Tate's local factor is $`\exp(-2\pi i x)`$ and the formula above gives $`\exp(-4\pi i x)`$ on the real coordinate.

## Relation to the standard definition

When $`E`$ is totally complex, as the CM fields of this project are, $`\mathbb A_E`$ is the adele ring of $`E`$ and $`\psi_E`$ is the character $`\psi`$ of [Standard additive character of the adele ring](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), since $`\mathrm{Tr}_{\mathbb C/\mathbb R}(z)=2\mathrm{Re}z`$ at a complex place and $`\psi_{E,f}`$ is its finite part. At a real place of $`E`$ the formula here differs from the standard local factor $`\exp(-2\pi i x)`$ on $`\mathbb R`$.

## Proof

Let $`w_0`$ be a real place of the number field $`E`$ and let $`x\in\mathbb R`$. In the attached ring $`\mathbb A_E=(V^\infty(E)\to\mathbb C)\times\mathbb A_f(E)`$, view $`x`$ as a complex coordinate with zero imaginary part. By [Definition A.104](grh_std_add_char.md) and the formula $`\mathbf{e}(t)=\exp(2\pi i t)`$, for $`z=(z_\infty,z_f)`$ we have

```math
\begin{aligned}
\psi_E(z)
&=\exp\!\left(-2\pi i\sum_{w\in V^\infty(E)}2\,\mathrm{Re}\,z_\infty(w)\right)\psi_f(z_f)\\
&=\left(\prod_{w\in V^\infty(E)}\exp\!\left(-4\pi i\,\mathrm{Re}\,z_\infty(w)\right)\right)\psi_f(z_f).
\end{aligned}
```

The product is finite and $`\mathrm{Re}\,x=x`$, so the $`w_0`$ factor is $`\exp(-4\pi i x)`$. Equivalently, put $`x`$ at $`w_0`$ and zero at every other infinite coordinate, and take $`z_f=0`$. In the formula for $`\psi_f(0)`$ from the definition of the standard additive character of the finite adeles cited above, we may choose $`a=0`$ because $`0-0\in\widehat{\mathcal O}_E`$. Thus $`\psi_f(0)=\mathbf{e}(\mathrm{Tr}_{E/\mathbb Q}(0))=1`$, so the full character on this input also equals $`\exp(-4\pi i x)`$.

On the real completion of $`\mathbb Q`$, Tate sets $`\lambda(t)=-t\bmod\mathbb Z`$ in Case 1 before Lemma 2.2.2. Immediately after the proof of that lemma, he defines $`\Lambda(\xi)=\lambda(\mathrm{Tr}_{k/\mathbb R}(\xi))`$ for an archimedean completion $`k`$ and takes the local character $`\xi\mapsto\exp(2\pi i\Lambda(\xi))`$ [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §2.2, p. 309]. The exponential is well defined on classes modulo $`\mathbb Z`$. The display preceding Theorem 4.1.1 gives the adelic character as the product of the local characters, with parameter $`1`$ at each place for the standard character [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §4.1, p. 328]. On the adele with coordinate $`x`$ at $`w_0`$ and zero at every other place, the product reduces to the $`w_0`$ factor because every local character takes $`0`$ to $`1`$.

At $`w_0`$ the completion is $`k=\mathbb R`$. Multiplication by $`x`$ on the one-dimensional $`\mathbb R`$-vector space $`\mathbb R`$ has trace $`x`$. Hence Tate's real local factor is

```math
\exp(2\pi i\Lambda(x))=\exp(-2\pi i x).
```

The same real formula appears in the first bullet after Definition 4.5 in Poonen's *Tate's Thesis*, §4.3. The definition of the standard additive character of the adele ring gives the archimedean trace formula $`\exp(-2\pi i\,\mathrm{Tr}_{k/\mathbb R}(\xi))`$ and specializes it at a real place, where the trace is the identity [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §2.2, p. 309].

*Results from the literature on which this result depends:* Standard additive character of the adele ring [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §4.1, Definition 4.1.1, p. 328; §2.2, p. 309].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharDefs.lean#L32-L33)

```lean
def stdAddChar : AddChar (𝔸 E) Circle := ⟨fun x ↦ 𝐞 (-∑ w, 2 * (x.1 w).re) * ψf E x.2,
  by simp, by simp [mul_add, map_add_eq_mul]; grind⟩
```
