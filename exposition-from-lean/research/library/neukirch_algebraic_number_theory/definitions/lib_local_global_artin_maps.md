---
type: definition
title: "Local and global Artin maps of a number field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Local symbol: Ch. V §1, p. 320-321 (PDF p. 333-334), infinite extensions Ch. IV §6, p. 303 (PDF p. 317); uniformizer to Frobenius: Ch. IV, Prop. (5.7), p. 295 (PDF p. 309) and Prop. (6.5), p. 303 (PDF p. 317), with Ch. V §1, p. 320 (PDF p. 333); units to inertia: Ch. V, Thm. (6.2), p. 354 (PDF p. 367); archimedean: Ch. V §1, p. 321 (PDF p. 334); decomposition groups: Ch. II, Prop. (9.6), p. 170 (PDF p. 185); global map as product: Ch. VI §5, p. 387-388 (PDF p. 399-400), Prop. (5.6) and Cor. (5.7), p. 391-393 (PDF p. 403-405); Hecke character: Ch. VII, Def. (6.11), p. 480 (PDF p. 491)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, $`\overline K`$ an algebraic closure, and $`G_K=\mathrm{Gal}(\overline K/K)`$ with the Krull topology. Write

```math
G_K^{\mathrm{ab}}=G_K/\overline{[G_K,G_K]}=\mathrm{Gal}(K^{\mathrm{ab}}/K)
```

for its topological abelianization, where $`K^{\mathrm{ab}}\subseteq\overline K`$ is the maximal abelian extension of $`K`$.

**Local Artin map at a place.** Let $`v`$ be a place of $`K`$ with completion $`K_v`$, and let $`w`$ be a place of $`\overline K`$ above $`v`$, with decomposition group $`G_w=\{\sigma\in G_K: w\circ\sigma=w\}`$. Completion at $`w`$ identifies $`\mathrm{Gal}(\overline{K_v}/K_v)`$ with $`G_w`$, hence $`\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)`$ with $`G_w^{\mathrm{ab}}`$. The local Artin map of $`K`$ at $`v`$ is the composite

```math
\mathrm{Art}_v\colon K_v^\times\xrightarrow{(\,\cdot\,,K_v^{\mathrm{ab}}/K_v)}\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)=G_w^{\mathrm{ab}}\longrightarrow G_K^{\mathrm{ab}},
```

of the local norm residue symbol and the map induced by the inclusion $`G_w\subseteq G_K`$. The places of $`\overline K`$ above $`v`$ are conjugate under $`G_K`$, and $`G_{\sigma w}=\sigma G_w\sigma^{-1}`$, so $`\mathrm{Art}_v`$ does not depend on the choice of $`w`$. The normalization is the one of the local reciprocity law. If $`v`$ is finite with residue field of $`q_v`$ elements, then $`\mathrm{Art}_v`$ sends every uniformizer of $`K_v`$ to an element acting on the maximal unramified extension of $`K_v`$ as the arithmetic Frobenius $`x\mapsto x^{q_v}`$ on residue fields, and it sends $`\mathcal O_{K_v}^\times`$ into the image of the inertia group of $`w`$. If $`v`$ is real, $`\mathrm{Art}_v(a)`$ is the complex conjugation attached to $`w`$ when $`a<0`$ and is $`1`$ when $`a>0`$. If $`v`$ is complex, $`\mathrm{Art}_v`$ is trivial.

**Global Artin map.** Let $`I_K`$ be the idele group of $`K`$. For $`\alpha=(\alpha_v)_v\in I_K`$ put

```math
\mathrm{Art}_K(\alpha)=\prod_v\mathrm{Art}_v(\alpha_v)\in G_K^{\mathrm{ab}}.
```

The product makes sense because, for every finite abelian extension $`L/K`$, almost all factors have trivial image in $`\mathrm{Gal}(L/K)`$. This $`\mathrm{Art}_K`$ is the global norm residue symbol $`(\,\cdot\,,K^{\mathrm{ab}}/K)`$. On the group of finite ideles $`\mathbb A_{K,f}^\times\subseteq I_K`$, the ideles with component $`1`$ at every archimedean place, it is the product over the finite places only:

```math
\mathrm{Art}_K(a)=\prod_{v\nmid\infty}\mathrm{Art}_v(a_v)\qquad(a\in\mathbb A_{K,f}^\times).
```

**Characters.** A continuous character $`\chi\colon G_K\to\mathbb Q/\mathbb Z`$, with $`\mathbb Q/\mathbb Z`$ discrete, factors through $`G_K^{\mathrm{ab}}`$. Its composite with the global Artin map is the character

```math
\alpha\longmapsto\chi\bigl(\mathrm{Art}_K(\alpha)\bigr)=\sum_v\chi\bigl(\mathrm{Art}_v(\alpha_v)\bigr)
```

of $`I_K`$, in which almost all terms vanish, and the attached complex character is $`\omega_\chi(\alpha)=\exp\bigl(2\pi i\,\chi(\mathrm{Art}_K(\alpha))\bigr)`$. By the global reciprocity law $`\omega_\chi`$ is trivial on the diagonally embedded $`K^\times`$, so it is a Hecke character of finite order of $`K`$. Its restriction to $`\mathbb A_{K,f}^\times`$ is $`a\mapsto\exp\bigl(2\pi i\,\chi(\mathrm{Art}_K(a))\bigr)`$.

Some authors use the geometric normalization instead, in which uniformizers go to inverses of arithmetic Frobenius elements. It differs from the one above by composing with $`\sigma\mapsto\sigma^{-1}`$ on $`G_K^{\mathrm{ab}}`$.
