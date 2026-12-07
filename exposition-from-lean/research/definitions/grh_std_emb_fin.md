---
type: definition
title: "Finite-adelic embedding of the rational unitary group for the standard space"
status: draft
source:
  kind: note
  location: "Appendix A, item A.122 of the paper"
depends_on: [grh_space_2, grh_std_space_2]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "stdEmbFin"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "320-320"
---

## Statement

The finite-adelic embedding of the rational unitary group for the standard space is the group homomorphism $`U(I_n)(E)\to G_f(E,n)`$ sending a matrix $`\gamma\in\mathrm{GL}_n(E)`$ with $`\gamma^H\gamma=I_n`$ to the finite-adelic component of its image in the adelic unitary group, namely the matrix $`\iota_f(\gamma)\in G_f(E,n)`$ obtained by applying the canonical diagonal embedding $`\iota_f\colon E\to\mathbb{A}_{E,f}`$ entrywise. It is the specialization of the finite-adelic rational embedding of a general framed space to the standard definite space.

**Conventions and unitary groups.** Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding $`\Phi_v\colon E\to\mathbb{C}`$ inducing each infinite place $`v`$ of $`E`$, and let $`n`$ be a finite index set (possibly empty). Write $`\mathbb{A}_{E,f}`$ for the ring of finite adeles of $`E`$ and

```math
\mathbb{A}_E = \left(\prod_{v\mid\infty}\mathbb{C}\right)\times \mathbb{A}_{E,f}
```

for the adele ring of $`E`$. Equip $`E`$ with CM complex conjugation, $`\mathbb{C}`$ with complex conjugation, $`\mathbb{A}_{E,f}`$ with the involution induced by CM conjugation on $`E`$, and $`\mathbb{A}_E`$ with the componentwise involution. Let $`\iota_f\colon E\to\mathbb{A}_{E,f}`$ be the canonical diagonal embedding and let

```math
\iota\colon E\to\mathbb{A}_E,\qquad a\mapsto\bigl((v\mapsto \Phi_v(a)),\,\iota_f(a)\bigr),
```

be the diagonal embedding into the adeles; both $`\iota_f`$ and $`\iota`$ are ring homomorphisms commuting with the involutions. Ring homomorphisms act entrywise on matrices, and $`M^H`$ denotes the conjugate transpose of a matrix $`M`$ with respect to the involution on its entry ring.

For any commutative ring $`R`$ with involution and any $`J\in\mathrm{Mat}_{n\times n}(R)`$, the unitary group of $`J`$ over $`R`$ is

```math
U(J)(R) = \{g\in\mathrm{GL}_n(R) : g^H J g = J\}.
```

For a sign vector $`s\colon n\to\{\pm 1\}`$, define the standard adelic form

```math
J_{s,\mathbb A_E} = \mathrm{diag}_{i\in n}\bigl((v\mapsto s(i)),\,1\bigr) \in \mathrm{Mat}_{n\times n}(\mathbb{A}_E),
```

whose component at each infinite place $`v`$ is $`\mathrm{diag}(s)\in\mathrm{Mat}_{n\times n}(\mathbb{C})`$ and whose finite-adelic component is the identity matrix $`I_n\in\mathrm{Mat}_{n\times n}(\mathbb{A}_{E,f})`$. The archimedean unitary group for signs $`s`$, the finite-adelic unitary group, and the adelic unitary group for signs $`s`$ are

```math
\begin{aligned}
G_\infty(E,s) &= \prod_{v\mid\infty} U(\mathrm{diag}(s))(\mathbb{C}), \\
G_f(E,n) &= U(I_n)(\mathbb{A}_{E,f}) = \{g\in\mathrm{GL}_n(\mathbb{A}_{E,f}) : g^H g = I_n\}, \\
G(E,s) &= G_\infty(E,s)\times G_f(E,n).
\end{aligned}
```

Notice that $`G_\infty(E,s)`$ depends on the sign vector $`s`$, whereas the finite-adelic factor $`G_f(E,n)`$ is the unitary group of the identity matrix $`I_n`$ for every $`s`$. Identifying $`\mathrm{Mat}_{n\times n}(\mathbb{A}_E)`$ entrywise with $`\bigl(\prod_{v\mid\infty}\mathrm{Mat}_{n\times n}(\mathbb{C})\bigr)\times\mathrm{Mat}_{n\times n}(\mathbb{A}_{E,f})`$ yields a canonical group isomorphism

```math
G(E,s) \xrightarrow{\;\sim\;} U(J_{s,\mathbb A_E})(\mathbb{A}_E) = \{g\in\mathrm{GL}_n(\mathbb{A}_E) : g^H J_{s,\mathbb A_E} g = J_{s,\mathbb A_E}\},
```

under which the second projection $`\mathrm{pr}_2\colon G(E,s)\to G_f(E,n)`$ corresponds to applying the finite-adelic projection $`\pi_f\colon\mathbb{A}_E\to\mathbb{A}_{E,f}`$ entrywise.

**General space and finite-adelic embedding.** A [framed space](grh_space_2.md) $`V=(J,x)`$ of signs $`s`$ ([Definition A.120](grh_space_2.md)) consists of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and an invertible matrix $`x\in\mathrm{GL}_n(\mathbb{A}_E)`$ satisfying the Gram identity

```math
x^H\,\iota(J)\,x = J_{s,\mathbb A_E}.
```

For any $`\gamma\in U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^H J\gamma=J\}`$, compatibility of $`\iota`$ with the involutions gives $`\iota(\gamma)^H\iota(J)\iota(\gamma)=\iota(J)`$, and the Gram identity gives

```math
\begin{aligned}
(x^{-1}\iota(\gamma)x)^H J_{s,\mathbb A_E} (x^{-1}\iota(\gamma)x)
&= x^H \iota(\gamma)^H (x^{-1})^H \bigl(x^H \iota(J) x\bigr) x^{-1} \iota(\gamma) x \\
&= x^H \iota(\gamma)^H \iota(J) \iota(\gamma) x
= x^H \iota(J) x
= J_{s,\mathbb A_E}.
\end{aligned}
```

Hence $`x^{-1}\iota(\gamma)x\in U(J_{s,\mathbb A_E})(\mathbb{A}_E)`$, and passing through the isomorphism $`U(J_{s,\mathbb A_E})(\mathbb{A}_E)\cong G(E,s)`$ defines the rational embedding homomorphism

```math
U(J)(E)\to G(E,s),\qquad \gamma\mapsto \bigl((\pi_v(x^{-1}\iota(\gamma)x))_{v\mid\infty},\,\pi_f(x^{-1}\iota(\gamma)x)\bigr),
```

where $`\pi_v\colon\mathbb{A}_E\to\mathbb{C}`$ (for each infinite place $`v`$) and $`\pi_f\colon\mathbb{A}_E\to\mathbb{A}_{E,f}`$ act entrywise. Composing with the second projection $`\mathrm{pr}_2\colon G(E,s)\to G_f(E,n)`$ gives the general finite-adelic embedding homomorphism

```math
U(J)(E)\to G_f(E,n),\qquad \gamma\mapsto \pi_f(x^{-1}\iota(\gamma)x).
```

**Standard space and definition.** The [standard definite space](grh_std_space_2.md) for $`(E,n)`$ ([Definition A.121](grh_std_space_2.md)) is the framed space with constant sign vector $`s=\mathbf{1}`$ (taking value $`1`$ on every $`i\in n`$), rational form $`J=I_n\in\mathrm{Mat}_{n\times n}(E)`$, and adelic point $`x=I_n\in\mathrm{GL}_n(\mathbb{A}_E)`$, which satisfies $`I_n^H\,\iota(I_n)\,I_n = I_n = J_{\mathbf{1},\mathbb A_E}`$. Specializing the general finite-adelic embedding to this standard space yields the group homomorphism

```math
U(I_n)(E)\to G_f(E,n),\qquad \gamma\mapsto \iota_f(\gamma),
```

where $`U(I_n)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^H\gamma=I_n\}`$. Indeed, since $`J=I_n`$ and $`x=I_n`$, we have $`x^{-1}\iota(\gamma)x=\iota(\gamma)`$ and $`\pi_f(\iota(\gamma))=\iota_f(\gamma)`$, so the map sends each $`\gamma\in U(I_n)(E)`$ to the matrix in $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb{A}_{E,f}):g^H g=I_n\}`$ obtained by applying $`\iota_f\colon E\to\mathbb{A}_{E,f}`$ entrywise. The parameters of the construction are the CM field $`E`$ (with its CM type) and the finite index set $`n`$, with sign vector $`s=\mathbf{1}`$ fixed by the standard space.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L320-L320)

```lean
abbrev stdEmbFin := (stdSpace E n).embFin
```
