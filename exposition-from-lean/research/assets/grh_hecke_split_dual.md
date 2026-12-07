---
type: lemma
title: "Duality of spherical Hecke operators at conjugate split places"
status: draft
source:
  kind: note
depends_on: [grh_hecke_gl_dual]
uses_definitions: [grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckeSplit_dual"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "68-70"
  statement_hash: "a49bb04faad8"
  proof_hash: "b7b8fd5cfa0a"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, $`A`$ a commutative ring, and $`W`$ an $`A`$-module. Let $`G_f`$ be the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I_n`$, where $`*`$ is conjugate transpose for the CM involution. Let $`\pi`$ be an $`A`$-linear representation of $`G_f`$ on $`W`$. Let $`w`$ be a finite place of $`E`$ split over its maximal real subfield, so that its conjugate $`\bar w`$ is distinct from $`w`$.

For $`x\in\{w,\bar w\}`$, write $`E_x`$ for the completion, $`\mathcal O_x`$ for its ring of integers, $`K_x=\mathrm{GL}_n(\mathcal O_x)`$, and $`\nu_x`$ for the multiplicative valuation with values in $`\{0\}\cup\{\exp(m):m\in\mathbb Z\}`$. Write $`\iota_x`$ for the split-place embedding, the homomorphism given by $`g\mapsto g^{(x)}\bigl((g^{-1})^{(x)}\bigr)^*`$, where $`g^{(x)}`$ is the adelic matrix with component $`g`$ at $`x`$ and identity elsewhere. For $`k\in\mathbb N`$, let $`C_{x,k}`$ consist of the $`g\in\mathrm{GL}_n(E_x)`$ such that
```math
\nu_x(g_{ab})\le 1,\qquad \nu_x((g^{-1})_{ab})\le\exp(1)\quad\text{for all }a,b\in n,\qquad \nu_x(\det g)=\exp(-k).
```
The operator $`T_{x,k}`$ is the sum of $`\mathbf 1_{C_{x,k}}(g)\,\pi(\iota_x(g))`$ over the chosen representatives $`g`$ of the cosets $`gK_x`$. The indicator takes values in $`A`$, and the sum is defined to be zero if infinitely many summands are nonzero.

Let $`v\in W`$ and $`i,j\in\mathbb N`$. Assume $`v`$ is spherical at $`w`$, meaning that it is fixed by the integral subgroup supported at $`w`$ and $`\bar w`$, the subgroup of $`K_0`$ (the [integral subgroup](../definitions/grh_kf.md) of $`G_f`$) consisting of elements whose components away from $`w`$ and $`\bar w`$ are the identity. Then for every $`\varpi\in E_w^\times`$ with $`\nu_w(\varpi)=\exp(-1)`$, if $`|n|=i+j`$, one has
```math
\pi\bigl(\iota_w(\varpi I_n)\bigr)\bigl(T_{\bar w,i}v\bigr)=T_{w,j}v.
```

## Proof

Since CM conjugation on $`E`$ interchanges each finite place $`u`$ with $`\bar u`$, it satisfies $`\nu_{\bar u}(\bar a)=\nu_u(a)`$ for all $`a\in E`$ and extends by continuity to a valued-field isomorphism $`c_u\colon E_u\to E_{\bar u}`$ preserving the normalized valuations (in particular, $`c_u(\mathcal O_u)=\mathcal O_{\bar u}`$ and $`c_{\bar u}=c_u^{-1}`$). Write $`c=c_{\bar w}\colon E_{\bar w}\to E_w`$, so $`c^{-1}=c_w`$. For an $`n\times n`$ matrix $`M`$ over the finite adeles of $`E`$, the conjugate transpose $`M^*`$ has component $`c_{\bar u}(M_{\bar u})^T`$ at every finite place $`u`$, with $`c_{\bar u}`$ applied entrywise. Because $`\bar w\ne w`$, multiplying the factors in $`\iota_x(g)=g^{(x)}\bigl((g^{-1})^{(x)}\bigr)^*`$ componentwise shows that for $`g\in\mathrm{GL}_n(E_w)`$, the element $`\iota_w(g)`$ has component $`g`$ at $`w`$, component $`c^{-1}(g^{-1})^T`$ at $`\bar w`$, and $`I_n`$ at every finite place outside $`\{w,\bar w\}`$; similarly, for $`h\in\mathrm{GL}_n(E_{\bar w})`$, the element $`\iota_{\bar w}(h)`$ has component $`h`$ at $`\bar w`$, component $`c(h^{-1})^T`$ at $`w`$, and $`I_n`$ outside $`\{w,\bar w\}`$.

Write $`\rho=\pi\circ\iota_w`$, an $`A`$-linear representation of $`\mathrm{GL}_n(E_w)`$ on $`W`$. For $`k\in K_w`$, both $`k`$ and $`k^{-1}`$ have entries in $`\mathcal O_w`$; since $`c^{-1}(\mathcal O_w)=\mathcal O_{\bar w}`$, both $`c^{-1}(k^{-1})^T`$ and its inverse $`c^{-1}(k)^T`$ have entries in $`\mathcal O_{\bar w}`$, so $`c^{-1}(k^{-1})^T\in K_{\bar w}`$. All other components of $`\iota_w(k)`$ equal $`I_n`$, so $`\iota_w(k)`$ lies in the subgroup of $`K_0`$ supported at $`w`$ and $`\bar w`$. Because $`v`$ is spherical at $`w`$, we obtain $`\rho(k)v=\pi(\iota_w(k))v=v`$ for all $`k\in K_w`$.

Define $`\varphi\colon \mathrm{GL}_n(E_{\bar w})\to\mathrm{GL}_n(E_w)`$ by $`\varphi(h)=\bigl(c(h)^{-1}\bigr)^T=c(h^{-1})^T`$, applying $`c`$ entrywise. Because $`c`$ is a ring isomorphism, $`\varphi`$ is a group isomorphism with inverse $`g\mapsto c^{-1}(g^{-1})^T`$:
```math
\varphi(h_1h_2)=c(h_2^{-1}h_1^{-1})^T=\bigl(c(h_2^{-1})c(h_1^{-1})\bigr)^T=c(h_1^{-1})^Tc(h_2^{-1})^T=\varphi(h_1)\varphi(h_2).
```
Comparing local components shows that $`\iota_{\bar w}(h)`$ and $`\iota_w(\varphi(h))`$ agree at $`w`$ (both equal $`\varphi(h)`$), at $`\bar w`$ (since $`c^{-1}(\varphi(h)^{-1})^T=c^{-1}(c(h)^T)^T=h`$), and outside $`\{w,\bar w\}`$ (both equal $`I_n`$); hence $`\iota_{\bar w}(h)=\iota_w(\varphi(h))`$ for all $`h\in\mathrm{GL}_n(E_{\bar w})`$. Moreover, the entries of $`\varphi(h)`$ and $`\varphi(h)^{-1}=c(h)^T`$ are the images under $`c`$ of the entries of $`h^{-1}`$ and $`h`$; since $`\nu_w\circ c=\nu_{\bar w}`$, we have $`\varphi(h)\in K_w`$ if and only if $`h\in K_{\bar w}`$. Thus $`\varphi`$ induces a bijection on cosets,
```math
\Phi\colon \mathrm{GL}_n(E_{\bar w})/K_{\bar w}\xrightarrow{\;\sim\;}\mathrm{GL}_n(E_w)/K_w,\qquad hK_{\bar w}\longmapsto \varphi(h)K_w.
```

Set $`f(g)=\mathbf 1_{C_{w,i}}(g^{-1})`$ for $`g\in\mathrm{GL}_n(E_w)`$. For any $`h\in\mathrm{GL}_n(E_{\bar w})`$ and $`g=\varphi(h)^{-1}=c(h)^T`$, we have $`g_{ab}=c(h_{ba})`$, $`(g^{-1})_{ab}=c((h^{-1})_{ba})`$, and $`\det g=c(\det h)`$. Since $`\nu_w\circ c=\nu_{\bar w}`$, the entry, inverse-entry, and determinant conditions defining $`C_{\bar w,i}`$ and $`C_{w,i}`$ coincide under $`h\mapsto\varphi(h)^{-1}`$, giving $`\mathbf 1_{C_{\bar w,i}}(h)=f(\varphi(h))`$. Next, for $`x\in\{w,\bar w\}`$, the set $`C_{x,i}`$ is $`K_x`$-bi-invariant: if $`g\in C_{x,i}`$ and $`k,k'\in K_x`$, then $`kgk'`$ has entries in $`\mathcal O_x`$, each entry of $`(kgk')^{-1}=k'^{-1}g^{-1}k^{-1}`$ is an $`\mathcal O_x`$-linear combination of entries of $`g^{-1}`$ and hence has valuation at most $`\exp(1)`$ by the ultrametric inequality, and $`\nu_x(\det(kgk'))=\nu_x(\det g)=\exp(-i)`$ because $`\det k,\det(k^{-1})\in\mathcal O_x`$ implies $`\nu_x(\det k)=1`$ (and likewise for $`k'`$). Applying this with $`k^{-1}`$ and $`k'^{-1}`$ gives $`kgk'\in C_{x,i}\iff g\in C_{x,i}`$. In particular, left $`K_w`$-invariance of $`C_{w,i}`$ yields $`f(gk)=\mathbf 1_{C_{w,i}}(k^{-1}g^{-1})=f(g)`$ for all $`k\in K_w`$.

We verify that $`C_{\bar w,i}`$ is a union of finitely many left cosets $`hK_{\bar w}`$. Put $`\varpi_{\bar w}=c^{-1}(\varpi)\in E_{\bar w}^\times`$, so $`\nu_{\bar w}(\varpi_{\bar w})=\nu_w(\varpi)=\exp(-1)`$, and $`\varpi_{\bar w}\mathcal O_{\bar w}`$ is the maximal ideal of $`\mathcal O_{\bar w}`$. For $`h\in\mathrm{GL}_n(E_{\bar w})`$, consider the $`\mathcal O_{\bar w}`$-submodule $`L_h=h(\mathcal O_{\bar w}^n)\subseteq E_{\bar w}^n`$. If $`h\in C_{\bar w,i}`$, then both $`h`$ and $`\varpi_{\bar w}h^{-1}`$ have entries in $`\mathcal O_{\bar w}`$, whence $`\varpi_{\bar w}\mathcal O_{\bar w}^n=h(\varpi_{\bar w}h^{-1})(\mathcal O_{\bar w}^n)\subseteq L_h\subseteq\mathcal O_{\bar w}^n`$. Such a submodule $`L_h`$ is uniquely determined by its image in $`\mathcal O_{\bar w}^n/\varpi_{\bar w}\mathcal O_{\bar w}^n\cong(\mathcal O_{\bar w}/\varpi_{\bar w}\mathcal O_{\bar w})^n`$, which is finite because $`n`$ is finite and the residue field $`\mathcal O_{\bar w}/\varpi_{\bar w}\mathcal O_{\bar w}`$ at a finite place of a number field is finite. On the other hand, $`L_{h_1}=L_{h_2}`$ holds if and only if $`h_1^{-1}h_2(\mathcal O_{\bar w}^n)=\mathcal O_{\bar w}^n`$, which by evaluating $`h_1^{-1}h_2`$ and $`h_2^{-1}h_1`$ on the standard basis vectors of $`\mathcal O_{\bar w}^n`$ is equivalent to $`h_1^{-1}h_2\in K_{\bar w}`$, that is, $`h_1K_{\bar w}=h_2K_{\bar w}`$. Thus $`hK_{\bar w}\mapsto L_h`$ injects the set $`S_{\bar w}`$ of cosets in $`\mathrm{GL}_n(E_{\bar w})/K_{\bar w}`$ meeting $`C_{\bar w,i}`$ into a finite set, so $`S_{\bar w}`$ is finite.

For each coset $`q'\in\mathrm{GL}_n(E_{\bar w})/K_{\bar w}`$ with chosen representative $`\tilde q'`$, let $`q=\Phi(q')`$ have chosen representative $`\tilde q`$. Then $`\varphi(\tilde q')=\tilde q k`$ for some $`k\in K_w`$. Using right $`K_w`$-invariance of $`f`$, the intertwining identity $`\iota_{\bar w}=\iota_w\circ\varphi`$, and $`\rho(k)v=v`$, we obtain
```math
\mathbf 1_{C_{\bar w,i}}(\tilde q')=f(\varphi(\tilde q'))=f(\tilde q k)=f(\tilde q)
```
and
```math
\pi\bigl(\iota_{\bar w}(\tilde q')\bigr)v=\pi\bigl(\iota_w(\varphi(\tilde q'))\bigr)v=\rho(\tilde q)\rho(k)v=\rho(\tilde q)v.
```
Because $`\mathbf 1_{C_{\bar w,i}}(\tilde q')=0`$ for $`q'\notin S_{\bar w}`$, the finitary sum defining $`T_{\bar w,i}`$ is supported on the finite set $`S_{\bar w}`$, and because $`\Phi`$ is a bijection with $`f(\tilde q)=\mathbf 1_{C_{\bar w,i}}(\tilde q')`$, the finitary sum defining the local Hecke operator $`\mathcal H(f)=\sum_{q\in\mathrm{GL}_n(E_w)/K_w}f(\tilde q)\,\rho(\tilde q)`$ is supported on the finite set $`\Phi(S_{\bar w})`$. Evaluating both finite sums at $`v`$ and reindexing via $`\Phi`$ gives
```math
T_{\bar w,i}v=\sum_{q'\in S_{\bar w}}\mathbf 1_{C_{\bar w,i}}(\tilde q')\,\pi\bigl(\iota_{\bar w}(\tilde q')\bigr)v=\sum_{q\in\Phi(S_{\bar w})}f(\tilde q)\,\rho(\tilde q)v=\mathcal H(f)v.
```
Since $`\rho(k)v=v`$ for every $`k\in K_w`$, $`\nu_w(\varpi)=\exp(-1)`$, and $`|n|=i+j`$, applying [inversion and uniformizer translation for local Hecke operators](grh_hecke_gl_dual.md) to the representation $`\rho=\pi\circ\iota_w`$ yields
```math
\pi\bigl(\iota_w(\varpi I_n)\bigr)\bigl(T_{\bar w,i}v\bigr)=\rho(\varpi I_n)\,\mathcal H(f)v=\rho(T_j)v=T_{w,j}v,
```
where the final equality holds by definition of the [Hecke operator at a split finite place](../definitions/grh_hecke_split.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L68-L70)

```lean
lemma heckeSplit_dual {ϖ} : Valued.v ϖ.1 = .exp (-1) → Fintype.card n = i + j →
  π (atSplit hw (.scalar n ϖ)) (heckeSplit π hw.star i v) = heckeSplit π hw j v :=
  heckeSplit_star hw _ hv ▸ heckeGL_dual ((mem_sphericalAt_iff _).1 hv)
```
