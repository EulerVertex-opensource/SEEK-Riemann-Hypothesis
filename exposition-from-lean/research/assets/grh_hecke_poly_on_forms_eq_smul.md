---
type: lemma
title: "Scalar action of the Hecke polynomial on a spherical form"
status: draft
source:
  kind: note
depends_on: [grh_mem_spherical_at, grh_hecke_poly_op_eq_sum, grh_map_hecke_poly_op]
uses_definitions: [grh_is_spherical_with, grh_hecke_poly_on_forms, grh_cm_type_2, grh_aux_pair_2, grh_form_v, grh_hecke_poly_op, grh_aux_pair_lifts, grh_hecke_split, grh_supported_on, grh_spherical_at]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.heckePolyOnForms_eq_smul"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "173-175"
  statement_hash: "8dff38cf9202"
  proof_hash: "692c39e893af"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place, let $`r,n`$ be finite types, and let $`O:\mathcal{AP}(E,r,n)`$. Let $`w`$ be a finite place of $`E`$ such that $`\overline w\ne w`$ and $`w\notin \Sigma_O\cup\overline{\Sigma_O}`$, where $`\Sigma_O`$ is the set of chosen and twist places of $`O`$ and $`\overline{\Sigma_O}`$ is its conjugate. Write $`V=\mathcal F_V(O)`$ for the complex space of algebraic forms on the standard definite Hermitian space $`I_n`$ of weight $`(\kappa_O,e_O)`$ that transform under the auxiliary level subgroup of $`O`$ by the pullback of $`\bar\chi_O`$ along reduction, and write $`\iota(y)`$ for the underlying function of $`y\in V`$.

For $`y\in V`$ and any function $`p:\mathbb C\to\mathbb C`$, suppose that $`\iota(y)`$ belongs to the space $`W^{K_w}`$ of vectors spherical at $`w`$ for the right regular representation and that, for every $`T\in\mathbb C`$,

```math
\mathcal H_{\mathrm{split}}(\rho,w,T)\,\iota(y)=p(T)\,\iota(y),
```

where $`\rho`$ is the right regular representation, acting by $`(\rho(g)f)(a)=f(ag)`$, and the split-place operator is taken at $`w`$, where $`\overline w\ne w`$. Then, for every $`X\in\mathbb C`$,

```math
H_{O,w}(X)(y)=p(X)\,y,
```

where $`H_{O,w}`$ is the Hecke polynomial operator on auxiliary-pair forms, defined using $`\overline w\ne w`$ and the stated exclusion of $`w`$ from the conjugation closure. No nonzero hypothesis on $`y`$ and no polynomial hypothesis on $`p`$ are imposed.

## Proof

Use the function space $`W=\mathrm{Fun}(G_f,C_{\kappa_O})`$ of the companion entry [Scalar action of the Hecke polynomial on a spherical form](grh_hecke_poly_on_forms_eq_smul.md), with pointwise complex operations and right regular action $`\rho`$. Here $`G_f=U(I_n)(\mathbb A_{E,f})`$ and $`C_{\kappa_O}`$ is the coefficient space of the underlying functions of forms in $`V`$ ([Definition A.411](../definitions/grh_form_v.md)).

Fix $`y,p`$ satisfying the hypotheses and $`X\in\mathbb C`$. Let $`A`$ be the ambient space of algebraic forms on $`I_n`$ of weight $`(\kappa_O,e_O)`$ with right-translation action $`\pi`$. Write $`s\colon V\hookrightarrow A`$ and $`j\colon A\hookrightarrow W`$ for the complex-linear inclusions. Put $`v=s(y)`$, so $`j(v)=\iota(y)`$. The chosen and twist families of $`O`$ give an injective, conjugate-disjoint level-places datum $`\mathsf P_O`$ with $`\mathrm{places}(\mathsf P_O)=\Sigma_O`$ ([Definition A.409](../definitions/grh_aux_pair_2.md)). Let $`H`$ be the auxiliary residue-level subgroup. The level group is $`K_O=\mathrm{red}^{-1}(H)`$ and the level character of $`y`$ is the pullback of the monoid character $`\bar\chi_O`$ ([Definition A.416](../definitions/grh_hecke_poly_on_forms.md)). Since $`w\notin\Sigma_O\cup\overline{\Sigma_O}`$, the lemma [Level forms are spherical outside the level places and their conjugates](grh_mem_spherical_at.md) shows that $`v`$ is fixed by $`K_w`$. The sphericality hypothesis with prescribed action $`p`$ ([Definition A.291](../definitions/grh_is_spherical_with.md)) gives $`j(v)\in W^{K_w}`$.

For a representation $`\tau`$, let $`P_\tau(Z)`$ be the ambient Hecke polynomial at $`w`$ and let $`h_w`$ denote the condition $`\bar w\ne w`$. Write $`K_{\mathrm{loc}}=\mathrm{GL}_n(\mathcal O_w)`$ and $`\iota_w=\iota^{\mathrm{spl}}(h_w)\colon\mathrm{GL}_n(E_w)\to G_f`$ for the split embedding. In degree $`i`$, the ambient polynomial ([Hecke polynomial as an operator at a split finite place](../definitions/grh_hecke_poly_op.md)) and the split polynomial ([Definitions A.285](../definitions/grh_hecke_split.md) and [A.419](../definitions/grh_aux_pair_lifts.md)) both use a sum over $`\mathrm{GL}_n(E_w)/K_{\mathrm{loc}}`$, with terms given by $`\tau`$ through $`\iota_w`$ and weighted by the indicator of the same basic double coset $`D_{w,i}=K_{\mathrm{loc}}\varpi^{(i)}K_{\mathrm{loc}}`$. The double coset is compact because $`K_{\mathrm{loc}}`$ is compact. Its image in the coset space is finite because $`K_{\mathrm{loc}}`$ is open and the coset space is discrete. Replacing a representative $`g`$ by $`gk`$ with $`k\in K_{\mathrm{loc}}`$ preserves the indicator. The element $`\iota_w(k)`$ is integral and has identity components away from $`w,\bar w`$, so it belongs to the adelic subgroup $`K_w`$ ([Definition A.286](../definitions/grh_spherical_at.md)). For a $`K_w`$-fixed vector $`u`$,

```math
\tau(\iota_w(gk))u=\tau(\iota_w(g))u.
```

The ambient and split coefficient sums therefore agree on $`v`$ for $`\pi`$ and on $`j(v)`$ for $`\rho`$.

Both polynomials sum over $`0\le i\le N`$, where $`N=|n|`$, with weights $`(-X)^i q_w^{\binom{i}{2}}`$. By the defining restriction to $`V`$ ([Definition A.416](../definitions/grh_hecke_poly_on_forms.md)) and the split polynomial formula, respectively, we obtain

```math
s\bigl(H_{O,w}(X)(y)\bigr)=P_\pi(X)v,
\qquad
P_\rho(X)j(v)=\mathcal H_{\mathrm{split}}(\rho,w,X)\,\iota(y).
```

For every $`g,a\in G_f`$, right translation gives

```math
[j(\pi(g)v)](a)=v(ag)=[\rho(g)j(v)](a).
```

This gives equivariance on the subgroup supported at $`\{w\}`$, whose elements have identity components outside $`\{w,\bar w\}`$ (see [Subgroup of finite adelic unitary elements supported on a set of places and its conjugate](../definitions/grh_supported_on.md)). Since $`j`$ is complex-linear, the lemma [Semilinear maps intertwine the Hecke polynomial operator at a split place](grh_map_hecke_poly_op.md) applies with $`L=j`$ and $`\sigma=\mathrm{id}_{\mathbb C}`$. It gives

```math
j(P_\pi(X)v)=P_\rho(X)j(v).
```

Combining these identities with the hypothesis at $`T=X`$ gives

```math
\iota\bigl(H_{O,w}(X)(y)\bigr)
=\mathcal H_{\mathrm{split}}(\rho,w,X)\,\iota(y)
=p(X)\,\iota(y)
=\iota\bigl(p(X)y\bigr).
```

The last equality uses complex linearity of $`\iota=j\circ s`$. Injectivity of the two inclusions gives $`H_{O,w}(X)(y)=p(X)y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L173-L175)

```lean
lemma heckePolyOnForms_eq_smul {y p} (h : IsSphericalWith (rightRegular ..) hw p y.1.1) X :
  O.heckePolyOnForms hw hS X y = p X • y := Subtype.ext
  (Subtype.ext ((map_heckePolyOp (Submodule.subtype _) _).trans (h.2 X)))
```
