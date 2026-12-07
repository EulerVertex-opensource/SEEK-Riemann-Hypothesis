---
type: proposition
title: "The lifts at finite level"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 282-380 (running text of the manuscript)"
depends_on: []
uses_definitions: ["def_automorphic_data", "def_definite_weights", "def_denominator_constants", "def_final_level_on_y_m", "def_finite_level_lift_data", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j", "def_split_prime_pi_n", "def_twist_and_composite_lift", "def_weights_and_harish_chandra_parameters", "def_weil_representation_data"]
tags: ["grh-manuscript", "sec-spaces"]
---

The assertions established in this passage of the running text (`sections/spaces.tex, lines 282-380 (running text of the manuscript)`, under the heading “The lifts at finite level”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

If \(k'\) is upper block triangular and \(k\) is its
first \(j\) blocks, the label \(I_{j-1,j}\) is fixed.
Changing variables by \(k\) in the theta integral
therefore gives the scalar for the new block
\(\prod_w \omega_w^j\vartheta_w^j(\det k'_{jj})\).
Iteration gives the displayed level character
because the first block at a place of \(\mathfrak q\)
acts on forms on \(Y_0\) fixed by the maximal integral
subgroup there. In particular if a finite element
\(k_s\) on \(Y_m\) reduces to \(\diag(s,1,\ldots,1)\)
over the marked places and to \(1\) over \(\mathfrak q\),
then
\begin{equation}\label{eq:lift-equivariance}
\Theta_\vartheta(\rho(s)y)(g')=
(\Theta_\vartheta y)(g'k_s).
\end{equation}
All \(k_s\) can be chosen in the lattice stabilizer,
and different lifts with these residues give the
same action on the final level forms.

## Proof

*Transcribed verbatim: sections/spaces.tex, lines 282-380 (running text of the manuscript).*

\subsection{The lifts at finite level}

For \(1\le j\le m\), the \(j\)-th lift uses the pair
\(Y_{j-1},Y_j\), with the character and rank shifts above.
Let \(\mathfrak q\) be the square-free product of the
places in the support of \(\vartheta\), using just the
chosen member of each split pair. Set \(K_j(\vartheta)\)
to be the kernel of reduction at these places and the
marked places over \(g_0,g_1\) in the stabilizer of
\(Y_j\). The finite theta datum is the part of the
standard lattice vacuum on \(\operatorname{Hom}(Y_{j-1},Y_j)\)
with residue label
\[
I_{j-1,j}=\binom{1_{r+(j-1)t}}0
\]
at those places. At each real place the lift uses a
joint harmonic for the two ordered Harish-Chandra
parameters. In the source the coefficient is paired
with the dual parameter. Normalize each theta
integral over \(Y_{j-1}\) by \(\vol(K_{j-1}(\vartheta))^{-1}\).
The maps \(\Theta_\vartheta\) are the resulting composites.

The final level on \(Y_m\) is the kernel of reduction
over the marked places and the inverse image of the
upper block parabolic at \(\mathfrak q\), in blocks
of sizes \(r,t,\ldots,t\). Number the initial block \(0\).
The character at a block upper triangular matrix \(k\) at
\(\mathfrak q\) is
\[
\prod_{w\mid\mathfrak q}\prod_{l=1}^m\vartheta_w^l(\det k_{ll}).
\]
To check the equivariance, the lattice
vacuum in a self-dual finite frame is fixed by the
lattice isometries in the lattice realization of the
Weil representation. At a split residue place the
components of the vacuum are indexed by matrices in
the two lattice frames. This follows by projecting
onto the characters of the finite translation group
of the dual residue coordinates. The pairing with a
matrix \(D\) gives the character
\(A\mapsto\psi_w(\tr(AD))\) on that group.
An integral isometry acts on these components by the
contragredient action on these characters, hence the
residue action \(D\mapsto k'Dk^{-1}\) for
\(k\) on the source and \(k'\) on the target.
The additional scalar in this action is the quotient
of the two determinant characters of the pair.
The weight-one splitting character has trivial
finite unit part, so the scalar at edge \(j\) is
\(\prod_w \omega_w^j\vartheta_w^j(\det k'/\det k)\).

If \(k'\) is upper block triangular and \(k\) is its
first \(j\) blocks, the label \(I_{j-1,j}\) is fixed.
Changing variables by \(k\) in the theta integral
therefore gives the scalar for the new block
\(\prod_w \omega_w^j\vartheta_w^j(\det k'_{jj})\).
Iteration gives the displayed level character
because the first block at a place of \(\mathfrak q\)
acts on forms on \(Y_0\) fixed by the maximal integral
subgroup there. In particular if a finite element
\(k_s\) on \(Y_m\) reduces to \(\diag(s,1,\ldots,1)\)
over the marked places and to \(1\) over \(\mathfrak q\),
then
\begin{equation}\label{eq:lift-equivariance}
\Theta_\vartheta(\rho(s)y)(g')=
(\Theta_\vartheta y)(g'k_s).
\end{equation}
All \(k_s\) can be chosen in the lattice stabilizer,
and different lifts with these residues give the
same action on the final level forms.

For the weights in the definite calculation put
\(a_{v,1}=a\) on \(A\) and \(a_{v,1}=0\) elsewhere.
The number of columns of height \(k\) is
\(a_{v,k}=w_1(v)-(k+t+1)/2\). At heights
\(k<d'\equiv k\pmod{t+1}\) use
\(a_{v,d'}=h-(t+1)\); all other multiplicities
are zero. On \(X_j\) use the columns of height
strictly less than \(n_j\), and multiply the
polynomial weight by the determinant power
\(e_j(v)=n_{j-1}/2-w_j(v)\) if \(j\ge1\), with
\(e_0(v)=0\). In particular the \(X_0\) weight is
the one-row weight of the short columns.

For the restriction to \(Y_m\), set \(c(d')=h_2-(t+1)/2\)
when \(d'\ge k\) and \(d'\equiv k\pmod{t+1}\), and \(c(d')=0\)
otherwise. At each source height \(1\le d'<n_m\), retain \(c(d')\)
columns and shorten the rest by one box. The multiplicity at height
\(d'\) is \(c(d')+a_{v,d'+1}-c(d'+1)\) for \(1\le d'<\dim Y_m=n_m-1\).
The source has no columns of height \(n_m-1\), so the full-height
multiplicity on \(Y_m\) is zero. The determinant exponent remains
\(e_m(v)\), and the restriction uses the factor
\(\prod_v v(\overline{\pi_N})^{-q_v}\), where
\(q_v=e_m(v)+\sum_{1\le d'<n_m}(a_{v,d'}-c(d'))\)
is computed from the source columns. These weights specify the
final Weyl lattice at each finite embedding.
