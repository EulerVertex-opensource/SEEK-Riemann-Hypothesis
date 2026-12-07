---
type: lemma
title: "The Petersson inner product on forms is invariant under the finite-adelic right-translation representation"
status: draft
source:
  kind: note
depends_on: [grh_inner_eq_petersson, grh_exists_is_compact_finite_part, grh_integral_quot_measure_tsum, grh_is_mul_right_invariant_of_finite_covolume, grh_measure_preserving_haar_u, lib_adele_fundamental_domain_volume, grh_mat_rat_embed, grh_adelic_cutoff_finite_volume_level, grh_mem_ud4]
uses_definitions: [grh_form_rep, grh_space_form, grh_space_is_form, grh_space_petersson, grh_space_quot_measure, grh_cm_type_2, grh_g_inf_2, grh_space_2, grh_space_gamma, grh_formalization_conventions, grh_af, grh_gf_at_place, grh_int_gl_2, grh_kf, grh_loc_prod_2, grh_num_inf_places, grh_star_stable, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Space.inner_formRep"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "153-154"
  statement_hash: "ba0e7e4721e7"
  proof_hash: "6fba5de95d4c"
---

## Statement

**Setting.** Let $`E`$ be a field with a CM type, $`n`$ a finite index type, $`s : n \to \mathbb{Z}^\times`$, $`V`$ a Hermitian space over $`E`$ with index set $`n`$ and a chosen adelic frame in which the Gram matrix is $`\mathrm{diag}(s)`$ at infinity and the identity at every finite place, and $`e : G_{\infty}(E,s) \to \mathbb{C}`$. Write $`G = G(E,s)`$ for the ambient group (a product of an infinite part and a finite part). Write $`G_f = G_f(E,n)`$ for the finite-adelic unitary group. Let $`\iota : G_f \to G`$ be the inclusion into the second (finite) factor. Let $`\mathrm{Form}_e(V)`$ be the $`\mathbb{C}`$-submodule of functions $`G \to \mathbb{C}`$ that are bounded automorphic forms of type $`e`$ on $`V`$. Let $`\rho = R_{V,e}`$ be the representation of $`G_f`$ on $`\mathrm{Form}_e(V)`$ obtained by restricting the right-regular representation through $`\iota`$. Then

```math
(\rho(k)y)(g) = y\bigl(g\,\iota(k)\bigr)\qquad (g \in G).
```

The inner product $`\langle\cdot,\cdot\rangle_{\mathbb{C}}`$ on $`\mathrm{Form}_e(V)`$ is the Petersson pairing $`P_V`$. By definition,

```math
\langle y,y'\rangle_{\mathbb{C}} = P_V(y,y').
```

**Statement.** For every $`k \in G_f`$ and all $`y, y' \in \mathrm{Form}_e(V)`$,

```math
\langle \rho(k)y,\ \rho(k)y'\rangle_{\mathbb{C}} \;=\; \langle y,\ y'\rangle_{\mathbb{C}} .
```

Thus each $`\rho(k)`$ is an isometry of the Petersson inner product.

## Proof

If $`n`$ is empty, then $`G_f`$ is trivial and $`\rho(k)`$ is the identity. Otherwise, fix $`k\in G_f`$ and $`y,y'\in\mathrm{Form}_e(V)`$. Put $`x:=\iota(k)\in G`$ and let $`R_x\colon G\to G`$, $`g\mapsto gx`$, be right translation.

**Step 0 (unfolding).** The underlying function of $`\rho(k)y`$ is $`y\circ R_x`$, and likewise for $`y'`$. By the definition of the inner product in the statement, the inner product on $`\mathrm{Form}_e(V)`$ is the Petersson pairing of the underlying functions. This inner product induces the norm for the asserted isometry (see *Complex vector space of adelic automorphic forms of type $`e`$*). It suffices to show that

```math
P_V(y\circ R_x,\ y'\circ R_x)=P_V(y,y').
```

**Step 1 (automorphy).** The bounded form condition for $`y\in\mathrm{Form}_e(V)`$ includes automorphy for $`V`$ (see [Definition A.158](../definitions/grh_form_rep.md) and *Bounded automorphic form of type $`e`$*). The representation in [Definition A.158](../definitions/grh_form_rep.md) preserves the form space under finite-adelic right translation, so $`y'\circ R_x=\rho(k)y'`$ is also automorphic for $`V`$.

**Step 2 (translation of the pairing).** We prove that for automorphic $`F,F'\colon G\to\mathbb C`$ and every $`x\in G`$,

```math
P_V(F\circ R_x,F')=P_V(F,F'\circ R_{x^{-1}}).
```

Write $`\Gamma_V`$ for the image in $`G`$ of the rational unitary group of $`V`$ ([Definition A.155](../definitions/grh_space_quot_measure.md) and *Image of the Rational Unitary Group in Adelic Coordinates*). Let $`\mu_V`$ be the cutoff-weighted measure on $`G`$ used to integrate over $`\Gamma_V\backslash G`$, and write $`dg=d\mu_G(g)`$ for the product Haar measure on $`G`$ in [Definition A.155](../definitions/grh_space_quot_measure.md).

First we verify that $`G=G_\infty(E,s)\times G_f(E,n)`$ is a locally compact, Hausdorff, second-countable topological group. Since $`E`$ is a CM number field ([Definition A.96](../definitions/grh_cm_type_2.md)), its set $`V^\infty(E)`$ of infinite places is finite ([Definition A.35](../definitions/grh_num_inf_places.md)). On each archimedean factor $`U(D_s;\mathbb C)`$ ([Definition A.150](../definitions/grh_g_inf_2.md)), the matrix $`D_s=\mathrm{diag}(s)`$ satisfies $`D_s^*=D_s`$ and $`D_s^2=I_n`$. If $`g\in M_n(\mathbb C)`$ satisfies $`g^*D_sg=D_s`$, then $`(D_sg^*D_s)g=I_n`$, so $`g\in\mathrm{GL}_n(\mathbb C)`$ and $`g^{-1}=D_sg^*D_s`$. Inversion is therefore continuous in the matrix entries. The topology on $`U(D_s;\mathbb C)`$ induced by $`g\mapsto(g,g^{-1})`$ (see *Adelic unitary group for a given sign family*) coincides with the subspace topology from $`M_n(\mathbb C)`$, in which $`U(D_s;\mathbb C)`$ is closed. Thus this unitary group and the finite product $`G_\infty(E,s)`$ are locally compact, Hausdorff, and second countable.

For the finite factor $`G_f=G_f(E,n)=U(I_n;\mathbb A_{E,f})`$ (as defined in the statement of [Definition A.132](../definitions/grh_kf.md)), see *The finite adelic unitary group of a CM field* and *Adelic unitary group for a given sign family*. It is a Polish, second-countable, hence Hausdorff topological group with the subspace topology from $`\mathrm{GL}_n(\mathbb A_{E,f})`$. The subring $`\widehat{\mathcal O}_E`$ defined in the statement of [Lemma A.87](grh_mem_ud4.md) is the product $`\prod_{w\in\Sigma_f(E)}\mathcal O_{E_w}`$. This is the basic open set with $`S=\varnothing`$ in [Definition A.98](../definitions/grh_af.md). Hence

```math
\bigl\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g,g^{-1}\in M_n(\widehat{\mathcal O}_E)\bigr\}
```

is open in $`\mathrm{GL}_n(\mathbb A_{E,f})`$. Its intersection with $`G_f`$ is $`K_f`$ by [Definition A.132](../definitions/grh_kf.md). Thus $`K_f`$ is open in $`G_f`$, and it is compact by *Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group.* Left translation in $`G_f`$ is a homeomorphism, so each $`g\in G_f`$ has a compact open neighborhood $`gK_f`$. Thus $`G_f`$ is locally compact, and $`G=G_\infty(E,s)\times G_f`$ is locally compact, Hausdorff, and second countable.

The diagonal copy of $`E`$ is discrete in $`\mathbb A_E`$ by Tate [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, Corollary 4.1.1, p. 331]. Since $`n`$ is finite, $`M_n(E)`$ is discrete in $`M_n(\mathbb A_E)`$. Write $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ for the adelic point of $`V`$ ([Definitions A.120](../definitions/grh_space_2.md) and [A.155](../definitions/grh_space_quot_measure.md)). The inclusion $`G\hookrightarrow M_n(\mathbb A_E)`$ is continuous by the product topology on the adele ring (see *The ring $`\mathbb C^{V^\infty(E)}\times\mathbb A_f(E)`$ attached to the number field $`E`$*) and the subspace topologies on the factors of $`G`$. Conjugation $`g\mapsto x_Vgx_V^{-1}`$ on $`M_n(\mathbb A_E)`$ is continuous and maps $`\Gamma_V=\{x_V^{-1}\gamma_{\mathbb A}x_V:\gamma\in U(J;E)\}`$ injectively into the discrete image of $`M_n(E)`$. Thus $`\Gamma_V`$ is discrete in $`G`$. As a discrete subgroup of a Hausdorff group, it is closed.

We construct a cutoff for a discrete subgroup $`\Delta`$ of a locally compact, Hausdorff, second-countable topological group $`H`$. Equip $`\Delta`$ with the measurable structure induced by the Borel $`\sigma`$-algebra of $`H`$ and with counting measure $`\#_\Delta`$. The subgroup $`\Delta`$ is closed in $`H`$. Choosing for each $`\delta\in\Delta`$ a member $`B_\delta`$ of a countable basis of $`H`$ with $`B_\delta\cap\Delta=\{\delta\}`$ embeds $`\Delta`$ in that basis, so $`\Delta`$ is countable. Since $`H`$ is Hausdorff, each singleton $`\{\delta\}`$ is closed and therefore Borel in $`H`$, so its intersection with $`\Delta`$ is measurable in $`\Delta`$. Countability now makes every subset of $`\Delta`$ measurable. Thus every map $`\Delta\to[0,\infty]`$ is measurable and its integral against $`\#_\Delta`$ is its sum over $`\Delta`$.

The left-multiplication action of $`\Delta`$ on $`H`$ is proper. The map $`(\delta,h)\mapsto(\delta h,h)`$ is a homeomorphism onto $`\{(a,b)\in H\times H:ab^{-1}\in\Delta\}`$ with continuous inverse $`(a,b)\mapsto(ab^{-1},b)`$. Its image is closed by continuity of $`(a,b)\mapsto ab^{-1}`$ and closedness of $`\Delta`$.

Choose an open neighborhood $`\Omega`$ of $`1`$ with $`\Omega\cap\Delta=\{1\}`$. By continuity of $`(u,v)\mapsto uv^{-1}`$ at $`(1,1)`$ there is an open neighborhood $`U`$ of $`1`$ with $`UU^{-1}\subseteq\Omega`$, so $`UU^{-1}\cap\Delta=\{1\}`$. Each right translate $`Uh`$ is open and meets a left $`\Delta`$-orbit in at most one point. Indeed, if $`u_1h=\delta u_2h`$ with $`u_1,u_2\in U`$ and $`\delta\in\Delta`$, then $`\delta=u_1u_2^{-1}\in UU^{-1}\cap\Delta=\{1\}`$, so $`u_1h=u_2h`$. Since $`H`$ is second countable, it is Lindelöf, and the cover by the sets $`Uh`$ has a countable subcover $`(U_j)_{j\in\mathbb N}`$. Each saturation $`\Delta U_i=\bigcup_{\delta\in\Delta}\delta U_i`$ is open because left multiplication by $`\delta`$ is a homeomorphism. Set

```math
T_j:=U_j\setminus\bigcup_{i<j}\Delta U_i\quad(j\in\mathbb N),
\qquad T:=\bigcup_{j\in\mathbb N}T_j.
```

Each $`T_j`$ is the difference of two open sets, so $`T`$ is Borel and $`\mathbf 1_T\colon H\to[0,\infty]`$ is Borel measurable.

Fix $`h\in H`$. The set $`\{j\in\mathbb N:(\Delta h)\cap U_j\ne\varnothing\}`$ is nonempty because the $`U_j`$ cover $`H`$. Let $`j_0`$ be its least element and choose $`\delta_0\in\Delta`$ with $`\delta_0h\in U_{j_0}`$. If $`\delta_0h=\eta u`$ for $`\eta\in\Delta`$ and $`u\in U_i`$ with $`i<j_0`$, then $`u=\eta^{-1}\delta_0h`$ belongs to $`(\Delta h)\cap U_i`$, contradicting the choice of $`j_0`$. Therefore $`\delta_0h\in T_{j_0}\subseteq T`$. For uniqueness, suppose $`\delta_1h\in T_{j_1}`$ and $`\delta_2h\in T_{j_2}`$. If $`j_1<j_2`$, then $`\delta_2h=(\delta_2\delta_1^{-1})(\delta_1h)\in\Delta U_{j_1}`$, contradicting $`\delta_2h\in T_{j_2}`$. Interchanging the two points excludes $`j_2<j_1`$. Hence $`j_1=j_2=j`$, and both points belong to $`(\Delta h)\cap U_j`$. That intersection contains at most one point, so $`\delta_1h=\delta_2h`$ and $`\delta_1=\delta_2`$. It follows that $`T`$ meets every left $`\Delta`$-orbit in exactly one point and

```math
\int_\Delta\mathbf 1_T(\delta h)\,d\#_\Delta(\delta)
=\sum_{\delta\in\Delta}\mathbf 1_T(\delta h)=1
\qquad(h\in H).
```

Any left Haar measure on $`H`$ is $`\sigma`$-finite. Local compactness ensures that the basis elements with compact closure cover $`H`$, so their countably many compact closures also cover $`H`$, and left Haar measure is finite on compact sets.

To verify right invariance of $`dg`$, take the standard definite space $`W=I_\bullet(E,n)`$ with identity Gram matrix and identity adelic point ([Definition A.121](../definitions/grh_std_space_2.md)). Its archimedean group $`G_\infty(E,\mathbf 1)`$ is a finite product of compact groups $`U(I_n;\mathbb C)`$. Each such group is closed and bounded in $`M_n(\mathbb C)`$, since $`g^*g=I_n`$ implies $`\sum_{i\in n}|g_{ij}|^2=1`$ for each $`j`$. Since $`K_f`$ is compact and open, the closed discrete subgroup $`\Gamma_W`$ meets $`G_\infty(E,\mathbf 1)\times K_f`$ in a compact discrete set, which is finite. Its projection to $`G_f`$ is $`\Gamma_{W,f}\cap K_f`$, where $`\Gamma_{W,f}`$ is the finite-adelic image of $`\Gamma_W`$. Removing the finitely many nonidentity points of this intersection from $`K_f`$ gives an open neighborhood isolating the identity in $`\Gamma_{W,f}`$. Thus $`\Gamma_{W,f}`$ is discrete and hence closed in $`G_f`$.

Put $`K=E^+`$ and $`m=|n|`$. By the CM type, $`K`$ is a number field and $`E/K`$ is quadratic. Choose a $`K`$-basis $`(1,\theta)`$ of $`E`$ and use it on each coordinate to identify $`E^n`$ with $`K^{2m}`$. Let $`M_\theta`$ be the matrix of scalar multiplication by $`\theta`$ in this basis. Write the two $`K`$-bilinear coordinate forms of $`h(u,v)=\sum_{i\in n}\overline{u_i}v_i`$ as $`u^{\mathsf T}H_1v`$ and $`u^{\mathsf T}H_2v`$ in the chosen basis. In $`\mathrm{GL}_{2m}`$ impose

```math
AM_\theta=M_\theta A,\qquad A^{\mathsf T}H_jA=H_j\quad(j=1,2).
```

These polynomial equations over $`K`$ define a closed algebraic subgroup $`\mathcal U`$ of $`\mathrm{GL}_{2m}`$ because the conditions are preserved by products and inverses. Over any $`K`$-algebra $`R`$, the commutation equation makes $`A`$ linear over $`E\otimes_K R`$, which is generated over $`R`$ by $`\theta\otimes 1`$. The two form equations give preservation of $`h`$ after base change. Thus $`\mathcal U(K)=U(I_n;E)`$, whose diagonal image is $`\Gamma_W`$ since the adelic point for $`W`$ is the identity.

For each finite place $`v`$ of $`K`$, let $`A_v=\prod_{w\mid v}E_w`$ ([Definition A.72](../definitions/grh_loc_prod_2.md)), where $`w\mid v`$ means $`\mathfrak p_w\cap\mathcal O_K=\mathfrak p_v`$.

The canonical isomorphism $`E\otimes_K K_v\simeq A_v`$[^fn1] carries CM conjugation to the map whose $`w`$-component is the image of the $`\bar w`$-component under the induced isomorphism $`E_{\bar w}\to E_w`$. Indeed, conjugation fixes $`K`$ and sends a prime above $`v`$ to a prime above $`v`$, by the action on finite places in the statement of [Definition A.115](../definitions/grh_star_stable.md). The isomorphism of completions and the resulting formula agree with conjugation on the image of $`E`$ and hence give the base-changed involution on $`E\otimes_K K_v`$.

Write $`U_v=U(I_n;A_v)`$, with the topology induced by the matrix and its inverse over the completions in the fiber. The equations defining $`\mathcal U`$ give $`\mathcal U(K_v)\simeq U_v`$. This is a homeomorphism because passage from matrix coordinates over $`A_v`$ to coordinates of the corresponding $`K_v`$-linear maps is an isomorphism of finite-dimensional $`K_v`$-vector spaces onto its image, and it applies to the matrix and its inverse. At each real place $`v`$ of $`K`$ there is one complex place of $`E`$ above it. In the chosen complex embedding the same argument gives $`U(I_n;\mathbb C)`$ with its ordinary topology. The product of these real-place groups is $`G_\infty(E,\mathbf 1)`$.

For finite $`v`$, put $`Q_v=\prod_{w\mid v}\mathcal O_{E_w}`$ and $`H_v=U_v\cap\mathrm{GL}_n(Q_v)`$, with the integral general linear group viewed inside $`\mathrm{GL}_n(A_v)`$ as in [Definition A.46](../definitions/grh_int_gl_2.md). Membership in $`H_v`$ means that the entries of $`g_v`$ and $`g_v^{-1}`$ lie in $`Q_v`$. It is an open subgroup in the topology on pairs of matrices because each $`\mathcal O_{E_w}`$ is open. It is compact because the image of $`g_v\mapsto(g_v,g_v^{-1})`$ on $`H_v`$ is the closed subset of $`M_n(Q_v)^2`$ defined by the two inverse equations and the unitary equation, and $`Q_v`$ is compact.

Entrywise evaluation at $`w`$ is the local component map of [Definition A.117](../definitions/grh_gf_at_place.md). Grouping the components over $`v`$ gives a bijection

```math
G_f\longrightarrow\prod_{v\text{ finite}}'(U_v,H_v).
```

To see this, take a family $`(g_v)_v`$ of local unitary matrices and let $`g_w`$ be its matrix over $`E_w`$. By the restricted-product definition of the adele ring ([Definition A.98](../definitions/grh_af.md)) and the finiteness of the number of entries, the entries of $`(g_w)_w`$ and $`(g_w^{-1})_w`$ are finite adeles exactly when both matrices are integral outside one finite set of places $`w`$. Enlarge that set to the union of the fibers over its image in the places of $`K`$. Each fiber is finite, so the condition is equivalent to $`g_v\in H_v`$ outside finitely many $`v`$. In that case, assembling the matrices entry by entry gives matrices $`g`$ and $`j`$ over $`\mathbb A_{E,f}`$ with $`gj=jg=I_n`$, since these identities hold at each $`w`$. Likewise $`g^\dagger g=I_n`$ holds coordinatewise because the involution acts within each fiber and $`g_v`$ is unitary there. Conversely, $`g`$ and $`g^{-1}`$ for $`g\in G_f`$ both have adelic entries and their local images satisfy these conditions. Evaluation and assembly preserve multiplication, so the bijection is a group homomorphism.

For the topology, an entrywise basic open condition on $`(g,g^{-1})`$ consists of open conditions at a finite set $`S`$ of places $`w`$ and integrality of all entries of both matrices elsewhere ([Definition A.98](../definitions/grh_af.md) and *Adelic unitary group for a given sign family*). To use a single $`S`$, take the union of the exceptional sets for the entries and retain $`\mathcal O_{E_w}`$ as the open condition in each coordinate originally required to be integral. Enlarge $`S`$ to complete fibers over a finite set $`T`$ of places of $`K`$, retaining the integrality conditions at added places. Restricting the conditions within each fiber to $`U_v`$ gives an open subset $`O_v\subseteq U_v`$ for $`v\in T`$. For $`v\notin T`$ the condition is precisely $`H_v`$. Thus the image of an entrywise basic open set intersected with $`G_f`$ is open in the restricted product.

Conversely, fix a point in a basic open set $`\prod_{v\in T}O_v\times\prod_{v\notin T}H_v`$ in the restricted product. For each $`v\in T`$, the topology of $`U_v`$ gives a rectangular open neighborhood of that point's matrix and inverse entries in the finite product over $`w\mid v`$ whose intersection with $`U_v`$ lies in $`O_v`$. Use those rectangles over the finitely many fibers and impose integrality of every entry of the matrix and inverse elsewhere. This is an entrywise basic open neighborhood in $`G_f`$ contained in the inverse image of the prescribed open set. The bijection is therefore a homeomorphism.

For the finite restricted product, let $`L=(\mathcal O_K+\mathcal O_K\theta)^n`$ be the coordinate lattice of the chosen basis. Both $`L`$ and $`\mathcal O_E^n`$ are full $`\mathbb Z`$-lattices in $`E^n`$. Clearing denominators in both directions gives a nonzero integer $`d`$ with $`d\mathcal O_E^n\subseteq L`$ and $`dL\subseteq\mathcal O_E^n`$. At each finite $`v`$ outside the divisors of $`d`$, completion over $`\mathcal O_{K_v}`$ gives

```math
L\otimes_{\mathcal O_K}\mathcal O_{K_v}
=\mathcal O_E^n\otimes_{\mathcal O_K}\mathcal O_{K_v}
=\prod_{w\mid v}\mathcal O_{E_w}^{\,n}.
```

The first equality holds because $`d`$ is a unit there. For the second equality, if $`\mathfrak p_v`$ is the prime of $`\mathcal O_K`$ for $`v`$, the Chinese remainder decomposition of $`\mathcal O_E/\mathfrak p_v^a\mathcal O_E`$ over the primes $`w\mid v`$ gives the displayed product on passing to the limit. Thus for each $`v\nmid d`$, the local isomorphism carries $`\mathcal U(K_v)\cap\mathrm{GL}_{2m}(\mathcal O_{K_v})`$ onto $`H_v`$. Each integral subgroup over $`K_v`$ is compact and open by closedness of $`\mathcal U(K_v)`$ in $`\mathrm{GL}_{2m}(K_v)`$ and compactness and openness of $`\mathrm{GL}_{2m}(\mathcal O_{K_v})`$. Include the finitely many remaining places in the exceptional set in the restricted-product bases. This preserves the restricted tuples and their topology. Combining the finite-place homeomorphism with the archimedean identifications gives a topological group isomorphism $`\mathcal U(\mathbb A_K)\simeq G_W=G_\infty(E,\mathbf 1)\times G_f`$ carrying the diagonal $`\mathcal U(K)`$ onto $`\Gamma_W`$.

Apply Borel's theorem [Borel, *Some finiteness properties of adele groups over number fields*, §1.2 and Theorem 5.1] to the linear algebraic group $`\mathcal U`$ over $`K`$, taking the archimedean places for the standard open subgroup of §1.2. The theorem gives $`G_W=BD\Gamma_W`$ with $`D`$ a finite set of representatives and $`B`$ the product of all archimedean factors and the finite integral subgroups in the chosen $`K`$-basis. The projection of $`B`$ to the finite factor is compact because it is the product of the local compact open integral subgroups.

Inverting gives $`G_W=\Gamma_W D^{-1}B`$. Thus $`G_f=\Gamma_{W,f}C_0`$ for the compact set $`C_0=\mathrm{pr}_f(D^{-1}B)`$. Since $`K_f`$ is open, finitely many cosets $`c_iK_f`$ cover $`C_0`$. They give a finite class set $`\Gamma_{W,f}\backslash G_f/K_f`$, and their compact union $`C`$ meets every left $`\Gamma_{W,f}`$-orbit.

Apply the cutoff construction to $`\Delta=\Gamma_{W,f}`$ in $`G_f`$ and write $`b=\mathbf 1_T`$ for its Borel cutoff. Write $`dh`$ for the finite-factor left Haar measure. Since $`C`$ meets every orbit, $`\sum_{\gamma\in\Delta}\mathbf 1_C(\gamma h)\geq 1`$ for every $`h`$. Tonelli's theorem [Gerald B. Folland, *Real Analysis: Modern Techniques and Their Applications*, Theorem 2.37(a), §2.5] and the left Haar change of variables $`u=\gamma h`$ give

```math
\begin{aligned}
\int_{G_f} b(h)\,dh
&\leq \sum_{\gamma\in\Delta}\int_{G_f} b(h)\mathbf 1_C(\gamma h)\,dh\\
&=\int_C\sum_{\gamma\in\Delta}b(\gamma^{-1}u)\,du
=\int_C du<\infty.
\end{aligned}
```

The image of $`C`$ is the whole left quotient, so that quotient is compact. Inversion gives compactness of the right quotient as well. Therefore $`\Gamma_{W,f}`$ is a lattice by Raghunathan [Raghunathan, *Discrete Subgroups of Lie Groups*, Ch. I, Remark 1.11, p. 21]. By Remark 1.9 of the same source [Raghunathan, *Discrete Subgroups of Lie Groups*, Ch. I, Remark 1.9, p. 21], $`G_f`$ is unimodular. Hence its left Haar measure is right invariant.

At each infinite place, put $`J_s=\mathrm{diag}(s)`$. Then $`J_s^*=J_s`$ and $`J_s^2=I_n`$, so the Cayley-chart measure $`\mu_{J_s}`$ is a left Haar measure on $`U(J_s;\mathbb C)`$ by the *Cayley-chart Haar theorem*. If $`b\in U(J_s;\mathbb C)`$, right multiplication by $`b`$ preserves $`\mu_{J_s}`$ by *Cayley measure change of frame*, with left multiplier $`1`$, scalar $`1`$, and $`b^*J_sb=J_s`$. Hence $`R_x`$ preserves the product Haar measure $`dg`$.

Write $`d\mu_V(g)=\beta(g)\,dg`$, where $`\beta=\beta_{\Gamma_V}\colon G\to[0,\infty]`$ is the function selected by the choice operator in [Definition A.155](../definitions/grh_space_quot_measure.md). The cutoff construction for $`\Delta=\Gamma_V`$ in $`H=G`$ gives a Borel measurable witness $`\mathbf 1_T`$ with $`\int_{\Gamma_V}\mathbf 1_T(\gamma g)\,d\#_{\Gamma_V}(\gamma)=1`$ for every $`g\in G`$. Since the choice predicate in [Definition A.155](../definitions/grh_space_quot_measure.md) has a witness, the selected function $`\beta`$ is Borel measurable and satisfies

```math
\sum_{\gamma\in\Gamma_V}\beta(\gamma g)
=\int_{\Gamma_V}\beta(\gamma g)\,d\#_{\Gamma_V}(\gamma)=1
\qquad(g\in G).
```

Set $`\beta_x(g):=\beta(gx^{-1})`$. Continuity of $`R_{x^{-1}}`$ makes $`\beta_x\colon G\to[0,\infty]`$ Borel measurable. Right translation commutes with left translation, so for each $`g\in G`$,

```math
\sum_{\gamma\in\Gamma_V}\beta_x(\gamma g)
=\sum_{\gamma\in\Gamma_V}\beta((\gamma g)x^{-1})
=\sum_{\gamma\in\Gamma_V}\beta(\gamma(gx^{-1}))=1.
```

Reindexing by the bijection $`\gamma\mapsto\gamma^{-1}`$ of $`\Gamma_V`$ gives $`\sum_{\gamma\in\Gamma_V}\beta_x(\gamma^{-1}u)=1`$ for every $`u\in G`$. The measure $`dg`$ is left invariant as the product of the left Haar measures $`\mu_{D_s}`$ from the *Cayley-chart Haar theorem* and the finite-factor left Haar measure in [Definition A.155](../definitions/grh_space_quot_measure.md). It is $`\sigma`$-finite by the preceding observation on Haar measures. The factors $`\mu_{D_s}`$ are finite on compact sets, and compact subsets of $`G_f`$ are covered by finitely many cosets of $`K_f`$. The counting measure $`\#_{\Gamma_V}`$ on the countable subgroup $`\Gamma_V`$ is also $`\sigma`$-finite. Thus for every nonnegative Borel measurable left-$`\Gamma_V`$-invariant function $`H\colon G\to[0,\infty]`$, Tonelli's theorem and the left Haar change of variables $`u=\gamma g`$, with $`H(\gamma^{-1}u)=H(u)`$, give

```math
\begin{aligned}
\int_G H(g)\beta_x(g)\,dg
&=\int_G H(g)\beta_x(g)\left(\sum_{\gamma\in\Gamma_V}\beta(\gamma g)\right)dg\\
&=\sum_{\gamma\in\Gamma_V}\int_G H(g)\beta_x(g)\beta(\gamma g)\,dg\\
&=\sum_{\gamma\in\Gamma_V}\int_G H(\gamma^{-1}u)\beta_x(\gamma^{-1}u)\beta(u)\,du\\
&=\int_G H(u)\beta(u)\left(\sum_{\gamma\in\Gamma_V}\beta_x(\gamma^{-1}u)\right)du\\
&=\int_G H(u)\beta(u)\,du.
\end{aligned}
```

By [Definition A.155](../definitions/grh_space_quot_measure.md), $`\mu_V=\beta\mu_G`$. Since $`\beta`$ is Borel, integrating a nonnegative Borel function against $`\mu_V`$ equals integrating its product with $`\beta`$ against $`dg`$. By right invariance of $`dg`$, the first integral is $`\int_G H(gx)\beta(g)\,dg=\int_G H(gx)\,d\mu_V(g)`$, and the last is $`\int_G H(u)\,d\mu_V(u)`$. Taking $`H=\mathbf 1_{\Phi^{-1}(B)}`$ for each Borel $`B\subseteq\mathbb C`$ gives equality of the Borel pushforward measures of $`\Phi\circ R_x`$ and $`\Phi`$ under $`\mu_V`$ whenever $`\Phi\colon G\to\mathbb C`$ is continuous and left-$`\Gamma_V`$-invariant. Since $`\mathbb C`$ is separable, both $`\Phi`$ and $`\Phi\circ R_x`$ are strongly measurable. Equality of the pushforwards gives $`\int_G|\Phi(gx)|\,d\mu_V(g)=\int_G|\Phi(g)|\,d\mu_V(g)`$, so $`\Phi\circ R_x`$ is $`\mu_V`$-integrable exactly when $`\Phi`$ is. In the integrable case the pushforward integrals agree, and in the nonintegrable case both Bochner integrals are zero by the convention for the Petersson pairing (see *Petersson product for a pointed adelic unitary space*). Therefore

```math
\int_G\Phi(gx)\,d\mu_V(g)=\int_G\Phi(g)\,d\mu_V(g).
```

For any functions $`A,B\colon G\to\mathbb C`$, the Petersson pairing is defined by

```math
P_V(A,B)=\int_G\overline{A(g)}\,B(g)\,d\mu_V(g),
```

where the Bochner integral is zero for a nonintegrable integrand.

For the translation identity take $`\Phi(g)=\overline{F(g)}\,F'(gx^{-1})`$. By automorphy of $`F`$ and $`F'`$ (see *Bounded automorphic form of type $`e`$*), this function is continuous and left-$`\Gamma_V`$-invariant. Since $`\Phi(gx)=\overline{F(gx)}\,F'(g)`$, the two integrals above are the Petersson pairings in the identity

```math
P_V(F\circ R_x,F')=P_V(F,F'\circ R_{x^{-1}}).
```

Apply the identity with $`F=y`$, $`F'=y'\circ R_x`$, and $`x=\iota(k)`$. The automorphy hypotheses hold by Step 1, so

```math
P_V(y\circ R_x,y'\circ R_x)=P_V\bigl(y,(y'\circ R_x)\circ R_{x^{-1}}\bigr).
```

**Step 3 (cancellation).** For all $`g\in G`$,

```math
\bigl((y'\circ R_x)\circ R_{x^{-1}}\bigr)(g)=y'(gx^{-1}x)=y'(g).
```

Thus $`(y'\circ R_x)\circ R_{x^{-1}}=y'`$ as functions by cancellation of $`\iota(k)^{-1}`$ using $`x^{-1}x=1`$. Substituting into Step 2 gives $`P_V(y\circ R_x,y'\circ R_x)=P_V(y,y')`$. By Step 0 this is the claim. $`\qquad\blacksquare`$

*Results from the literature on which this result depends:* Fundamental domain and volume of the adele quotient [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §4.1, Lemma 4.1.3, p. 329, and Theorem 4.1.3, p. 330[^fn2][^fn3]].

[^fn1]: MIT 18.785, Lecture 11 (Fall 2019), Theorem 11.23(5).
[^fn2]: Misprint in Tate, *Fourier analysis …* (Cassels–Fröhlich 1967), p. 330, proof of Thm 4.1.3(2), last display: the text prints $`\prod_{\mathfrak p\notin S}(N\mathfrak d_{\mathfrak p})^{-1/2}`$; it should read $`\prod_{\mathfrak p\notin S_\infty}`$.
[^fn3]: Misprint in Tate, same, p. 331, line 3: the text prints $`\lvert d\rvert=\prod_{\mathfrak p\in S_\infty}N\mathfrak d_{\mathfrak p}`$; it should read $`\prod_{\mathfrak p\notin S_\infty}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Petersson.lean#L153-L154)

```lean
lemma inner_formRep k y y' : ⟪V.formRep e k y, V.formRep e k y'⟫_ℂ = ⟪y, y'⟫_ℂ :=
  by simpa [-Prod.inv_mk] using! y.2.petersson_comp_mul_right (y'.2.comp_mul_right k).1 k
```
