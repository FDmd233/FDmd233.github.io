# Partially solved

This index records the cases for which the project manuscripts give an answer to the question as posed. *Partially solved* describes the scope claimed in those manuscripts. Each entry states the hypothesis under which the manuscript answers the corresponding part of Litt’s question.

## Problem 1. Denominators of ordinary differential equations

**Zero-initial Painlevé II.** For each rational parameter $A$, let $y_A$ be the unique power series satisfying

```math
y_A''=2y_A^3+t y_A+A,\qquad y_A(0)=y_A'(0)=0.
```

The manuscript gives the following classification.

| Parameter | Solution | Denominators |
| --- | --- | --- |
| $A\in3\mathbb Z$ | Rational and regular at the origin | Supported on finitely many primes |
| $A\in\mathbb Q\setminus3\mathbb Z$ | Transcendental | For a positive-density set of primes $p$, a denominator occurs by degree $p+1$ |

Here is how the denominator estimate answers the finite-window question. Write $M_p/p\to\infty$. Eventually $M_p\ge p+1$, so in the second row infinitely many primes already fail the integrality test within that window. In the first row, expansion of a rational function regular at zero gives integral coefficients outside a fixed finite set of primes. Thus the finite-denominator and superlinear-window implications both hold for this initial-value family. The rational solutions at integral parameters have a classical description. The manuscript’s arithmetic contribution is the first-obstruction polynomial and the resulting prime progressions. [Proof and prior work](https://github.com/FDmd233/litt-problem-1/blob/main/paper/main.tex) · [Exact coefficient checks](https://github.com/FDmd233/litt-problem-1/blob/main/verification/verify_pii_obstruction.py)

## Problem 7. Integral characters on virtually abelian components

Fix the rank and an irreducible component on which every semisimple representation has virtually abelian image. Over a single number field depending on the component, characters of actual determinant-one integral matrices are Zariski dense. This includes all components for a finitely generated virtually abelian group. [Theorem and proof](results/litt-7-virtually-abelian.md) · [Original question](https://www.problemsilike.com/7)

## Problem 10. Minimum rank for triangularizable representations

Let the genus be $g\ge2$ and allow any number of punctures. Among infinite-image triangularizable representations whose actual conjugacy class has finite mapping class group orbit, the minimum rank is $2g-1$. If all composition factors equal one finite character, the minimum is $2g+1$. The argument treats the mixed boundary cohomology directly. The unrestricted and semisimple minima are outside this calculation. [Construction, lower bound and prior work](results/litt-10-triangularizable.md) · [Original question](https://www.problemsilike.com/10)

## Problem 13. Exceptional convolution Tannaka groups

Litt asks for a subvariety $X$ of an abelian variety whose intersection complex has a prescribed simple Tannaka group. Two preprints give constructions for two of the four requested types.

| Group and representation | Subvariety | Proof |
| --- | --- | --- |
| $G_2$, dimension 7 | Normal theta surface in the Prym threefold of a shifted cyclic triple cover of an elliptic curve | [Manuscript, including specialization](https://github.com/FDmd233/litt-problem-13-g2/blob/main/Litt_Problem_13_G2_complete.tex) |
| $F_4$, dimension 26 | Image of the Fano surface of a smooth cubic threefold with a marked Eckardt point in an abelian fourfold | [Manuscript](https://github.com/FDmd233/litt-problem-13-f4/blob/main/Litt_Problem_13_F4.tex) · [Albert Hessian calculation](https://github.com/FDmd233/litt-problem-13-f4/blob/main/verification/verify_albert_hessian.py) |

Both manuscripts identify the full convolution Tannaka pair. The finite Hessian computation checks one lemma in the second construction. The other requested types are $E_7$ and $E_8$. [Original question and discussion](https://www.problemsilike.com/13)

[Principally polarized realizations](https://github.com/FDmd233/litt-problem-13-f4/tree/main/supplements/principal-isogeny). The supplement transfers the same full Tannaka pairs to principally polarized abelian varieties. The G₂ image is nonnormal and has numerical class three times the principal polarization; it is not a principal theta divisor.

## Problem 15. Propagation of geometric origin

The archived research argument treats local systems on the total space of a smooth proper family with connected fibres over a smooth connected complex algebraic base. On the specified source fibre, the hypothesis is a tensor subquotient of first cohomology of abelian schemes after a finite étale cover of a dense open set. The argument propagates geometric origin to every target fibre, with no rank or tensor-weight bound in this class. Section L15-05o gives the proper-family extension of L15-05n. External review is pending. [Proof and dependencies, in Chinese](results/litt-15-abelian-tensor.zh.md) · [Original question](https://www.problemsilike.com/15)

## Related research drafts

The following drafts are not counted as solved cases in this index. The arbitrary-order Liouvillian manuscript concerns the finite-denominator implication at an ordinary rational initial jet, and does not prove the superlinear-window assertion. [Liouvillian manuscript](https://github.com/FDmd233/litt-problem-1/blob/main/liouvillian/main.tex)

The balanced cyclic draft studies the superlinear-window question for a specified family and ordinary centre. Its hypotheses and verification status are stated in the [balanced cyclic research notes](https://github.com/FDmd233/litt-problem-1/tree/main/research/balanced-cyclic).
