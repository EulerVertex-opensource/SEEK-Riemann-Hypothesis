---
type: lemma
title: "Archimedean convolution by an idempotent kernel produces a level-fixed automorphic form"
status: draft
source:
  kind: note
depends_on: [grh_is_haar_measure_haar_u]
uses_definitions: [grh_space_2, grh_form_rep, grh_haar_u, grh_space_is_form, grh_space_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_form_eq_realConv"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "148-151"
  statement_hash: "d5e4d4280f0d"
  proof_hash: "63d5b7a0c001"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`s:n\to\mathbb Z^\times=\{\pm1\}`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`s`$, so $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ with $`x^*Jx`$ equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Put $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=U(I_n)(\mathbb A_{E,f})`$. Write $`\Gamma=x^{-1}U(J)(E)x\subseteq G`$ for the image of the rational unitary group under adelic embedding and conjugation.

Let $`F:G\to\mathbb C`$, let $`\alpha:G_\infty\to\mathbb C`$, and let $`K\le G_f`$ be open. Suppose $`F`$ is strongly measurable and uniformly bounded, $`F(\gamma g)=F(g)`$ for every $`\gamma\in\Gamma`$ and $`g\in G`$, and $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and $`g\in G`$. Assume that $`\alpha`$ is an idempotent kernel on $`G_\infty`$: a continuous, integrable kernel with $`\alpha(u^{-1})=\overline{\alpha(u)}`$ for every $`u\in G_\infty`$, $`\alpha(1)\ne0`$, and, for every $`a,t\in G_\infty`$,

```math
\int_{G_\infty}\alpha(u)\alpha((ua)^{-1}t)\,d\mu(u)
=\frac{\alpha(a^{-1})}{\alpha(1)}\alpha(t),
```

where $`\mu`$ is the fixed volume measure on $`G_\infty`$ used in the convolution, namely the product over the infinite places $`w\mid\infty`$ of the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`U(\mathrm{diag}(s))`$. Then there exists a form $`y`$ of type $`\alpha`$ on $`V`$, fixed by $`K`$ under right translation in the finite factor, whose underlying function is the right convolution $`R_\infty(\alpha)F`$, where

```math
(R_\infty(\alpha)F)(g)=\int_{G_\infty}\alpha(u)F(g(u,1))\,d\mu(u).
```

A form of type $`\alpha`$ is a continuous, uniformly bounded, left $`\Gamma`$-invariant function that is right invariant under some open subgroup of $`G_f`$ and satisfies $`R_\infty(\alpha)y=y`$ as a function whenever $`\alpha`$ is integrable.

## Proof

Put $`H=R_\infty(\alpha)F`$, so that

```math
H(g)=\int_{G_\infty}\alpha(u)\,F\bigl(g(u,1)\bigr)\,d\mu(u)\qquad(g\in G).
```

We first record the topological and measure-theoretic properties of $`(G_\infty,\mu)`$. Because $`E`$ is a CM number field, it has finitely many infinite places $`w\mid\infty`$. Put $`S=\mathrm{diag}(s)\in M_n(\mathbb C)`$; since $`s(i)\in\{\pm1\}`$, we have $`S^*=S`$, $`S^2=I_n`$, and $`|\det S|=1`$. Any matrix $`A\in M_n(\mathbb C)`$ with $`A^*SA=S`$ satisfies $`|\det A|^2=1`$, hence $`A\in\mathrm{GL}_n(\mathbb C)`$ with inverse $`A^{-1}=SA^*S`$. Thus $`U(S)=\{A\in M_n(\mathbb C):A^*SA=S\}`$ is a closed subset of $`M_n(\mathbb C)`$ on which matrix multiplication and inversion are continuous. Consequently, $`G_\infty=\prod_{w\mid\infty}U(S)`$ is a closed subset of the finite-dimensional real vector space $`\prod_{w\mid\infty}M_n(\mathbb C)`$ and is therefore a locally compact, $`\sigma`$-compact, second-countable Hausdorff topological group. By [the Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md), each factor measure on $`U(S)`$ is a left Haar measure (left-invariant and finite on compact sets, hence $`\sigma`$-finite by $`\sigma`$-compactness). Because $`G_\infty`$ is second-countable, the Borel $`\sigma`$-algebra on $`G_\infty`$ coincides with the product of the Borel $`\sigma`$-algebras on the factors, and similarly $`\mathcal B(G_\infty\times G_\infty)=\mathcal B(G_\infty)\otimes\mathcal B(G_\infty)`$. The finite product measure $`\mu`$ is therefore $`\sigma`$-finite, finite on compact sets (any compact subset of $`G_\infty`$ lies in the product of its compact coordinate projections), and left-invariant (it is preserved by left translation on measurable rectangles, hence on all Borel sets by uniqueness of $`\sigma`$-finite product measures).

Since $`F`$ is uniformly bounded, there exists $`M\ge0`$ such that $`|F(g)|\le M`$ for every $`g\in G`$ (any upper bound $`C`$ satisfies $`C\ge|F(1)|\ge0`$). Fix $`g\in G`$. The map $`u\mapsto g(u,1)`$ from $`G_\infty`$ to $`G`$ is continuous, hence Borel measurable, so $`u\mapsto F(g(u,1))`$ is strongly measurable on $`G_\infty`$ and bounded by $`M`$. Since $`\alpha`$ is continuous and $`\mu`$-integrable, the product $`u\mapsto\alpha(u)F(g(u,1))`$ is strongly measurable and satisfies

```math
\bigl|\alpha(u)F\bigl(g(u,1)\bigr)\bigr|\le M\,|\alpha(u)|\qquad(u\in G_\infty),
```

so it is $`\mu`$-integrable. Taking absolute values inside the integral gives

```math
|H(g)|\le\int_{G_\infty}\bigl|\alpha(u)F\bigl(g(u,1)\bigr)\bigr|\,d\mu(u)\le M\int_{G_\infty}|\alpha(u)|\,d\mu(u)=M\|\alpha\|_1
```

for every $`g\in G`$, where $`\|\alpha\|_1=\int_{G_\infty}|\alpha|\,d\mu<\infty`$. Hence $`H`$ is uniformly bounded.

Next, we verify left $`\Gamma`$-invariance and right $`K`$-invariance of $`H`$. For any $`\gamma\in\Gamma`$ and $`g\in G`$, left $`\Gamma`$-invariance of $`F`$ gives $`F(\gamma g(u,1))=F(g(u,1))`$ for every $`u\in G_\infty`$; multiplying by $`\alpha(u)`$ and integrating over $`G_\infty`$ yields $`H(\gamma g)=H(g)`$. For any $`k\in K`$ and $`g\in G`$, the elements $`(1,k)`$ and $`(u,1)`$ commute in $`G=G_\infty\times G_f`$ for every $`u\in G_\infty`$, so right $`K`$-invariance of $`F`$ gives

```math
F\bigl(g(1,k)(u,1)\bigr)=F\bigl(g(u,1)(1,k)\bigr)=F\bigl(g(u,1)\bigr).
```

Multiplying by $`\alpha(u)`$ and integrating yields $`H(g(1,k))=H(g)`$.

We now prove that $`H`$ is continuous on $`G=G_\infty\times G_f`$. Fix $`g\in G`$ and let $`(a,k)\in G_\infty\times K`$. Using right $`K`$-invariance of $`H`$ and left-invariance of $`\mu`$ under the substitution $`v=au`$ (that is, $`u=a^{-1}v`$), we have

```math
H\bigl(g(a,k)\bigr)
=H\bigl(g(a,1)\bigr)
=\int_{G_\infty}\alpha(u)\,F\bigl(g(au,1)\bigr)\,d\mu(u)
=\int_{G_\infty}\alpha(a^{-1}v)\,F\bigl(g(v,1)\bigr)\,d\mu(v).
```

Both $`v\mapsto\alpha(a^{-1}v)F(g(v,1))`$ and $`v\mapsto\alpha(v)F(g(v,1))`$ are $`\mu`$-integrable, so subtracting $`H(g)`$ and using $`|F(g(v,1))|\le M`$ yields

```math
\bigl|H\bigl(g(a,k)\bigr)-H(g)\bigr|
=\left|\int_{G_\infty}\bigl(\alpha(a^{-1}v)-\alpha(v)\bigr)F\bigl(g(v,1)\bigr)\,d\mu(v)\right|
\le M\int_{G_\infty}\bigl|\alpha(a^{-1}v)-\alpha(v)\bigr|\,d\mu(v).
```

We show that $`\int_{G_\infty}|\alpha(a^{-1}v)-\alpha(v)|\,d\mu(v)\to0`$ as $`a\to1`$ in $`G_\infty`$. Fix a norm $`\|\cdot\|`$ on the finite-dimensional real vector space $`\prod_{w\mid\infty}M_n(\mathbb C)`$, and let $`U_0=\{u\in G_\infty:\|u-1\|\le1\}`$ and $`U_1=\{u\in G_\infty:\|u-1\|<1\}`$. Since $`G_\infty`$ is closed in $`\prod_{w\mid\infty}M_n(\mathbb C)`$, the closed bounded subset $`U_0`$ is compact and contains the open neighborhood $`U_1`$ of $`1`$ in $`G_\infty`$. Given $`\delta>0`$, the closed bounded sets $`C_j=\{u\in G_\infty:\|u\|\le j\}`$ ($`j\ge1`$) are compact and increase to $`G_\infty`$, so $`\mathbf 1_{G_\infty\setminus C_j}|\alpha|\to0`$ pointwise while dominated by $`|\alpha|\in L^1(G_\infty,\mu)`$; by dominated convergence we may choose an integer $`j\ge\max(1,\|1\|)`$ such that $`C=C_j`$ satisfies $`\int_{G_\infty\setminus C}|\alpha|\,d\mu<\delta`$ and $`1\in C`$. Set $`C'=U_0C`$. Then $`C'`$ is compact (as the continuous image of $`U_0\times C`$ under multiplication), nonempty (since $`1\in U_0`$ and $`1\in C`$, so $`1\in C'`$), and hence Borel with finite measure $`\mu(C')<\infty`$. For any $`a\in U_0`$ and $`v\in G_\infty\setminus C'`$, we have $`v\notin C`$ (since $`1\in U_0`$, so $`C\subseteq C'`$) and $`a^{-1}v\notin C`$ (otherwise $`v=a(a^{-1}v)\in U_0C=C'`$), so $`a^{-1}(G_\infty\setminus C')\subseteq G_\infty\setminus C`$. By the triangle inequality and left-invariance of $`\mu`$,

```math
\int_{G_\infty\setminus C'}\bigl|\alpha(a^{-1}v)-\alpha(v)\bigr|\,d\mu(v)
\le\int_{a^{-1}(G_\infty\setminus C')}|\alpha(u)|\,d\mu(u)+\int_{G_\infty\setminus C'}|\alpha(v)|\,d\mu(v)
\le2\int_{G_\infty\setminus C}|\alpha|\,d\mu<2\delta.
```

On $`C'`$, put $`\eta=\delta/(\mu(C')+1)>0`$. The map $`(a,v)\mapsto|\alpha(a^{-1}v)-\alpha(v)|`$ is continuous on $`G_\infty\times G_\infty`$ and vanishes at $`(1,v)`$ for every $`v\in C'`$, so each $`v\in C'`$ admits open neighborhoods $`V_v\ni1`$ and $`W_v\ni v`$ in $`G_\infty`$ such that $`|\alpha(a^{-1}w)-\alpha(w)|<\eta`$ for all $`(a,w)\in V_v\times W_v`$. Covering the compact set $`C'`$ by finitely many $`W_{v_1},\dots,W_{v_r}`$ and setting $`U=U_1\cap\bigcap_{i=1}^r V_{v_i}`$ gives an open neighborhood $`U\subseteq U_0`$ of $`1`$ in $`G_\infty`$ such that for all $`a\in U`$,

```math
\int_{C'}\bigl|\alpha(a^{-1}v)-\alpha(v)\bigr|\,d\mu(v)\le\eta\,\mu(C')<\delta,
```

and therefore $`\int_{G_\infty}|\alpha(a^{-1}v)-\alpha(v)|\,d\mu(v)<3\delta`$. Now given $`\varepsilon>0`$, apply this with $`\delta=\varepsilon/(3(M+1))>0`$ to obtain an open neighborhood $`U`$ of $`1`$ in $`G_\infty`$. Since $`K`$ is an open subgroup of $`G_f`$ containing $`1`$ and left multiplication by $`g`$ is a homeomorphism of $`G`$, the set $`g(U\times K)`$ is an open neighborhood of $`g`$ in $`G`$, and for every $`h=g(a,k)\in g(U\times K)`$ (with $`a\in U`$ and $`k\in K`$) we have

```math
|H(h)-H(g)|\le M\int_{G_\infty}\bigl|\alpha(a^{-1}v)-\alpha(v)\bigr|\,d\mu(v)\le 3M\delta=\frac{M}{M+1}\,\varepsilon<\varepsilon.
```

Thus $`H`$ is continuous on $`G`$.

Next, we prove the reproduction identity $`R_\infty(\alpha)H=H`$. Fix $`g\in G`$. Since $`H`$ is continuous and bounded by $`M\|\alpha\|_1`$, the function $`u\mapsto\alpha(u)H(g(u,1))`$ is $`\mu`$-integrable, and

```math
\bigl(R_\infty(\alpha)H\bigr)(g)
=\int_{G_\infty}\alpha(u)\left(\int_{G_\infty}\alpha(v)\,F\bigl(g(uv,1)\bigr)\,d\mu(v)\right)d\mu(u),
```

using $`(u,1)(v,1)=(uv,1)`$. For each fixed $`u\in G_\infty`$, substituting $`t=uv`$ (that is, $`v=u^{-1}t`$) in the inner integral by left-invariance of $`\mu`$ and bringing $`\alpha(u)`$ inside gives

```math
\bigl(R_\infty(\alpha)H\bigr)(g)
=\int_{G_\infty}\left(\int_{G_\infty}\alpha(u)\,\alpha(u^{-1}t)\,F\bigl(g(t,1)\bigr)\,d\mu(t)\right)d\mu(u).
```

Consider $`\Psi(u,t)=\alpha(u)\alpha(u^{-1}t)F(g(t,1))`$ on $`G_\infty\times G_\infty`$. The function $`(u,t)\mapsto\alpha(u)\alpha(u^{-1}t)`$ is continuous on $`G_\infty\times G_\infty`$, hence measurable with respect to $`\mathcal B(G_\infty\times G_\infty)=\mathcal B(G_\infty)\otimes\mathcal B(G_\infty)`$, and $`(u,t)\mapsto F(g(t,1))`$ is the composition of the second projection with the strongly measurable function $`t\mapsto F(g(t,1))`$, so $`\Psi`$ is product-measurable. Moreover, $`|\Psi(u,t)|\le M|\alpha(u)|\,|\alpha(u^{-1}t)|`$. Since $`\mu`$ is $`\sigma`$-finite, Tonelli's theorem and left-invariance of $`\mu`$ (substituting $`v=u^{-1}t`$ in the inner $`t`$-integral for each $`u`$) give

```math
\int_{G_\infty\times G_\infty}\bigl|\alpha(u)\alpha(u^{-1}t)\bigr|\,d(\mu\times\mu)(u,t)
=\int_{G_\infty}|\alpha(u)|\left(\int_{G_\infty}|\alpha(u^{-1}t)|\,d\mu(t)\right)d\mu(u)
=\|\alpha\|_1^2<\infty,
```

and consequently $`\int_{G_\infty\times G_\infty}|\Psi(u,t)|\,d(\mu\times\mu)(u,t)\le M\|\alpha\|_1^2<\infty`$. Thus $`\Psi\in L^1(G_\infty\times G_\infty,\mu\times\mu)`$, and by Tonelli's theorem the function $`u\mapsto\alpha(u)\alpha(u^{-1}t)`$ is $`\mu`$-integrable for $`\mu`$-almost every $`t\in G_\infty`$. Applying Fubini's theorem to swap the order of integration and pulling the $`u`$-independent factor $`F(g(t,1))`$ out of the inner integral for $`\mu`$-almost every $`t\in G_\infty`$, we obtain

```math
\bigl(R_\infty(\alpha)H\bigr)(g)
=\int_{G_\infty}\left(\int_{G_\infty}\alpha(u)\,\alpha(u^{-1}t)\,d\mu(u)\right)F\bigl(g(t,1)\bigr)\,d\mu(t).
```

Define $`(\alpha*\alpha)(t)=\int_{G_\infty}\alpha(u)\alpha(u^{-1}t)\,d\mu(u)`$. Specializing the kernel identity to $`a=1`$ gives $`(\alpha*\alpha)(t)=\alpha(t)`$ for every $`t\in G_\infty`$, since $`(u\cdot1)^{-1}t=u^{-1}t`$ and $`\alpha(1^{-1})/\alpha(1)=\alpha(1)/\alpha(1)=1`$ (as $`\alpha(1)\ne0`$). Hence

```math
\bigl(R_\infty(\alpha)H\bigr)(g)
=\int_{G_\infty}(\alpha*\alpha)(t)\,F\bigl(g(t,1)\bigr)\,d\mu(t)
=\int_{G_\infty}\alpha(t)\,F\bigl(g(t,1)\bigr)\,d\mu(t)
=H(g).
```

Since $`g\in G`$ was arbitrary, $`R_\infty(\alpha)H=H`$.

We have shown that $`H`$ is continuous, uniformly bounded, left $`\Gamma`$-invariant, right invariant under the open subgroup $`K\le G_f`$, and satisfies $`R_\infty(\alpha)H=H`$. Thus $`H`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`\alpha`$ on $`V`$, defining an element $`y`$ of the [space of forms of type](../definitions/grh_space_form.md) $`\alpha`$ $`\mathcal A(V,\alpha)`$ with underlying function $`H=R_\infty(\alpha)F`$. Under the [finite-adelic right translation representation](../definitions/grh_form_rep.md) $`\rho_{V,\alpha}`$ of $`G_f`$ on $`\mathcal A(V,\alpha)`$, right $`K`$-invariance of $`H`$ gives

```math
\bigl(\rho_{V,\alpha}(k)y\bigr)(g)=H\bigl(g(1,k)\bigr)=H(g)=y(g)
```

for every $`k\in K`$ and every $`g\in G`$. Therefore $`\rho_{V,\alpha}(k)y=y`$ for all $`k\in K`$, so $`y`$ lies in the $`K`$-fixed subspace of $`\mathcal A(V,\alpha)`$ and has underlying function $`R_\infty(\alpha)F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L148-L151)

```lean
/-- Let e be a kernel on G_∞ (`IsIdempotentKernel`), K open in G_f, and F bounded, measurable, left
Γ-invariant and right K-invariant. Then R(e)F is a form of type e fixed by K. -/
lemma Space.exists_form_eq_realConv (k : IsIdempotentKernel α) : ∃ y : levelSpace (V.formRep α) K.1,
  y.1.1 = realConv α F := ⟨⟨⟨_, (isAutomorphic_realConv K b r l k.2).elim (⟨·, ·.2, (by
    simpa [-realConv, k.convolution_self] using realConv_realConv b · k.2 1)⟩)⟩,
  mem_levelSpace_formRep_iff.2 (by aesop)⟩, rfl⟩
```
