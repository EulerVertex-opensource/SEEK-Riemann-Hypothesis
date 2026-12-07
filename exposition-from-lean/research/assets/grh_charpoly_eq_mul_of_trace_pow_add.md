---
type: lemma
title: "Characteristic polynomials from power-trace identities over an algebraically closed field of characteristic zero"
status: draft
source:
  kind: note
depends_on: [grh_trace_pow_eq_sum_roots]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "charpoly_eq_mul_of_trace_pow_add"
  module: "Lib.GaloisRep.Pseudocharacter.FibreSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Pseudocharacter/FibreSum.lean"
  lines: "70-76"
  statement_hash: "87999c6e0f54"
  proof_hash: "04fa8e73df51"
---

## Statement

**Setting.** Let $`k`$ be an algebraically closed field with $`\mathrm{char} k = 0`$. Let $`n`$ and $`r`$ be finite types. Let $`A \in M_n(k)`$ and $`B \in M_r(k)`$. Let $`\iota`$ be any type, $`S \subseteq \iota`$ a finite set (the sum below runs over $`e \in S`$), and $`\alpha : \iota \to k`$.

**Statement.** Suppose that for every natural number $`m \ge 0`$ (including $`m=0`$, where $`A^0=1`$ and the trace is $`|n|\cdot 1_k`$):

```math
\mathrm{tr}(A^m) = \mathrm{tr}(B^m) + \sum_{e \in S} \alpha(e)^m .
```

Then, in $`k[X]`$,

```math
\chi_A(X) = \chi_B(X)\cdot \prod_{e \in S} \bigl(X - \alpha(e)\bigr),
```

where $`\chi_M = \det(X\cdot 1 - M)`$ is the characteristic polynomial and $`C(\alpha(e))`$ is the constant polynomial. The characteristic polynomial depends only on the matrix.

## Proof

**Step 1. Express the traces as power sums.** For a monic polynomial $`f\in k[X]`$, let $`\mathrm{roots}(f)`$ be its multiset of roots with multiplicity. For a finite multiset $`s`$ in $`k`$, put $`p_m(s)=\sum_{x\in s}x^m`$. For this calculation, let $`D\in M_J(k)`$ for an arbitrary finite type $`J`$. Upper triangularization gives the trace formula over any algebraically closed field. We use $`D^0=I_J`$ and $`0^0=1_k`$.

*Empty index type.* If $`|J|=0`$, then $`D^m`$ is the unique $`0\times 0`$ matrix, so $`\mathrm{tr}(D^m)=0`$. Also $`\chi_D(X)=\det(XI_J-D)=1`$ by the empty-product convention for the determinant. Its root multiset is empty, so $`\sum_{x\in\mathrm{roots}(\chi_D)}x^m=0`$.

*Relabeling the indices.* Suppose $`d:=|J|\geq 1`$ and choose a bijection $`\beta\colon\{1,\dots,d\}\xrightarrow{\sim}J`$. For $`E,F\in M_J(k)`$, let $`E',F'\in M_d(k)`$ be the relabeled matrices, with $`E'_{ij}=E_{\beta(i),\beta(j)}`$ and $`F'_{ij}=F_{\beta(i),\beta(j)}`$. Reindexing the sums by $`\beta`$ gives

```math
(E'F')_{ij}=(EF)_{\beta(i),\beta(j)},\qquad
(I_d)_{ij}=(I_J)_{\beta(i),\beta(j)}.
```

Let $`D'`$ be the relabeling of $`D`$. By induction on $`m\in\mathbb N`$, $`(D'^m)_{ij}=(D^m)_{\beta(i),\beta(j)}`$, so $`\mathrm{tr}(D'^m)=\mathrm{tr}(D^m)`$. Conjugation by $`\beta`$ gives a sign-preserving bijection $`S_d\xrightarrow{\sim}S_J`$ between the symmetric groups. Reindexing the Leibniz expansion over $`k[X]`$ therefore gives

```math
\det(XI_d-D')=\det(XI_J-D)=\chi_D(X).
```

Thus we may assume $`J=\{1,\dots,d\}`$ and $`D\in M_d(k)`$.

*Upper triangularization.* For any $`r\geq 1`$ and $`M\in M_r(k)`$, the Leibniz expansion is

```math
\chi_M(X)=\det(XI_r-M)
=\sum_{\sigma\in S_r}\mathrm{sgn}(\sigma)
\prod_{i=1}^r(XI_r-M)_{i,\sigma(i)}.
```

The identity permutation contributes $`\prod_{i=1}^r(X-M_{ii})`$, which is monic of degree $`r`$. For $`\sigma\ne\mathrm{id}`$, the term vanishes if any factor is the zero polynomial. In each remaining term, at least two indices satisfy $`\sigma(i)\ne i`$, so at least two factors are nonzero constants $`-M_{i,\sigma(i)}`$ of degree zero. Every other factor has degree at most one, so the product has degree at most $`r-2`$. Thus $`\chi_M`$ is monic of degree $`r\geq 1`$. Since $`k`$ is algebraically closed, $`\chi_M`$ has a root $`\lambda\in k`$, and $`\det(\lambda I_r-M)=0`$. The matrix $`\lambda I_r-M`$ is therefore noninvertible and has nonzero kernel. Hence a nonzero column vector $`c=(c_1,\dots,c_r)^T\in k^r`$ satisfies $`Mc=\lambda c`$.

We prove by induction on $`r=\dim_k V\geq 1`$ that every $`k`$-linear endomorphism $`T\colon V\to V`$ admits a basis $`(v_1,\dots,v_r)`$ with $`T(v_j)\in\mathrm{span}_k(v_1,\dots,v_j)`$ for each $`1\leq j\leq r`$. For $`r=1`$ this holds for any basis $`(v_1)`$. For $`r>1`$, let $`M\in M_r(k)`$ be the matrix of $`T`$ in a basis $`(e_1,\dots,e_r)`$. The preceding argument gives $`\lambda\in k`$ and $`c\in k^r\setminus\{0\}`$ with $`Mc=\lambda c`$. Thus $`v_1:=\sum_{i=1}^r c_i e_i\ne 0`$ and $`T(v_1)=\lambda v_1`$. Since $`T(kv_1)\subseteq kv_1`$, $`T`$ induces a $`k`$-linear endomorphism $`\overline T`$ of the $`(r-1)`$-dimensional quotient $`W:=V/kv_1`$. By induction, $`W`$ has a basis $`(\overline v_2,\dots,\overline v_r)`$ with

```math
\overline T(\overline v_j)\in
\mathrm{span}_k(\overline v_2,\dots,\overline v_j)
\qquad (2\leq j\leq r).
```

Choose lifts $`v_j\in V`$ of $`\overline v_j`$ for $`2\leq j\leq r`$. Together with $`v_1`$ they span $`V`$, since their images span $`W`$ and $`v_1`$ spans the kernel of the quotient map. Projecting a relation $`\sum_{j=1}^r a_jv_j=0`$ to $`W`$ gives $`a_2=\cdots=a_r=0`$, and then $`a_1v_1=0`$ gives $`a_1=0`$. Moreover, $`T(v_1)=\lambda v_1\in\mathrm{span}_k(v_1)`$ and the displayed containment in $`W`$ gives $`T(v_j)\in\mathrm{span}_k(v_1,\dots,v_j)`$ for $`2\leq j\leq r`$. This completes the induction.

Apply this to $`V=k^d`$ and $`T(v)=Dv`$. Let $`P\in M_d(k)`$ have columns $`v_1,\dots,v_d`$. Then $`P`$ is invertible and $`U:=P^{-1}DP`$ is upper triangular, so $`U_{ij}=0`$ for $`i>j`$. Set $`\lambda_j:=U_{jj}`$ for $`1\leq j\leq d`$.

*Characteristic roots.* Regard $`P,P^{-1}\in M_d(k)`$ as matrices over $`k[X]`$. Multiplicativity of the determinant over $`k[X]`$ gives $`\det(P^{-1})\det(P)=\det(I_d)=1`$ and

```math
\begin{aligned}
\chi_D(X)
&=\det(P^{-1})\det(XI_d-D)\det(P)\\
&=\det\bigl(P^{-1}(XI_d-D)P\bigr)=\det(XI_d-U).
\end{aligned}
```

Since $`U`$ is upper triangular, $`(XI_d-U)_{ij}=0`$ for $`i>j`$. Every nonidentity permutation $`\sigma\in S_d`$ has $`\sigma(i)<i`$ for some $`i\in\{1,\dots,d\}`$. Indeed, if $`\sigma(i)\geq i`$ for every $`i`$, downward induction from $`i=d`$ to $`1`$ forces $`\sigma=\mathrm{id}`$. Thus every nonidentity Leibniz term vanishes and the identity term gives

```math
\chi_D(X)=\prod_{j=1}^d(X-\lambda_j).
```

For distinct $`c\in k`$ the polynomials $`X-c`$ are pairwise nonassociate irreducibles in $`k[X]`$. By unique factorization, the multiplicity of $`x\in k`$ as a root of $`\chi_D`$ is $`|\{j\in\{1,\dots,d\}\colon\lambda_j=x\}|`$. Hence $`\mathrm{roots}(\chi_D)`$ consists of $`\lambda_1,\dots,\lambda_d`$ counted with multiplicity.

*Traces of powers.* By induction on $`m\in\mathbb N`$, $`U^m`$ is upper triangular with diagonal entries $`\lambda_1^m,\dots,\lambda_d^m`$. For $`m=0`$, $`U^0=I_d`$ is upper triangular with diagonal entries $`1_k=\lambda_j^0`$. For the induction step, if $`i>\ell`$, then

```math
(U^{m+1})_{i\ell}=\sum_{r=1}^d(U^m)_{ir}U_{r\ell}=0,
```

because for $`r<i`$ we have $`(U^m)_{ir}=0`$, and for $`r\geq i>\ell`$ we have $`U_{r\ell}=0`$. For the diagonal,

```math
(U^{m+1})_{ii}=\sum_{r=1}^d(U^m)_{ir}U_{ri}
=(U^m)_{ii}U_{ii}=\lambda_i^m\lambda_i=\lambda_i^{m+1},
```

since $`(U^m)_{ir}=0`$ for $`r<i`$ and $`U_{ri}=0`$ for $`r>i`$. Also $`D^m=PU^mP^{-1}`$ for all $`m\in\mathbb N`$ by induction, since $`D^0=I_d=PU^0P^{-1}`$ and

```math
D^{m+1}=(PU^mP^{-1})(PUP^{-1})=PU^{m+1}P^{-1}.
```

By cyclicity of trace, $`\mathrm{tr}(XY)=\sum_{i,j}X_{ij}Y_{ji}=\mathrm{tr}(YX)`$, we obtain

```math
\begin{aligned}
\mathrm{tr}(D^m)
&=\mathrm{tr}(PU^mP^{-1})
=\mathrm{tr}(U^mP^{-1}P)=\mathrm{tr}(U^m)\\
&=\sum_{j=1}^d(U^m)_{jj}
=\sum_{j=1}^d\lambda_j^m
=\sum_{x\in\mathrm{roots}(\chi_D)}x^m.
\end{aligned}
```

*Determinant and coefficient derivation.* For $`d>0`$, put $`u=\mathrm{roots}(\chi_D)`$, so $`|u|=d`$ and $`\chi_D(X)=\prod_{x\in u}(X-x)`$. For $`q\in k[Y]`$, evaluate $`q(-D)`$ by sending $`Y`$ to $`-D`$ and each scalar $`c`$ to $`cI_d`$. The maps $`q\mapsto\det(q(-D))`$ and $`q\mapsto\prod_{x\in u}q(-x)`$ are multiplicative by the polynomial evaluation and determinant product rules. Both maps send a constant $`q=c`$ to $`c^d`$. For a monic linear polynomial $`q(Y)=Y-c`$, both give $`\chi_D(-c)`$. The first equality follows by evaluating $`\det(XI_d-D)`$ at $`X=-c`$, which commutes with the determinant by the Leibniz formula. The second follows by evaluating the factorization of $`\chi_D`$ at $`-c`$. Every nonzero $`q`$ is a leading coefficient times a product of monic linear factors, so the maps agree for all $`q`$, including the zero polynomial by the constant case.

Fix $`m\in\mathbb N`$ and apply the determinant identity to $`q_t(Y)=t-(-Y)^m`$ for each $`t\in k`$. Since $`q_t(-D)=tI_d-D^m`$ and $`q_t(-x)=t-x^m`$, we get

```math
\det(tI_d-D^m)=\prod_{x\in u}(t-x^m).
```

The field $`k`$ is infinite because it has characteristic zero, so equality at every $`t`$ gives the identity in $`k[Z]`$

```math
\det(ZI_d-D^m)=\prod_{x\in u}(Z-x^m).
```

The coefficient of $`Z^{d-1}`$ on the left is $`-\mathrm{tr}(D^m)`$. A term contributing to this coefficient selects $`Z`$ from all but one diagonal position, so the permutation fixes all positions and the remaining factor is a diagonal entry of $`-D^m`$. On the right, the coefficient is $`-\sum_{x\in u}x^m`$. Thus the coefficient comparison gives the same trace formula, with $`d=0`$ covered by the empty index type above.

Let $`a=\mathrm{roots}(\chi_A)`$ and $`b=\mathrm{roots}(\chi_B)`$. The two characteristic polynomials are monic and split over $`k`$, so

```math
\chi_A=\prod_{x\in a}(X-x),\qquad
\chi_B=\prod_{x\in b}(X-x).
```

Applying the trace formula to $`A`$ and $`B`$ gives $`\mathrm{tr}(A^m)=p_m(a)`$ and $`\mathrm{tr}(B^m)=p_m(b)`$ for every $`m\in\mathbb N`$.

**Step 2. Apply the trace hypothesis.** Let $`T`$ be the multiset containing one occurrence of $`\alpha(e)`$ for each $`e\in S`$. Then $`p_m(T)=\sum_{e\in S}\alpha(e)^m`$. By additivity of $`p_m`$ on multisets, the hypothesis gives

```math
p_m(a)=p_m(b+T)\qquad\text{for every }m\in\mathbb N.\tag{1}
```

**Step 3. Recover the multisets.** Let $`G`$ be the additive monoid $`\mathbb N`$ written multiplicatively, and let $`g_m`$ denote the element corresponding to $`m`$. Each $`x\in k`$ defines a monoid homomorphism $`\psi_x\colon G\to(k,\cdot,1)`$ by $`\psi_x(g_m)=x^m`$. This includes $`x=0`$ because $`0^0=1`$ under the convention for natural powers. The maps $`\psi_x`$ are distinct since $`\psi_x(g_1)=x`$. By Dedekind–Artin independence for monoid homomorphisms into $`(k,\cdot,1)`$, the family $`(\psi_x)_{x\in k}`$ is linearly independent over $`k`$.

To see this, suppose distinct monoid homomorphisms $`\eta_1,\dots,\eta_\ell\colon G\to(k,\cdot,1)`$ satisfy a nontrivial finite relation $`\sum_{i=1}^\ell c_i\eta_i=0`$. Choose such a relation with the smallest number $`\ell`$ of nonzero coefficients, discarding any zero coefficients. If $`\ell=1`$, evaluating at the identity of $`G`$ gives $`c_1=0`$. If $`\ell\geq 2`$, choose $`h\in G`$ such that $`\eta_1(h)\ne\eta_2(h)`$. For each $`g\in G`$, subtract $`\eta_1(h)`$ times the relation at $`g`$ from the relation at $`gh`$. By multiplicativity,

```math
\sum_{i=2}^\ell c_i\bigl(\eta_i(h)-\eta_1(h)\bigr)\eta_i(g)=0.
```

The coefficient of $`\eta_2`$ is nonzero, contradicting the minimality of $`\ell`$. The argument applies to homomorphisms that take the value zero.

For a finite multiset $`s`$, let $`c_s(x)\in\mathbb N`$ be the multiplicity of $`x`$. If finite multisets $`s,t`$ satisfy $`p_m(s)=p_m(t)`$ for all $`m\in\mathbb N`$, then

```math
\sum_{x\in k}(c_s(x)\cdot 1_k)\psi_x
=
\sum_{x\in k}(c_t(x)\cdot 1_k)\psi_x
```

as functions on $`G`$, since evaluation at $`g_m`$ gives the corresponding power sums. The sums have finite support. Linear independence gives $`c_s(x)\cdot 1_k=c_t(x)\cdot 1_k`$ for every $`x`$. Characteristic zero makes the natural-number map into $`k`$ injective, so $`c_s(x)=c_t(x)`$ for every $`x`$ and $`s=t`$.

**Step 4. Compare the factorizations.** Equation (1) gives $`a=b+T`$. Multiplying the factors with their multiplicities yields

```math
\chi_A
=\prod_{x\in a}(X-x)
=\chi_B\prod_{x\in T}(X-x)
=\chi_B\prod_{e\in S}\bigl(X-C(\alpha(e))\bigr).
```

**Remark.** Taking $`m=0`$ in the hypothesis gives $`|n|=|r|+|S|`$ in $`k`$, hence in $`\mathbb N`$ by $`\mathrm{char}k=0`$. This is consistent with the degree of the conclusion but is not used separately: it is already part of the identity $`a=b+T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Pseudocharacter/FibreSum.lean#L70-L76)

```lean
lemma charpoly_eq_mul_of_trace_pow_add [CharZero k] {r ι} [Fintype r] {B : Matrix r r k} S
  (α : ι → k) (h : ∀ m, (A ^ m).trace = (B ^ m).trace + ∑ e ∈ S, α e ^ m) : A.charpoly = B.charpoly
  * ∏ e ∈ S, (X - C (α e)) := have H s t := by simpa [Finsupp.linearCombination, Finsupp.sum,
    -nsmul_eq_mul, ← Finset.sum_multiset_map_count] using (Multiset.toFinsupp.injective <| ((
  linearIndependent_monoidHom ..).comp _ (powersHom k).injective).restrict_scalars' ℕ · : _ → s = t)
  funext (by simp [eval_prod, (splits _).eval_eq_prod_roots_of_monic, charpoly_monic, H _
    (_ + S.1.map α) (funext (by simpa [Pi.multiset_sum_apply, trace_pow_eq_sum_roots] using! h))])
```
