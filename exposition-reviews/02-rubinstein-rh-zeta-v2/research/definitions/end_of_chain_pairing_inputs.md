---
type: definition
definition_kind: assumption
title: "Assumption (inputs for the pairing at the end of the chain)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The pairing at the end of the chain', pp. 81–83"
tags: [part-iii, size, assumption, quoted]
---

# Assumption (inputs for the pairing at the end of the chain)

*Setting and notation*, transcribed from the source (§III.4, "The pairing at the end of the chain", pp. 81–82). The Gaussian norms and the spaces $W_\nu$ of polynomials with column degrees $\nu$ (invariant under adding an earlier column to a later one) are those of §III.4, "Where the bound for the polynomial comes from"; $p_\mu$ is the product of leading minors of the same section; $\mathcal T$ is the level of Part II, §6.7.

*This passage is conditional: the form of the last map, its level factor and the form of the final functional are inputs from the source, marked below.* Here the rank decreases from $\Psi=\psi+1$ to $\psi$, with $\psi\ge1$. The last map of the chain goes from polynomials of weight $\lambda$ on $\Psi$ by $\Psi$ matrices (the space $W_{\lambda'}$, in the notation $W_\nu$ above) to polynomials of weight $\sigma$ on $\psi$ by $\psi$ matrices (the space $W_{\sigma'}$); $\mathcal T$ is the level of Part II, §6.7. We give the calculation at one place. Let $\lambda_1\ge\cdots\ge\lambda_\Psi$ and $\sigma_1\ge\cdots\ge\sigma_\psi$ be the integer weights, with $\lambda_i\ge\sigma_i\ge\lambda_{i+1}$ and $\lambda_\Psi=\sigma_\psi$. Subtract their common last entry to get polynomial degrees $\lambda'_i,\sigma'_i$. In the polynomial spaces used above, divide each Gaussian norm by the Gaussian norm of the corresponding highest polynomial, $p_{\lambda'}$ or $p_{\sigma'}$. Set
$$
a_i=\sigma_i-\lambda_{i+1},\quad b_i=\lambda_i-\sigma_i,\quad
d_0=\sum_{i=1}^\psi a_i,\quad
\ell=\sum_{i=1}^\Psi\lambda_i-\sum_{i=1}^\psi\sigma_i=\lambda_1-d_0 . \tag{III.72}
$$
 The exponent $\ell$ uses the original integer weights.


Write the matrix of variables as its first $\psi$ rows and a last row $(z_1,\ldots,z_\psi)$, omitting its last column, whose degree is zero. Let $C$ extract the coefficient of $z_1^{b_1}\cdots z_\psi^{b_\psi}$ and project it orthogonally on the target weight space. Let $D_i$ be the upper left $i$ by $i$ minor and let $D_i'$ be that minor with row $i$ replaced by the last row. Put
$$
\xi=\prod_{i=1}^\psi D_i^{a_i}(D_i')^{b_i},\qquad
\kappa=\frac{\|\xi\|_G^2}{\|p_{\lambda'}\|_G^2}. \tag{III.73}
$$
 Then $C\xi=p_{\sigma'}$. Indeed the exponent $b_\psi$ forces every factor $D'_\psi$ to use $z_\psi$. Descending induction forces each $D'_i$ to contribute $z_iD_{i-1}$, with $D_0=1$. The remaining product is $p_{\sigma'}$.

The next identity is needed for the norm of $C$: $C^*p_{\sigma'}=\xi/\kappa$. The operator $C$ commutes with unitary substitutions on the first $\psi$ rows, as does its adjoint. Such an intertwiner also commutes with complex invertible row substitutions: differentiate on the unitary group and take complex linear combinations, since skew-Hermitian matrices span all matrices over $\mathbb C$. Thus $C^*p_{\sigma'}$ has row degrees $\sigma'_i$ in the first $\psi$ rows and is invariant under adding an earlier row to a later one among them. (Rows are meant here, where the definition of $W_\nu$ used columns: this step uses that $p_{\sigma'}$ has row degrees $\sigma'_i$ and is unchanged when an earlier row is added to a later one, as well as the corresponding properties for columns.) There is at most one such polynomial up to scalar in the weight space of the domain. Indeed, where the leading minors are nonzero, these row operations and the allowed column operations reduce the upper $\psi$ by $\psi$ matrix to a diagonal matrix. On this slice row and column degrees force a single monomial, $\prod_i X_{ii}^{\sigma'_i}z_i^{b_i}$. Polynomial identity extends uniqueness to all matrices. The polynomial $\xi$ has these properties, and pairing with $\xi$ gives the asserted scalar. The unitary row translates of $p_{\sigma'}$ span the target. To see this, any nonzero invariant orthogonal complement would contain a vector of lexicographically largest row degree among its diagonal torus weights. Adding an earlier row to a later one fixes this vector, since every nonconstant term of the substitution raises that weight. Reduction to a diagonal matrix as above now identifies this vector with a multiple of $p_{\sigma'}$. It could not lie in the complement. It follows by equivariance that $CC^*=I/\kappa$ on the target.

*The integral normalisation is an input from the source.* There the map is $\vartheta\kappa C$ (Lean: `brStd`, with the constant `brConst`), where $\vartheta$ is the following nonzero integer. For each $i\le\psi$ take all integers $v$ from $\lambda_{i+1}$ to $\min(\lambda_i,\lambda_{i+1}+d_0)$, omitting $\sigma_i$. Multiply $v-i-(\sigma_j-j)$ over these $i,v$ and over $1\le j\le\psi$. Interlacing gives $v-i>\sigma_j-j$ for $i<j$ and the reverse inequality for $i>j$. The omission excludes zero when $i=j$. Put $\Gamma=\lambda_1-\lambda_\Psi+\Psi$ and $d_1=\sum_{i=1}^\psi\min(\lambda_i-\lambda_{i+1},d_0)$. Each factor has absolute value at most $\Gamma$ and there are $\psi d_1$ of them. What the source shows to be integral is the transposed map $\vartheta\kappa C^*$ (Lean: `BranchMap`); the map $\vartheta\kappa C$ itself can have denominators. A map and its adjoint have the same norm, so the statements about norms here are not affected. By $CC^*=I/\kappa$, the squared norm of either map is $\vartheta^2\kappa$.

*The assumptions.* Taken from the source (Lean `brStd`, `brConst`, `brAt`, `BranchMap`, `sum_pair_le`), not proved in the paper:

- the last map of the chain is $\vartheta\kappa C$ (and the source shows the transposed map $\vartheta\kappa C^*$ integral), with $C$ the coefficient extraction of $z_1^{b_1}\cdots z_\psi^{b_\psi}$ projected on the target weight space;
- at level $\mathcal T$ the map has the additional scalar $\varpi^{-\ell}$ with $|\varpi|^2=\mathcal T$;
- the final functional pairs the images with the target by a weighted sum over lattice classes with reciprocal stabilizer orders as weights;
- the two weights interlace with a common last entry.
