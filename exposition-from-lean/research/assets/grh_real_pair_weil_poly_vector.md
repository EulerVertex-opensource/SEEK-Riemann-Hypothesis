---
type: lemma
title: "Archimedean Weil action of a block-diagonal unitary pair on polynomial vectors"
status: draft
source:
  kind: note
depends_on: [grh_map_eq_integral, grh_real_multiplier_block_u, grh_hol_coord_eq]
uses_definitions: [grh_real_pair_weil, grh_poly_vector, grh_principal_minor, grh_real_multiplier, grh_pair_sign, grh_real_weil, grh_real_action, grh_pair_fock, grh_real_heis, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "realPairWeil_polyVector"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "54-75"
  statement_hash: "f5d8e3ca25a7"
  proof_hash: "69ad9f02e24b"
---

## Statement

Let $`E`$ be a number field with set of infinite places $`W`$. Let $`I,I'`$ be finite sets and let $`s:I\to\{1,-1\}`$ and $`s':I'\to\{1,-1\}`$ be sign functions. For a sign function $`t`$, write $`D_t=\mathrm{diag}(t)`$ and let $`U(D_t)`$ be the group of invertible complex matrices $`g`$ satisfying $`g^*D_tg=D_t`$, where $`g^*`$ denotes conjugate transpose. Fix integer-valued functions $`\gamma,\gamma':W\to\mathbb Z`$, followed by families $`x=(x_w)_{w\in W}\in\prod_{w\in W}U(D_s)`$ and $`y=(y_w)_{w\in W}\in\prod_{w\in W}U(D_{s'})`$. Assume that $`x_w`$ commutes with $`D_s`$ for every $`w`$ and that $`y_w`$ commutes with $`D_{s'}`$ for every $`w`$.

Put $`K=W\times(I'\times I)`$ and $`\varepsilon_{w,a,b}=s'(a)s(b)`$. Define $`\zeta(z)_{w,a,b}`$ to be $`\overline{z_{w,a,b}}`$ when $`\varepsilon_{w,a,b}=1`$ and $`z_{w,a,b}`$ when $`\varepsilon_{w,a,b}=-1`$. For every polynomial $`P\in\mathbb C[X_{w,a,b}\mid (w,a,b)\in K]`$, write $`v_P(z)=P(\zeta(z))\exp(-\|z\|^2/2)`$ for its [polynomial vector](../definitions/grh_poly_vector.md) in the Fock model on $`\mathbb C^K`$ with signs $`\varepsilon`$. Let $`Q`$ be the image of $`P`$ under the complex-algebra endomorphism defined on the generators by
```math
X_{w,a,b}\longmapsto L_{w,a,b}:=
\sum_{i\in I'}\sum_{j\in I}
\begin{cases}
(y_w)_{ia}(x_w^{-1})_{bj}\,X_{w,i,j},&s'(a)=s(b),\\
(y_w^{-1})_{ai}(x_w)_{jb}\,X_{w,i,j},&s'(a)\ne s(b).
\end{cases}
```
For $`\sigma\in\{1,-1\}`$ set $`I_\sigma=\{b\in I:s(b)=\sigma\}`$ and $`I'_\sigma=\{a\in I':s'(a)=\sigma\}`$. Let $`d_{x,w,\sigma}=\Delta_{s=\sigma}(x_w)`$ and $`d_{y,w,\sigma}=\Delta_{s'=\sigma}(y_w)`$ be the [principal minors](../definitions/grh_principal_minor.md) of $`x_w`$ on $`I_\sigma`$ and of $`y_w`$ on $`I'_\sigma`$, respectively. The [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$ of the pair satisfies
```math
\omega^\infty_{\gamma,\gamma'}(x,y)v_P
=
\left(\prod_{w\in W}\prod_{\sigma\in\{1,-1\}}
 d_{y,w,\sigma}^{\,\gamma(w)-|I_{-\sigma}|}
 d_{x,w,\sigma}^{\,|I'_{-\sigma}|-\gamma'(w)}\right)v_Q.
```
The cardinalities in the exponents are viewed as integers. Empty sums are zero, and empty products and determinants on empty index sets are one.

## Proof

Throughout, $`\varepsilon_{ab}=s'(a)s(b)`$ for $`(a,b)\in I'\times I`$, so $`\varepsilon_{w,a,b}=\varepsilon_{ab}`$ does not depend on $`w`$. Write $`e(z)=\exp(-\|z\|^2/2)`$ for the Gaussian on $`\mathbb C^K`$, $`\mu=\pi^{-|K|}\mathrm{vol}`$, $`\beta`$ for the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) with signs $`\varepsilon`$, $`\varrho(y)`$ for the Heisenberg operator $`(\varrho(y)u)(z)=\beta(y,z)u(z-y)`$, and $`\mathcal M=\mathcal F_{s,s'}`$ for the [Fock space of the pair](../definitions/grh_pair_fock.md). A square matrix $`g`$ indexed by a set with a sign function $`t`$ is called *$`t`$-block diagonal* if $`g_{ij}=0`$ whenever $`t(i)\ne t(j)`$.

**Step 0 (block-diagonal unitary matrices).** Let $`t`$ be a sign function on a finite set and let $`g\in U(D_t)`$ commute with $`D_t`$.

(i) Comparing entries of $`D_tg=gD_t`$ gives $`t(i)g_{ij}=g_{ij}t(j)`$, so $`g`$ is $`t`$-block diagonal.

(ii) Since $`D_t^2=1`$, we get $`g^*g=g^*D_tgD_t=D_tD_t=1`$, so $`g`$ is unitary, $`g^{-1}=g^*`$ and $`(g^{-1})_{ij}=\overline{g_{ji}}`$. In particular $`g^{-1}`$ is also $`t`$-block diagonal.

(iii) Order the index set so that the indices of sign $`1`$ come first. A simultaneous permutation of rows and columns does not change the determinant, and by (i) the reordered matrix is block diagonal with diagonal blocks the submatrices on $`\{t=1\}`$ and $`\{t=-1\}`$. Hence $`\det g=\Delta_{t=1}(g)\,\Delta_{t=-1}(g)`$. This also holds if one of the two sets is empty, since the corresponding minor is $`1`$. As $`\det g\ne0`$, both [principal minors](../definitions/grh_principal_minor.md) are nonzero.

Apply this to $`x_w`$ (with $`t=s`$) and to $`y_w`$ (with $`t=s'`$) for every $`w`$. Then $`x_w,x_w^{-1}`$ are $`s`$-block diagonal, $`y_w,y_w^{-1}`$ are $`s'`$-block diagonal, all four are unitary, and

```math
\det x_w=d_{x,w,1}\,d_{x,w,-1},\qquad \det y_w=d_{y,w,1}\,d_{y,w,-1},\qquad d_{x,w,\sigma},\,d_{y,w,\sigma}\in\mathbb C^\times .\qquad\text{(0)}
```

Let $`A=A_{x,y}`$ be the matrix in the definition of the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md). It is block diagonal over $`W`$, and its block $`M_w`$ is the matrix of $`z\mapsto y_wzx_w^{-1}`$ on $`\mathbb C^{I'\times I}`$, that is, $`(M_w)_{(a,b),(i,j)}=(y_w)_{ai}(x_w^{-1})_{jb}`$. By that definition $`A\in U(J_\varepsilon)`$. Since $`A`$ and $`J_\varepsilon`$ are block diagonal over $`W`$, the identity $`A^*J_\varepsilon A=J_\varepsilon`$ holds block by block, so $`M_w\in U(J')`$ with $`J'=\mathrm{diag}(\varepsilon_{ab})_{(a,b)\in I'\times I}`$. The inverse $`M_w^{-1}`$ is the matrix of $`z\mapsto y_w^{-1}zx_w`$, with entries $`(M_w^{-1})_{(a,b),(i,j)}=(y_w^{-1})_{ai}(x_w)_{jb}`$, and $`A^{-1}`$ is block diagonal with blocks $`M_w^{-1}`$. For unitary $`u,v`$ the Frobenius norm satisfies $`\|uzv\|_F=\|z\|_F`$. Hence each $`M_w`$ is unitary for the standard inner product on $`\mathbb C^{I'\times I}`$, so $`M_w^{-1}=M_w^*`$, and $`\|A^{-1}z\|=\|z\|`$ for every $`z\in\mathbb C^K`$.

**Step 1 (the substitution).** *Claim 1.* For every $`z\in\mathbb C^K`$ and $`c=(w,a,b)\in K`$ we have $`\zeta(A^{-1}z)_c=L_c(\zeta(z))`$, where $`L_c(\xi)`$ denotes the linear form $`L_{w,a,b}`$ evaluated at the point $`\xi\in\mathbb C^K`$. Consequently $`v_P(A^{-1}z)=v_Q(z)`$.

*Proof.* We have $`(A^{-1}z)_{w,a,b}=\sum_{i\in I'}\sum_{j\in I}(y_w^{-1})_{ai}\,z_{w,i,j}\,(x_w)_{jb}`$. By Step 0, a term can be nonzero only if $`s'(i)=s'(a)`$ and $`s(j)=s(b)`$, and then $`\varepsilon_{ij}=\varepsilon_{ab}`$.

*Case $`s'(a)\ne s(b)`$, so $`\varepsilon_{ab}=-1`$.* Then $`\zeta(A^{-1}z)_{w,a,b}=(A^{-1}z)_{w,a,b}`$. In each nonzero term $`\varepsilon_{ij}=-1`$, so $`z_{w,i,j}=\zeta(z)_{w,i,j}`$. Hence $`\zeta(A^{-1}z)_{w,a,b}=\sum_{i,j}(y_w^{-1})_{ai}(x_w)_{jb}\,\zeta(z)_{w,i,j}=L_{w,a,b}(\zeta(z))`$, which is the second case of the definition of $`L`$.

*Case $`s'(a)=s(b)`$, so $`\varepsilon_{ab}=1`$.* Then $`\zeta(A^{-1}z)_{w,a,b}=\overline{(A^{-1}z)_{w,a,b}}=\sum_{i,j}\overline{(y_w^{-1})_{ai}}\;\overline{(x_w)_{jb}}\;\overline{z_{w,i,j}}`$. By Step 0(ii), $`\overline{(y_w^{-1})_{ai}}=(y_w)_{ia}`$ and $`\overline{(x_w)_{jb}}=(x_w^{-1})_{bj}`$. In each nonzero term $`\varepsilon_{ij}=1`$, so $`\overline{z_{w,i,j}}=\zeta(z)_{w,i,j}`$. Hence $`\zeta(A^{-1}z)_{w,a,b}=\sum_{i,j}(y_w)_{ia}(x_w^{-1})_{bj}\,\zeta(z)_{w,i,j}=L_{w,a,b}(\zeta(z))`$, which is the first case.

Write $`L(\xi)=(L_c(\xi))_{c\in K}`$. Evaluation at a point is a $`\mathbb C`$-algebra homomorphism. So evaluating $`Q`$ at $`\xi`$ and evaluating $`P`$ at $`L(\xi)`$ are two algebra homomorphisms that agree on the generators $`X_c`$, and hence $`Q(\xi)=P(L(\xi))`$ for every $`\xi`$. With $`\|A^{-1}z\|=\|z\|`$ from Step 0 this gives

```math
v_P(A^{-1}z)=P(\zeta(A^{-1}z))\,e(A^{-1}z)=P(L(\zeta(z)))\,e(z)=Q(\zeta(z))\,e(z)=v_Q(z).\qquad\square
```

**Step 2 (the Fock operator).** *Claim 2.* The normed space $`\mathcal M`$ is complete.

*Proof.* Let $`(u_n)`$ be Cauchy in $`\mathcal M`$. Since $`L^1(\mu)`$ is complete, there is an integrable $`u`$ with $`\|u_n-u\|_1\to0`$. Put $`\tilde u(z)=\int u(y)\beta(y,z)e(z-y)\,d\mu(y)`$. Since $`|\beta|=1`$ and $`0< e\le1`$, the reproducing identity for $`u_n`$ gives $`|u_n(z)-\tilde u(z)|\le\|u_n-u\|_1`$ for every $`z`$, so $`u_n\to\tilde u`$ pointwise. A subsequence converges to $`u`$ almost everywhere, so $`\tilde u=u`$ almost everywhere. Hence $`\tilde u`$ is integrable, $`\|u_n-\tilde u\|_1\to0`$, and $`\tilde u(z)=\int\tilde u(y)\beta(y,z)e(z-y)\,d\mu(y)`$ for every $`z`$. So $`\tilde u\in\mathcal M`$ is the limit of $`(u_n)`$. $`\square`$

*Claim 3.* $`\omega^\infty_\varepsilon(A)v_P=\Delta_\infty(A)\,v_Q`$, where $`\Delta_\infty`$ is the [real multiplier](../definitions/grh_real_multiplier.md).

*Proof.* By the definition of the [Fock-model Weil representation](../definitions/grh_real_weil.md),

```math
\omega^\infty_\varepsilon(A)v_P=\Delta_\infty(A)\int v_P(y)\,\varrho(Ay)e\,d\mu(y).
```

The map $`y\mapsto Ay`$ is a linear homeomorphism of $`\mathbb C^K`$. By property 2 of the [Gaussian multiplier action](../definitions/grh_real_action.md) it pushes $`\mu`$ forward to $`\mu`$. The change of variables for Bochner integrals along a measure-preserving measurable equivalence preserves both integrability and the value, so it holds without integrability assumptions under the zero convention. Together with Claim 1 it gives

```math
\int v_P(y)\,\varrho(Ay)e\,d\mu(y)=\int v_P(A^{-1}y)\,\varrho(y)e\,d\mu(y)=\int v_Q(y)\,\varrho(y)e\,d\mu(y).
```

The space $`\mathcal M`$ is the [vacuum model](../definitions/grh_is_vacuum_model.md) of the Heisenberg datum with the Gaussian vacuum $`e`$ and the Haar measure $`\mu`$; these are the data to which the Weil construction is applied in the definition of $`\omega^\infty_\varepsilon`$. By Claim 2, $`\mathcal M`$ is a Banach space. So [the integral formula for bounded maps on the vacuum model](grh_map_eq_integral.md), applied with $`Y=\mathcal M`$, $`T=\mathrm{id}_{\mathcal M}`$ and $`v=v_Q\in\mathcal M`$, gives $`v_Q=\int v_Q(y)\,\varrho(y)e\,d\mu(y)`$. $`\square`$

**Step 3 (the multiplier of a block).** *Claim 4.* Let $`N`$ be a subset of a finite index set, and let $`P_1,P_2`$ be square matrices on it such that $`(P_1)_{ij}=0`$ or $`(P_2)_{jk}=0`$ whenever $`i,k\in N`$ and $`j\notin N`$. Then the principal minors on $`N`$ satisfy $`\Delta_N(P_1P_2)=\Delta_N(P_1)\Delta_N(P_2)`$.

*Proof.* Write $`N^c`$ for the complement. Then $`(P_1P_2)_{NN}=(P_1)_{NN}(P_2)_{NN}+(P_1)_{NN^c}(P_2)_{N^cN}`$, and every entry of the second product is a sum of terms $`(P_1)_{ij}(P_2)_{jk}`$ with $`i,k\in N`$, $`j\notin N`$, all of which vanish. Take determinants. $`\square`$

*Claim 5.* For every $`w\in W`$,

```math
\Delta_\infty(M_w)=\prod_{\sigma\in\{1,-1\}}d_{x,w,\sigma}^{\,|I'_{-\sigma}|}\,d_{y,w,\sigma}^{\,-|I_{-\sigma}|}.
```

*Proof.* Fix $`w`$ and drop it from the notation. Put $`N=\{(a,b):\varepsilon_{ab}=-1\}`$, the set on which the real multiplier takes the minor. Since $`M^{-1}=M^*`$ (Step 0) and the determinant of a conjugate transpose is the conjugate,

```math
\Delta_\infty(M)=\overline{\Delta_N(M)}=\Delta_N(M^*)=\Delta_N(M^{-1}).
```

Let $`Y`$ be the matrix of $`z\mapsto yz`$, with entries $`Y_{(i,j),(k,l)}=y_{ik}\delta_{jl}`$, and let $`C`$ be the matrix of $`z\mapsto zx`$, with entries $`C_{(a,b),(i,j)}=\delta_{ai}x_{jb}`$. Then $`C=M^{-1}Y`$, because $`y^{-1}(yz)x=zx`$. We apply Claim 4 to $`P_1=M^{-1}`$ and $`P_2=Y`$. Take $`(i,j)\notin N`$ and $`(k,l)\in N`$. If $`j\ne l`$ then $`Y_{(i,j),(k,l)}=0`$. If $`j=l`$, then $`s'(i)s(j)=1`$ and $`s'(k)s(j)=-1`$ give $`s'(i)\ne s'(k)`$, so $`y_{ik}=0`$ by Step 0. Hence $`\Delta_N(C)=\Delta_N(M^{-1})\Delta_N(Y)`$.

*Computation of $`\Delta_N(Y)`$.* We have $`N=\bigsqcup_{j\in I}I'_{-s(j)}\times\{j\}`$, and $`Y_{NN}`$ has no entries between different pieces, since they carry the factor $`\delta_{jl}`$. So, after a simultaneous reordering, $`Y_{NN}`$ is block diagonal with blocks the submatrices of $`y`$ on $`I'_{-s(j)}`$. Hence

```math
\Delta_N(Y)=\prod_{j\in I}\Delta_{s'=-s(j)}(y)=\prod_{\sigma}d_{y,-\sigma}^{\,|I_\sigma|}=\prod_\sigma d_{y,\sigma}^{\,|I_{-\sigma}|}.
```

*Computation of $`\Delta_N(C)`$.* Similarly $`N=\bigsqcup_{a\in I'}\{a\}\times I_{-s'(a)}`$, and $`C_{NN}`$ has no entries between different pieces, since they carry the factor $`\delta_{ai}`$. The block at $`a`$ is $`(b,j)\mapsto x_{jb}`$ on $`I_{-s'(a)}`$, the transpose of the submatrix of $`x`$ on $`I_{-s'(a)}`$. Hence

```math
\Delta_N(C)=\prod_{a\in I'}\Delta_{s=-s'(a)}(x)=\prod_\sigma d_{x,-\sigma}^{\,|I'_\sigma|}=\prod_\sigma d_{x,\sigma}^{\,|I'_{-\sigma}|}.
```

By (0), $`\Delta_N(Y)\ne0`$, so $`\Delta_N(M^{-1})=\Delta_N(C)/\Delta_N(Y)`$, which is the claim. $`\square`$

**Step 4 (assembly).** By its definition, $`A`$ is the block-diagonal matrix $`\bigoplus_{w\in W}M_w`$ on $`W\times(I'\times I)`$, with the sign $`\varepsilon_{ab}`$ at $`(w,(a,b))`$, and $`M_w\in U(J')`$ by Step 0. So [the multiplicativity of the real multiplier on block-diagonal matrices](grh_real_multiplier_block_u.md) gives $`\Delta_\infty(A)=\prod_w\Delta_\infty(M_w)`$. By the definition of $`\omega^\infty_{\gamma,\gamma'}`$, Claim 3, Claim 5 and (0),

```math
\omega^\infty_{\gamma,\gamma'}(x,y)v_P=\prod_{w\in W}\Bigl(\prod_\sigma d_{y,w,\sigma}\Bigr)^{\gamma(w)}\Bigl(\prod_\sigma d_{x,w,\sigma}\Bigr)^{-\gamma'(w)}\prod_\sigma d_{x,w,\sigma}^{\,|I'_{-\sigma}|}d_{y,w,\sigma}^{\,-|I_{-\sigma}|}\;v_Q .
```

All the $`d`$'s lie in $`\mathbb C^\times`$. So the integer power laws $`(uv)^k=u^kv^k`$ and $`u^ku^l=u^{k+l}`$ in the commutative group $`\mathbb C^\times`$ regroup the scalar as

```math
\prod_{w\in W}\prod_{\sigma\in\{1,-1\}}d_{y,w,\sigma}^{\,\gamma(w)-|I_{-\sigma}|}\,d_{x,w,\sigma}^{\,|I'_{-\sigma}|-\gamma'(w)},
```

which is the asserted identity. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L54-L75)

```lean
/-- For x, y block diagonal for signs s, s′ of signatures (p,q), (p′,q′): Ω(x,y)v_P = ∏_w (det
y⁺)^{γ−q}(det y⁻)^{γ−p}(det x⁺)^{q′−γ′}(det x⁻)^{p′−γ′} v_Q, Q from P by X_{ab} ↦ ∑
y_{ia}(x⁻¹)_{bj}X_{ij} if s′_a = s_b, else ∑ (y⁻¹)_{ai}x_{jb}X_{ij}. -/
lemma realPairWeil_polyVector (hx : ∀ w, ↑(x w) ∈ blockDiagAlg s) (hy : ∀ w,
  ↑(y w) ∈ blockDiagAlg s') P : realPairWeil γ γ' (x, y) (polyVector _ P) =
  (∏ w, ∏ σ ∈ {1, -1}, principalMinor (y w) (s' · = σ) ^ (γ w - Nat.card {i //
  s i = -σ}) * principalMinor (x w) (s · = σ) ^ (Nat.card {i // s' i = -σ} - γ' w)) •
  polyVector _ (aeval (fun c ↦ ∑ i, ∑ j, ite (s' c.2.1 = s c.2.2) ((y c.1).1.1 i c.2.1 *
  (x c.1)⁻¹.1.1 c.2.2 j) ((y c.1)⁻¹.1.1 c.2.1 i * (x c.1).1.1 j c.2.2) • X (c.1, i, j)) P) := by
  have e := maxCompactU.coe_inv ⟨pairHomInf (x, y), ?_⟩
  erw [_root_.smul_apply, weilRep_eq_integral, ← integrated_vacElem (polyVector _ (aeval _ P)),
    smul_smul, congr(_ * $(realMultiplier_blockU _)), ← prod_mul_distrib]
  congrm (∏ w, ?_) • ∫ _, ?_ • _ ∂_
  rw [realMultiplier, ← U.principalMinor_coe_inv,
    ← div_eq_of_eq_mul _ (principalMinor_mul (b := y w ⊗ₖ 1) _)]
  pick_goal 4
  simp [realVac, star_mulVec_dotProduct, *]
  simp [← e]; convert! (eval₂Hom_bind₁ ..).symm
  nth_rw 1 [holCoord_eq, e]; norm_cast
  repeat simp [← map_inv, principalMinor_kronecker_one, one_kronecker, pairHom, blockDiagonal_apply,
    sum_prod_type, holCoord_eq, ← fun w ↦ prod_fiberwise' s fun c ↦
    principalMinor (y w) (s' · * c = -1), mul_zpow, zpow_sub₀, pairHomInf, pairSign, ← fun w ↦
    prod_fiberwise' s' fun c ↦ principalMinor (x w) (c * s · = -1), det_eq_prod_principalMinor, *,
    entrywise, mem_blockDiagAlg, mem_maxCompactU, mul_eq_one_iff_eq_inv,
    apply_ite] <;> (try split) <;> grind [mul_eq_zero, mem_blockDiagAlg, → blockDiagAlg.inv_mem]
```
