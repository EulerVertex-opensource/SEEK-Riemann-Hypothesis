---
type: lemma
title: "The chosen standard tableaux form a standard tableau set"
status: draft
source:
  kind: note
depends_on: [lib_standard_bitableaux_basis, lib_unipotent_invariants_bitableaux, lib_schur_polynomial_tableau_formula]
uses_definitions: [grh_std_tableau, grh_is_std_tableau_set, grh_tableau, grh_tableau_poly, grh_alternant, lib_alternant]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isStdTableauSet_epsilon"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "29-36"
---

## Statement

Let $`m`$ be a finite set, let $`N\in\mathbb N`$, and let $`k\colon\mathbb N\to\mathbb N`$. Consider the [tableaux](../definitions/grh_tableau.md) for $`(m,N,k)`$, and let $`S_*`$ be the finite set of tableaux chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(m,N,k)`$, so that $`\mathcal T^{\mathrm{std}}(m,N,k)`$ consists of the elements of $`S_*`$ (the [chosen standard tableaux](../definitions/grh_std_tableau.md)). Then $`S_*`$ is a standard tableau set for $`(m,N,k)`$.

## Proof

Throughout, $`\mathrm{Fin}(d)=\{0,\dots,d-1\}`$ and $`[d]=\{1,\dots,d\}`$. A tableau $`T`$ has entries $`T(h,j,a)\in m`$ for $`h< N`$, $`j< k(h)`$, $`a< h`$; we call $`(h,j)`$ a column of height $`h`$. For a commutative ring $`R`$ write $`P=R[Y_{u,b}\mid u\in m,\ b\in\mathbb N]`$ and let $`\Delta_T\in P`$ be the [tableau polynomial](../definitions/grh_tableau_poly.md) with the identity row map,

```math
\Delta_T=\prod_{h< N}\prod_{j< k(h)}\det\bigl(Y_{T(h,j,a),b}\bigr)_{a,b< h},
```

the polynomial of clause 1 of the definition of a [standard tableau set](../definitions/grh_is_std_tableau_set.md). Columns of height $`0`$ contribute the empty determinant $`1`$ and carry no entries. Let $`M=|m|`$. A bijection $`e\colon\mathrm{Fin}(M')\to m`$ exists only for $`M'=M`$, so clause 2 is a condition for $`M'=M`$ only. Put $`\ell(p)=\sum_{p< h< N}k(h)`$ for $`p\in\mathbb N`$, and let $`J=\{(h,j):1\le h< N,\ j< k(h)\}`$ be the set of columns of positive height.

**Step 0 (reduction).** By the defining property of Hilbert's $`\varepsilon`$-operator, $`S_*`$ satisfies the predicate "standard tableau set for $`(m,N,k)`$" as soon as some finite set of tableaux satisfies it. So it suffices to construct one finite set $`S`$ of tableaux satisfying clauses 1 and 2. The set of all tableaux is finite, since $`m`$ is finite and there are finitely many positions $`(h,j,a)`$; hence every set of tableaux below is finite. We distinguish three exhaustive cases.

**Step 1 (case A: some $`(h_0,j_0)\in J`$ has $`h_0>M`$).** Take $`S=\varnothing`$.

*Clause 1.* For every tableau $`T`$, the column $`(h_0,j_0)`$ has $`h_0>M=|m|`$ entries $`T(h_0,j_0,a)\in m`$, so two of them coincide, and the corresponding $`h_0\times h_0`$ matrix $`(Y_{T(h_0,j_0,a),b})_{a,b< h_0}`$ has two equal rows. Its determinant is $`0`$ over every commutative ring, so $`\Delta_T=0`$. The empty family is linearly independent, and $`\Delta_T=0`$ lies in the span $`\{0\}`$ of the empty set.

*Clause 2.* The left-hand side is the empty sum $`0`$ times an alternant, hence $`0`$. On the right, $`\ell(M)=\sum_{M< h< N}k(h)\ge k(h_0)\ge1`$ because $`M< h_0< N`$ and $`k(h_0)>j_0\ge0`$. By the definition of the [alternant](../definitions/grh_alternant.md), $`\mathrm{Alt}_M(x\circ e,\ell)=0`$ when $`\ell(M)\neq0`$. So both sides vanish.

**Step 2 (case B: $`J=\varnothing`$).** Then $`k(h)=0`$ for all $`1\le h< N`$, every column has height $`0`$, and there is exactly one tableau $`T_0`$ (the empty assignment of entries). Take $`S=\{T_0\}`$.

*Clause 1.* $`\Delta_{T_0}=1`$, an empty product of empty determinants. If $`c\in R`$ and $`c\cdot1=0`$ in $`P`$, comparing constant coefficients gives $`c=0`$, so the one-element family is linearly independent. Every tableau equals $`T_0`$, so $`\Delta_T=\Delta_{T_0}`$ lies in the span.

*Clause 2.* The sum over $`S`$ is the single term $`\prod_{h,j}\prod_{a< h}x(T_0(h,j,a))`$, in which every inner product is over $`a<0`$ (only $`h=0`$ has $`k(h)>0`$); so it equals $`1`$. For every $`p\in\mathbb N`$, each $`h`$ with $`p< h< N`$ satisfies $`h\ge1`$, hence $`k(h)=0`$, so $`\ell\equiv0`$. The identity reads $`\mathrm{Alt}_M(x\circ e,0)=\mathrm{Alt}_M(x\circ e,0)`$.

**Step 3 (case C: $`J\neq\varnothing`$ and every $`(h,j)\in J`$ has $`h\le M`$; construction of $`S`$).** Then $`M\ge1`$ and $`N\ge2`$. Fix a bijection $`\phi\colon[M]\to m`$. Order $`J`$ totally by $`(h,j)\prec(h',j')`$ if $`h>h'`$, or $`h=h'`$ and $`j< j'`$, and list it as $`\gamma_1\prec\gamma_2\prec\dots\prec\gamma_q`$ ($`q=|J|\ge1`$). Let $`\mu_r`$ be the height of $`\gamma_r`$. Then $`\mu=(\mu_1\ge\mu_2\ge\dots\ge\mu_q\ge1)`$ is a partition, with $`\mu_1\le M`$ and $`\mu_1\le N-1`$. For a tableau $`T`$ and $`r\in[q]`$ put

```math
t_r(a)=\phi^{-1}\bigl(T(\gamma_r,a)\bigr)\in[M]\qquad(0\le a<\mu_r),
```

writing $`T(\gamma,a)`$ for $`T(h,j,a)`$ when $`\gamma=(h,j)`$. Since columns of height $`0`$ carry no entries, $`T`$ is determined by $`(t_r)_{r\in[q]}`$, and every family of sequences $`t_r\colon\mathrm{Fin}(\mu_r)\to[M]`$ comes from a unique tableau. Let $`S`$ be the set of tableaux $`T`$ such that

- (i) for each $`r`$, $`t_r(0)< t_r(1)<\dots< t_r(\mu_r-1)`$;
- (ii) for each $`a`$ and all $`r< r'`$ with $`\mu_{r'}>a`$, $`t_r(a)\le t_{r'}(a)`$.

We now verify the two clauses for $`S`$. Fix a commutative ring $`R`$ for clause 1, and put $`n=N\ge2`$.

**Claim 1 (dictionary with bitableaux).** We use the notation of the [standard basis theorem for bitableaux](../library/deconcini_young_diagrams_determinantal/assets/lib_standard_bitableaux_basis.md): $`X=(x_{i,c})`$ is the $`M\times n`$ matrix of indeterminates over $`R`$, $`P_n=R[x_{i,c}]`$, $`[i_1\cdots i_p\mid c_1\cdots c_p]`$ is the minor on rows $`i_1<\dots< i_p`$ and columns $`c_1<\dots< c_p`$, a tableau of shape $`\nu`$ has strictly increasing rows, it is standard if its columns weakly increase, and $`(\Sigma\mid\Sigma')=\prod_r[\Sigma_r\mid\Sigma'_r]`$. Let $`C_\nu`$ be the tableau whose $`r`$-th row is $`(1,\dots,\nu_r)`$; it is standard, since its rows strictly increase and its column $`c`$ has the constant entry $`c`$. Let $`\iota\colon P_n\to P`$ be the $`R`$-algebra map with $`x_{i,c}\mapsto Y_{\phi(i),c-1}`$. Then:

(a) $`\iota`$ is injective. It maps the variables injectively to variables, hence the monomial $`R`$-basis of $`P_n`$ injectively into the monomial $`R`$-basis of $`P`$.

(b) For a tableau $`T`$ whose sequences $`t_r`$ are all strictly increasing, let $`\Sigma(T)`$ be the tableau of shape $`\mu`$ with $`r`$-th row $`(t_r(0),\dots,t_r(\mu_r-1))`$, entries in $`[M]`$. Then $`\iota\bigl((\Sigma(T)\mid C_\mu)\bigr)=\Delta_T`$. Indeed, the shape condition $`\mu_1\le\min(M,n)`$ holds, and

```math
\iota\bigl([\Sigma(T)_r\mid 1\cdots\mu_r]\bigr)=\iota\Bigl(\det\bigl(x_{t_r(\alpha-1),\beta}\bigr)_{\alpha,\beta\in[\mu_r]}\Bigr)=\det\bigl(Y_{T(\gamma_r,a),b}\bigr)_{a,b<\mu_r},
```

which is the factor of $`\Delta_T`$ at the column $`\gamma_r`$. The product over $`r\in[q]`$ runs over all of $`J`$, and the remaining columns (height $`0`$) contribute $`1`$.

(c) $`T\mapsto\Sigma(T)`$ is a bijection from $`S`$ onto the set $`\mathrm{Std}_\mu`$ of standard tableaux of shape $`\mu`$ with entries in $`[M]`$. Condition (i) says that the rows of $`\Sigma(T)`$ strictly increase. The column $`a+1`$ of $`\Sigma(T)`$ consists of the entries $`t_r(a)`$ for the $`r`$ with $`\mu_r>a`$, read with $`r`$ increasing, so condition (ii) says exactly that the columns weakly increase. Conversely, a standard $`\Sigma'\in\mathrm{Std}_\mu`$ determines the unique tableau $`T`$ with $`t_r(a)=\Sigma'_r(a+1)`$, and this $`T`$ lies in $`S`$.

**Claim 2 (clause 1, independence).** By the [standard basis theorem](../library/deconcini_young_diagrams_determinantal/assets/lib_standard_bitableaux_basis.md) (applicable as $`M,n\ge1`$), the standard bitableaux, indexed by pairs of standard tableaux of a common shape, form an $`R`$-basis of $`P_n`$. In particular the subfamily $`\bigl((\Sigma'\mid C_\mu)\bigr)_{\Sigma'\in\mathrm{Std}_\mu}`$ is $`R`$-linearly independent. Apply the injective $`R`$-linear map $`\iota`$ (Claim 1(a)) and reindex along the bijection of Claim 1(c). By Claim 1(b), $`(\Delta_T)_{T\in S}`$ is $`R`$-linearly independent.

**Claim 3 (clause 1, spanning).** For every tableau $`T`$, $`\Delta_T\in\mathrm{span}_R\{\Delta_U:U\in S\}`$.

*Proof.* (a) If some $`t_r`$ takes a value twice, the factor at $`\gamma_r`$ has two equal rows and $`\Delta_T=0`$. Otherwise, for each $`r`$ let $`\pi_r`$ be the permutation of $`\mathrm{Fin}(\mu_r)`$ that sorts $`t_r`$ into an increasing sequence $`s_r=t_r\circ\pi_r`$. Permuting the rows of a determinant multiplies it by the sign of the permutation, so

```math
\det\bigl(Y_{T(\gamma_r,a),b}\bigr)_{a,b<\mu_r}=\mathrm{sgn}(\pi_r)\det\bigl(Y_{\phi(s_r(a)),b}\bigr)_{a,b<\mu_r}.
```

Let $`T'`$ be the tableau with sequences $`s_r`$. Then $`\Delta_T=\pm\Delta_{T'}=\pm\iota\bigl((\Sigma\mid C_\mu)\bigr)`$ with $`\Sigma=\Sigma(T')`$ by Claim 1(b). Here $`\Sigma`$ is a tableau of shape $`\mu`$, possibly not standard.

(b) *Invariance.* Let $`U`$ be the generic $`n\times n`$ upper unitriangular matrix ($`U_{cc}=1`$, $`U_{\beta c}=u_{\beta c}`$ for $`\beta< c`$, $`U_{\beta c}=0`$ for $`\beta>c`$). Then $`(XU)_{i,c}=\sum_{\beta\le c}x_{i,\beta}U_{\beta c}`$ only involves columns $`\beta\le c`$. So for $`p\le n`$ and rows $`i_1<\dots< i_p`$, the submatrix of $`XU`$ on these rows and the columns $`1,\dots,p`$ equals $`A\cdot U_{[p]}`$, where $`A=(x_{i_\alpha,\beta})_{\alpha,\beta\in[p]}`$ and $`U_{[p]}=(U_{\beta c})_{\beta,c\in[p]}`$ is unitriangular with determinant $`1`$. Thus $`[i_1\cdots i_p\mid1\cdots p](XU)=\det A\cdot\det U_{[p]}=[i_1\cdots i_p\mid1\cdots p](X)`$. Since $`f\mapsto f(XU)`$ is a ring homomorphism $`P_n\to P_n[u_{\beta c}]`$, the product $`(\Sigma\mid C_\mu)`$ is invariant under the upper unitriangular group. By the [basis of the unipotent invariants](../library/deconcini_young_diagrams_determinantal/assets/lib_unipotent_invariants_bitableaux.md), there are finitely many $`c_{\nu,\Sigma'}\in R`$ with

```math
(\Sigma\mid C_\mu)=\sum_{\nu}\ \sum_{\Sigma'\in\mathrm{Std}_\nu}c_{\nu,\Sigma'}\,(\Sigma'\mid C_\nu),
```

where $`\nu`$ runs over the partitions with $`\nu_1\le\min(M,n)`$.

(c) *Column multidegree.* For $`d\in\mathbb N^n`$ let $`P_n^{(d)}`$ be the $`R`$-span of the monomials $`\prod x_{i,c}^{e_{i,c}}`$ with $`\sum_i e_{i,c}=d_c`$ for every $`c\in[n]`$. Then $`P_n=\bigoplus_dP_n^{(d)}`$, and the projection $`\mathrm{pr}_d`$ onto $`P_n^{(d)}`$ is $`R`$-linear. The expansion $`[i_1\cdots i_p\mid1\cdots p]=\sum_{w\in S_p}\mathrm{sgn}(w)\prod_{\beta=1}^px_{i_{w(\beta)},\beta}`$ shows that this minor lies in $`P_n^{(d)}`$ with $`d=(1^p,0^{n-p})`$. Multidegrees add under products, so $`(\Sigma''\mid C_\nu)\in P_n^{(\nu')}`$ for every tableau $`\Sigma''`$ of shape $`\nu`$, where $`\nu'_c=\#\{r:\nu_r\ge c\}`$ for $`c\in[n]`$. For a partition $`\nu`$ with $`\nu_1\le n`$ we have $`\nu'_c\ge r\iff\nu_r\ge c`$, so $`\nu_r=\#\{c\in[n]:\nu'_c\ge r\}`$. Hence $`\nu'=\mu'`$ forces $`\nu=\mu`$. Applying $`\mathrm{pr}_{\mu'}`$ to the expansion in (b) gives

```math
(\Sigma\mid C_\mu)=\sum_{\Sigma'\in\mathrm{Std}_\mu}c_{\mu,\Sigma'}(\Sigma'\mid C_\mu).
```

Apply $`\iota`$, use Claim 1(b) and (c) to write $`\iota((\Sigma'\mid C_\mu))=\Delta_U`$ with $`U\in S`$, and multiply by the sign from (a). This gives $`\Delta_T\in\mathrm{span}_R\{\Delta_U:U\in S\}`$. $`\square`$

Claims 2 and 3 prove clause 1 for $`S`$, for every commutative ring $`R`$.

**Claim 4 (tableaux of $`S`$ as semistandard tableaux).** Let $`\lambda=\mu'`$, that is, $`\lambda_{a+1}=\#\{r:\mu_r>a\}`$ for $`a\in\mathbb N`$. Then:

(a) $`\lambda_{p+1}=\ell(p)`$ for every $`p\in\mathbb N`$. Indeed, $`\#\{r:\mu_r>p\}=\#\{(h,j)\in J:h>p\}=\sum_{p< h< N}k(h)`$, because every column of height $`h>p\ge0`$ has positive height and so lies in $`J`$. In particular $`\lambda`$ has length $`\lambda'_1=\mu_1\le M`$, and $`\ell(M)=\lambda_{M+1}=0`$.

(b) For $`T\in S`$, place $`t_r(a)`$ in row $`a+1`$ and column $`r`$. The cells used are those $`(a+1,r)`$ with $`a<\mu_r`$. Since $`\mu`$ is non-increasing, row $`a+1`$ consists of the columns $`1,\dots,\lambda_{a+1}`$, so these cells form the Young diagram of $`\lambda`$. Call the filled diagram $`Y_T`$. Condition (i) says that the columns of $`Y_T`$ strictly increase, and condition (ii) says that its rows weakly increase. Conversely, every semistandard tableau of shape $`\lambda`$ with entries in $`[M]`$ arises from a unique $`T\in S`$ by reading back $`t_r(a)`$. So $`T\mapsto Y_T`$ is a bijection from $`S`$ onto the semistandard tableaux of shape $`\lambda`$ with entries in $`[M]`$.

(c) For $`x\colon m\to\mathbb C`$, the multiset of entries of $`Y_T`$ is $`\{t_r(a)\}`$. With $`y=x\circ\phi`$, this gives

```math
\prod_{h< N}\prod_{j< k(h)}\prod_{a< h}x(T(h,j,a))=\prod_{r=1}^q\prod_{a<\mu_r}x(\phi(t_r(a)))=y^{Y_T},
```

the columns of height $`0`$ contributing empty products. Therefore $`\sum_{T\in S}\prod_{h,j,a}x(T(h,j,a))=K(x\circ\phi)`$, where $`K=\sum_Yy^Y\in\mathbb Z[y_1,\dots,y_M]`$, the sum running over the semistandard tableaux $`Y`$ of shape $`\lambda`$ with entries in $`[M]`$.

**Claim 5 ($`K`$ is symmetric).** By the [tableau formula for Schur polynomials](../library/macdonald_symmetric_functions/assets/lib_schur_polynomial_tableau_formula.md), applicable since $`\lambda`$ has length $`\le M`$ (Claim 4(a)), we have $`a_\delta K=a_{\lambda+\delta}`$ in $`\mathbb Z[y_1,\dots,y_M]`$, with the [alternants](../library/macdonald_symmetric_functions/definitions/lib_alternant.md) $`a_\delta=\det(y_i^{M-j})`$ and $`a_{\lambda+\delta}=\det(y_i^{\lambda_j+M-j})`$. For a permutation $`w`$ of $`[M]`$ write $`F^w(y)=F(y_{w(1)},\dots,y_{w(M)})`$; the map $`F\mapsto F^w`$ is a ring automorphism. It permutes the rows of both determinants, so $`a_\delta^w=\mathrm{sgn}(w)a_\delta`$ and $`a_{\lambda+\delta}^w=\mathrm{sgn}(w)a_{\lambda+\delta}`$. Applying $`F\mapsto F^w`$ to $`a_\delta K=a_{\lambda+\delta}`$ gives $`\mathrm{sgn}(w)a_\delta K^w=\mathrm{sgn}(w)a_\delta K`$, so $`a_\delta(K^w-K)=0`$. Now $`a_\delta=\sum_{w'}\mathrm{sgn}(w')\prod_jy_{w'(j)}^{M-j}`$, and distinct $`w'`$ give distinct monomials because the exponents $`M-j`$ are distinct. So $`a_\delta\ne0`$, and since $`\mathbb Z[y]`$ is an integral domain, $`K^w=K`$.

**Step 4 (clause 2 in case C).** Let $`e\colon\mathrm{Fin}(M)\to m`$ be a bijection and $`x\colon m\to\mathbb C`$. Define $`e'\colon[M]\to m`$ by $`e'(i)=e(i-1)`$ and $`w=\phi^{-1}\circ e'`$, a permutation of $`[M]`$. Evaluating $`K^w=K`$ at $`y=x\circ\phi`$ gives $`K(x\circ e')=K(x\circ\phi)`$. With $`z=x\circ e'`$, so that $`z_{i+1}=(x\circ e)(i)`$, Claim 4(c) and the evaluation of $`a_\delta K=a_{\lambda+\delta}`$ at $`z`$ give

```math
\Bigl(\sum_{T\in S}\prod_{h,j,a}x(T(h,j,a))\Bigr)a_\delta(z)=K(z)\,a_\delta(z)=a_{\lambda+\delta}(z).
```

*Column reversal.* Let $`f\colon\mathbb N\to\mathbb N`$ with $`f(M)=0`$. Then $`\mathrm{Alt}_M(x\circ e,f)=\det\bigl((x\circ e)(i)^{f(M-1-j)+j}\bigr)_{i,j< M}`$. Send column $`j`$ to position $`j'=M-j\in[M]`$, where its exponent is $`f(j'-1)+M-j'`$, and renumber the rows $`i\mapsto i+1`$. The column permutation $`j\mapsto M-1-j`$ of $`\mathrm{Fin}(M)`$ has sign $`(-1)^{M(M-1)/2}`$. Hence

```math
\mathrm{Alt}_M(x\circ e,f)=(-1)^{M(M-1)/2}\det\bigl(z_i^{\,f(j'-1)+M-j'}\bigr)_{i,j'\in[M]}.
```

For $`f=0`$ (so $`f(M)=0`$) this is $`(-1)^{M(M-1)/2}a_\delta(z)`$. For $`f=\ell`$ we have $`\ell(M)=0`$ and $`\ell(j'-1)=\lambda_{j'}`$ by Claim 4(a), so it is $`(-1)^{M(M-1)/2}a_{\lambda+\delta}(z)`$. Multiplying the displayed identity by $`(-1)^{M(M-1)/2}`$ gives

```math
\Bigl(\sum_{T\in S}\prod_{h< N}\prod_{j< k(h)}\prod_{a< h}x(T(h,j,a))\Bigr)\mathrm{Alt}_M(x\circ e,\mathbf 0)=\mathrm{Alt}_M(x\circ e,\ell),
```

which is clause 2.

**Step 5 (conclusion).** In each of the cases A, B and C we have constructed a finite set $`S`$ of tableaux satisfying clauses 1 and 2, that is, a standard tableau set for $`(m,N,k)`$. By Step 0, $`S_*=\varepsilon(\text{standard tableau set for }(m,N,k))`$ is a standard tableau set for $`(m,N,k)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L29-L36)

```lean
lemma isStdTableauSet_epsilon {k} : IsStdTableauSet (epsilon (@IsStdTableauSet ι M k)) :=
  epsilon_spec (by
  choose _ _ I h W using
    @exists_minorProduct_basis Unit (Σ _, Σ h : Fin M, Fin (k h)) ι _ _ 0 fst (·.2.1)
  use univ.map ⟨_, .of_comp (f := tableauPoly ℤ id) (by simpa using! (h ℤ).1.injective)⟩,
    fun R ↦ ⟨coe_map .. ▸ .image_of_comp _ _ (by simpa using! (h _).1), fun T ↦ by
    simpa [← Set.range_comp] using!
      (h R).2 (minorProduct_mem_nabla (⟨T _ ·.2.2 ·, rfl⟩))⟩, by simpa using W ())
```
