---
type: lemma
title: "Descent of attached representations along a weak base change"
status: draft
source:
  kind: note
depends_on: [grh_eventually_most_frobenii, grh_most_frobenii_push, grh_tendsto_charpoly_coeff, grh_dense_of_most_frobenii, grh_artin_at_trivial_iff_decomp_group_le, grh_artin_map_loc_idele, grh_local_clauses_of_retract, lib_infinite_galois_theory, lib_decomposition_inertia_algebraic_closure, lib_hilbert_ramification_galois, lib_ramified_primes_divide_discriminant, lib_semisimple_modules_same_character]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_embedded_number_field, grh_step_field, grh_symmetrise, grh_idele_char, grh_is_weak_base_change, grh_attached, grh_is_finite_type_at, grh_has_jumps_at, grh_jumps, grh_weight_base_change, grh_poly_kills_at, grh_frobenius_datum, grh_most_frobenii, grh_most_frobenii_at, grh_is_trace_nondeg, grh_has_hecke_poly_at, grh_hecke_split, grh_is_matched_2, grh_artin_at, grh_artin_map_2, grh_jumps_rel_at, grh_weight_2, grh_place_embedding]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsWeakBaseChange.exists_attached_descent"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "202-232"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\cong\overline{\mathbb Q}_\ell`$, let $`E`$ be a [CM number field](../definitions/grh_cm_type_2.md) [embedded](../definitions/grh_embedded_number_field.md) in $`\Omega=\overline{\mathbb Q}`$, and let $`n`$ be a finite index set. Let $`\chi\colon\mathrm{Gal}(\Omega/E)\to\mathbb Q/\mathbb Z`$ be a continuous character, let $`L=\Omega^{\ker(\chi+\chi^c)}`$ be its [step field](../definitions/grh_step_field.md), and put

```math
N=\ker(\chi+\chi^c)\cap\ker\chi\subseteq\mathrm{Gal}(\Omega/E),
```

the intersection of the kernels of the [symmetrised character](../definitions/grh_symmetrise.md) and of $`\chi`$. Since $`N`$ fixes $`L`$, it is a subgroup of $`\mathrm{Gal}(\Omega/L)`$; write $`i\colon N\to\mathrm{Gal}(\Omega/L)`$ for this inclusion. Let $`f\colon G_f(E,n)\to(M\to\mathbb C)`$ and $`f'\colon G_f(L,n)\to(M'\to\mathbb C)`$ be families of functions on the [finite adelic unitary groups](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), let $`S`$ be a set of finite places of $`E`$, let $`P,P'`$ be families of polynomials indexed by the finite places of $`E`$ and of $`L`$, and let $`r'`$ be an $`\ell`$-adic Galois representation of $`L`$ of rank $`n`$. Assume that $`f'`$ is a [weak base change](../definitions/grh_is_weak_base_change.md) of $`f`$ for the [idele character](../definitions/grh_idele_char.md) $`\chi_{\mathbb A}`$ outside $`S`$, that $`r'`$ is [attached](../definitions/grh_attached.md) to $`P'`$, and that $`f'`$ and $`f`$ are eigenforms for $`P'`$ and $`P`$. Then $`N`$ is open in $`\mathrm{Gal}(\Omega/E)`$, and:

1. for every $`\ell`$-adic representation $`r`$ of $`\mathrm{Gal}(\Omega/E)`$ of rank $`n`$ attached to $`P`$ and every valuation subring $`A`$ of $`\Omega`$: if $`r'`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$, so is $`r`$; for every weight $`\kappa`$ of $`E`$ and $`m\in\mathbb N`$, if $`r'`$ [has the jumps](../definitions/grh_has_jumps_at.md) $`J_{\kappa_L,m}`$ [↗](../definitions/grh_jumps.md) at $`A`$, where $`\kappa_L`$ is the [base change](../definitions/grh_weight_base_change.md) of $`\kappa`$, then $`r`$ has the jumps $`J_{\kappa,m}`$ at $`A`$; and for every $`s\in N`$, $`\det r(s)=\det r'(i(s))`$ and every polynomial $`Q`$ that [annihilates](../definitions/grh_poly_kills_at.md) $`r'`$ at $`(A,i(s))`$ annihilates $`r`$ at $`(A,s)`$;
2. there is a homomorphism $`\rho\colon N\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ that is attached to $`P`$ via the inclusion $`N\subseteq\mathrm{Gal}(\Omega/E)`$ and satisfies $`\rho(s)=r'(i(s))`$ for every $`s\in N`$.

## Proof

**Notation and conventions.** Write $`G=\mathrm{Gal}(\Omega/E)`$, $`G_L=\mathrm{Gal}(\Omega/L)`$, $`k=\overline{\mathbb Q}_\ell`$, $`U=\ker\chi^{\mathrm{sym}}`$ (so $`L=\Omega^U`$), and $`\varphi\colon G_L\to G`$ for the map regarding an automorphism of $`\Omega`$ fixing $`L`$ as one fixing $`E\subseteq L`$. Then $`\varphi`$ is an injective homomorphism with $`\varphi(g)(x)=g(x)`$ for all $`x\in\Omega`$, and $`\varphi\circ i`$ is the inclusion $`N\hookrightarrow G`$. Recall that "$`f`$ is an eigenform for $`P`$" means that $`f\ne0`$ and that, outside a finite set of finite places $`w`$ of $`E`$, whenever $`q_w`$ is prime there is a witness of $`\bar w\ne w`$ for which $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P_w`$ at $`w`$; likewise for $`f'`$ and $`P'`$. A witness of $`\bar w\ne w`$ is only a proof of this inequality, so the [Hecke operators](../definitions/grh_hecke_split.md) $`T_{w,j}`$ do not depend on it. Finally, $`L`$ carries the CM type compatible with that of $`E`$, as in the [definition of weak base change](../definitions/grh_is_weak_base_change.md): at an infinite place $`v'`$ of $`L`$ above the place $`v`$ of $`E`$, the chosen embedding $`\Phi^L_{v'}`$ is the one of the two conjugate embeddings inducing $`v'`$ whose restriction to $`E`$ is $`\Phi_v`$. (Exactly one of them qualifies: if $`e`$ induces $`v'`$, then $`e|_E`$ induces $`v`$, so $`e|_E\in\{\Phi_v,\overline{\Phi_v}\}`$; and $`\bar e|_E=\overline{e|_E}`$, while $`\Phi_v\ne\overline{\Phi_v}`$ because $`E`$ is totally complex.) Consequently, for every embedding $`\tau'\colon L\to\mathbb C`$ inducing $`v'`$,

```math
\tau'=\Phi^L_{v'}\iff\tau'|_E=\Phi_v .
```

**Step 1 (openness).** The characters $`\chi`$ and $`\chi^{\mathrm{sym}}`$ are continuous with values in the discrete group $`\mathbb Q/\mathbb Z`$, so their kernels are preimages of the open set $`\{0\}`$ and are open subgroups of $`G`$; hence $`N=U\cap\ker\chi`$ is open. Both kernels are normal (kernels of homomorphisms), so $`N`$ is normal in $`G`$.

*Claim 1. $`L/E`$ is a finite Galois extension with $`G_L=U`$, and $`\varphi`$ is an open embedding with image $`U`$.* An open subgroup of the compact group $`G`$ is closed and of finite index. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\mathrm{Gal}(\Omega/\Omega^U)=U`$ and $`[L:E]=[G:U]<\infty`$; $`L/E`$ is Galois because $`U`$ is normal. The image of $`\varphi`$ is the set of elements of $`G`$ fixing $`L`$, which is $`U`$. The map $`\varphi`$ is continuous: a basic open set of $`G`$ is $`\sigma\mathrm{Gal}(\Omega/M)`$ with $`M/E`$ finite, and its preimage is $`\{g\in G_L: g|_M=\sigma|_M\}`$, which is empty or a coset of $`\mathrm{Gal}(\Omega/ML)`$ in $`G_L`$ with $`ML/L`$ finite, hence open. A continuous injection from the compact space $`G_L`$ to the Hausdorff space $`G`$ is a closed embedding, and its image $`U`$ is open, so $`\varphi`$ is an open embedding.

Since $`N\subseteq U`$, every element of $`N`$ fixes $`L`$, and $`i(s)`$ is $`s`$ regarded as an element of $`G_L`$; thus $`i(N)=\varphi^{-1}(N)`$, an open subgroup of $`G_L`$. It is normal in $`G_L`$: for $`g\in G_L`$ and $`s\in N`$, $`\varphi(g\,i(s)\,g^{-1})=\varphi(g)s\varphi(g)^{-1}\in N`$.

**Step 2 (semisimplicity facts).** For a group $`H`$ and a homomorphism $`\sigma\colon H\to\mathrm{GL}_n(k)`$ write $`S_\sigma\subseteq k^{n\times n}`$ for the linear span of $`\sigma(H)`$. It contains $`1=\sigma(1)`$ and is closed under products, so it is a finite-dimensional $`k`$-algebra, and the $`H`$-submodules of $`k^n`$ are exactly its $`S_\sigma`$-submodules.

*Claim 2. The [trace form is nondegenerate](../definitions/grh_is_trace_nondeg.md) on $`S_\sigma`$ if and only if $`k^n`$ is a semisimple $`H`$-module.* Suppose it is nondegenerate. The Jacobson radical $`\mathfrak J`$ of the finite-dimensional algebra $`S_\sigma`$ is a nilpotent two-sided ideal (Lang, *Algebra*, XVII §6). For $`x\in\mathfrak J`$ and $`h\in H`$, $`x\sigma(h)\in\mathfrak J`$ is a nilpotent matrix, so $`\mathrm{tr}(x\sigma(h))=0`$; nondegeneracy gives $`x=0`$. An Artinian ring with zero radical is semisimple (Wedderburn), so every $`S_\sigma`$-module is semisimple, in particular $`k^n`$. Conversely, suppose $`k^n`$ is semisimple. The radical $`\mathfrak J`$ annihilates every simple module, hence the faithful module $`k^n`$, so $`\mathfrak J=0`$ and $`S_\sigma`$ is semisimple. Let $`I=\{x\in S_\sigma:\mathrm{tr}(x\sigma(h))=0\ \forall h\in H\}`$. It is a two-sided ideal: for $`x\in I`$ and $`h,h'\in H`$, $`\mathrm{tr}(\sigma(h')x\sigma(h))=\mathrm{tr}(x\sigma(hh'))=0`$ and $`\mathrm{tr}(x\sigma(h')\sigma(h))=\mathrm{tr}(x\sigma(h'h))=0`$, and this extends linearly. In a semisimple ring every two-sided ideal is $`S_\sigma e`$ for a central idempotent $`e\in I`$. By linearity $`\mathrm{tr}(xy)=0`$ for $`x\in I`$, $`y\in S_\sigma`$, so $`\mathrm{tr}(e)=\mathrm{tr}(e\cdot e)=0`$. The trace of an idempotent matrix is its rank, and $`k`$ has characteristic $`0`$, so $`e=0`$ and $`I=0`$.

*Claim 3 (Clifford). If $`k^n`$ is a semisimple $`H`$-module and $`H_0\trianglelefteq H`$ is normal, then $`k^n`$ is a semisimple $`H_0`$-module.* It suffices to treat a simple $`H`$-submodule $`V`$. Let $`W\subseteq V`$ be a nonzero $`H_0`$-submodule of minimal dimension, a simple $`H_0`$-module. For $`g\in H`$, $`gW`$ is $`H_0`$-stable, since $`h\,gW=g(g^{-1}hg)W=gW`$ for $`h\in H_0`$, and simple, since $`W'\mapsto gW'`$ matches $`H_0`$-submodules of $`W`$ with those of $`gW`$. The sum $`\sum_{g\in H}gW`$ is a nonzero $`H`$-submodule of $`V`$, hence equal to $`V`$, and a sum of simple modules is semisimple.

Apply these. The attachment of $`r'`$ gives nondegeneracy for $`r'`$ on $`G_L`$, so $`k^n`$ is a semisimple $`G_L`$-module (Claim 2), hence a semisimple $`i(N)`$-module (Claim 3, $`i(N)`$ normal by Step 1). As $`S_{r'\circ i}`$ is the span of $`r'(i(N))`$, Claim 2 shows that the trace form is nondegenerate on the span of $`\rho(N)`$, where $`\rho=r'\circ i`$. Similarly, for any $`r`$ attached to $`P`$, $`k^n`$ is a semisimple $`G`$-module, hence (since $`N\trianglelefteq G`$) a semisimple $`N`$-module via $`r|_N`$.

**Step 3 ($`\rho=r'\circ i`$ is attached to $`P`$ via the inclusion $`N\subseteq G`$).** We check the four conditions of the [definition](../definitions/grh_attached.md).

(1) Continuity: $`\varphi\circ i`$ is the continuous inclusion of $`N`$ and $`\varphi`$ is a homeomorphism onto its image (Claim 1), so $`i`$ is continuous, and so is $`\rho=r'\circ i`$.

(2) Trace nondegeneracy: Step 2.

(3) The inclusion $`N\to G`$ is open, since $`N`$ is open (Step 1) and open subsets of an open subspace are open.

(4) Frobenius condition. Fix $`\eta>0`$. In terms of the [filter of most Frobenius data](../definitions/grh_most_frobenii.md), the condition to prove is that the set $`X_\eta`$ of [Frobenius data](../definitions/grh_frobenius_datum.md) $`(w,A,s)`$ of $`E`$ such that, if $`s\in N`$, then $`\|[X^m](\det(XI-r'(i(s)))-\iota_{\ell,*}P_w)\|_\ell\le\eta`$ for all $`m\in\mathbb N`$, belongs to $`\mathcal F_E`$. Indeed, membership in $`\mathcal F_E`$ unfolds literally to condition (4) with $`H=N`$ and $`j`$ the inclusion.

*(a) Data over $`L`$.* Let $`X'_\eta\subseteq\mathsf{Frob}(L)`$ be the set of data $`(u,B,t)`$ with $`\|[X^m](\det(XI-r'(t))-\iota_{\ell,*}P'_u)\|_\ell\le\eta`$ for all $`m`$. Condition (4) for $`r'`$ (attached via the identity) says $`X'_\eta\in\mathcal F_L`$. Let $`Y_1`$ be the set of data $`(u,B,t)`$ such that $`f'`$ has Hecke polynomial $`P'_u`$ at $`u`$ for some witness of $`\bar u\ne u`$. Since $`f'`$ is an eigenform for $`P'`$ and every datum has $`q_u`$ prime, [the cofinite-to-Frobenius lemma](grh_eventually_most_frobenii.md) gives $`Y_1\in\mathcal F_L`$. Hence $`Y=X'_\eta\cap Y_1\in\mathcal F_L`$. By [the push lemma](grh_most_frobenii_push.md) applied to the open embedding $`\varphi`$ (Claim 1) and to $`\pi(u)=u\cap\mathcal O_E`$, the set $`Z_1`$ of data $`(w,A,s)`$ of $`E`$ such that every datum $`(u,B,t)`$ of $`L`$ with $`u\cap\mathcal O_E=w`$ and $`\varphi(t)=s`$ lies in $`Y`$, belongs to $`\mathcal F_E`$.

*(b) Cofinite conditions over $`E`$.* Let $`W`$ be the set of finite places $`w`$ of $`E`$ such that: (i) if $`q_w`$ is prime, $`f`$ has Hecke polynomial $`P_w`$ at $`w`$ for some witness $`h_w`$ of $`\bar w\ne w`$; (ii) $`I_A\subseteq N`$ for every valuation subring $`A`$ of $`\Omega`$ over $`w`$; (iii) $`w\notin S\cup\bar S`$. Condition (i) holds cofinitely since $`f`$ is an eigenform for $`P`$, (iii) since $`S`$ is finite (part of the weak base change hypothesis), and (ii) by the following claim with the open subgroup $`N`$.

*Claim 4. For an open subgroup $`V\subseteq G`$, all but finitely many finite places $`w`$ of $`E`$ satisfy $`I_A\subseteq V`$ for every valuation subring $`A`$ of $`\Omega`$ over $`w`$.* Put $`M=\Omega^V`$; by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`M/E`$ is finite and $`\mathrm{Gal}(\Omega/M)=V`$. Only finitely many $`w`$ ramify in $`M`$ ([ramified primes divide the discriminant](../library/neukirch_algebraic_number_theory/assets/lib_ramified_primes_divide_discriminant.md)). For $`w`$ unramified in $`M`$ and $`A`$ over $`w`$, part 4 of [decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ gives $`[I_A:I_A\cap V]=e(\mathfrak m_A\cap\mathcal O_M\mid w)=1`$, so $`I_A\subseteq V`$.

Thus $`W`$ is cofinite, and by [the cofinite-to-Frobenius lemma](grh_eventually_most_frobenii.md) the set $`Z_2`$ of data $`(w,A,s)`$ with $`w\in W`$ belongs to $`\mathcal F_E`$. Hence $`Z_1\cap Z_2\in\mathcal F_E`$, and it remains to show $`Z_1\cap Z_2\subseteq X_\eta`$.

*(c) The key computation.* Let $`(w,A,s)\in Z_1\cap Z_2`$ with $`s\in N`$. So $`q_w`$ is prime, $`A`$ lies over $`w`$, and $`s^{-1}\in D_A`$ is an arithmetic $`q_w`$-Frobenius at $`A`$.

*Claim 5. $`D_A\subseteq N`$.* By part 3 of [decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$, the set $`\{(s^{-1})^a\iota: a\ge0,\ \iota\in I_A\}`$ is dense in $`D_A`$. It lies in $`N`$ because $`s^{-1}\in N`$ and $`I_A\subseteq N`$ by (ii). The open subgroup $`N`$ is closed, so $`N\cap D_A`$ is closed in $`D_A`$ and contains a dense subset; hence $`D_A\subseteq N`$.

*Claim 6. Let $`u=\mathfrak m_A\cap\mathcal O_L`$. Then $`u`$ is a finite place of $`L`$ above $`w`$ over which $`A`$ lies, and every finite place $`u'`$ of $`L`$ above $`w`$ satisfies $`q_{u'}=q_w`$ and $`\sigma(u')\ne u'`$ for every $`\sigma\in\mathrm{Gal}(L/E)`$, $`\sigma\ne1`$.* The ideal $`u`$ is prime, contains $`w\ne0`$, and satisfies $`u\cap\mathcal O_E=\mathfrak m_A\cap\mathcal O_E=w`$; by construction $`x\in\mathcal O_L`$ lies in $`u`$ iff $`v_A(x)<1`$. By Claim 5, $`D_A\subseteq N\subseteq U=\mathrm{Gal}(\Omega/L)`$, so part 4 of the same library result gives $`e(u\mid w)=d(u\mid w)=1`$, where $`d`$ denotes the residue degree. Since $`L/E`$ is finite Galois (Claim 1), [Hilbert's theory](../library/neukirch_algebraic_number_theory/assets/lib_hilbert_ramification_galois.md) shows that all primes $`u'`$ above $`w`$ have the same $`e=d=1`$, so $`q_{u'}=q_w^{d}=q_w`$, and the decomposition group of each $`u'`$ in $`\mathrm{Gal}(L/E)`$ has order $`ed=1`$, so no $`\sigma\ne1`$ fixes $`u'`$ (and then also $`\sigma^{-1}(u')\ne u'`$).

*$`w`$ is matched.* By Claim 5, $`D_A\subseteq N\subseteq\ker\chi`$. By [triviality of a character on the local Artin image](grh_artin_at_trivial_iff_decomp_group_le.md), $`\chi^{\mathrm{ab}}(\mathrm{Art}_w(x))=0`$ for every $`x\in E_w^\times`$, and by [the global Artin map on a local idele](grh_artin_map_loc_idele.md), $`\mathrm{Art}([x]_w)=\mathrm{Art}_w(x)`$. By the definition of the [idele character](../definitions/grh_idele_char.md), $`\chi_{\mathbb A}([x]_w)=\exp(2\pi \mathrm{i}\cdot0)=1`$. Together with Claim 6, $`w`$ is [matched](../definitions/grh_is_matched_2.md) for $`(L,\chi_{\mathbb A})`$.

*Hecke polynomials.* Since $`q_w`$ is prime, (i) gives a witness $`h_w`$ with $`f`$ having Hecke polynomial $`P_w`$ at $`w`$. As $`w\notin S\cup\bar S`$, $`u`$ lies above $`w`$ and $`w`$ is matched, clause 2 of the weak base change yields a witness $`h_u`$ of $`\bar u\ne u`$ such that $`f'`$ has Hecke polynomial $`P_w`$ at $`u`$.

Now $`(u,A,i(s))`$ is a Frobenius datum of $`L`$: $`q_u=q_w`$ is prime, $`A`$ lies over $`u`$ (Claim 6), and $`i(s)^{-1}`$ acts on $`\Omega`$ as $`s^{-1}`$, so it stabilizes $`A`$ and is an arithmetic $`q_u`$-Frobenius there. Moreover $`u\cap\mathcal O_E=w`$ and $`\varphi(i(s))=s`$, so $`(w,A,s)\in Z_1`$ gives $`(u,A,i(s))\in Y`$. Thus
```math
\|[X^m](\det(XI-r'(i(s)))-\iota_{\ell,*}P'_u)\|_\ell\le\eta\quad(m\in\mathbb N),
```
and $`f'`$ has Hecke polynomial $`P'_u`$ at $`u`$ for some witness. The operators $`T_{u,j}`$ do not depend on the witness, so there are scalars $`t_j,t'_j`$ with $`T_{u,j}f'=t_jf'=t'_jf'`$ for all $`j`$, $`P_w=\sum_{j=0}^{|n|}(-1)^jq_u^{\binom j2}t_jX^{|n|-j}`$ and $`P'_u`$ the same expression in the $`t'_j`$. Since $`f'\ne0`$, $`t_j=t'_j`$ for all $`j`$, so $`P'_u=P_w`$. Substituting gives the bound defining $`X_\eta`$, so $`(w,A,s)\in X_\eta`$. This proves condition (4), and $`\rho`$ is attached to $`P`$ via the inclusion.

**Step 4 (conjugation on $`N`$).** Let $`r`$ be attached to $`P`$.

*Claim 7. $`\mathrm{tr}r(s)=\mathrm{tr}\rho(s)`$ for every $`s\in N`$.* Fix $`s\in N`$ and consider the [filter](../definitions/grh_most_frobenii_at.md) $`\mathcal F_{E,s}`$ on $`\mathsf{Frob}(E)`$. It is nontrivial: given $`X\in\mathcal F_E`$ and an open $`V\ni s`$, apply [density along most Frobenii](grh_dense_of_most_frobenii.md) to the predicate "$`t`$ is the Frobenius element of some datum in $`X`$". For a nonempty open $`V'`$, the definition of $`\mathcal F_E`$ supplies an open nonempty $`O\subseteq V'`$ and a finite set of places outside which every datum with Frobenius element in $`O`$ lies in $`X`$, which is exactly the hypothesis of that lemma. So the predicate holds on a dense set, which meets $`V`$, and $`X\cap\{y: s_y\in V\}\ne\varnothing`$. By [coefficientwise convergence along the Frobenius filter](grh_tendsto_charpoly_coeff.md), applied to $`r`$ (via the identity, at $`x=s`$) and to $`\rho`$ (via the inclusion, Step 3, at $`x=s`$, whose image is $`s`$), the same function $`y\mapsto\iota_\ell([X^m]P_{w_y})`$ tends along $`\mathcal F_{E,s}`$ both to $`[X^m]\det(XI-r(s))`$ and to $`[X^m]\det(XI-\rho(s))`$. Limits along a nontrivial filter in the Hausdorff field $`k`$ are unique, so the characteristic polynomials agree. If $`|n|=0`$, both $`r(s)`$ and $`\rho(s)`$ act on the zero-dimensional space $`k^n=\{0\}`$, so both traces equal $`0`$; if $`|n|>0`$, the traces are the negatives of the coefficients of $`X^{|n|-1}`$ in the characteristic polynomials and therefore agree.

By Step 2, $`k^n`$ is a semisimple $`N`$-module both via $`\rho`$ and via $`r|_N`$. By [Brauer–Nesbitt](../library/curtis_representation_theory/assets/lib_semisimple_modules_same_character.md) over the field $`k`$ of characteristic $`0`$, with the group algebra $`k[N]`$, Claim 7 gives an invertible matrix $`Z`$ with

```math
\rho(s)Z=Zr(s)\qquad(s\in N).
```

Taking determinants and cancelling $`\det Z\ne0`$ gives $`\det r(s)=\det r'(i(s))`$ for every $`s\in N`$.

**Step 5 (transfer of local conditions).** Apply [the retract transfer lemma](grh_local_clauses_of_retract.md) with $`E'=L`$, $`c=\mathrm{id}_\Omega`$, the inclusion $`E\to L`$ as the ring map (so $`c`$ carries the image of $`x\in E`$ in $`\Omega`$ via $`L`$ to its image via $`E`$), the open embedding $`\varphi`$ (Claim 1; $`\varphi(g)(c(x))=c(g(x))`$ holds trivially), the neighbourhood $`\varphi^{-1}(N)`$ of $`1`$ in $`G_L`$ (open by continuity of $`\varphi`$), the intertwining matrix $`Z`$ and its inverse $`Z^{-1}`$, and the given $`A`$, so that $`A'=c^{-1}(A)=A`$. The intertwining hypothesis holds: for $`g\in\varphi^{-1}(N)`$ put $`s=\varphi(g)\in N`$; then $`i(s)=g`$ (both are the same automorphism of $`\Omega`$), so $`r'(g)Z=\rho(s)Z=Zr(s)=Zr(\varphi(g))`$. Also $`Z^{-1}Z=ZZ^{-1}=1`$. The lemma yields:

- If $`r'`$ is of finite type at $`A`$, then $`r`$ is of finite type at $`A`$.
- For the relation $`R`$ given by equality and every assignment $`J`$ of a multiset of integers to each complex embedding of $`E`$, if $`J'=(\tau'\mapsto J(\tau'|_E))`$ is $`R`$-related to the jumps of $`r'`$ at $`A`$, then $`J`$ is $`R`$-related to the jumps of $`r`$ at $`A`$. With $`R`$ equality, "$`R`$-related [↗](../definitions/grh_jumps_rel_at.md)" is literally "[has the jumps](../definitions/grh_has_jumps_at.md)".
- For $`g\in\varphi^{-1}(N)`$ and $`Q\in k[X]`$, if $`Q`$ annihilates $`r'`$ at $`(A,g)`$ then it annihilates $`r`$ at $`(A,\varphi(g))`$. For $`s\in N`$ take $`g=i(s)`$, which lies in $`\varphi^{-1}(N)`$ since $`\varphi(i(s))=s`$: annihilation of $`r'`$ at $`(A,i(s))`$ implies annihilation of $`r`$ at $`(A,s)`$.

*Claim 8. For every weight $`\kappa`$ of $`E`$, every $`m\in\mathbb N`$ and every embedding $`\tau'\colon L\to\mathbb C`$, $`J_{\kappa_L,m}(\tau')=J_{\kappa,m}(\tau'|_E)`$.* Let $`\tau'`$ induce the infinite place $`v'`$ of $`L`$; then $`\tau'|_E`$ induces the place $`v`$ of $`E`$ below $`v'`$. By the definition of the [base change of a weight](../definitions/grh_weight_base_change.md), $`\kappa_L`$ has the same column counts and determinant exponent at $`v'`$ as $`\kappa`$ at $`v`$, so the integers $`u_j`$ in the [definition of the jump multiset](../definitions/grh_jumps.md) coincide for $`(\kappa_L,v')`$ and $`(\kappa,v)`$, $`0\le j< m`$. The branch is chosen by whether $`\tau'=\Phi^L_{v'}`$, resp. $`\tau'|_E=\Phi_v`$, and these are equivalent by the compatibility of CM types recorded in the conventions. Hence the multisets agree entry by entry.

By Claim 8, $`r'`$ having the jumps $`J_{\kappa_L,m}`$ at $`A`$ is the same as $`J'=(\tau'\mapsto J_{\kappa,m}(\tau'|_E))`$ being equality-related to the jumps of $`r'`$ at $`A`$, so $`r`$ has the jumps $`J_{\kappa,m}`$ at $`A`$. Together with Step 4, this proves item 1.

**Conclusion.** $`N`$ is open by Step 1, item 1 holds by Steps 4 and 5, and item 2 holds with the homomorphism $`\rho=r'\circ i\colon N\to\mathrm{GL}_n(k)`$, which is attached to $`P`$ via the inclusion by Step 3 and satisfies $`\rho(s)=r'(i(s))`$ by definition.

## Formalization

```lean
lemma IsWeakBaseChange.exists_attached_descent {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E n M M'} [Field E]
  [CMType E] [EmbeddedNumberField E] [Fintype n] {χ : QZChar Gal(Ω/E)} {f : _ → M → ℂ} {f' :
  Gf (QZChar.stepField χ) n → M' → ℂ} {S P P'} {r' : GalRep ℓ _ n} (hs : IsWeakBaseChange
  (QZChar.ideleChar χ) S f f') (hr' : Attached P' r') (he' : IsEigenform f' P') (he : IsEigenform f
  P) : let L := QZChar.stepField χ; let N := QZChar.ker (QZChar.symmetrise χ) ⊓ QZChar.ker χ
    let i : N →* _ := L.fixingSubgroupEquiv.toMonoidHom.comp (Subgroup.inclusion (id fun s h ↦
      (·.2 ⟨s, h.1⟩))); N.IsOpen ∧ (∀ {r : GalRep ℓ E n}, Attached P r → ∀ A, (IsFiniteTypeAt r' A →
    IsFiniteTypeAt r A) ∧ (∀ {κ} m, HasJumpsAt r' A (jumps κ.baseChange m) → HasJumpsAt r A
      (jumps κ m)) ∧ ∀ s, (r s.1).1.det = (r' (i s)).1.det ∧ ∀ Q, PolyKillsAt r' A (i s) Q →
      PolyKillsAt r A s Q) ∧ ∃ ρ : N →* _, Attached P ρ (·.1) ∧ ∀ s, ρ s = r' (i s) :=
```
