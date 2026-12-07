---
type: lemma
title: "Nonvanishing and holomorphic weight of the highest-vector polynomial in letters of a fixed sign"
status: draft
source:
  kind: note
depends_on: [grh_prod_mem_holomorphic_data, grh_staircase_harmonic_highest, grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_highest_vector, grh_poly_vector, grh_holomorphic_data, grh_fock_letters, grh_row_subst, grh_highest_poly, grh_letter_poly, grh_minor_2, grh_perm_array, grh_staircase_weight, grh_tableau_poly, grh_weyl_kernel, grh_fock_dual_pair_std, grh_is_hol_of_weight, grh_is_std_tableau_set, grh_pair_fock, grh_real_pair_weil, grh_row_pos, grh_to_poly, grh_weyl_eval, grh_decr_position]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "letterPoly_highestVector_holomorphic"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "84-92"
  statement_hash: "0b5e8e7344c0"
  proof_hash: "915ad76eb88e"
---

## Statement

Let $`I`$ and $`J`$ be finite sets, let $`s:I\to\mathbb Z^\times=\{1,-1\}`$, and let $`O:I\to\mathbb Z`$ be injective. Assume that $`O(a)<O(b)`$ whenever $`s(a)=1`$ and $`s(b)=-1`$. Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`\tau`$, of a complex embedding inducing $`\tau`$. Write $`\Phi`$ for the set of infinite places of $`E`$.

Let $`o:I\to\mathbb N`$ and $`l:I\to\mathbb Z`$. Assume that $`l(a)<l(b)`$ whenever $`s(a)=s(b)`$ and $`O(a)<O(b)`$, that the pointwise negative $`-l`$ is injective, and that for every $`a\in I`$,

```math
o(a)=\#\{b\in I:s(b)=s(a),\ s(a)l(a)<s(a)l(b)\}.
```

Fix $`c\in\{1,-1\}`$, a family $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$, and functions $`\gamma,w:\Phi\to\mathbb Z`$. Assume that for every $`\tau\in\Phi`$ and $`h\in\mathbb N`$,

```math
\#\{a\in I:s(a)=c\}<h\quad\Longrightarrow\quad \kappa(\tau,h)=0.
```

Put $`M=|J|`$ and let $`e:J\simeq\{j\in\mathbb N:j<M\}`$ be the fixed standard enumeration of $`J`$ by $`\{0,\dots,M-1\}`$. The construction below depends on this choice. Form the vector $`v^+_{\kappa,e}`$ of weight $`\kappa`$ using the integer parameter $`i\mapsto e(i)`$ at every place, with $`e(i)`$ viewed as an integer. This is the Weyl evaluation vector at the array whose $`(\tau,i,j)`$ entry is $`1`$ when $`j=\#\{i'\in J:e(i)<e(i')\}`$ and $`0`$ otherwise. Let $`Q`$ be the image of this vector under $`\mathrm{poly}^{s,c}_\kappa`$ for $`(s,o,c,\kappa)`$. Thus $`\mathrm{poly}^{s,c}_\kappa`$ first applies $`\mathrm{poly}_\kappa`$ and then substitutes

```math
y_{\tau,i,j}\longmapsto\sum_{\substack{a\in I\\s(a)=c,\ o(a)=j}}X_{\tau,i,a}
```

in the resulting polynomial. Here $`i\in J`$, $`j\in\mathbb N`$, and $`Q`$ is a complex polynomial in the variables indexed by $`\Phi\times J\times I`$.

For $`\eta\in\{1,-1\}`$ define $`k_\tau(\eta,h)=\kappa(\tau,h)`$ if $`\eta=c`$ and $`k_\tau(\eta,h)=0`$ otherwise. Define the weight $`u_\tau:I\to\mathbb Z`$ by

```math
u_\tau(a)=-w(\tau)+M\mathbf 1_{\{s(a)=-1\}}-s(a)\sum_{\substack{h\in\mathbb N\\o(a)<h<M}}k_\tau(s(a),h).
```

Then $`Q\ne 0`$, and its Fock vector $`v_Q=v(Q)`$ lies in $`\mathcal F^{\mathrm{hol}}(s,\mathbf 1_J,O,u,\gamma,w)`$. The sign on the coordinate $`(\tau,i,a)`$ is $`s(a)`$, so $`v_Q(x)=Q(\zeta(x))\exp(-\lVert x\rVert^2/2)`$, where $`\zeta(x)_{\tau,i,a}`$ is the conjugate of $`x_{\tau,i,a}`$ for $`s(a)=1`$ and is $`x_{\tau,i,a}`$ for $`s(a)=-1`$. The membership means that for every bounded complex-linear functional $`\Lambda`$ on $`\mathcal F_{s,\mathbf 1_J}`$ over $`E`$, the function $`g\mapsto\Lambda(\omega^{\infty,\mathrm{pair}}(\gamma,w)(g,1)v_Q)`$ on $`U(\mathrm{diag}s)^\Phi`$ is holomorphic for the order $`O`$, weight $`u`$, and auxiliary sign function $`\mathbf 1_I`$.

## Proof

For $`i\in J`$, put $`d(i)=\#\{i'\in J:e(i)<e(i')\}`$ and $`l'(i)=c\,e(i)`$. At each place $`\tau`$, let $`T_\tau`$ be the standard Fock dual pair of [Definition A.584](../definitions/grh_fock_dual_pair_std.md) with rows $`J`$, columns $`I`$, row signs $`\mathbf 1_J`$, column signs $`s`$, and standard parameters $`\gamma(\tau),-w(\tau)`$. Its overall sign is $`1`$, its integer shifts are $`\gamma(\tau)`$ and $`M-w(\tau)`$, and its variable indexing is the identity on $`J\times I`$.

Apply the result [Staircase products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md) with parameters $`l',l`$ and multiplicities $`k_\tau`$. The map $`l'`$ is injective because $`e`$ is a bijection and $`c=\pm1`$. The injectivity of $`-l`$ and the required formula for $`o`$ are hypotheses. If $`\#\{a\in I:s(a)=\eta\}<h<M`$, then $`k_\tau(\eta,h)=0`$ by the bound on $`\kappa`$ when $`\eta=c`$ and by the definition of $`k_\tau`$ otherwise. If $`M<h_++h_-`$, then the exponent of sign $`-c`$ among $`k_\tau(1,h_+)`$ and $`k_\tau(-1,h_-)`$ is zero. This gives both multiplicity conditions.

Since $`c\,l'(i)=e(i)`$, the decreasing position of $`c\,l'`$ at $`i`$ is $`d(i)`$. Only the sign-$`c`$ term contributes to the row-weight correction, so the row formula in the staircase theorem gives

```math
\nu_\tau(i)=\gamma(\tau)-\#\{a\in I:s(a)=-1\}
+c\sum_{\substack{h\in\mathbb N\\d(i)<h<M}}\kappa(\tau,h).
```

The column formula of the same theorem at $`\gamma'=-w(\tau)`$ gives

```math
-w(\tau)+M\mathbf 1_{\{s(a)=-1\}}
-s(a)\sum_{\substack{h\in\mathbb N\\o(a)<h<M}}k_\tau(s(a),h)=u_\tau(a).
```

The local theorem gives a nonzero polynomial that is harmonic for both actions and highest for parameters $`(l',-l)`$ and weights $`(\nu_\tau,u_\tau)`$. Thus it satisfies the joint-highest hypothesis of [Lemma A.257](grh_prod_mem_holomorphic_data.md). With only the sign-$`c`$ factors and with decreasing row position $`d`$, the polynomial in the single-place variables $`X_{i,a}`$ is

```math
P_\tau=\prod_{0\le h<M}
\left[\det\left(
\sum_{\substack{i\in J,\ a\in I\\d(i)=t,\ s(a)=c,\ o(a)=j}}X_{i,a}
\right)_{0\le t,j<h}\right]^{\kappa(\tau,h)}.
```

The determinant at $`h=0`$ is $`1`$, and the product is $`1`$ when $`M=0`$.

To identify $`Q`$, take independent universal arrays $`z,y`$ with rows $`(\tau,i)`$, $`i\in J`$, and columns indexed by $`\mathbb N`$. Write $`K(z,y)=f^+_\kappa(z^{\mathsf T}y)`$ for the blockwise [Weyl kernel polynomial](../definitions/grh_weyl_kernel.md). Order the rows of $`J`$ by $`e`$. For an $`h`$-element subset $`D\subseteq J`$, write $`z_{\tau,D,<h}`$ and $`y_{\tau,D,<h}`$ for the submatrices with those rows in that order and the first $`h`$ columns. The factor of the kernel at $`(\tau,h)`$ before exponentiation is

```math
\det\bigl((z_\tau^{\mathsf T}y_\tau)_{<h,<h}\bigr)
=\sum_{\substack{D\subseteq J\\|D|=h}}
\det(z_{\tau,D,<h})\det(y_{\tau,D,<h}).
```

Indeed, expand the determinant multilinearly in its rows, using $`(z_\tau^{\mathsf T}y_\tau)_{t,j}=\sum_{i\in J}z_{\tau,i,t}y_{\tau,i,j}`$. Terms with repeated row choices vanish. For each fixed set of distinct choices, the sum over permutations gives the determinant of the corresponding $`z`$ submatrix. At $`h=0`$ the formula gives $`1`$.

Multiplying these expansions with the prescribed exponents gives an integral linear combination of products of tableau minor products in $`z`$ and in $`y`$. By the [standard tableau spanning result](grh_is_std_tableau_set_epsilon.md), the chosen standard tableaux at each place span all such minor products over $`\mathbb Z`$. Thus, with $`p,q`$ indexing families of chosen tableaux and $`b_p,b_q`$ denoting their blockwise minor products, there are integers $`H_{pq}`$ such that

```math
K(z,y)=\sum_p\left(\sum_q H_{pq}b_q(z)\right)b_p(y).
```

The blockwise products are linearly independent over every commutative coefficient ring. In any relation, regard the variables from all but one place as coefficients and use the independence in that place from the definition of [standard tableau sets](../definitions/grh_is_std_tableau_set.md). Iterate over the places to obtain zero for every coefficient in the original relation. For an empty family of places, the sole product is $`1`$. The first coordinate extraction in the definition of the Gram matrix ([Definition A.34](../definitions/grh_to_poly.md)), in the variables $`y`$ over $`\mathbb Z[z]`$, therefore returns the unique coefficients $`\sum_q H_{pq}b_q(z)`$. The second extraction, in the variables $`z`$ over $`\mathbb Z`$, returns $`H_{pq}`$, so $`H_{pq}=G_{pq}`$.

Set $`Y_{\tau,i,t}=\mathbf 1_{\{d(i)=t\}}`$. Evaluating at $`z=Y`$ and extending scalars to $`\mathbb C`$ sends $`b_q(z)`$ to $`(v^+_{\kappa,e})_q`$. Comparing the resulting expansion with the defining formula for $`\mathrm{poly}_\kappa`$ gives

```math
K(Y,y)=\sum_p\left(\sum_q G_{pq}(v^+_{\kappa,e})_q\right)b_p(y)
=\mathrm{poly}_\kappa(v^+_{\kappa,e}).
```

In the kernel, the row substitution of [Definition A.33](../definitions/grh_row_subst.md) replaces entry $`(t,j)`$ at $`\tau`$ by $`\sum_{i\in J}Y_{\tau,i,t}y_{\tau,i,j}`$. The Fock letters substitution in the [letter substitution map for Weyl coordinates](../definitions/grh_letter_poly.md) sends this expression to

```math
\sum_{i\in J}Y_{\tau,i,t}\sum_{\substack{a\in I\\s(a)=c,\ o(a)=j}}X_{\tau,i,a}
=\sum_{\substack{i\in J,\ a\in I\\d(i)=t,\ s(a)=c,\ o(a)=j}}X_{\tau,i,a}.
```

Both substitutions are algebra homomorphisms and preserve the determinant products. Hence $`Q=\prod_{\tau\in\Phi}\iota_\tau(P_\tau)`$, where $`\iota_\tau`$ replaces $`X_{i,a}`$ by $`X_{\tau,i,a}`$.

Apply [Lemma A.257](grh_prod_mem_holomorphic_data.md) with order $`O`$, column parameter $`l`$ at every place, and twist functions $`\gamma,w`$. The order $`O`$ is injective and puts the positive signs first by assumption, and the hypothesis on $`l`$ gives compatibility with $`O`$ for columns of the same sign. The local joint-highest conditions and the product identity give the remaining hypotheses. The lemma yields $`Q\ne 0`$ and $`v_Q\in\mathcal F^{\mathrm{hol}}(s,\mathbf 1_J,O,u,\gamma,w)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L84-L92)

```lean
/-- Let the orders o, O be those of an injective parameter l, and κ have no column longer than
the number of signs c. The highest vector of weight κ, in the letters of sign c, is a
nonzero polynomial, holomorphic of weight `staircaseWeight`.

Known result: Harmonic highest vectors for (U(p,q), U(n)) give holomorphic vectors. -/
lemma letterPoly_highestVector_holomorphic {o} {l : n → ℤ} (hl : ∀ a b, s a = s b → O a < O b →
  l a < l b) (hi : (-l).Injective) (hO : ∀ a, o a = #{b | s b = s a ∧ s a * l a < s a * l b}) c {κ γ
  w} (hκ : ∀ τ i, card {a // s a = c} < i → κ τ i = 0) : let Q := letterPoly s o c κ (highestVector
    κ fun _ ↦ (equivFin n' ·)); Q ≠ 0 ∧ polyVector _ Q ∈ holomorphicData (E := E) s 1 O (fun τ ↦
    staircaseWeight n' s o (Pi.single c (κ τ)) (-w τ)) γ w := by
  apply prod_mem_holomorphicData ho (fun _ ↦ hl) (fun τ ↦ staircase_harmonic_highest (l' :=
    (c * equivFin n' ·)) hi ?_ hO _ (by aesop) ?_ (by tauto)) <;> fin_cases c <;> simp [letterPoly,
    highestVector, weylKernel, highestPoly, tableauPoly, minor, _root_.permArray, fockLetters,
    ite_and, sum_filter, rowSubst, apply_ite, Fin.val_inj, decrPosition, Injective]
```
