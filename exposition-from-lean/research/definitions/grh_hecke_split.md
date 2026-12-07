---
type: definition
title: "Hecke operator at a split finite place"
status: draft
depends_on: [grh_hecke_gl, lib_spherical_hecke_operators_gln, grh_at_split, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "heckeSplit"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "26-26"
  statement_hash: "cf550bd68f30"
  proof_hash: "d53aa3bf481c"
uses_definitions: [grh_fin_place, grh_kw]
---

## Statement

This definition assigns an $`A`$-linear endomorphism of $`W`$ by applying the local general linear Hecke operator to the representation pulled back along the split-place embedding.

Let $`n`$ be a finite indexing type, $`E`$ a CM number field, $`A`$ a commutative ring, and $`W`$ an $`A`$-module whose additive structure is an abelian group. Let $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=I\}`$ be the finite adelic unitary group for the identity Hermitian form, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Given a representation $`\pi:G_f(E,n)\to\mathrm{End}_A(W)`$, a finite place $`w`$ of $`E`$ with a witness $`h_w`$ that $`w`$ splits over the maximal real subfield of $`E`$, and $`j\in\mathbb N`$, define

```math
T_{\mathrm{split}}(\pi,h_w,j)
:=(\pi\circ\iota^{\mathrm{spl}}(h_w))(T_j)
\in\mathrm{End}_A(W).
```

Here $`(\pi\circ\iota^{\mathrm{spl}}(h_w))(T_j)`$ is the $`j`$th local Hecke operator of the pulled-back representation, $`E_w=E_{\bullet}(w)`$ is the completion of $`E`$ at $`w`$, and the homomorphism $`\iota_w=\iota^{\mathrm{spl}}(h_w):\mathrm{GL}_n(E_w)\to G_f(E,n)`$ has underlying matrix

```math
\iota_w(g)=g^{(w)}\,\bigl((g^{-1})^{(w)}\bigr)^*,
\qquad
g^{(w)}=I+{s^{(1)}}_w(g-I).
```

Here $`g^{(w)}`$ is the adelic matrix obtained by inserting $`g`$ at $`w`$, $`s^{(1)}_w`$ is extension by zero applied entrywise, and $`^*`$ denotes conjugate transpose. More explicitly, put $`K_w=\mathrm{GL}_n(\mathcal O_{\bullet}(w))`$, the integral general linear group of the valuation ring $`\mathcal O_{\bullet}(w)`$ of $`E_w`$, and let $`D_{w,j}`$ be the set defined by the valuation conditions below for every $`j\in\mathbb N`$. For $`0\le j\le |n|`$ it is the basic double coset $`K_w\varpi^{(j)}K_w`$, where $`\varpi^{(j)}`$ is diagonal with a uniformizer $`\varpi`$ in $`j`$ positions and $`1`$ elsewhere. Write $`v`$ for the multiplicative valuation of $`E_w`$, normalized by $`v(\varpi)=\exp(-1)`$, where $`\exp(m)`$ is the value corresponding to the integer $`m`$ in the multiplicatively written value group. Then

```math
D_{w,j}=\left\{g\in\mathrm{GL}_n(E_w):
(\forall a,b\in n,\ v(g_{ab})\le1)\ \land\
(\forall a,b\in n,\ v((g^{-1})_{ab})\le\exp(1))\ \land\
v(\det g)=\exp(-j)\right\}.
```

The defining endomorphism is

```math
T_{\mathrm{split}}(\pi,h_w,j)
=\sum_{q\in\mathrm{GL}_n(E_w)/K_w}^{\mathrm{fin}}
\mathbf1_{D_{w,j}}(\tilde q)\,\pi\bigl(\iota_w(\tilde q)\bigr).
```

Here $`\tilde q`$ is the chosen representative of the coset $`q`$. The indicator takes values $`1_A`$ and $`0_A`$, and multiplication by it means scalar multiplication of endomorphisms. The symbol $`\sum^{\mathrm{fin}}`$ denotes the finitary sum: it sums the nonzero terms when their support is finite and is zero otherwise. Thus this is the representative-based sum, with no additional measure factor. The index $`j`$ is unrestricted, including $`j=0`$ and $`j>|n|`$. No continuity, invariant-vector, or nonemptiness hypothesis is imposed.

The proof in the formalization also uses the following results.

- [Local Hecke operator for the general linear group](grh_hecke_gl.md)
- [Homomorphism into the finite adelic unitary group at a split place](grh_at_split.md)

*Relation to the standard spherical Hecke action.* For $`0\le j\le |n|`$, when the pulled-back representation is smooth and complex, the displayed sum agrees on its $`K_w`$-fixed vectors with the standard spherical Hecke action of $`T_j`$ [Bump, *Automorphic Forms and Representations*]. For $`j>|n|`$, the displayed sum is zero because $`D_{w,j}=\varnothing`$.

## Proof

Use the setup of [Definition A.285](grh_hecke_split.md). Put $`N=|n|`$ and suppose $`0\le j\le N`$. Write $`\mathcal O_w=\mathcal O_{\bullet}(w)`$, $`G=\mathrm{GL}_n(E_w)`$, and $`K_w=\mathrm{GL}_n(\mathcal O_w)`$. The pullback $`\rho=\pi\circ\iota_w`$ along the split homomorphism $`\iota_w\colon G\to G_f(E,n)`$ is a representation, smooth and complex by hypothesis. Write $`W^{K_w}`$ for its fixed subspace.

If $`N=0`$, then $`j=0`$ and $`G=K_w=\{I_0\}`$. The entry conditions for $`D_{w,0}`$ are vacuous and $`v(\det I_0)=v(1)=1`$, so $`D_{w,0}=\{I_0\}`$. The representative sum has the single term $`\rho(I_0)=\mathrm{id}_W`$. The spherical algebra of the trivial group has unit $`T_0=\mathbf1_{\{I_0\}}`$, with the single point of mass one. Its integrated action is also $`\rho(I_0)`$ by the action formula used in Step 4.

Assume $`N\ge1`$ and index the matrices by $`\{1,\ldots,N\}`$.

**Step 1 (Identify the double coset).** The entry conditions for $`g\in D_{w,j}`$ say that $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O_w`$. For $`k_1,k_2\in K_w`$, both $`k_1gk_2`$ and $`\varpi(k_1gk_2)^{-1}=k_2^{-1}(\varpi g^{-1})k_1^{-1}`$ still have integral entries. Applying the determinant lemma (*The determinant of a matrix with entries in a subring lies in that subring*) to $`k`$ and $`k^{-1}`$ for $`k\in K_w`$ gives $`\det k,(\det k)^{-1}\in\mathcal O_w`$, so $`v(\det k)=1`$. Thus $`v(\det(k_1gk_2))=v(\det g)`$ and $`D_{w,j}`$ is $`K_w`$-bi-invariant. The diagonal matrix $`\varpi^{(j)}`$ with $`j`$ copies of $`\varpi`$ and $`N-j`$ copies of $`1`$ satisfies all three conditions, giving $`K_w\varpi^{(j)}K_w\subseteq D_{w,j}`$.

Conversely, let $`g\in D_{w,j}`$. If $`x\ne0`$ and $`v(y)\le v(x)`$, then $`y/x\in\mathcal O_w`$. Each nonzero $`x\in\mathcal O_w`$ with $`v(x)=\exp(-m)`$ has the form $`u\varpi^m`$, where $`m\ge0`$ is an integer and $`u`$ is a unit because $`v(x/\varpi^m)=1`$. Move an entry of maximal valuation to position $`(1,1)`$ by row and column permutations. This pivot is nonzero and divides every entry. Integral elementary row operations clear the rest of its column, and integral elementary column operations clear the rest of its row. The remaining block has integral entries and is invertible over $`E_w`$. Repeat on that block and absorb the diagonal units to obtain $`k_1,k_2\in K_w`$ and integers $`m_a\ge0`$ such that

```math
k_1gk_2=d=\mathrm{diag}(\varpi^{m_1},\ldots,\varpi^{m_N}).
```

Since $`d\in D_{w,j}`$, integrality of $`\varpi d^{-1}`$ gives $`m_a\le1`$ for every $`a`$, and the determinant condition gives $`\sum_{a=1}^N m_a=j`$. Conjugating by a permutation matrix in $`K_w`$ moves the $`j`$ copies of $`\varpi`$ to the designated positions. Hence $`D_{w,j}=K_w\varpi^{(j)}K_w`$.

**Step 2 (Decompose into finitely many cosets).** The valuation ring $`\mathcal O_w=\{x:v(x)\le1\}=\{x:v(x)<\exp(1)\}`$ is closed and open in the complete field $`E_w`$, so it is complete. By Step 1 its nonunits form $`\varpi\mathcal O_w`$. Thus $`k_w=\mathcal O_w/\varpi\mathcal O_w`$ has $`q_w=\#(\mathcal O_E/\mathfrak p_w)<\infty`$ elements by the residue-field cardinality lemma (*Cardinality of the residue field at a finite place*). Multiplication by $`\varpi^r`$ identifies this quotient with $`\varpi^r\mathcal O_w/\varpi^{r+1}\mathcal O_w`$. Consequently the cosets of $`\varpi^r\mathcal O_w`$ give finite covers by balls of arbitrarily small radius, so $`\mathcal O_w`$ is totally bounded and complete and therefore compact. The ideal $`\varpi\mathcal O_w`$ is closed and open, so $`\mathcal O_w^\times`$ is compact and open in $`E_w`$.

The compact open neighborhood $`\mathcal O_w`$ gives local compactness of $`E_w`$. Valuation balls are closed and open and separate points, giving total disconnectedness. The group $`G`$ is open in the finite product $`M_n(E_w)`$, and matrix inversion is continuous by the adjugate formula. Hence $`G`$ is a locally profinite group. The same formula gives

```math
K_w=M_n(\mathcal O_w)\cap\det^{-1}(\mathcal O_w^\times).
```

This is open in $`G`$ and closed in the compact space $`M_n(\mathcal O_w)`$, so $`K_w`$ is compact and open. The double coset $`D_{w,j}`$ is compact as the continuous image of $`K_w\times K_w`$ under $`(k_1,k_2)\mapsto k_1\varpi^{(j)}k_2`$. Its disjoint open cover by left cosets $`q=gK_w`$ is therefore finite. Write $`S_j=\{q\in G/K_w:q\subseteq D_{w,j}\}`$ for the cosets in that cover.

**Step 3 (Evaluate the representative sum).** Right $`K_w`$-invariance gives $`\tilde q\in D_{w,j}`$ exactly when $`q\in S_j`$. Hence the finitary sum in [Definition A.285](grh_hecke_split.md) becomes

```math
T_{\mathrm{split}}(\pi,h_w,j)(u)=\sum_{q\in S_j}\rho(\tilde q)u.
```

For $`u\in W^{K_w}`$ and $`g=\tilde qk`$ with $`k\in K_w`$, one has $`\rho(g)u=\rho(\tilde q)u`$. This gives independence of representatives on $`W^{K_w}`$. Left multiplication by any element of $`K_w`$ permutes $`S_j`$, so the sum lies in $`W^{K_w}`$.

**Step 4 (Compare with the spherical action).** Give $`G`$ left Haar measure $`\mu`$ with $`\mu(K_w)=1`$. The mass of the nonempty compact open subgroup is positive and finite, so the normalization is possible. (Note: Heyer, *Smooth Representations of $`p`$-Adic Groups*, § 6, Proposition 6.4 [↗](https://claudius-heyer.github.io/files/smooth.pdf).)

The spherical Hecke algebra for $`K_w`$ consists of the compactly supported locally constant bi-$`K_w`$-invariant functions, with convolution for this measure. In the characteristic-function convention the level-$`j`$ element is $`T_j=\mathbf1_{K_w\varpi^{(j)}K_w}`$. For any such function $`f`$, the smooth representation action on $`W^{K_w}`$ is

```math
\rho(f)u=\int_G f(g)\rho(g)u\,d\mu(g),\qquad u\in W^{K_w}.
```

This is the integrated action for locally profinite groups, which applies here in characteristic zero. (Note: [Heyer, § 7, Proposition 7.4(c) and equation (2.7)](https://claudius-heyer.github.io/files/smooth.pdf).) The same normalized characteristic-function convention is used for $`\mathrm{GL}_N`$ over local factors of function fields, (Note: [Frenkel, *Lectures on the Langlands Program and Conformal Field Theory*, § 2.3, equations (2.3), (2.4), and (2.6)](https://math.berkeley.edu/~frenkel/houches.pdf#page=30).) and the same double-coset characteristic functions occur over $`p`$-adic fields. (Note: [Li–Rapoport–Zhang, *Arithmetic fundamental lemma for the spherical Hecke algebra*, § 3.4, discussion after (3.4.2)](https://link.springer.com/article/10.1007/s00229-024-01572-0).) At $`j=0`$ the characteristic function is $`\mathbf1_{K_w}`$, the unit for $`\mu(K_w)=1`$.

For $`f=T_j`$ the integrand is constant with value $`\rho(\tilde q)u`$ on each coset in $`S_j`$ and zero elsewhere. Thus the integral is an algebraic finite sum. Left invariance gives $`\mu(\tilde qK_w)=\mu(K_w)=1`$ for each $`q\in S_j`$, so

```math
\begin{aligned}
\rho(T_j)u
&=\sum_{q\in S_j}\mu(\tilde qK_w)\rho(\tilde q)u\\
&=\sum_{q\in S_j}\rho(\tilde q)u\\
&=T_{\mathrm{split}}(\pi,h_w,j)(u).
\end{aligned}
```

Use the setup of [Definition A.285](grh_hecke_split.md) and let $`j\in\mathbb N`$ satisfy $`j>|n|`$. Here $`n`$ is a finite indexing type, possibly empty, $`E_w=E_{\bullet}(w)`$ is the completion of the number field $`E`$ at the finite place $`w`$, and $`\mathcal O_{\bullet}(w)`$ is its valuation ring. Let $`\varpi\in E_w`$ be the uniformizer and $`v`$ the canonical multiplicative valuation, normalized by $`v(\varpi)=\exp(-1)`$. The map $`\exp\colon(\mathbb Z,+)\xrightarrow{\sim}\exp(\mathbb Z)`$ is the order-preserving isomorphism onto the multiplicatively written value group, to which one adjoins an absorbing zero with $`0<\exp(m)`$ for every $`m\in\mathbb Z`$ (see [Definition A.105](grh_loc_int_2.md)).

To prove $`D_{w,j}=\varnothing`$, suppose that $`g\in D_{w,j}`$. By [Definition A.285](grh_hecke_split.md), we have $`g\in\mathrm{GL}_n(E_w)`$ and

```math
\forall a,b\in n,\quad v\bigl((g^{-1})_{ab}\bigr)\le\exp(1),
\qquad\text{and}\qquad v(\det g)=\exp(-j).
```

The $`n\times n`$ matrix $`\varpi g^{-1}`$ over $`E_w`$ has $`(a,b)`$-entry $`\varpi(g^{-1})_{ab}`$. By multiplicativity of $`v`$ and monotonicity of multiplication by $`v(\varpi)\ge 0`$ in the ordered value group with zero, for every $`a,b\in n`$ we have

```math
v\bigl((\varpi g^{-1})_{ab}\bigr)
=v(\varpi)\,v\bigl((g^{-1})_{ab}\bigr)
\le\exp(-1)\exp(1)=\exp(0)=1.
```

This condition is vacuous if $`n=\varnothing`$. By [Definition A.105](grh_loc_int_2.md) and the local ring description in the setup of [Lemma A.87](../assets/grh_mem_ud4.md), $`\mathcal O_{\bullet}(w)=\{x\in E_w:v(x)\le 1\}`$ is a subring of $`E_w`$. Thus every entry of $`\varpi g^{-1}`$ lies in $`\mathcal O_{\bullet}(w)`$. By the subring determinant lemma ([The determinant of a matrix with entries in a subring lies in that subring](../assets/grh_is_int_matrix_det_mem.md)), the determinant of a square matrix over the commutative field $`E_w`$ with entries in $`\mathcal O_{\bullet}(w)`$ belongs to $`\mathcal O_{\bullet}(w)`$. In particular, $`\det(\varpi g^{-1})\in\mathcal O_{\bullet}(w)`$, so

```math
v\bigl(\det(\varpi g^{-1})\bigr)\le 1=\exp(0).
```

Since $`g`$ is invertible, $`\det g\in E_w^\times`$ and $`\det(g^{-1})=(\det g)^{-1}`$. Scaling the matrix by $`\varpi`$ gives

```math
\det(\varpi g^{-1})=\varpi^{|n|}\det(g^{-1})
=\varpi^{|n|}(\det g)^{-1}.
```

This identity also holds for $`n=\varnothing`$, when $`|n|=0`$, $`\varpi^0=1`$, and the determinant of the $`0\times 0`$ matrix is $`1`$. Multiplicativity gives $`v(x^k)=v(x)^k`$ for $`x\in E_w`$ and $`k\in\mathbb N`$, and $`v(x^{-1})=v(x)^{-1}`$ for $`x\in E_w^\times`$. Hence

```math
\begin{aligned}
v\bigl(\det(\varpi g^{-1})\bigr)
&=v(\varpi)^{|n|}\,v(\det g)^{-1}\\
&=\exp(-1)^{|n|}\bigl(\exp(-j)\bigr)^{-1}\\
&=\exp(-|n|)\exp(j)\\
&=\exp(j-|n|).
\end{aligned}
```

The bound $`v(\det(\varpi g^{-1}))\le \exp(0)`$ now gives $`\exp(j-|n|)\le \exp(0)`$. Since $`\exp`$ is an order-preserving isomorphism, $`j-|n|\le 0`$ in $`\mathbb Z`$, so $`j\le |n|`$. This contradicts $`j>|n|`$, proving $`D_{w,j}=\varnothing`$.

The endomorphism in [Definition A.285](grh_hecke_split.md) is the finitary sum

```math
\sum_{q\in\mathrm{GL}_n(E_w)/K_w}^{\mathrm{fin}}
\mathbf1_{D_{w,j}}(\tilde q)\,\pi\bigl(\iota_w(\tilde q)\bigr).
```

For every coset $`q\in\mathrm{GL}_n(E_w)/K_w`$, its chosen representative $`\tilde q`$ is outside the empty set $`D_{w,j}`$. By the indicator convention of [Definition A.285](grh_hecke_split.md) and [Local Hecke operator for the general linear group](grh_hecke_gl.md), $`\mathbf1_{D_{w,j}}(\tilde q)=0_A\in A`$. Scalar multiplication in the $`A`$-module $`\mathrm{End}_A(W)`$ gives $`0_A\cdot\pi(\iota_w(\tilde q))=0\in\mathrm{End}_A(W)`$ for every $`q`$. Thus the set of cosets with nonzero summand is empty and therefore finite. By the definition of the finitary sum in [Definition A.285](grh_hecke_split.md), the sum over this empty support is $`0\in\mathrm{End}_A(W)`$.

*Results from the literature on which this result depends:* Spherical Hecke operators $`T_j`$ of $`\mathrm{GL}_n`$ over a nonarchimedean local field [Bump, *Automorphic Forms and Representations*, cf. §3.4, p. 320 (Cartan decomposition for $`\mathrm{GL}_n`$); §4.6, Prop. 4.6.2 and (6.4), pp. 491–494 (for $`\mathrm{GL}_2`$); §4.2, (2.9), p. 429 (Hecke action)].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L26-L26)

```lean
noncomputable def heckeSplit := heckeGL (π.comp (atSplit hw)) j
```
