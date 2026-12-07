---
type: lemma
title: "Weak base change of eigenforms from matching local Hecke data"
status: draft
source:
  kind: note
depends_on: [grh_exists_base_change_level, grh_mem_local_level, grh_trivial_on_le_local_level, grh_exists_commuting_hecke_family, grh_base_change_gf_mem_supported_on, grh_twisted_trace_identity, grh_idem_smul_eq_iff_mem_trivial_on, grh_exists_hecke_stable_matching, grh_exists_eigenvector_of_trace_identity, grh_has_hecke_poly_at_iff, grh_is_split_of_q_prime, grh_hecke_split_comp_base_change_gf, grh_gap_finite_form_translation_level_space, grh_gap_is_matching_pair_mul, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_step, grh_stably_unram, grh_is_local_matching, grh_std_space_2, grh_is_weak_base_change, grh_is_matched_2, grh_local_level, grh_supported_on, grh_hecke_split, grh_space_forms, grh_cocycles_split, grh_is_matching_pair_above, grh_is_matching_pair, grh_is_step_unramified_at, grh_hecke_poly_2, grh_kf, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isWeakBaseChange_of_matching"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "151-239"
  statement_hash: "dbd32f0c481b"
  proof_hash: "05549baba957"
---

## Statement

Let $`E\subset E'`$ be CM number fields with chosen CM types, with the chosen embedding at each infinite place of $`E'`$ extending the chosen embedding at the place below it. Let $`n`$ be a finite matrix index set and let $`\mu:(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a group homomorphism. Assume that $`E'/E`$ is Galois of prime degree $`d`$, that both fields contain a primitive $`5040`$th root of unity, and that some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$. Assume that $`\ker\mu`$ is open, that $`\mu`$ is trivial on principal finite ideles, and that for every finite idele $`z`$ of $`E`$,

```math
\mu(z\bar z)=1\quad\Longleftrightarrow\quad z=x_f\mathrm{Nm}_{E'/E}(y)\text{ for some }x\in E^\times,\ y\in(\mathbb A_{E',f})^\times,
```

where $`x_f`$ is the principal finite idele of $`x`$.

Write $`\Gamma=G_f(E,n)`$ and $`\Gamma'=G_f(E',n)`$ for the finite adelic unitary groups of the identity form, and $`b:\Gamma\to\Gamma'`$ for the entrywise base change map. Let $`\kappa`$ be a weight of $`E`$, consisting of a function $`\mathbb N\to\mathbb N`$ and an integer determinant exponent at each infinite place. Write $`\kappa'`$ for the weight obtained by pulling both functions back to the infinite places of $`E'`$. Let $`\mathcal A=\mathcal A_\kappa(I_n)`$ and $`\mathcal A'=\mathcal A_{\kappa'}(I_n)`$ be the [spaces of algebraic modular forms](../definitions/grh_space_forms.md) on the [standard definite spaces](../definitions/grh_std_space_2.md) over $`E`$ and $`E'`$ of weights $`\kappa`$ and $`\kappa'`$, respectively, with open right stabilizers and the defining left equivariance under the rational unitary group. Denote their right-translation representations by $`\pi`$ and $`\pi'`$, and fix $`f\in\mathcal A`$.

Let $`Z`$ be a set of finite places of $`E`$. Let $`G,G'`$ be groups, $`a:G\to\Gamma`$ and $`a':G'\to\Gamma'`$ homomorphisms, and $`L\le G`$, $`L'\le G'`$ subgroups. Let $`\iota,J`$ be index sets, $`P\subseteq J`$, and $`F_j:G\to\mathbb C`$, $`F'_j:G'\to\mathbb C`$ functions for each $`j\in J`$. Assume that these data form a [local matching](../definitions/grh_is_local_matching.md) for $`(\mu,Z)`$. Explicitly, write $`Z^c_{\rm conj}=Z\cup\bar Z`$ for the conjugation closure of $`Z`$, and for any set $`S`$ of places of $`E`$ write $`S^\uparrow`$ for the places of $`E'`$ above $`S\cup\bar S`$. The matching hypothesis gives a nonidentity $`\sigma\in\mathrm{Gal}(E'/E)`$ and homomorphisms $`r:\Gamma\to G`$, $`r':\Gamma'\to G'`$ with the following properties.

- For every $`j\in J`$, $`F_j`$ is $`L`$-bi-invariant and supported on finitely many cosets $`xL`$, and $`F'_j`$ has the corresponding properties for $`L'`$. The set $`Z`$ is finite.
- The image of $`a`$ has identity components off $`Z\cup\bar Z`$, $`r\circ a=\mathrm{id}`$, and $`\ker r`$ consists of the elements trivial at every place in $`Z`$. The corresponding conditions hold for $`a',r'`$ with $`Z^\uparrow`$ in place of $`Z`$.
- Put $`M=(r')^{-1}(L')`$ and let $`\tau`$ be the entrywise Galois action $`g\mapsto{}^{\sigma}g`$ on $`\Gamma'`$. Then $`M`$ is open, $`\tau^{-1}(M)=M`$, and $`b^{-1}(M)=r^{-1}(L)`$.
- There is a subgroup $`K`$ containing $`M`$ whose components at each $`u\in Z^\uparrow`$ lie in $`\mathrm{GL}_n(\mathcal O_{E'_u})`$. With $`e`$ the finite adele equal to $`1`$ on $`Z^\uparrow`$ and $`0`$ elsewhere, the [twisted cocycles split](../definitions/grh_cocycles_split.md) in $`K`$ for $`(d,e,\tau)`$. That is, for every $`s\in K`$ with $`s\tau(s)\cdots\tau^{d-1}(s)=1`$ there is $`t\in K`$ with $`(1-e)t=(1-e)I`$ and $`e(t^{-1}s\tau(t))=eI`$, using the underlying matrices in these two equalities. For every $`j\in P`$, $`(F_j\circ r,F'_j\circ r')`$ is a [matching pair above](../definitions/grh_is_matching_pair_above.md) $`Z`$ for $`(\sigma,\mu,K)`$. This means that it is a [matching pair](../definitions/grh_is_matching_pair.md) with coefficient automorphism induced by $`\sigma`$ on finite adeles, degree $`d`$, idempotent $`e`$, subgroup $`\ker(\mu\circ\mathrm{Nm}_{E'/E})`$ of finite ideles, and map $`b`$.

Fix $`o:\iota\to J`$, $`\theta:\iota\to\mathbb C`$, and $`j_0\in P`$. Set $`\rho=\pi\circ a`$, $`\rho'=\pi'\circ a'`$, $`V=\mathcal A^{\rho(L)}`$, and $`V'=(\mathcal A')^{\rho'(L')}`$. Let $`A_j=\sum_{q\in G/L}F_j(\tilde q)\rho(\tilde q)`$ and $`A'_j=\sum_{q\in G'/L'}F'_j(\tilde q)\rho'(\tilde q)`$ be the Hecke operators attached to $`F_j`$ and $`F'_j`$. These are endomorphisms of the ambient form spaces defined by summing $`F_j(x)\rho(x)`$, or $`F'_j(x)\rho'(x)`$, over chosen representatives of the cosets $`xL`$, or $`xL'`$. The defining finite sum convention gives zero if infinitely many terms are nonzero. Here bi-invariance and finite coset support give finite sums and preservation of the fixed spaces.

Assume that for every $`j,k\in J`$, $`A_jA_k=A_kA_j`$ on $`V`$ and $`A'_jA'_k=A'_kA'_j`$ on $`V'`$. Assume also that for every $`i\in\iota`$ and every $`j\in P`$, there is a single $`k\in P`$ such that $`A_{o(i)}A_j=A_k`$ on $`V`$ and $`A'_{o(i)}A'_j=A'_k`$ on $`V'`$. Finally, for every $`\rho`$-subrepresentation $`W`$ containing $`f`$, put

```math
U_W=V\cap\bigcap_{i\in\iota}\ker\bigl(A_{o(i)}-\theta(i)\bigr)^{\infty}\cap W,
```

where $`\ker(A-\lambda)^{\infty}=\bigcup_{m\ge1}\ker(A-\lambda I)^m`$ in the ambient form space is the generalized eigenspace. Assume that if $`U_W`$ is finite-dimensional, then for every witness that $`A_{j_0}`$ maps $`U_W`$ into itself, the trace of the resulting endomorphism of $`U_W`$ is nonzero.

Then there exist $`g\in\mathcal A'`$ and a function $`H`$ from the finite places of $`E'`$ to $`\mathbb C[X]`$ such that $`g`$ is an eigenform for the Hecke polynomials $`H`$, $`g`$ is a [weak base change](../definitions/grh_is_weak_base_change.md) of $`f`$ for $`\mu`$ outside $`Z`$, and

```math
g\in V'\cap A'_{j_0}(V'),\qquad A'_{o(i)}g=\theta(i)g\quad\text{for every }i\in\iota.
```

Here an eigenform for $`H`$ is nonzero and, at all but finitely many finite places $`u`$ of prime residue cardinality, $`u\ne\bar u`$ and the form has Hecke polynomial $`H(u)`$. A form $`\varphi`$ has Hecke polynomial $`Q`$ at a split place $`w`$ if and only if it is spherical there and there is a sequence $`t:\mathbb N\to\mathbb C`$ satisfying $`T_{w,\ell}\varphi=t_\ell\varphi`$ for every $`\ell\in\mathbb N`$, with

```math
Q(X)=\sum_{\ell=0}^{|n|}(-1)^\ell q_w^{\binom{\ell}{2}}t_\ell X^{|n| - \ell},
```

where $`q_w`$ is the residue cardinality and $`T_{w,\ell}`$ is the [split Hecke operator](../definitions/grh_hecke_split.md). Sphericity means right invariance under the integral subgroup supported at $`w`$ and its conjugate, consisting of elements integral at all finite places and trivial off $`\{w,\bar w\}`$; we denote it $`C_w`$, because $`K_u`$ below denotes the local integral group $`\mathrm{GL}_n(\mathcal O_{E'_u})`$. Weak base change means that $`Z`$ is finite and that for every $`w\notin Z\cup\bar Z`$ and every $`u`$ above $`w`$, both of the following hold. If the [step is unramified](../definitions/grh_is_step_unramified_at.md) at $`w`$ and $`f`$ is spherical at $`w`$, then $`g`$ is spherical at $`u`$. If $`w`$ is [matched](../definitions/grh_is_matched_2.md), then for every split witness at $`w`$ and every Hecke polynomial of $`f`$ there, $`u`$ is split and $`g`$ has that same polynomial at $`u`$. The first place condition means that at every $`v`$ above $`w`$ some Galois element lies outside inertia and $`\mu`$ kills the local norms of all units of $`\mathcal O_{E'_v}`$ embedded as finite ideles at $`w`$. The second means that $`\mu`$ is trivial on $`E_w^\times`$ embedded at $`w`$, and every $`v`$ above $`w`$ has $`q_v=q_w`$ and is moved by every nonidentity element of $`\mathrm{Gal}(E'/E)`$.

## Proof

Choose $`\sigma,r,r',M,K`$ from local matching and put $`S_0=Z^\uparrow`$. Write $`K_0'`$ and $`K_0`$ for the everywhere [integral subgroups](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) over $`E'`$ and $`E`$. Write $`K_u`$ for the local integral subgroup $`\mathrm{GL}_n(\mathcal O_{E'_u})`$. For a set $`S`$ of places, use $`G_f^{S}`$ for the subgroup trivial on $`S`$ and $`G_{f,S}`$ for the [subgroup supported](../definitions/grh_supported_on.md) on $`S`$, with identity components off $`S\cup\bar S`$, over the field specified by $`S`$. Over $`E'`$, write $`K_S(m)`$ for the [local level](../definitions/grh_local_level.md) defined by $`x_u\in m(u)`$ at all $`u\in S`$, and $`K_S`$ for the level with $`m(u)=K_u`$. Let $`C_w`$ be the integral subgroup supported at $`w`$ and its conjugate, over the field of $`w`$.

The right stabilizer $`H_f\le\Gamma`$ of $`f`$ is open by the definition of the form space. Apply the [existence of matching congruence levels for unitary base change](grh_exists_base_change_level.md) to $`H_f`$ and $`\sigma`$. It gives local subgroups $`m(u)\le K_u`$ such that $`b^{-1}K_{\mathrm{all}}(m)\le H_f`$, where $`\mathrm{all}`$ denotes the set of all finite places of $`E'`$. For every set $`S`$ of places of $`E`$, the level $`K_{S^\uparrow}(m)`$ is open and $`\tau`$-stable, its twisted cocycles split for the idempotent $`e_{S^\uparrow}`$, and its indicator pulled back by $`b`$ and its indicator upstairs form a matching pair above $`S`$. Moreover, if the step is unramified at $`w`$ and $`C_w\le H_f`$, then $`m(u)=K_u`$ throughout $`\{w\}^\uparrow`$.

Define $`B(w)`$ to mean that $`w\notin Z\cup\bar Z`$ and that $`m(u)=K_u`$ for every $`u\in\{w\}^\uparrow`$. Let $`\mathcal X`$ consist of the places satisfying $`B(w)`$ that are split and matched, and put

```math
N=K_{S_0^{\complement}}(m),\qquad \Lambda=M\cap N,\qquad \Lambda_E=b^{-1}(\Lambda).
```

We have $`\Lambda\le K\cap N\le K_0'`$. Indeed $`M\le K`$, and the integrality of a member of $`K\cap N`$ follows from $`K\le K_{S_0}`$ on $`S_0`$ and $`m(u)\le K_u`$ off $`S_0`$, since membership in $`K_0'`$ is tested place by place. Also $`G_f^{S_0}=\ker r'\le M`$. If $`B(w)`$ holds and $`S\subseteq\{w\}^\uparrow`$, then

```math
K_0'\cap G_{f,S}\le\Lambda.
```

In fact $`\{w\}^\uparrow`$ is conjugation-stable and disjoint from $`S_0`$, so such an element lies in $`G_f^{S_0}`$. In the conditions for $`N`$, its components on $`\{w\}^\uparrow`$ are integral and hence belong to $`m(u)=K_u`$, and all other components are identities. Define $`\mathcal X'`$ to consist of split places $`u`$ of $`E'`$ outside $`S_0`$ with $`C_u\le\Lambda`$. Every $`u`$ above $`w\in\mathcal X`$ belongs to $`\mathcal X'`$. Splitness follows because contraction of finite places commutes with complex conjugation and $`w\ne\bar w`$, and the subgroup inclusion follows from the displayed bound with $`S=\{u\}`$. The same bound and the support and integrality properties of $`b`$ give $`C_w\le\Lambda_E`$ for $`w\in\mathcal X`$.

Define $`Y=(Z\cup\bar Z\cup\mathcal X\cup\overline{\mathcal X})^{\complement}`$ to be the complement in the finite places of $`E`$ of the conjugation closure of $`Z\cup\mathcal X`$, and put $`S_X=\mathcal X^\uparrow`$ and $`S_Y=Y^\uparrow`$. Since complex conjugation is an involution, $`Y`$ is conjugation-stable. Every $`w\in\mathcal X`$ satisfies $`B(w)`$, so $`w\notin Z\cup\bar Z`$ and hence $`\bar w\notin Z\cup\bar Z`$; thus $`Z\cup\bar Z`$, $`\mathcal X\cup\overline{\mathcal X}`$, and $`Y`$ are pairwise disjoint and partition the finite places of $`E`$. Taking preimages under contraction of finite places from $`E'`$ to $`E`$ shows that $`S_0`$, $`S_X`$, and $`S_Y`$ are pairwise disjoint and partition the finite places of $`E'`$, so $`S_X\cup S_Y=(\mathcal X\cup Y)^\uparrow=S_0^{\complement}`$. Evaluating finite adele idempotents componentwise, disjointness gives $`e_{S_X}e_{S_Y}=0`$ and the partition of $`S_0^{\complement}`$ gives $`e_{S_X}+e_{S_Y}=1-e_{S_0}`$. Put $`B'=K_{S_X}(m)`$ and $`C'=K_{S_Y}(m)`$. Because membership in a local level subgroup is tested componentwise at each place, $`S_0^{\complement}=S_X\cup S_Y`$ gives $`N=B'\cap C'`$. For any $`u\in S_X`$, its contraction $`w`$ lies in $`\mathcal X\cup\overline{\mathcal X}`$, so $`u\in\{w'\}^\uparrow`$ for $`w'\in\{w,\bar w\}\cap\mathcal X`$; then $`B(w')`$ gives $`m(u)=K_u`$, whence $`B'=K_{S_X}`$. Finally, contraction commutes with complex conjugation, so $`S_X`$ is conjugation-stable; since $`S_X`$ and $`S_Y`$ are disjoint, every $`u\in S_Y`$ satisfies $`u\notin S_X`$ and $`\bar u\notin S_X`$, and therefore every element of $`G_{f,S_X}`$ has component $`1\in m(u)`$ at every $`u\in S_Y`$, giving $`G_{f,S_X}\le C'`$. In summary,

```math
N=B'\cap C',\qquad B'=K_{S_X}(m)=K_{S_X},\qquad C'=K_{S_Y}(m),\qquad G_{f,S_X}\le C'.
```

Since $`S_0^{\complement}=(\mathcal X\cup Y)^\uparrow`$, the level properties supplied by the existence of matching congruence levels apply to $`N`$: it is open, $`\tau`$-stable, and its twisted cocycles split for $`e_{S_0^{\complement}}`$. Thus $`\Lambda`$ is open and $`\tau`$-stable. By continuity of base change on finite adelic unitary groups, $`\Lambda_E`$ is open. [Fixed spaces of open subgroups in the form spaces are finite-dimensional](grh_gap_finite_form_translation_level_space.md), so the fixed spaces $`p=\mathcal A^{\pi(\Lambda_E)}`$ and $`p'=(\mathcal A')^{\pi'(\Lambda)}`$ are finite-dimensional.

We check the full cocycle condition for the trace identity at $`K\cap N`$. Take $`s\in K\cap N`$ of twisted norm one. The cocycle condition at $`K`$ gives $`t\in K`$ trivial off $`S_0`$ with $`t^{-1}s\tau(t)`$ trivial on $`S_0`$. The condition at $`N`$ gives $`v\in N`$ trivial on $`S_0`$ with $`v^{-1}s\tau(v)`$ trivial off $`S_0`$. These component interpretations follow from the [idempotent criterion for triviality at a set of finite places](grh_idem_smul_eq_iff_mem_trivial_on.md) and the complement of a finite adele idempotent. We have $`t\in N`$ by the defining local conditions of $`N`$, and $`v\in M\le K`$ because $`v\in G_f^{S_0}`$. The Galois action preserves $`S_0`$ and its complement. Consequently, on $`S_0`$ the components of $`(tv)^{-1}s\tau(tv)`$ are those of $`t^{-1}s\tau(t)`$, and on the complement they are those of $`v^{-1}s\tau(v)`$. Both are identities on their respective sets, so extensionality for $`G_f`$ gives $`\tau(tv)=s^{-1}tv`$ with $`tv\in K\cap N`$.

Apply the [twisted trace identity for prime-degree CM base change](grh_twisted_trace_identity.md) with upper subgroup $`K\cap N`$ and level $`\Lambda`$. It gives $`c\ne0`$ and a linear map $`D`$ on $`\mathcal A'`$ with $`D\pi'(x)=\pi'(\tau x)D`$ for every $`x\in\Gamma'`$, preserving $`p'`$. Write $`D_0=D|_{p'}`$. For every matching pair of functions for the degree $`d`$, the idempotent $`1`$, the norm kernel, and the subgroup $`K\cap N`$, and every pair of operators $`(T,T')`$ on $`p,p'`$ such that these functions realize $`T`$ and $`T'`$, it gives

```math
\mathrm{tr}_{p'}(T'D_0)=c\mathrm{tr}_{p}(T).
```

Set $`B_E=b^{-1}B'`$ and $`C=b^{-1}C'`$. We apply the result on [commuting Hecke operators at a common level and their representing functions](grh_exists_commuting_hecke_family.md) downstairs with $`a,r,\Lambda_E,L,B_E,C,\mathcal X`$, and upstairs with $`a',r',\Lambda,L',B',C',\mathcal X'`$. The required level identities are $`\Lambda_E=r^{-1}(L)\cap(B_E\cap C)`$ and $`\Lambda=(r')^{-1}(L')\cap(B'\cap C')`$. The level $`\Lambda_E`$ lies in $`K_0`$ because base change preserves and reflects integral subgroup membership, and $`\Lambda`$ lies in $`K_0'`$. The images of $`a'`$ and $`b\circ a`$ are supported on $`S_0`$ by the retraction conditions and the [support of finite adelic unitary elements under base change](grh_base_change_gf_mem_supported_on.md), so they lie in $`N`$. The split places used on each side are outside the corresponding conjugation-closed exceptional set and satisfy the required compact subgroup bounds proved above. Bi-invariance and the assumed commutation on $`V,V'`$ supply the remaining inputs.

Let $`T_j,T'_j`$ denote the restrictions of $`A_j,A'_j`$ to $`p,p'`$, and let $`T_{w,\ell}`$ and $`T'_{u,\ell}`$ be the restrictions of the split Hecke operators at $`w\in\mathcal X`$ and $`u\in\mathcal X'`$. The commuting-family result gives preservation of $`p,p'`$ and commutation within each of these two enlarged families. It also gives

```math
p=V\cap W_0,\qquad W_0=\mathcal A^{\pi(G_f^{Z}\cap\Lambda_E)},\qquad p'\subseteq V'.
```

Here $`W_0`$ is $`\rho`$-invariant, and each ambient split operator at a place of $`\mathcal X`$ commutes with every $`\rho(x)`$. The result further supplies relations $`R_j(T,\phi)`$ and $`R'_j(T',\phi')`$ between operators and functions on the respective adelic groups. They contain the initial data $`R_j(T_j,\mathbf1_{B_E})`$ and $`R'_j(T'_j,\mathbf1_{B'})`$. They identify $`T,T'`$ as operators of the functions $`(F_j\circ r)\phi\mathbf1_C`$ and $`(F'_j\circ r')\phi'\mathbf1_{C'}`$, respectively. When an original operator is multiplied on the left and the product of the original operators on $`V`$ or $`V'`$ equals the operator with index $`k`$, the corresponding relation changes its index to $`k`$ and keeps its function argument. When a split operator is multiplied on the left, the relation keeps its index and applies the split Hecke operator in the left-translation representation to its function argument, provided the subgroup supported at that place lies in $`C`$ or $`C'`$. These are the three relation properties in the commuting-family result.

Apply the [existence of a Hecke-stable family of matching pairs](grh_exists_hecke_stable_matching.md) to $`\mathcal X`$. It gives a set $`\mathcal D`$ of pairs $`(\phi,\phi')`$ that match for $`\mathcal X`$ at $`B'`$, containing $`(\mathbf1_{B_E},\mathbf1_{B'})`$. For each $`w\in\mathcal X`$ it chooses a place $`u_w`$ above $`w`$ and gives stability of $`\mathcal D`$ under applying simultaneously the left-translation split Hecke operators at $`w,u_w`$ of any common index $`\ell\in\mathbb N`$. Each $`u_w`$ belongs to $`\mathcal X'`$. In the operator-pair space define $`\mathcal Q`$ by requiring that $`(T,T')\in\mathcal Q`$ if there are $`j\in P`$ and $`(\phi,\phi')\in\mathcal D`$ with $`R_j(T,\phi)`$ and $`R'_j(T',\phi')`$. Then $`(T_{j_0},T'_{j_0})\in\mathcal Q`$.

For such a pair, the local matching hypothesis gives matching for $`(F_j\circ r,F'_j\circ r')`$ at $`K`$ on $`S_0`$. Membership in $`\mathcal D`$ gives matching for $`(\phi,\phi')`$ at $`B'`$ on $`S_X`$. The level result for $`Y`$ gives matching for $`(\mathbf1_C,\mathbf1_{C'})`$ at $`C'`$ on $`S_Y`$. The three sets are conjugation-stable and their idempotents are mutually orthogonal with sum $`1`$. The idempotents are self-adjoint because conjugation sends the idempotent of a set of finite places to the idempotent of the conjugate set. Applying twice the fact that [products of matching pairs on orthogonal idempotents match on the sum of the idempotents](grh_gap_is_matching_pair_mul.md) therefore gives matching for the two product functions with idempotent $`1`$ at $`K\cap B'\cap C'=K\cap N`$. The relation properties identify their operators as $`T,T'`$, so the trace identity holds throughout $`\mathcal Q`$.

Simultaneous left multiplication by $`T_{o(i)},T'_{o(i)}`$ preserves $`\mathcal Q`$: the product hypothesis supplies the same new index $`k\in P`$ on both sides. Simultaneous left multiplication by $`T_{w,\ell},T'_{u_w,\ell}`$ also preserves $`\mathcal Q`$. Indeed $`G_{f,\{u_w\}}\le G_{f,S_X}\le C'`$, and base change maps $`G_{f,\{w\}}`$ into $`G_{f,S_X}`$, so $`G_{f,\{w\}}\le C`$. The split multiplication clauses of the relations apply, and stability of $`\mathcal D`$ gives the new function pair.

Use the index families $`J\sqcup(\mathcal X\times\mathbb N)`$ and $`J\sqcup(\mathcal X'\times\mathbb N)`$ for the commuting operators. For the result that [a trace identity yields a common eigenvector with prescribed eigenvalues](grh_exists_eigenvector_of_trace_identity.md), use the constraints indexed first by $`i\in\iota`$, with paired operators $`A_{o(i)},A'_{o(i)}`$ and prescribed value $`\theta(i)`$. Add a constraint for every $`(w,\ell,\lambda)`$ with $`w\in\mathcal X`$, $`\ell\in\mathbb N`$, and $`f`$ in the eigenspace of the ambient split operator at $`(w,\ell)`$ for $`\lambda`$. Its paired indices are $`(w,\ell)`$ and $`(u_w,\ell)`$, with prescribed value $`\lambda`$. These choices allow all the actual eigenspace memberships of $`f`$ as constraints, including any for which $`f=0`$. The closure conditions just proved apply to every prescribed pair.

To verify the trace hypothesis for these constraints, intersect $`W_0`$ with the ambient generalized eigenspaces for all the added constraints and call the resulting subspace $`W`$. Commutation of the ambient split operators with $`\rho`$ makes their generalized eigenspaces $`\rho`$-invariant, so $`W`$ is a $`\rho`$-subrepresentation. It contains $`f`$. For the $`W_0`$ condition, an element of $`G_f^{Z}\cap\Lambda_E`$ base changes to an element trivial on $`S_0`$, since finite-place evaluation commutes with adelic unitary base change and by the identity component condition at conjugate finite places. Off $`S_0`$ its base change lies in $`N`$, hence it belongs to $`b^{-1}K_{\mathrm{all}}(m)\le H_f`$. This proves $`f\in W_0`$. The other memberships follow from ordinary eigenspace containment in generalized eigenspace. By $`p=V\cap W_0`$, the intersection of $`p`$ with all prescribed generalized eigenspaces equals $`U_W`$. It has finite dimension because it is contained in $`p`$. The trace assumption of the theorem now supplies exactly the nonzero trace of the restriction of $`A_{j_0}`$ on this intersection for every preservation witness.

The eigenvector result gives a nonzero $`g\in p'`$, an element $`y\in p'`$, and an eigenvalue function $`\Theta`$ on $`J\sqcup(\mathcal X'\times\mathbb N)`$. We have $`g=T'_{j_0}y`$, $`g`$ is a simultaneous eigenvector of the entire upstairs family, and $`\Theta`$ has the prescribed values on the upstairs indices of every constraint. The result also gives equality of $`\Theta`$ at two indices whenever $`D_0`$ intertwines their operators in that order. In particular $`g\in V'\cap A'_{j_0}(V')`$ and $`A'_{o(i)}g=\theta(i)g`$ for each $`i`$.

For each $`u\in\mathcal X'`$, $`C_u\le\Lambda`$ makes $`g`$ spherical at $`u`$. The simultaneous eigenvector equations and the description of [Hecke polynomials at a split place via the representation on forms](grh_has_hecke_poly_at_iff.md) give it the [Hecke polynomial](../definitions/grh_hecke_poly_2.md) $`P_{q_u,|n|,\Theta(u,\cdot)}`$ there, where $`\Theta(u,\ell)`$ uses the split index. Define $`H`$ by this polynomial on $`\mathcal X'`$ and by zero elsewhere. To see that this gives an eigenform, apply the finite-place conditions for inclusion in an open adelic unitary subgroup to the open subgroup $`\Lambda`$. They give a finite set $`S_*`$ of places of $`E'`$ with $`K_0'\cap G_f^{S_*}\le\Lambda`$. Outside $`S_*\cup\bar S_*`$ the group $`C_u`$ is contained in that intersection. Also, $`S_0`$ is finite because the conjugation closure of a finite set of finite places is finite and contraction of finite places is cofinite-to-cofinite. For every $`u`$ of prime residue cardinality outside these finite sets, [a finite place of prime absolute norm is split](grh_is_split_of_q_prime.md), using the primitive-root hypothesis on $`E'`$. Such a place belongs to $`\mathcal X'`$. Together with $`g\ne0`$ and the Hecke polynomial equations, this proves that $`g`$ is an eigenform for $`H`$.

It remains to verify weak base change. Fix $`w\notin Z\cup\bar Z`$ and $`u`$ above $`w`$. If the step is unramified at $`w`$ and $`f`$ is spherical at $`w`$, then $`C_w\le H_f`$. The property of $`m`$ gives $`B(w)`$, and the subgroup bound with $`S=\{u\}`$ gives $`C_u\le\Lambda`$. Thus $`g`$ is spherical at $`u`$.

Now suppose $`w`$ is matched and split and $`f`$ has Hecke polynomial $`Q`$ there. By the description of Hecke polynomials via the representation on forms, $`C_w\le H_f`$ and there is a scalar sequence $`t`$ giving the split Hecke eigenvalues of $`f`$ and expressing $`Q`$ as $`P_{q_w,|n|,t}`$. The matched condition implies that the step is unramified at $`w`$: at each place above $`w`$, the nonidentity $`\sigma`$ moves the place, so it lies outside inertia because an automorphism whose inverse image moves a finite place lies outside its inertia subgroup, and $`\mu`$ kills the embedded local norms because it kills all of $`E_w^\times`$. It follows that $`B(w)`$ holds and $`w\in\mathcal X`$. The added constraints give $`\Theta(u_w,\ell)=t_\ell`$ for every $`\ell`$. We show that these values hold at every $`u`$ above $`w`$.

For any such $`u`$ write $`u^\sigma=u|_\sigma`$ for the contraction of $`u`$ along $`\sigma`$, which is again above $`w`$ because contraction of a finite place is invariant under base-field automorphisms. For every $`\ell`$, the restricted split operators satisfy

```math
D_0T'_{u^\sigma,\ell}=T'_{u,\ell}D_0.
```

To prove the equality, use that semilinear maps commute with the split Hecke action on a vector and $`D\pi'(x)=\pi'(\tau x)D`$ to move $`D`$ past the split operator at $`u^\sigma`$. This produces the split operator at $`u^\sigma`$ for the representation $`\pi'\circ\tau`$, applied to $`D\psi`$ for $`\psi\in p'`$. Regard $`\sigma`$ as the embedding $`E'\to E'`$ in the [compatibility of split Hecke operators with base change on fixed vectors](grh_hecke_split_comp_base_change_gf.md). Its base change map is $`\tau`$. The associated local map $`E'_{u^\sigma}\to E'_u`$ is surjective: for $`y\in E'_u`$, take the component at $`u^\sigma`$ of $`(\sigma^{-1})_{\mathbb A_f}(s_u(y))`$, where $`(\sigma^{-1})_{\mathbb A_f}`$ is the induced map on finite adeles and $`s_u`$ the single-place map. The coordinate formula for the induced map, the composition of induced maps, and evaluation of $`s_u(y)`$ at $`u`$ show that its image is $`y`$. The place map of the automorphism is bijective, so the set of places above $`u^\sigma`$ with $`u`$ removed is empty. The support condition in the compatibility result therefore concerns only the identity, by membership in the subgroup supported on a set of places and extensionality for $`G_f`$. Finally $`D\psi`$ lies in $`p'`$ and is spherical at $`u`$ because $`u\in\mathcal X'`$. The comparison result applies and gives the split operator at $`u`$ for $`\pi'`$, proving the equality on $`p'`$.

The intertwining clause for $`\Theta`$ yields $`\Theta(u^\sigma,\ell)=\Theta(u,\ell)`$. By Galois transitivity on finite places above a fixed place, the Galois group acts transitively on the places above $`w`$. By the result on powers of a nonidentity automorphism in a prime-degree Galois extension, the nonidentity $`\sigma`$ generates this prime-order group, so iteration gives $`\Theta(u,\ell)=\Theta(u_w,\ell)=t_\ell`$ for every $`\ell`$ and every $`u`$ above $`w`$. Each such $`u`$ is split and spherical for $`g`$. The matched condition gives $`q_u=q_w`$, so the description of Hecke polynomials via the representation on forms gives the identical polynomial $`Q`$ at $`u`$. This establishes both local implications in the definition of weak base change for the finite set $`Z`$ and completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L151-L239)

```lean
/-- Base change along a step: given matching local data with commuting operators A_j, A'_j, P stable
under the A_{o(i)}, and A_{j₀} of nonzero trace on stable spaces through f of generalised
eigenvalues θ, some weak base change eigenform in the image of A'_{j₀} has eigenvalues θ.

Known result: Cyclic base change of prime degree for definite unitary groups (weak lift, local
matching). -/
lemma exists_isWeakBaseChange_of_matching [Fintype n] {μ} [hμ : IsStep (E := E) E' μ] [StablyUnram
  E'] {κ} f {Z G G'} [Group G] [Group G'] {a : G →* _} {a' : G' →* _} {L L'} {ι J : Type} {P F F'}
  (hM : IsLocalMatching μ Z a a' L L' P F F') (o : ι → J) (θ : ι → ℂ) j₀ (h₀ : j₀ ∈ P)
  : let ρ := ((stdSpace ..).formTranslation κ).comp a; let ρ' :=
      ((stdSpace E' n).formTranslation κ.baseChange).comp a'
    let A j := heckeFun ρ L (F j); let A' j := heckeFun ρ' L' (F' j); let V := levelSpace ρ L
        let V' := levelSpace ρ' L'; (∀ i j, (∀ x ∈ V, A i (A j x) = A j (A i x)) ∧ ∀ x ∈ V',
          A' i (A' j x) = A' j (A' i x)) → (∀ i, ∀ j ∈ P, ∃ k ∈ P, (∀ x ∈ V, A (o i) (A j x) =
          A k x) ∧ ∀ x ∈ V', A' (o i) (A' j x) = A' k x) → (∀ W : Subrepresentation ρ,
          f ∈ W → let U := (V ⊓ ⨅ i, (A (o i)).maxGenEigenspace (θ i)) ⊓ W.1; Module.Finite ℂ U →
            ∀ h, ((A j₀).restrict h).trace ℂ U ≠ 0) → ∃ g H, IsEigenform g.1 H ∧
          IsWeakBaseChange μ Z f.1 g.1 ∧ g ∈ V' ∧ g ∈ V'.map (A' j₀) ∧ ∀ i, A' (o i) g = θ i • g :=
  hM.elim fun σ ⟨hσ, r, r', ⟨hF, ha, ha', hZ, _⟩, hL, O, K, ⟨MK, KZ⟩, coh, Q⟩ c M pos ↦ by
  choose m mK l n₄ un using exists_baseChange_level hσ f.2.1
  let B w := w ∉ Z.conjClosure ∧ ∀ u ∈ placesAbove _ {w}, m u = Kw ..
  let X := {w | B w ∧ w.IsSplit ∧ IsMatched E' μ w}
  let N := localLevel n (placesAbove _ Z)ᶜ m
  let 𝓛 := L'.comap r' ⊓ N
  have kK : K ⊓ N ≤ _ := fun g h ↦ mem_Kf_iff.2 fun u ↦ by_cases (KZ h.1 u) (mK u <| h.2 u ·)
  obtain ⟨LK, oM⟩ := inf_le_inf_right N MK, ha'.2.2 ▸ L'.ker_le_comap r'
  let X' := {u // u.IsSplit ∧ u ∉ placesAbove _ Z ∧ maxCompactAt n u ≤ 𝓛}
  have kv {w S} (h : B w) (s : S ⊆ placesAbove E' {w} := by simp [placesAbove]) :
    Kf .. ⊓ Gf.supportedOn n S ≤ 𝓛 := fun g k ↦ .imp (oM ·) mem_localLevel.2 (by
    clear * - h k s; simp_all; grind [mem_Kf_iff, placesAbove, star_star, one_mem, below_star])
  let j u (e : _ ∈ X) : X' := ⟨u, ne_of_apply_ne _ ((below_star u).trans_ne e.2.1), e.1.1, kv e.1⟩
  choose Y y oX eZ _ eL using exists_remaining_places (S := Z) (T := X) (by grind) (·.2.1.2)
  choose n₀ _ n₂ _ using l _ N (by rw [eZ])
  have oL : 𝓛.IsOpen := O.inter n₀
  obtain ⟨oZ, _, _, T, -, hT⟩ := (Gf.supportedOn_le_trivialOn (S :=
    placesAbove _ Z) (by simp)).trans (eL ▸ trivialOn_le_localLevel), (stdSpace
    ..).finite_formTranslation_levelSpace κ (K := 𝓛.comap _) (continuous_baseChangeGf.1 _ oL),
    (stdSpace ..).finite_formTranslation_levelSpace κ.baseChange oL, exists_inf_trivialOn_le oL
  choose e₁ w st cm R r₀ r₁ r₂ r₃ using exists_commuting_hecke_family a r (𝓛.comap _) (fun _ h ↦
    baseChangeGf_mem_Kf.1 (kK (LK h))) (hF · |>.1) (·.2.2.1) (fun x : X ↦
    ⟨x.2.1.1, fun _ h ↦ kv x.2.1 .rfl (h.imp baseChangeGf_mem_Kf.2 baseChangeGf_mem_supportedOn)⟩)
    ha congr($hL ⊓ $((congrArg _ eL).trans (Subgroup.comap_inf ..))) (oZ <|
    baseChangeGf_mem_supportedOn <| ha.1 ·) (c · · |>.1)
  choose e₂ _ _ cm' R' u₀ u₁ u₂ u₃ using exists_commuting_hecke_family _ _ 𝓛 (LK.trans kK)
    (hF · |>.2) (X := X') (·.2.1) (by simp [X']) ha' (eL ▸ rfl) (oZ <| ha'.1 ·) (c · · |>.2)
  choose z z₀ t₀ htw tw tr using
    twisted_trace_identity hσ κ kK LK oL (by ext; simp [*]) fun s h e ↦ by
    obtain ⟨⟨t, a, c, H⟩, r, b, d, I⟩ := coh s h.1 e, n₂ s h.2 e
    simp [eZ, ↓← idem_compl, ↓idem_smul_eq_iff_mem_trivialOn, mul_assoc, inv_mul_eq_one] at c d H I
    use t * r, mul_mem ⟨a, trivialOn_le_localLevel (by simpa)⟩ ⟨MK (oM (by simpa)), b⟩
    ext1 w
    by_cases w ∈ placesAbove _ Z <;> simp [*, atPlace_galoisGf σ _ rfl, show w.comap σ ∈ placesAbove
      E' Z ↔ w ∈ placesAbove _ Z by simp [placesAbove]]
  choose D s₁ s₂ U hU s₃ using exists_hecke_stable_matching (n := n) (S := X) hσ fun _ ↦ .right
  choose Θ f' v t₁ t₂ t₅ t₃ t₄ using exists_eigenvector_of_trace_identity st rfl (.map o fun y : Σ'
    y : X × _, Σ' c, f ∈ End.eigenspace (heckeSplit _ y.1.2.2.1 y.2) c ↦ y.1) (.map o fun y ↦
    (j _ (hU _ ▸ y.1.1.2), y.1.2)) (.inl j₀) _ (Sum.elim θ _) cm cm'
    (by rw [e₁, iInf_sum, inf_inf_inf_comm]; exact (pos ⟨_ ⊓ _, fun k x h ↦
    ⟨(w k).1 _ h.1, (Submodule.mem_iInf _).2 (End.mapsTo_maxGenEigenspace_of_comm ((w k).2 _) _ <|
    (Submodule.mem_iInf _).1 h.2 ·)⟩⟩ ⟨fun g ↦ by simpa [Subtype.ext_iff] using! _root_.funext (n₄
    fun u _ ↦ by_cases (by simp +contextual [placesAbove, or_imp, atPlace_baseChangeGf,
    Gf.mem_trivialOn.1 g.2.1, Gf.atPlace_star_eq_one_iff.1]) (g.2.2.2 u)), (Submodule.mem_iInf
    _).2 (End.eigenspace_le_maxGenEigenspace ·.2.2)⟩ (Submodule.finiteDimensional_of_le
    (e₁.trans_ge fun _ ↦ .imp (·.1) (·.1))))) z₀ {t | ∃ᵉ (k ∈ P) (x ∈ D), R k t.1 x.1 ∧
    R' k t.2 x.2} ⟨_, h₀, _, s₁, r₀ _, u₀ _⟩ (by rintro _ ⟨k, p, x, i, e, d⟩; exact ⟨tr _ _
    (by convert (Q p).mul ((s₂ x i).mul (l Y _ rfl).2.2.2 ..) .. <;> simp [*, star_idem,
    idem_mul_self, Set.preimage, mul_sub, sub_mul]; rfl) _ _ (r₁ _ e) (u₁ _ d),
    Sum.forall.2 ⟨(M · k p |>.imp fun _ ⟨a, b, c⟩ ↦ ⟨a, x, i, r₂ _ e b, u₂ _ d c⟩), fun y ↦
    ⟨k, p, _, s₃ _ x i .., r₃ _ e _ fun _ h ↦ oX (baseChangeGf_mem_supportedOn (Gf.supportedOn_mono
    (by simp) h)), u₃ _ d _ (oX.trans' (by simp [Gf.supportedOn_mono, placesAbove, j, *]))⟩⟩⟩)
  have eig (x : X') := (hasHeckePolyAt_iff x.2.1).2 ⟨levelSpace_anti x.2.2.2 f'.2, _, rfl,
    (congr($(t₄ <| .inr ⟨x, ·⟩)))⟩
  choose! H hH using (Exists.intro _ <| eig ⟨·, ·⟩)
  use f', H, ⟨by simpa, .mp (tendsto_place_comap_cofinite _ hZ.cj.compl_mem_cofinite)
    ((T.eventually_all.2 (by simp [↓eventually_and])).mono fun u b a p ↦ ⟨_,
    hH u ⟨isSplit_of_q_prime p, a, (inf_le_inf_left _ (Gf.supportedOn_le_trivialOn b)).trans hT⟩⟩)⟩,
    ⟨hZ, ?_⟩, (e₂.le f'.2).1, ⟨_, (e₂.le
    v.2).1, t₅ ▸ rfl⟩, fun i ↦ congr($(t₄ _).1).trans congr($t₂ (.inl i) • _)
  rintro _ a u rfl; use fun b
    c ↦ by simpa [Subtype.ext_iff, -Gf.mem_supportedOn] using! levelSpace_anti (kv ⟨a,
    un _ b (by simpa [LE.le, funext_iff] using c)⟩) f'.2
  simp_rw [hasHeckePolyAt_iff (f := f)]; rintro b hw _ ⟨c, t, rfl, ht⟩
  let x : X := ⟨_, ⟨a, un _ (fun u e ↦ ⟨⟨_, notMem_inertia_of_comap_ne ((b.2 u e).2 σ hσ)⟩,
    fun _ _ ↦ (e ▸ b).1 _⟩) (by simpa [Subtype.ext_iff, funext_iff, LE.le] using! c)⟩, hw, b⟩
  let P u := ∀ e i, Θ (.inr (j u e, i)) = t i
  have h u (a : P u) : P (u.comap σ) := fun e i ↦ .trans (t₁ _ _ (let := σ.toAlgHom.toAlgebra
    by ext ψ : 2; exact (map_heckeSplit _ _ t₀ fun _ _ ↦
      htw ..).trans (heckeSplit_comp_baseChangeGf _ _ (fun y ↦ ⟨adeleMap ↑σ⁻¹ (singleAdele u y)
      _, by erw [← adeleMap_apply, adeleMap_adeleMap, σ.toRingEquiv.comp_symm]; simp⟩)
      (levelSpace_anti (kv e.1) (tw _ ψ.2)) fun k h ↦ by simp [Gf.eq_of_supportedOn h (one_mem _)
      fun v ⟨a, b⟩ ↦ b.elim (v.ext (Ideal.comap_injective_of_surjective _ (MulAction.surjective σ)
      congr($a.1)))]))) (a (below_comap σ u ▸ e) i)
  exact ⟨_, (b.2 u rfl).1 ▸ _root_.funext ((((bijective_pow_gal hσ).2.exists.1
    (FinPlace.exists_gal_comap_eq (hU x))).rec fun i ↦ (· ▸ i.1.rec (fun _ i ↦ congr($t₂
    (.inr ⟨(x, i), _, End.mem_eigenspace_iff.2 (ht _)⟩))) fun _ ↦ h _) : P u) x.2) ▸ eig _⟩
```
