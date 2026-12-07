---
type: definition
title: "Local Matching of Function Families under Base Change"
status: draft
depends_on: [grh_is_local_retraction, grh_cocycles_split, grh_is_matching_pair_above, grh_local_level, grh_twisted_norm, grh_is_norm_root, grh_is_root_quotient]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLocalMatching"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "128-133"
  statement_hash: "b7b42c799af9"
  proof_hash: "cafa86b0352d"
uses_definitions: []
---

## Statement

Let $`E_1`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`E''`$ be a field with an $`E_1`$-algebra structure $`\iota`$ and a compatible CM type. Thus $`E''`$ is a CM number field with a chosen embedding $`\Phi''_w`$ inducing each infinite place $`w`$, and for every embedding $`\rho:E''\hookrightarrow\mathbb C`$ we have $`\rho=\Phi''_{w(\rho)}`$ if and only if $`\rho\circ\iota=\Phi_{v(\rho\circ\iota)}`$, where $`w(\rho)`$ and $`v(\rho\circ\iota)`$ are the infinite places induced by the indicated embeddings.

Let $`n'`$ be a finite matrix index set. Write $`H=G_f(E_1,n')`$ and $`H'=G_f(E'',n')`$, where $`G_f(B,n')`$ consists of invertible $`n'\times n'`$ matrices over the finite adeles $`\mathbb A_{B,f}`$ satisfying $`g^*g=I`$. Here $`g^*`$ is the transpose followed by the adelic involution induced by CM conjugation. Let $`b:H\to H'`$ be the entrywise base-change homomorphism induced by $`\iota`$. Fix a homomorphism $`\mu:\mathbb A_{E_1,f}^{\times}\to\mathbb C^{\times}`$ and a set $`Z`$ of finite places of $`E_1`$. Let $`S`$ be the set of finite places of $`E''`$ lying above places in $`Z\cup\overline Z`$, where the bar denotes CM conjugation.

Let $`G,G'`$ be groups, $`a:G\to H`$ and $`a':G'\to H'`$ group homomorphisms, and $`L\le G`$, $`L'\le G'`$ subgroups. Let $`J`$ be an index set, $`P\subseteq J`$, and let $`F_j:G\to\mathbb C`$ and $`F'_j:G'\to\mathbb C`$ be given for each $`j\in J`$.

We say that these data form a local matching for $`(\mu,Z)`$ if there exist an $`E_1`$-algebra automorphism $`\sigma`$ of $`E''`$ with $`\sigma\ne 1`$ and group homomorphisms $`r:H\to G`$ and $`r':H'\to G'`$ satisfying all the following conditions. Write $`\tau(k)={}^{\sigma}k`$ for the entrywise action of $`\sigma`$ on $`H'`$.

1. For every $`j\in J`$, $`F_j`$ is invariant under both left and right multiplication by $`L`$ and is nonzero on only finitely many cosets $`gL`$. Likewise, $`F'_j`$ is invariant under both left and right multiplication by $`L'`$ and is nonzero on only finitely many cosets $`g'L'`$.
2. Every $`a(g)`$ has identity component outside $`Z\cup\overline Z`$, and $`r(a(g))=g`$ for every $`g\in G`$. The kernel of $`r`$ consists exactly of the elements of $`H`$ with identity component at every place in $`Z`$. Every $`a'(g')`$ has identity component outside $`S\cup\overline S`$, and $`r'(a'(g'))=g'`$ for every $`g'\in G'`$. The kernel of $`r'`$ consists exactly of the elements of $`H'`$ with identity component at every place in $`S`$.
3. The set $`Z`$ is finite, and for every $`k\in H'`$ one has $`r'(\tau(k))\in L'`$ if and only if $`r'(k)\in L'`$.
4. Set $`M=(r')^{-1}(L')`$. Then $`b^{-1}(M)=r^{-1}(L)`$, and $`M`$ is open in $`H'`$ for the finite adelic topology.
5. There exists a subgroup $`K`$ of $`H'`$ with $`M\le K\le K_S`$. The [local level subgroup](grh_local_level.md) $`K_S`$ of $`H'`$ consists of the elements whose component at each $`w\in S`$ belongs to $`\mathrm{GL}_{n'}(\mathcal O_w)`$, where $`\mathcal O_w`$ is the ring of integers in the completion of $`E''`$ at $`w`$. For this same $`K`$, the cocycle-splitting condition below holds and, for every $`j\in P`$, the pair $`f=F_j\circ r`$, $`\varphi=F'_j\circ r'`$ satisfies the matching condition below.

For [cocycle splitting](grh_cocycles_split.md), put $`q=[E'':E_1]`$ and let $`u=e_S\in\mathbb A_{E'',f}`$ be the idempotent with component $`1`$ at each place in $`S`$ and $`0`$ elsewhere. Define the [twisted norm](grh_twisted_norm.md) $`\mathrm{N}_{\tau,q}(x)`$ as the ordered product of $`\tau^i(x)`$ for $`i=0,\ldots,q-1`$, with the empty product equal to the identity. For every $`s\in K`$ with $`\mathrm{N}_{\tau,q}(s)=1`$, there exists $`t\in K`$ such that, on underlying matrices,

```math
(1-u)t=(1-u)I,\qquad u\bigl(t^{-1}s\tau(t)\bigr)=uI.
```

For matching, put $`R=\mathbb A_{E'',f}`$, write $`\sigma_R`$ for the induced ring automorphism of $`R`$, and set $`D=\ker(\mu\circ N_{E''/E_1})`$ on the finite ideles of $`E''`$, where $`N_{E''/E_1}`$ is the finite idelic norm. First, $`\varphi(k^{-1}\delta\tau(k))=\varphi(\delta)`$ for every $`k\in K`$ and $`\delta\in H'`$. Second, for every polynomial $`Q\in R[X]`$ that occurs as the characteristic polynomial of an element of $`b(\mathrm{supp}f)\cup \mathrm{N}_{\tau,q}(\mathrm{supp}\varphi)`$ and is fixed by applying $`\sigma_R`$ to its coefficients, there exists $`z\in R[X]`$ such that $`z`$ is a [norm root](grh_is_norm_root.md) of $`Q`$ for the data $`(n',\sigma_R,q,u,D)`$, with the following property. For every $`\gamma,x\in H'`$ such that the characteristic polynomial of $`\gamma`$ is $`Q`$ and the underlying invertible matrix $`x_{\mathrm{GL}}`$ of $`x`$ is a [root quotient](grh_is_root_quotient.md) of $`u\cdot z`$ at $`\gamma`$, where $`u\cdot z`$ denotes scalar multiplication of the polynomial, both assertions hold:

- For every $`g\in H`$, if $`b(g)=\gamma`$ and $`\mathrm{N}_{\tau,q}(x)=\gamma`$, then $`f(g)=\varphi(x)`$.
- For every $`\delta\in H'`$, if $`\mathrm{N}_{\tau,q}(\delta)=\gamma`$ and $`\varphi(\delta)\ne 0`$, then $`x^{-1}\delta\in K`$.

Here each function support is its set of nonzero values' arguments.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L128-L133)

```lean
/-- Matching local data above a finite set Z: retracts G, G' of the adelic groups, compatible
levels L, L', and bi-invariant functions F_j, F'_j that form pairs for j ∈ P at a level
where σ-cocycles split. -/
def IsLocalMatching μ Z {G G' J} [Group G] [Group G'] a a' L L' P (F : J → G → ℂ) (F' : J → G' →
  ℂ) := ∃ σ ≠ (1 : Gal(E''/E₁)), ∃ r r', ((∀ j, IsBiInvariant L (F j) ∧ IsBiInvariant L' (F' j)) ∧
  IsLocalRetraction a r Z ∧ IsLocalRetraction a' r' (placesAbove _ Z) ∧ Z.Finite ∧ ∀ k, r' (galoisGf
  σ k) ∈ L' ↔ r' k ∈ L') ∧ let M := L'.comap r'; M.comap baseChangeGf = L.comap r ∧ M.IsOpen ∧
    ∃ K ∈ Set.Icc M (localLevel n' (placesAbove _ Z)), CocyclesSplit (finrank E₁ E'') (idem
    (placesAbove _ Z)) K (galoisGf σ) ∧ P ⊆ {j | IsMatchingPairAbove σ μ Z K (F j ∘ r) (F' j ∘ r')}
```
