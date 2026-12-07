---
type: lemma
title: "Rank pairing for Hall multiplication by a function supported in one dimension"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_mul_eq_sum_skew]
uses_definitions: [grh_hall_skew, grh_block_average]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.rankInner_mul_eq_rankInner_skew"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "19-22"
  statement_hash: "ba935d822449"
  proof_hash: "d5b8880a6226"
---

## Statement

Let $`k`$ be a finite field. Let $`F,H,f`$ be complex-valued functions on the similarity classes of all square matrices over $`k`$, and let $`d,n\in\mathbb N`$. Suppose that $`f(c)=0`$ for every similarity class $`c`$ with $`\dim c\ne d`$, where $`\dim c`$ is the size of a matrix representing $`c`$. Then

```math
\langle f*H,F\rangle_{d+n}=\langle H,f^{\perp}_dF\rangle_n.
```

Here $`*`$ is the Hall product. Writing $`[g]`$ for the similarity class of an endomorphism $`g`$ of a finite-dimensional space $`V`$, the value $`(A*B)([g])`$ is the sum of $`A([g|_U])B([\bar g_{V/U}])`$ over all $`g`$-stable subspaces $`U\subseteq V`$, where $`g|_U`$ is the restriction and $`\bar g_{V/U}`$ is the induced endomorphism of the quotient. The rank-$`r`$ pairing $`\langle A,B\rangle_r`$ is the uniform average of $`\overline{A([g])}B([g])`$ over $`g\in\mathrm{GL}_r(k)`$. For any similarity class $`a`$, the value $`(A^{\perp}_rB)(a)`$ of the rank-$`r`$ [skew](../definitions/grh_hall_skew.md) is the uniform average of $`\overline{A([g])}\,\mathrm{Av}B(a,[g])`$ over the same group. If $`a`$ and $`b`$ are represented by endomorphisms $`a_0`$ of $`V`$ and $`b_0`$ of $`W`$, respectively, then the [block average](../definitions/grh_block_average.md) $`\mathrm{Av}B(a,b)`$ is the uniform average of $`B([T_x])`$ over $`x\in\mathrm{Hom}_k(W,V)`$, where $`T_x(w,v)=(b_0w,xw+a_0v)`$. The group $`\mathrm{GL}_0(k)`$ consists of the unique automorphism of the zero-dimensional space.

## Proof

We first prove that the Hall product is commutative, i.e., $`f*H=H*f`$. Let $`g`$ be an endomorphism of a finite-dimensional $`k`$-vector space $`V`$, and let $`g^*\colon V^*\to V^*`$ be its dual map given by $`(g^*\varphi)(v)=\varphi(g(v))`$. We claim first that $`[g]=[g^*]`$. Viewing $`V`$ as a $`k[X]`$-module with $`X`$ acting by $`g`$, finite-dimensionality over $`k`$ implies that $`V`$ is a finitely generated torsion $`k[X]`$-module. By the structure theorem over the principal ideal domain $`k[X]`$, there is a $`k[X]`$-module isomorphism $`E\colon V\xrightarrow{\sim}\bigoplus_{m=1}^r M_m`$ onto a finite direct sum of cyclic modules $`M_m=k[X]/(p_m)`$ with each $`p_m\ne 0`$. On each summand $`M=k[X]/(p)`$ of dimension $`s=\deg p`$, if $`s=0`$ then $`M=0`$ is trivially isomorphic to $`M^*`$; if $`s\ge 1`$, let $`\lambda\colon M\to k`$ be the $`k`$-linear functional taking the coefficient of $`\bar X^{s-1}`$ in the basis $`1,\bar X,\dots,\bar X^{s-1}`$. Every nonzero $`q\in M`$ has a unique representative polynomial of degree $`t< s`$ with nonzero leading coefficient $`c`$, so $`\lambda(\bar X^{s-1-t}q)=c\ne 0`$. Hence the bilinear form $`(a,b)\mapsto\lambda(ab)`$ is nondegenerate, and finite-dimensionality gives a $`k`$-linear isomorphism $`\Phi\colon M\xrightarrow{\sim} M^*`$ via $`\Phi(a)(b)=\lambda(ab)`$, which satisfies $`\Phi(Xa)(b)=\lambda((Xa)b)=\lambda(a(Xb))=(X^*\Phi(a))(b)`$. Combining these isomorphisms across the finite direct sum with the canonical identification $`\bigoplus_{m=1}^r M_m^*\simeq(\bigoplus_{m=1}^r M_m)^*`$ and the dual $`E^*`$ yields a $`k`$-linear isomorphism $`V\xrightarrow{\sim} V^*`$ intertwining $`g`$ with $`g^*`$, so $`[g]=[g^*]`$.

Next, for each subspace $`U\subseteq V`$ let $`U^0=\{\varphi\in V^*\mid\varphi|_U=0\}`$ be its annihilator, and for each subspace $`W\subseteq V^*`$ let $`{}^0W=\{v\in V\mid\varphi(v)=0\text{ for all }\varphi\in W\}`$. If $`U`$ is $`g`$-stable, then for $`\varphi\in U^0`$ and $`u\in U`$ we have $`(g^*\varphi)(u)=\varphi(g(u))=0`$, so $`U^0`$ is $`g^*`$-stable; similarly, if $`W`$ is $`g^*`$-stable, then for $`v\in {}^0W`$ and $`\varphi\in W`$ we have $`\varphi(g(v))=(g^*\varphi)(v)=0`$, so $`{}^0W`$ is $`g`$-stable. Since $`V`$ is finite-dimensional, $`{}^0(U^0)=U`$ and $`({}^0W)^0=W`$, so $`U\mapsto U^0`$ is a bijection between the $`g`$-stable subspaces of $`V`$ and the $`g^*`$-stable subspaces of $`V^*`$. For any $`g`$-stable subspace $`U\subseteq V`$, dualizing the quotient map $`\pi\colon V\to V/U`$ gives an injection $`\pi^*\colon(V/U)^*\to V^*`$ with image $`U^0`$ satisfying $`g^*\circ\pi^*=\pi^*\circ(\bar g_{V/U})^*`$, so $`\pi^*`$ induces an isomorphism $`(V/U)^*\xrightarrow{\sim} U^0`$ intertwining $`(\bar g_{V/U})^*`$ with $`g^*|_{U^0}`$; thus $`[g^*|_{U^0}]=[(\bar g_{V/U})^*]=[\bar g_{V/U}]`$. Likewise, dualizing the inclusion $`\iota\colon U\hookrightarrow V`$ gives a surjection $`\iota^*\colon V^*\to U^*`$ with kernel $`U^0`$ satisfying $`(g|_U)^*\circ\iota^*=\iota^*\circ g^*`$, so $`\iota^*`$ induces an isomorphism $`V^*/U^0\xrightarrow{\sim} U^*`$ intertwining $`\overline{g^*}_{V^*/U^0}`$ with $`(g|_U)^*`$; thus $`[\overline{g^*}_{V^*/U^0}]=[(g|_U)^*]=[g|_U]`$. Reindexing the Hall-product sum along $`U\mapsto U^0`$ and using $`[g]=[g^*]`$ therefore gives

```math
(f*H)([g])=\sum_{\substack{U\subseteq V\\g(U)\subseteq U}} f([g|_U])H([\bar g_{V/U}])=\sum_{\substack{U\subseteq V\\g(U)\subseteq U}} H([g^*|_{U^0}])f([\overline{g^*}_{V^*/U^0}])=(H*f)([g^*])=(H*f)([g]).
```

Since every similarity class has the form $`[g]`$, it follows that $`f*H=H*f`$.

Now apply [Frobenius reciprocity for the Hall induction product](grh_rank_inner_mul_eq_sum_skew.md) to $`H,f,F`$ in rank $`d+n`$ (using that $`k`$ is a finite field and $`d+n\in\mathbb N`$):

```math
\langle f*H,F\rangle_{d+n}=\langle H*f,F\rangle_{d+n}=\sum_{\substack{i,j\in\mathbb N\\i+j=d+n}}\langle H,f^{\perp}_jF\rangle_i.
```

The pair $`(n,d)`$ lies in the index set since $`n+d=d+n`$, and every other pair $`(i,j)`$ with $`i+j=d+n`$ satisfies $`j\ne d`$. For $`j\ne d`$ and any similarity class $`a`$, every $`g\in\mathrm{GL}_j(k)`$ acts on $`k^j`$ and therefore has $`\dim[g]=j\ne d`$, so $`f([g])=0`$ by hypothesis. Hence every term in the uniform average defining $`(f^{\perp}_jF)(a)`$ vanishes, giving $`f^{\perp}_jF=0`$ and consequently $`\langle H,f^{\perp}_jF\rangle_i=0`$. Only the term $`(i,j)=(n,d)`$ survives, yielding $`\langle f*H,F\rangle_{d+n}=\langle H,f^{\perp}_dF\rangle_n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L19-L22)

```lean
lemma Hall.rankInner_mul_eq_rankInner_skew (hf : ∀ c, c.dim ≠ d → f c = 0) :
  rankInner (d + n) (f * H) F = rankInner n H (skew d f F) := by
  rw [mul_comm, rankInner_mul_eq_sum_skew,
    Finset.sum_eq_single (n, d)] <;> simp +contextual (disch := simp; lia) [*]
```
