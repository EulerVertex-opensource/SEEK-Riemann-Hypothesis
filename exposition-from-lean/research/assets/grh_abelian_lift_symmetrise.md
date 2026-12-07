---
type: lemma
title: "Evaluation of a symmetrised Galois character on the Artin image of a finite idele"
status: draft
source:
  kind: note
depends_on: [grh_artin_map_adele_norm]
uses_definitions: [grh_symmetrise, grh_artin_map_2, grh_conj_gal_2, grh_is_pro_galois, grh_cm_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZChar.abelianLift_symmetrise"
  module: "Lib.ClassField.Grunwald.Grunwald"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Grunwald/Grunwald.lean"
  lines: "62-64"
  statement_hash: "cd46275f2f92"
  proof_hash: "1f9bf1ffcd41"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ with its profinite topology and $`G^{\mathrm{ab}}=G/\overline{[G,G]}`$ for its topological abelianisation. Let $`\mathsf c`$ be the fixed complex conjugation on $`\Omega`$, and write $`g^{\mathsf c}=\mathsf c g\mathsf c`$ for $`g\in G`$, the [conjugation by complex conjugation](../definitions/grh_conj_gal_2.md). Let $`\mathrm{Art}\colon (\mathbb A_{E,f})^\times\to G^{\mathrm{ab}}`$ be the [global Artin map](../definitions/grh_artin_map_2.md) on the units of the finite adele ring. Write $`a^\star=\bar\cdot_{\mathbb A_f}(a)`$ for the involution on these units induced by the map on finite adeles attached to complex conjugation $`x\mapsto\bar x`$ of $`E`$.

For every continuous character $`\chi\colon G\to\mathbb Q/\mathbb Z`$, with discrete target, define its [symmetrisation](../definitions/grh_symmetrise.md) $`\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(g^{\mathsf c})`$. For a continuous character $`\psi`$, let $`\psi^{\mathrm{ab}}\colon G^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ denote its induced homomorphism on the topological abelianisation, with the target group written multiplicatively. Then for every finite idele $`a\in(\mathbb A_{E,f})^\times`$,
```math
(\chi^{\mathrm{sym}})^{\mathrm{ab}}\bigl(\mathrm{Art}(a)\bigr)
=
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(a)\bigr)\,
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(a^\star)\bigr).
```

## Proof

Write $`i_E\colon E\hookrightarrow\Omega`$ for the chosen embedding and $`[h]_G`$ for the class of $`h\in G`$ in $`G^{\mathrm{ab}}=G/\overline{[G,G]}`$. Since the quotient map $`G\to G^{\mathrm{ab}}`$ is surjective, choose $`g\in G`$ with $`\mathrm{Art}(a)=[g]_G`$.

We show that $`\mathrm{Art}(a^\star)=[g^{\mathsf c}]_G`$ using [norm compatibility of the global Artin map on finite ideles](grh_artin_map_adele_norm.md). Set $`K=E`$ and $`L=E`$, both with the chosen embedding $`i_E\colon E\hookrightarrow\Omega`$, and give $`L`$ the $`K`$-algebra structure whose structure map $`\iota\colon K\to L`$ is complex conjugation $`\iota(x)=\bar x`$. Because $`\iota`$ is a field automorphism of $`E`$, we have $`[L:K]=1`$ with basis $`\{1\}`$. Under this algebra structure, the induced homomorphism of finite adele rings $`\phi\colon\mathbb A_{K,f}\to\mathbb A_{L,f}`$ is the continuous ring endomorphism $`\bar\cdot_{\mathbb A_f}`$ of $`\mathbb A_{E,f}`$ extending $`\iota`$. Since $`\mathbb A_{E,f}`$ is Hausdorff, $`E`$ is dense in $`\mathbb A_{E,f}`$, and $`\phi(\phi(x))=\bar{\bar x}=x`$ for all $`x\in E`$, we have $`\phi\circ\phi=\mathrm{id}_{\mathbb A_{E,f}}`$, so $`(a^\star)^\star=a`$. Moreover, $`\mathbb A_{L,f}`$ is a free $`\mathbb A_{K,f}`$-module of rank $`[L:K]=1`$ with basis $`\{1\}`$, so for every $`u\in\mathbb A_{K,f}`$, multiplication by $`\phi(u)=u^\star`$ on $`\mathbb A_{L,f}`$ is scalar multiplication by $`u`$, whose determinant—the finite-adele algebra norm $`\mathbb A_{L,f}\to\mathbb A_{K,f}`$—equals $`u^1=u`$. Applying this to the underlying finite adele of $`a^\star`$ and using $`(a^\star)^\star=a`$ shows that the induced norm map on units satisfies $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}(a)=a^\star`$.

Now take $`\Gamma=\Gamma'=G=\mathrm{Gal}(\Omega/E)`$ with its profinite (Krull) topology and tautological action on $`\Omega`$, which is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/E`$, and let $`j=\mathsf c\colon\Omega\to\Omega`$ be the [fixed complex conjugation](../definitions/grh_cm_conj.md), a unital ring homomorphism (indeed a $`\mathbb Q`$-automorphism of $`\Omega`$). By definition of $`\mathsf c`$, there is a unital ring embedding $`\tau\colon\Omega\hookrightarrow\mathbb C`$ satisfying $`\tau(\mathsf c(z))=\overline{\tau(z)}`$ for every $`z\in\Omega`$. Then $`\tau(\mathsf c(\mathsf c(z)))=\overline{\overline{\tau(z)}}=\tau(z)`$, so injectivity of $`\tau`$ gives $`\mathsf c^2=\mathrm{id}_\Omega`$. Because $`\tau\circ i_E\colon E\hookrightarrow\mathbb C`$ is a complex embedding of the CM field $`E`$, complex conjugation on $`E`$ satisfies $`\tau(i_E(\bar x))=\overline{\tau(i_E(x))}=\tau(\mathsf c(i_E(x)))`$ for all $`x\in E`$, whence $`\mathsf c(i_E(x))=i_E(\iota(x))`$ by injectivity of $`\tau`$. Furthermore, since $`g^{\mathsf c}=\mathsf c g\mathsf c`$ and $`\mathsf c^2=\mathrm{id}_\Omega`$, every $`z\in\Omega`$ satisfies

```math
\mathsf c\bigl(g^{\mathsf c}(z)\bigr) = \mathsf c\bigl(\mathsf c(g(\mathsf c(z)))\bigr) = g\bigl(\mathsf c(z)\bigr).
```

Applying [norm compatibility of the global Artin map on finite ideles](grh_artin_map_adele_norm.md) with $`y=a`$, target element $`g^{\mathsf c}\in G`$, source element $`g\in G`$ (with $`\mathrm{Art}(a)=[g]_G`$), and $`j=\mathsf c`$ therefore yields

```math
\mathrm{Art}(a^\star) = \mathrm{Art}\bigl(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(a)\bigr) = [g^{\mathsf c}]_G.
```

Finally, for any continuous character $`\psi\colon G\to\mathbb Q/\mathbb Z`$ and any $`h\in G`$, the induced homomorphism $`\psi^{\mathrm{ab}}`$ sends $`[h]_G`$ to $`\psi(h)`$ written multiplicatively. Since $`\mathrm{Art}(a)=[g]_G`$ and $`\mathrm{Art}(a^\star)=[g^{\mathsf c}]_G`$, the left-hand side $`(\chi^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}(a))`$ is $`\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(g^{\mathsf c})`$ written multiplicatively, and the right-hand side $`\chi^{\mathrm{ab}}(\mathrm{Art}(a))\,\chi^{\mathrm{ab}}(\mathrm{Art}(a^\star))`$ is the multiplicative product of $`\chi(g)`$ and $`\chi(g^{\mathsf c})`$, which is the same element.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Grunwald/Grunwald.lean#L62-L64)

```lean
lemma QZChar.abelianLift_symmetrise a : abelianLift (symmetrise χ) (artinMap _ a) =
  abelianLift χ (artinMap _ a) * abelianLift χ (artinMap _ (star a)) := by
  rcases h : artinMap _ a; exact artinMap_star _ h ▸ rfl
```
