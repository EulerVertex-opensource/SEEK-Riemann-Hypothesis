---
type: definition
title: "Finite-adelic image of the rational unitary group $`U_n(E)`$ for the standard definite space"
status: draft
source:
  kind: note
  location: "Appendix A, item A.123 of the paper"
depends_on: [grh_space_2, grh_std_space_2]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "stdRatPoints"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "324-324"
---

## Statement

**Description.** The subgroup $`\Gamma_{I_n,f}=\Gamma_f(V_0)`$ of the finite adelic unitary group $`G_f(E,n)`$ is formed by the finite-adelic parts of the images of the rational points of the standard definite unitary group $`U(I_n)(E)`$ associated with the standard definite framed Hermitian space $`V_0`$.

**Definition.** Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding $`\Phi_w\colon E\hookrightarrow \mathbb C`$ inducing each infinite place $`w`$ of $`E`$, and let $`n`$ be a finite index set (possibly empty). Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and

```math
\mathbb A_E = \left(\prod_{w\mid\infty}\mathbb C\right)\times\mathbb A_{E,f}
```

for the adele ring of $`E`$. Let $`\iota\colon E\to\mathbb A_E`$ be the diagonal ring embedding whose infinite components are $`(\Phi_w)_{w\mid\infty}`$ and whose finite component is the canonical embedding $`\iota_f\colon E\to\mathbb A_{E,f}`$. Equip $`E`$ with its CM conjugation, $`\mathbb C`$ with complex conjugation, $`\mathbb A_{E,f}`$ with the continuous ring involution extending CM conjugation on $`E`$ along $`\iota_f`$, and $`\mathbb A_E`$ with the product involution; both $`\iota`$ and $`\iota_f`$ commute with these involutions. For any matrix $`M`$ over one of these rings, write $`M^H`$ for its conjugate transpose with respect to the corresponding involution, and apply ring homomorphisms (such as $`\iota`$, $`\iota_f`$, and the projections $`\pi_w\colon \mathbb A_E\to\mathbb C`$ and $`\pi_f\colon \mathbb A_E\to\mathbb A_{E,f}`$) entrywise to matrices.

For a commutative ring $`R`$ with involution and a matrix $`B\in M_n(R)`$, define the unitary group

```math
U(B)(R) = \{g\in \mathrm{GL}_n(R) : g^H B g = B\}.
```

In particular, the finite adelic unitary group is

```math
G_f(E,n) = U(I_n)(\mathbb A_{E,f}) = \{g\in\mathrm{GL}_n(\mathbb A_{E,f}) : g^H g = I_n\}.
```

For a sign function $`s\colon n\to\{\pm 1\}`$, let $`J_{s,\mathbb A_E}\in M_n(\mathbb A_E)`$ be the diagonal adelic sign form equal to $`\mathrm{diag}(s)`$ at every infinite place $`w\mid\infty`$ and to $`I_n`$ on $`\mathbb A_{E,f}`$, and define the adelic unitary group of signature $`s`$ by

```math
G(E,s) = G_\infty(E,s)\times G_f(E,n), \qquad G_\infty(E,s) = \prod_{w\mid\infty} U(\mathrm{diag}(s))(\mathbb C).
```

Assembling the infinite and finite components entrywise gives a canonical group isomorphism $`G(E,s)\xrightarrow{\sim} U(J_{s,\mathbb A_E})(\mathbb A_E)`$, whose inverse sends $`g\in U(J_{s,\mathbb A_E})(\mathbb A_E)`$ to $`((\pi_w(g))_{w\mid\infty},\,\pi_f(g))`$.

For a general [framed Hermitian space (Definition A.120)](grh_space_2.md) $`V=(J,x)`$ of index set $`n`$ and signature $`s`$—consisting of a matrix $`J\in M_n(E)`$ and an adelic matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying the Gram identity $`x^H \iota(J) x = J_{s,\mathbb A_E}`$—and any $`\gamma\in U(J)(E)`$, the Gram identity and involution-compatibility of $`\iota`$ give

```math
\begin{aligned}
(x^{-1}\iota(\gamma)x)^H\,J_{s,\mathbb A_E}\,(x^{-1}\iota(\gamma)x)
&= x^H \iota(\gamma)^H (x^{-1})^H (x^H \iota(J) x) x^{-1} \iota(\gamma) x \\
&= x^H \iota(\gamma^H J \gamma) x
= x^H \iota(J) x
= J_{s,\mathbb A_E},
\end{aligned}
```

so $`x^{-1}\iota(\gamma)x\in U(J_{s,\mathbb A_E})(\mathbb A_E)\cong G(E,s)`$. Under this identification:

- conjugation by $`x`$ defines a group homomorphism $`U(J)(E)\to G(E,s)`$ sending $`\gamma`$ to the element of $`G(E,s)`$ corresponding to $`x^{-1}\iota(\gamma)x`$, with infinite components $`\pi_w(x^{-1}\iota(\gamma)x)\in U(\mathrm{diag}(s))(\mathbb C)`$ ($`w\mid\infty`$) and finite component $`\pi_f(x^{-1}\iota(\gamma)x)\in G_f(E,n)`$;
- composing conjugation with projection onto the second (finite) factor of $`G(E,s)`$ yields the finite-adelic homomorphism $`U(J)(E)\to G_f(E,n)`$, $`\gamma\mapsto \pi_f(x^{-1}\iota(\gamma)x)`$;
- the finite-adelic rational subgroup associated to $`V`$ is the image $`\Gamma_f(V) = \{\pi_f(x^{-1}\iota(\gamma)x) : \gamma\in U(J)(E)\} \le G_f(E,n)`$ of this homomorphism.

Now specialize to the constant sign function $`s\equiv 1`$ (written $`\mathbf 1\colon n\to\{\pm 1\}`$), for which $`J_{\mathbf 1,\mathbb A_E}=I_n\in M_n(\mathbb A_E)`$. The [standard definite framed Hermitian space (Definition A.121)](grh_std_space_2.md) is

```math
V_0 = (I_n, I_n),
```

whose Gram identity $`I_n^H \iota(I_n) I_n = I_n = J_{\mathbf 1,\mathbb A_E}`$ holds directly. The subgroup of finite-adelic rational points for the standard definite space is $`\Gamma_{I_n,f} = \Gamma_f(V_0) \le G_f(E,n)`$. Since $`J=I_n`$ and $`x=I_n`$, we have $`U(I_n)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^H\gamma=I_n\}`$ and $`\pi_f(x^{-1}\iota(\gamma)x)=\iota_f(\gamma)`$ for every $`\gamma\in U(I_n)(E)`$. Because $`\iota_f\colon E\to\mathbb A_{E,f}`$ is a ring homomorphism commuting with the CM involution, entrywise application preserves $`\gamma^H\gamma=I_n`$, the identity matrix, and matrix multiplication; hence $`\Gamma_{I_n,f} = \Gamma_f(V_0)`$ is equivalently the subgroup of $`G_f(E,n)`$ given by the image of $`U(I_n)(E)`$ under entrywise application of $`\iota_f`$:

```math
\Gamma_{I_n,f} = \Gamma_f(V_0) = \{\iota_f(\gamma)\in G_f(E,n) : \gamma\in\mathrm{GL}_n(E),\ \gamma^H\gamma = I_n\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L324-L324)

```lean
abbrev stdRatPoints := (stdSpace E n).Γf
```
