---
type: lemma
title: "Finite adele evaluation at the support of a split tame character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_reads_at_2, grh_split_tame_char, grh_has_weight, grh_eval_places, grh_semilocal_field, grh_uniformizer_2, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.readsAt"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "67-69"
  statement_hash: "eed83fe0ddda"
  proof_hash: "dda1e481b243"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) over $`E`$ of weight $`\mu`$. Thus $`\mathfrak c`$ consists of a continuous circle-valued character $`\nu`$ of the norm-one adelic group, trivial on rational points, a family $`\psi=(\psi_w)_w`$ of complex-valued multiplicative characters of the residue fields at the finite places, and a nonempty finite set $`S`$ of finite places. It is required that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`\mu`$ with tame residue characters $`\psi`$, that $`\mu(v)>0`$ at every infinite place $`v`$, that $`\psi_w\ne 1`$ exactly when $`w\in S`$, and that $`\bar w\notin S`$ whenever $`w\in S`$, where $`\bar w`$ denotes the conjugate place.

For each finite place $`w`$, let $`E_w`$ be the completion and $`\mathcal O_w`$ its valuation ring. Put $`F_S=\prod_{w\in S}E_w`$, $`O_S=\prod_{w\in S}\mathcal O_w`$, and let $`\widehat{\mathcal O}_E`$ be the subring of the finite adele ring $`\mathbb A_{E,f}`$ consisting of adeles integral at every finite place. Let $`e_S`$ be the finite adele with component $`1`$ on $`S`$ and $`0`$ elsewhere. Then the coordinate evaluation ring homomorphism $`x\mapsto x_S`$, $`\mathbb A_{E,f}\to F_S`$, of evaluation at the places of $`S`$ [reads the components at](../definitions/grh_reads_at_2.md) the underlying set of $`S`$. Explicitly, $`S`$ is disjoint from its conjugate, and for every $`x\in\mathbb A_{E,f}`$,

```math
x_S\in O_S\quad\Longleftrightarrow\quad e_Sx\in\widehat{\mathcal O}_E.
```

Moreover, $`x\mapsto x_S`$ is continuous and admits a continuous additive homomorphism $`\sigma\colon F_S\to\mathbb A_{E,f}`$ satisfying

```math
(\sigma(y))_S=y\quad(y\in F_S),
\qquad
\sigma(x_S)=e_Sx\quad(x\in\mathbb A_{E,f}).
```

## Proof

We equip $`F_S`$ with the [semilocal field structure](../definitions/grh_semilocal_field.md) of the finite product. Each $`E_w`$ is a locally compact Polish field, so the product topology makes $`F_S`$ a locally compact Polish topological ring. On its Borel sets take the product of the additive Haar measures on $`E_w`$ normalized by $`\mathrm{vol}_w(\mathcal O_w)=1`$. This product is an additive Haar measure. The subring $`O_S`$ is compact and open as a finite product of compact open valuation rings, and its measure is the product of their measures, hence one. The tuple $`\varpi=(\varpi_w)_{w\in S}`$ of [local uniformizers](../definitions/grh_uniformizer_2.md) is a unit of $`F_S`$ lying in $`O_S`$. Each $`\varpi_w`$ has multiplicative valuation less than one, so $`\varpi_w^n\to0`$ for every $`w`$ and thus $`\varpi^n\to0`$ in $`F_S`$.

For the [valuation-pair condition](../definitions/grh_is_valuation_pair.md), let $`a,b\in F_S`$. At each $`w`$, the cyclic modules $`\mathcal O_w a_w`$ and $`\mathcal O_w b_w`$ are comparable because $`\mathcal O_w`$ is a valuation ring. Set $`e_w=0`$ if $`\mathcal O_w b_w\subseteq\mathcal O_w a_w`$, and $`e_w=1`$ otherwise. Then $`e=(e_w)_{w\in S}`$ is an idempotent of $`O_S`$, and the $`w`$-component of $`c=a-e(a-b)`$ generates the larger of the two modules. Thus $`a_w=r_wc_w`$ and $`b_w=s_wc_w`$ for some $`r_w,s_w\in\mathcal O_w`$. Assembling these coefficients gives $`a=rc`$ and $`b=sc`$ with $`r,s\in O_S`$, proving $`O_Sa+O_Sb\subseteq O_Sc`$.

By the definition of a split tame character, $`\bar w\notin S`$ for every $`w\in S`$, so $`S`$ is disjoint from its conjugate. Both $`x_S\in O_S`$ and $`e_Sx\in\widehat{\mathcal O}_E`$ say that $`x_w\in\mathcal O_w`$ for every $`w\in S`$, since $`e_Sx`$ has component $`x_w`$ at $`w\in S`$ and $`0\in\mathcal O_w`$ at $`w\notin S`$.

For each $`w\in S`$, the coordinate projection $`x\mapsto x_w\colon\mathbb A_{E,f}\to E_w`$ is continuous for the restricted-product topology: on each open chart $`\prod_{v\in T}E_v\times\prod_{v\notin T}\mathcal O_v`$ with $`T`$ a finite set of finite places containing $`w`$, it is the ordinary product projection and therefore continuous, and these open charts cover $`\mathbb A_{E,f}`$. Since $`F_S=\prod_{w\in S}E_w`$ carries the product topology, the evaluation map $`x\mapsto x_S=(x_w)_{w\in S}`$ is continuous because each of its coordinate projections is continuous.

For $`\sigma\colon F_S\to\mathbb A_{E,f}`$, take extension by zero, setting $`(\sigma(y))_w=y_w`$ for $`w\in S`$ and $`(\sigma(y))_w=0`$ for $`w\notin S`$. Because $`S`$ is finite and $`0\in\mathcal O_w`$ for every $`w\notin S`$, $`\sigma`$ factors through the open chart $`\prod_{w\in S}E_w\times\prod_{w\notin S}\mathcal O_w\hookrightarrow\mathbb A_{E,f}`$. Into this product (with the product topology), each coordinate of $`\sigma`$ is either a projection $`y\mapsto y_w`$ ($`w\in S`$) or the constant map $`0`$ ($`w\notin S`$), so the map is continuous; composing with the continuous inclusion into the restricted product shows that $`\sigma`$ is continuous. Additivity and the identities $`(\sigma(y))_S=y`$ and $`\sigma(x_S)=e_Sx`$ hold componentwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L67-L69)

```lean
lemma SplitTameChar.readsAt : ReadsAt 𝔠.S (evalPlaces 𝔠.S) :=
  ⟨by grind [star_notMem], by simp [mem_O_locProd, idem_mul_mem_Ô], by fun_prop, adeleOfLocal 𝔠.S,
  continuous_adeleOfLocal _, evalPlaces_adeleOfLocal _, adeleOfLocal_evalPlaces _⟩
```
