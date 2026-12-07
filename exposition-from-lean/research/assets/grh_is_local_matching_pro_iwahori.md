---
type: lemma
title: "Local matching of pro-$`p`$ Iwahori double cosets at a unique place above a split place"
status: draft
source:
  kind: note
depends_on: [grh_is_local_retraction_at_split, grh_exists_is_tame_at_level_int_adele_map, grh_exists_coboundary_pro_iwahori, grh_idem_smul_eq_iff_mem_trivial_on, grh_pro_iwahori_double_coset_match, grh_mem_range_fin_adele_incl_iff, grh_is_norm_root_of_one_side, grh_gap_exists_norm, grh_reduce_at_eq_zero]
uses_definitions: [lib_pro_p_iwahori_gln, grh_is_local_matching, grh_reindex_gl, grh_is_local_retraction, grh_is_step, grh_is_matching_pair_above, grh_places_above, grh_local_level, grh_is_tame_at_level, grh_cocycles_split, grh_is_norm_root, grh_is_root_quotient, grh_af, grh_gf_at_place, grh_reduce_at_2, grh_is_profinite_ring]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isLocalMatching_proIwahori"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "246-295"
  statement_hash: "13890b17eb39"
  proof_hash: "6f421e98e81f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`E'/E`$ be an extension of CM number fields with compatible choices, in the sense that a complex embedding of $`E'`$ is chosen at its place if and only if its restriction to $`E`$ is chosen at the place below it. Let $`n'`$ be a finite index set and put $`N=|n'|`$. Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree, and some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$. The homomorphism $`\mu\colon\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$ has open kernel, is trivial on principal ideles, and for every $`z\in\mathbb A_{E,f}^{\times}`$ satisfies

```math
\mu(z\bar z)=1\quad\Longleftrightarrow\quad z\in E^{\times}\mathrm{Nm}_{E'/E}(\mathbb A_{E',f}^{\times}),
```

where $`E^{\times}`$ is embedded diagonally and the norm is the finite idelic norm.

Let $`u`$ be a finite place of $`E'`$ and let $`w=u|_E`$ be the place below. Assume $`w\ne\bar w`$ and $`u\ne\bar u`$, with conjugation taken in the respective CM fields. Assume that for every finite place $`u'`$ of $`E'`$ one has $`u'|_E=w`$ if and only if $`u'=u`$. Assume also that $`\mu([x]_w)=1`$ for every $`x\in E_w^{\times}`$, where the finite idele $`[x]_w`$ is $`x`$ at $`w`$ and $`1`$ at every other place.

Write $`F_0=E_w`$ and $`F_1=E'_u`$ for the completions. For $`i=0,1`$, let $`I_{F_i}(1)`$ be the subgroup of $`\mathrm{GL}_N(\mathcal O_{F_i})`$ whose reduction modulo the maximal ideal is upper unitriangular: for $`N\ge 1`$ this is the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), while for $`N=0`$ the entry conditions are vacuous and $`I_{F_i}(1)=\mathrm{GL}_0(\mathcal O_{F_i})=\{1\}`$. Let $`\iota_w`$ and $`\iota_u`$ be the split-place embeddings of $`\mathrm{GL}_N(F_0)`$ and $`\mathrm{GL}_N(F_1)`$ into the respective finite adelic unitary groups of the identity form, using a fixed numbering of the matrix index set $`n'`$. Put $`\nu=\mathrm{N}_{F_1/F_0}\colon F_1^{\times}\to F_0^{\times}`$, the local norm. Thus $`\nu(x)`$ is the $`w`$-component of the finite idelic norm of $`[x]_u`$.

Let $`J`$ consist of the families $`t\colon\{0,\ldots,N-1\}\to F_1^{\times}`$ whose multiplicative valuations $`v_{F_1}(t_i)`$ are nondecreasing, and let $`\mathcal P\subseteq J`$ consist of those for which these valuations are strictly increasing. For every $`t\in J`$ define the complex-valued functions, indicators of pro-Iwahori double cosets,

```math
F_t=\mathbf 1_{I_{F_0}(1)\mathrm{diag}(\nu\circ t)I_{F_0}(1)},\qquad F'_t=\mathbf 1_{I_{F_1}(1)\mathrm{diag}(t)I_{F_1}(1)}.
```

Then these data, namely $`\mu`$, $`\{w\}`$, the embeddings $`\iota_w,\iota_u`$, the levels $`I_{F_0}(1),I_{F_1}(1)`$, the pairing set $`\mathcal P`$, and the families $`(F_t)_{t\in J},(F'_t)_{t\in J}`$, form a [local matching](../definitions/grh_is_local_matching.md) for $`(\mu,\{w\})`$. In particular, its bi-invariance and finite coset support requirements range over every $`t\in J`$, and its requirement that the pulled-back pairs be [matching pairs above](../definitions/grh_is_matching_pair_above.md) $`\{w\}`$ ranges over $`t\in\mathcal P`$ for a common Galois element, pair of retractions, and level.

## Proof

Put $`p=[E':E]`$, $`Z=\{w\}`$, and $`B=(Z\cup\bar Z)_{E'}`$, the set of [finite places](../definitions/grh_places_above.md) of $`E'`$ above $`w`$ or $`\bar w`$. Write $`G`$ and $`G'`$ for the finite adelic unitary groups of the identity form over $`E`$ and $`E'`$, with matrix index set $`n'`$. Let $`j\colon G\to G'`$ be the base change map. Let $`r_0\colon G\to\mathrm{GL}_N(F_0)`$ and $`r_1\colon G'\to\mathrm{GL}_N(F_1)`$ be evaluation at $`w`$ and $`u`$, respectively, followed by reindexing via the fixed numbering of $`n'`$. The result on [local retractions and the integral level at a split place with a unique place above it](grh_is_local_retraction_at_split.md), transported through this reindexing, shows that $`(\iota_w,r_0)`$ and $`(\iota_u,r_1)`$ are [local retractions](../definitions/grh_is_local_retraction.md) at $`Z`$ and $`B`$. In each case the embedding has image supported on the indicated set and its conjugate, its composite with the retraction is the identity on the local group, and the kernel of the retraction consists of the elements trivial at all places of the indicated set. The same result identifies the upper level bound, the [local level](../definitions/grh_local_level.md) $`K_B`$, with $`r_1^{-1}(\mathrm{GL}_N(\mathcal O_{F_1}))`$. Reindexing preserves this integrality condition because it permutes the entries of each matrix and its inverse, as in the entrywise characterization of the image of a general linear group over a subring.

Since a nonidentity Galois automorphism exists for every base-change step, choose $`\tau\ne 1`$ in $`\mathrm{Gal}(E'/E)`$. By the result on powers of a nonidentity automorphism in a prime-degree Galois extension, its powers $`\tau^i`$ for $`0\le i< p`$ enumerate the Galois group. The place obtained by pulling $`u`$ back along $`\tau`$ lies over $`w`$ because contraction of a finite place is invariant under base-field automorphisms, so it is $`u`$ by uniqueness. Let $`\alpha=\tau_u\colon F_1\to F_1`$ be the induced map on the completion and $`\epsilon\colon F_0\to F_1`$ the completed inclusion. The map $`\alpha`$ is continuous by continuity of the induced homomorphism between completions and preserves $`v_{F_1}`$ because the local map induced by a surjective homomorphism preserves normalized valuations, applied to the surjective field automorphism $`\tau`$. The valuation pulled back along $`\epsilon`$ is equivalent to $`v_{F_0}`$ by valuation equivalence under pullback along the map of completions. Write $`\tau_G`$ for the entrywise Galois action $`g\mapsto{}^{\tau}g`$, and let $`T`$ and $`T_1`$ denote the length-$`p`$ twisted norms on $`G'`$ and $`\mathrm{GL}_N(F_1)`$ for $`\tau_G`$ and entrywise $`\alpha`$, respectively. Each twisted norm is the ordered product of the iterates starting with the zeroth iterate. The coordinate formula for the induced map on finite adeles and the localization of the Galois action on finite adelic unitary matrices give

```math
r_1(j(g))=\epsilon(r_0(g)),\qquad r_1(\tau_G(\delta))=\alpha(r_1(\delta)),\qquad r_1(T(\delta))=T_1(r_1(\delta)).
```

Here the field maps on matrices act entrywise. The third identity follows from the second by applying the group homomorphism $`r_1`$ to the ordered product, as for monoid homomorphisms intertwining twisted norms. Similarly, evaluation at $`u`$ carries the $`i`$th iterate of the adelic action to $`\alpha^i`$ applied to the $`u`$-component. Evaluating the extension-degree power of a Galois automorphism on finite adeles on the finite adele with arbitrary $`u`$-component $`x`$ and zero elsewhere gives $`\alpha^p(x)=x`$.

Let $`R=\widehat{\mathcal O}_{E'}`$ be the ring of integral finite adeles and $`S=\widehat\tau`$ its induced automorphism. The [uniform integral-adelic tameness criterion from residue vanishing](grh_exists_is_tame_at_level_int_adele_map.md) shows that $`S`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at level $`m`$ for any $`S`$-fixed $`m\in R`$ whose reductions vanish at every finite place, since that vanishing implies all the residue conditions of the criterion. At $`m=0`$ the trace congruence in the definition of tameness gives $`c_R\in R`$ with $`\sum_{i=0}^{p-1}S^i(c_R)=1`$. Evaluating at $`u`$ gives $`c_u\in\mathcal O_{F_1}`$ with $`\sum_{i=0}^{p-1}\alpha^i(c_u)=1`$.

The local descent and norm conditions needed for the [twisted-norm matching of pro-Iwahori double cosets](grh_pro_iwahori_double_coset_match.md) follow as follows. If $`\alpha(x)=x`$ for $`x\in F_1`$, the finite adele supported at $`u`$ with component $`x`$ is fixed by $`\tau`$. In fact $`\tau`$ fixes $`u`$ and permutes the other places, so the component formula gives equality at every place. By descent of finite adeles fixed by a nonidentity automorphism in prime degree this adele is in the image of the finite adelic inclusion. Evaluation at $`u`$ shows that $`x\in\mathrm{im}(\epsilon)`$.

To verify the norm condition, we first show that $`R=\widehat{\mathcal O}_{E'}`$ satisfies the [profinite ring predicate](../definitions/grh_is_profinite_ring.md). In the restricted-product topology on the [finite adele ring](../definitions/grh_af.md) $`\mathbb A_{E',f}`$, the integral subring $`R=\prod_v\mathcal O_{E'_v}`$ is an open subring whose subspace topology is the product topology. For each finite place $`v`$ of $`E'`$, the completion $`E'_v`$ is a complete discrete valuation field with finite residue field (since the nonzero prime ideal $`v`$ of $`\mathcal O_{E'}`$ has finite quotient), so its valuation ring $`\mathcal O_{E'_v}`$ is compact; each $`\mathcal O_{E'_v}`$ is also Hausdorff as a subspace of the valued field $`E'_v`$. By Tychonoff's theorem, $`R`$ is compact and Hausdorff. We claim that the ideals $`dR`$ of $`R`$ for nonzero $`d\in\mathbb N`$ form a neighborhood basis of $`0`$ in $`\mathbb A_{E',f}`$. Indeed, for any nonzero $`d\in\mathbb N`$, since $`\mathrm{char}(E')=0`$, $`d`$ is a unit in $`E'`$ and hence in $`\mathbb A_{E',f}`$; multiplication by a unit is a homeomorphism of the topological ring $`\mathbb A_{E',f}`$, so $`dR`$ is an open neighborhood of $`0`$ in $`\mathbb A_{E',f}`$. Conversely, let $`U`$ be any neighborhood of $`0`$ in $`\mathbb A_{E',f}`$. Since multiplication on $`\mathbb A_{E',f}`$ is continuous and $`R`$ is compact with $`0\cdot R=\{0\}\subseteq U`$, covering $`R`$ by finitely many open sets $`V_i`$ with associated neighborhoods $`W_i`$ of $`0`$ in $`\mathbb A_{E',f}`$ satisfying $`W_i\cdot V_i\subseteq U`$, and taking $`W=\bigcap_i W_i`$, gives a neighborhood $`W`$ of $`0`$ in $`\mathbb A_{E',f}`$ with $`W\cdot R\subseteq U`$. By continuity of subtraction on $`R`$, choose an open neighborhood $`W_0`$ of $`0`$ in $`R`$ with $`W_0-W_0\subseteq W\cap R`$. Because $`R`$ is compact, finitely many translates $`a_1+W_0,\ldots,a_s+W_0`$ cover $`R`$. By the pigeonhole principle, among $`0,1_R,\ldots,s\cdot 1_R`$ two distinct multiples $`k_1\cdot 1_R`$ and $`k_2\cdot 1_R`$ ($`0\le k_1< k_2\le s`$) lie in the same translate, so $`d=k_2-k_1>0`$ satisfies $`d\cdot 1_R\in W_0-W_0\subseteq W`$, whence $`dR=(d\cdot 1_R)R\subseteq W\cdot R\subseteq U`$. Now let $`(y_n)_{n\in\mathbb N}`$ be any sequence in $`R`$, and let $`\mathcal U`$ be the fixed hyperfilter on $`\mathbb N`$ in the [profinite ring predicate](../definitions/grh_is_profinite_ring.md). Since $`R`$ is compact and Hausdorff, the pushforward ultrafilter along $`n\mapsto y_n`$ converges in $`R`$ to a unique limit $`L_0\in R`$. For any $`L\in R`$, because $`R`$ carries the subspace topology from the topological additive group $`\mathbb A_{E',f}`$, convergence of $`y_n`$ to $`L`$ along $`\mathcal U`$ in $`R`$ is equivalent to convergence of $`y_n-L`$ to $`0`$ along $`\mathcal U`$ in $`\mathbb A_{E',f}`$. Because $`\{dR:d\in\mathbb N\setminus\{0\}\}`$ is a neighborhood basis of $`0`$ in $`\mathbb A_{E',f}`$, this holds if and only if for every nonzero $`d\in\mathbb N`$, the membership $`y_n-L\in dR`$—equivalently $`(d\cdot 1_R)\mid y_n-L`$ in $`R`$—holds eventually along $`\mathcal U`$. Therefore $`L_0`$ is the unique element of $`R`$ with this property, proving that $`R`$ satisfies the [profinite ring predicate](../definitions/grh_is_profinite_ring.md).

Now let $`x\in F_0`$ satisfy $`v_{F_1}(\epsilon(x)-1)<1`$. Let $`m\in R`$ have component $`\epsilon(x)-1`$ at $`u`$ and zero elsewhere. This is the image of the finite adele supported at $`w`$ with component $`x-1`$, since $`u`$ is the unique place above $`w`$. Thus $`m`$ is fixed by $`S`$ by [Galois descent for finite adeles](grh_mem_range_fin_adele_incl_iff.md). All of its reductions $`\mathrm{red}_v(m)`$ vanish by the description of the kernel of reduction, so $`S`$ is tame of order $`p`$ at level $`m`$. The element $`1+m`$ is a unit of $`R`$ because every component has valuation $`1`$, by the ultrametric inequality and the description of the units of the integral finite adeles. It is fixed by $`S`$ and $`m`$ divides $`(1+m)-1`$. Apply the [norm property of tame endomorphisms at level](grh_gap_exists_norm.md) $`m`$, using that $`R`$ satisfies the [profinite ring predicate](../definitions/grh_is_profinite_ring.md) as just proved. It gives $`b\in R^{\times}`$ such that $`m`$ divides $`b-1`$ and $`\prod_{i=0}^{p-1} S^i(b)=1+m`$. Reduction at $`u`$ shows that $`b_u-1`$ has zero residue because $`m`$ does. Evaluation of the product at $`u`$ gives

```math
v_{F_1}(b_u-1)<1,\qquad \prod_{i=0}^{p-1}\alpha^i(b_u)=\epsilon(x).
```

For every $`x\in F_1^{\times}`$ the scalar norm identity is

```math
\epsilon(\nu(x))=\prod_{i=0}^{p-1}\alpha^i(x).
```

Indeed, apply the finite adele norm as a product of Galois conjugates to the idele with component $`x`$ at $`u`$ and $`1`$ elsewhere. The component at $`u`$ on the left is $`\epsilon(\nu(x))`$ by the definition of $`\nu`$. On the right, evaluate the product of Galois translates at $`u`$ and enumerate the translates by the powers of $`\tau`$. Applied to each diagonal entry, the identity gives $`\epsilon(\mathrm{diag}(\nu\circ t))=T_1(\mathrm{diag}(t))`$. It also gives $`v_{F_1}(\epsilon(\nu(t_i)))=v_{F_1}(t_i)^p`$. The $`p`$th power preserves strict order on nonzero values of the multiplicative discrete valuation because $`p>0`$. Equivalence of the pulled-back valuation and $`v_{F_0}`$ therefore shows that $`\nu\circ t`$ has strictly increasing valuations whenever $`t\in\mathcal P`$.

Take $`M=r_1^{-1}(I_{F_1}(1))`$ and choose $`K=M`$ in the definition of a local matching. The equivalence of valuations and pro-Iwahori membership under a valuation-compatible field map give $`j^{-1}(M)=r_0^{-1}(I_{F_0}(1))`$ by the component formula for $`j`$. The subgroup $`M`$ is open because $`I_{F_1}(1)`$ is open and $`r_1`$ is continuous. Continuity follows from continuity of the finite-place component map and the permutation of matrix coordinates. The inclusion $`I_{F_1}(1)\subseteq\mathrm{GL}_N(\mathcal O_{F_1})`$ gives $`M\subseteq K_B`$. The identity for $`r_1\circ\tau_G`$ and pro-Iwahori membership under a valuation-preserving endomorphism give $`r_1(\tau_G(k))\in I_{F_1}(1)`$ if and only if $`r_1(k)\in I_{F_1}(1)`$. For every $`t\in J`$, both indicators are bi-invariant with finite coset support by the bi-invariance of a double-coset indicator, since the two pro-Iwahori subgroups are compact and open. The set $`Z`$ is finite.

To check that the [twisted cocycles split](../definitions/grh_cocycles_split.md) in $`K`$, take $`s\in K`$ with $`T(s)=1`$. Its image $`r_1(s)`$ belongs to $`I_{F_1}(1)`$ and has twisted norm $`1`$. The local trace element $`c_u`$, valuation preservation, and $`\alpha^p=1`$ give the hypotheses of [Hilbert 90 for the pro-Iwahori subgroup](grh_exists_coboundary_pro_iwahori.md). Hence there is $`b\in I_{F_1}(1)`$ with $`r_1(s)\alpha(b)=b`$. Set $`k=\iota_u(b)`$. Then $`r_1(k)=b`$, so $`k\in K`$, and $`k`$ is the identity off $`B`$ because $`B`$ is conjugation-stable and the embedding has the support required by the local retraction. Moreover,

```math
r_1(k^{-1}s\tau_G(k))=b^{-1}r_1(s)\alpha(b)=1.
```

The kernel property of $`r_1`$ makes $`k^{-1}s\tau_G(k)`$ the identity at every place of $`B`$. If $`e_B`$ is the adelic idempotent with component $`1`$ on $`B`$ and $`0`$ elsewhere, these two componentwise identities are exactly the equations on $`(1-e_B)k`$ and $`e_B(k^{-1}s\tau_G(k))`$ in the definition of split twisted cocycles.

Fix $`t\in\mathcal P`$ and set $`f=F_t\circ r_0`$ and $`\phi=F'_t\circ r_1`$. For $`k\in K`$ both $`r_1(k)`$ and $`r_1(\tau_G(k))`$ lie in $`I_{F_1}(1)`$. Bi-invariance of $`F'_t`$ then gives $`\phi(k^{-1}\delta\tau_G(k))=\phi(\delta)`$ for every $`\delta\in G'`$. This is the twisted invariance required of a matching pair above $`Z`$.

Take a polynomial $`P`$ over $`\mathbb A_{E',f}`$ fixed by the coefficient action of $`\tau`$ and occurring as the characteristic polynomial of an element of $`j(\mathrm{supp} f)\cup T(\mathrm{supp}\phi)`$. Write $`P_u`$ for its specialization at $`u`$. Characteristic polynomials commute with entrywise specialization and with simultaneous reindexing of rows and columns. If $`P`$ comes from $`j(g)`$ with $`f(g)\ne0`$, then $`P_u`$ is the characteristic polynomial of $`\epsilon(r_0(g))`$, with $`r_0(g)`$ in the base double coset. If $`P`$ comes from $`T(\delta)`$ with $`\phi(\delta)\ne0`$, then $`P_u`$ is the characteristic polynomial of $`T_1(r_1(\delta))`$, with $`r_1(\delta)`$ in the upper double coset. Thus $`P_u`$ lies in the characteristic-polynomial image of the union required by the [twisted-norm matching of pro-Iwahori double cosets](./grh_pro_iwahori_double_coset_match.md).

Apply that result with $`F=F_1`$, $`F'=F_0`$, endomorphism $`\alpha`$, inclusion $`\epsilon`$, upper family $`t`$, and base family $`\nu\circ t`$. The local integer rings of the completions are compact. The other hypotheses are positivity of $`p`$, continuity and valuation preservation of $`\alpha`$, $`\alpha^p=1`$, descent of $`\alpha`$-fixed elements, the equivalence of valuations, the norm condition for principal units, strict dominance of the two families, and the diagonal norm identity. All were verified above. The result gives $`y\in F_1[X]`$ such that

```math
P_u\mid\prod_{i=0}^{p-1}(\alpha^i)_*y-X,
```

where the subscript $`*`$ means applying the field map to coefficients. It also gives two conclusions whenever $`\Gamma,A\in\mathrm{GL}_N(F_1)`$ satisfy $`\mathrm{charpoly}(\Gamma)=P_u`$ and $`A=y(\Gamma)`$. For every $`x_0\in\mathrm{GL}_N(F_0)`$ with $`\epsilon(x_0)=\Gamma=T_1(A)`$, membership of $`x_0`$ in the base double coset is equivalent to membership of $`A`$ in the upper double coset. For every $`d`$ in the upper double coset with $`T_1(d)=\Gamma`$, one has $`A^{-1}d\in I_{F_1}(1)`$.

Form $`z\in\mathbb A_{E',f}[X]`$ by adding to the constant polynomial $`1`$ the coefficientwise image of $`y-1`$ under the single-place map $`s_u`$. Its specialization is $`y`$ at $`u`$ and $`1`$ elsewhere. Specializing the polynomial twisted norm of $`z`$ at $`u`$ gives $`\prod_{i=0}^{p-1}(\alpha^i)_*y`$ by the product formula for the twisted norm of a polynomial and the compatibility of evaluation with the iterates of $`\tau`$. The displayed divisibility therefore verifies the divisibility hypothesis of the [norm-root criterion from local divisibility at one side of a conjugation-stable set](grh_is_norm_root_of_one_side.md) at every place above $`w`$, since there is only $`u`$. The specialization of $`z`$ is $`1`$ at every place whose restriction is outside $`Z`$. The remaining hypotheses of that criterion are $`B=(Z\cup\bar Z)_{E'}`$, the triviality of $`\mu`$ on the local ideles at $`w`$, $`\bar w\notin Z`$, and $`p\ne0`$. The criterion shows that $`z`$ is a [norm root](../definitions/grh_is_norm_root.md) of $`P`$ with idempotent $`e_B`$ and determinant subgroup $`\ker(\mu\circ\mathrm{Nm}_{E'/E})`$. It also gives, for any $`\gamma,a\in G'`$ such that $`a`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of $`e_Bz`$ at $`\gamma`$, the identity $`a_u=y(\gamma_u)`$. The root-quotient hypothesis is the matrix equation $`a((e_Bz)(\gamma))^*=(e_Bz)(\gamma)`$, with $`*`$ denoting conjugate transpose.

Now let such $`\gamma,a`$ satisfy $`\mathrm{charpoly}(\gamma)=P`$. Put $`\Gamma=r_1(\gamma)`$ and $`A=r_1(a)`$. Reindexing commutes with polynomial evaluation since it is a matrix algebra isomorphism. Thus $`A=y(\Gamma)`$ and $`\mathrm{charpoly}(\Gamma)=P_u`$. If $`g\in G`$ satisfies $`j(g)=\gamma`$ and $`T(a)=\gamma`$, the component identities give $`\epsilon(r_0(g))=\Gamma=T_1(A)`$. The first conclusion of the local result gives equality of the two indicators at $`r_0(g)`$ and $`A`$, hence $`f(g)=\phi(a)`$. If $`\delta\in G'`$ satisfies $`T(\delta)=\gamma`$ and $`\phi(\delta)\ne0`$, then $`r_1(\delta)`$ is in the upper double coset and has local twisted norm $`\Gamma`$. The second conclusion gives $`r_1(a^{-1}\delta)=A^{-1}r_1(\delta)\in I_{F_1}(1)`$, hence $`a^{-1}\delta\in K`$. These are the two conclusions required for the polynomial $`P`$ of a matching pair above $`Z`$. Together with twisted invariance they prove that $`(f,\phi)`$ is a matching pair above $`Z`$ for each $`t\in\mathcal P`$. The common choices $`\tau,r_0,r_1,K`$ consequently satisfy every clause of the definition of a local matching.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L246-L295)

```lean
/-- For a step (E'/E, μ), u split, the only place above a split w, and μ_w trivial: the
indicators of the pro-p Iwahori double cosets of N(t) at w and t at u are matching local
data (`IsLocalMatching`), paired for t strictly dominant. -/
lemma isLocalMatching_proIwahori (h : ∀ u', .below E u' = u.below E ↔ u' = u) (hD : ∀ x,
  μ (locIdele (u.below E) x) = 1) : IsLocalMatching (n' := n') μ {u.below E} (embedAtSplit hw)
  (embedAtSplit hu) proIwahori proIwahori {t : dominantTorus | StrictMono (v <| t.1
  · |>.1)} (fun t ↦ (iwahoriDoubleCoset (localNorm E u ∘ t)).indicator 1) fun t ↦
  (iwahoriDoubleCoset t.1).indicator 1 := by
  let ε := Fintype.equivFin n'
  obtain ⟨Q, τ, hτ⟩ := isLocalRetraction_atSplit n' h hu hw, hμ.exists_gal_ne_one
  obtain ⟨hs, C, -, T⟩ := (h _).1 (below_comap τ u), exists_isTameAtLevel_intAdeleMap hτ
  obtain ⟨⟨c, _, hc⟩, hv, l⟩ := (T 0 (by simp) (by simp)).2.1,
    v_locMap_eq_of_surjective _ hs τ.surjective,
    (@Function.Semiconj.iterate_right (𝔸f E') _ (· u) _ _ (adeleMap_apply _ hs) · |>.eq)
  have hσ x := by simpa using
    (l ..).symm.trans congr($adeleMap_pow_finrank_eq_one (singleAdele u x) u)
  set ρ := (reindexGL ε).toMonoidHom.comp (Gf.atPlace u); have tw δ : ρ _ = (ρ δ).map (locMap _
    hs) := congr(reindexGL ε $(atPlace_galoisGf ..)); have tn := (map_twistedNorm _
    tw · · |>.symm); have cp g : (ρ g).1.charpoly = _ := (charpoly_reindex ..).trans
    (charpoly_map ..); refine have R := (by simp_all [IsLocalRetraction, ρ, ε, IsBiInvariant,
      isBiInvariant_doubleCoset, isOpen_proIwahori, map_mem_proIwahori_iff_of_isometry]); ⟨τ, hτ,
      (reindexGL ε).toMonoidHom.comp (Gf.atPlace _), ρ, R, SetLike.ext fun _ ↦
      .symm (map_mem_proIwahori_iff_of_isEquiv (isEquiv_comap_locMap _ _)).symm,
      isOpen_proIwahori.preimage (.comp (.units_map _ (by simp; fun_prop)) (by fun_prop)), _,
      ⟨le_rfl, fun _ h ↦ by simpa [Q, mem_intGL, reindex_equiv ε.symm, ρ] using h.1⟩, fun δ s e ↦
      (exists_coboundary_proIwahori hv (RingHom.ext hσ) (mem_Ô.1 c.2 _)
      (by simpa [l] using congr(evalAt u ($hc + 1))) s (by simp_all)).imp' (embedAtSplit hu)
      (by clear * - R tw; simp_all [← idem_compl, ↓idem_smul_eq_iff_mem_trivialOn,
      IsLocalRetraction, ← R.2.2.1.2.2, mul_assoc]),
      fun t ht ↦ ⟨by simp_all, fun | _, ⟨g, c, rfl⟩, _ => ((map_surjective (evalAt u) (⟨singleAdele
      u ·, by simp⟩)).exists.1 (proIwahori_doubleCoset_match hv (RingHom.ext hσ) hμ.out.pos
      (by fun_prop) (fun x e ↦ (adeleMap_galois_descent hτ (x := singleAdele u x)
      (by ext1 o; obtain rfl | _ := em (o = u) <;> simp [*, ← (h _).ne, adeleMap_apply])).imp' (· _)
      (by simp_all [← adeleMap_apply])) (isEquiv_comap_locMap _ rfl) (fun x b ↦ let n' : Ô E' :=
        ⟨singleAdele u _, by simpa +contextual [mem_Ô, ← and_forall_ne u] using b.le⟩
      have hm : ∀ o, reduceAt o n' = 0 := by simp +contextual [b, n', ← and_forall_ne u]
      have t := T n' (Subtype.ext (mem_range_finAdeleIncl_iff.1 ⟨singleAdele _ (x - 1), by
        simp +contextual [DFunLike.ext_iff, ← and_forall_ne u, n', h, adeleMap_apply]⟩ τ))
        (by tauto)
      (t.exists_norm (.inr isProfiniteRing_intAdeles) (x := 1 + n') (by simp [v.map_one_add_of_lt,
        ← reduceAt_eq_zero, hm]) (by simp [t.1]) (by simp)).elim fun z ⟨d, _, hb⟩ ↦ ⟨z.map
        ((evalAt u).domRestrict _).1, by simpa [hm, -map_sub] using map_dvd (reduceAt u) d, by
        simpa [l, n'] using congr(evalAt u $hb)⟩) ht
      (by simp_all [StrictMono, ← toNormedField.norm_lt_iff]) ?_ _ ⟨ρ g, c.imp (fun ⟨_, a, b⟩ ↦ ⟨_,
      Set.mem_of_indicator_ne_zero a, b ▸ rfl⟩) (.imp' ρ (by simp_all)), cp g⟩)).elim fun y ⟨Z, B⟩ ↦
      ⟨1 + idem {u} • (y - 1), (hμ.isNormRoot_of_one_side rfl (by simpa) (by simpa) (by simp_all)
      (by simp [h, twistedNorm_map_eq_prod,
      Polynomial.map_prod] at Z ⊢; convert Z; ext; simp [l])).imp_right fun H γ a b c ↦ (B _ (ρ a)
      (b ▸ cp _) (.trans (congrArg (reindexAlgEquiv (LocField u) _ ε) (by simp [H _ a c]))
      (aeval_algHom_apply (reindexAlgEquiv (LocField u) _ ε) ..).symm)).imp
      (fun B g i k ↦ by exact if_congr (B _ (i ▸ rfl) (by simp [*])) rfl rfl) (by simp_all)⟩⟩⟩
  ext1; simp; intro; erw [← adeleMap_apply, finAdeleIncl_adeleNorm, map_prod (evalAt _), prod_range,
    ← (bijective_pow_gal hτ).prod_comp]; simp [← adeleMap_gal_pow, l]
```
