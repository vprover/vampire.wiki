# Praise for Vampire

If you use Vampire in your software and want to credit us, that's great! In an academic context you can cite either [*First-Order Theorem Proving and Vampire*](https://doi.org/10.1007/978-3-642-39799-8_1) or [*The Vampire Diary*](https://doi.org/10.1007/978-3-031-98682-6_4) (or both!). On the web please link to GitHub, and, if you like, use our logos ([square](https://vprover.github.io/img/vampire_logo.svg), [full](https://vprover.github.io/img/vampire_full_logo.svg)).

Below are some testimonials, approximately by date.

## Iltis: Learning Formal Foundations of Computer Science Online

[Iltis](https://iltis.rub.de/) is an interactive, web-based system for learning the formal foundations of computer science, including first-order logic. For modelling and equivalence-transformation exercises in first-order logic (example exercise: [modelling using first-order logic](https://iltis.rub.de/Logic-for-CS/#10/01-Exercises/00-FOLModelling/11-FOCreateFormulaMillisoft)), Iltis uses Vampire to check whether formulas submitted by students are correct.

Vampire has been able to determine correctness very quickly for every formula Iltis has encountered so far (approximately 126,000 submissions). Moreover, for more than 97% of the incorrect submissions, Vampire can construct a counterexample that illustrates how the submitted formula differs from the property it is intended to model. Further details can be found in this [arXiv paper](https://arxiv.org/abs/2602.19673).

## Equational Theories

Vampire [can prove](https://arxiv.org/abs/2508.15856) all (true) implications of the [Equational Theories Project](https://teorth.github.io/equational_theories/) and refute "the vast majority" of those which do not hold.

## Implicational Logic

Vampire [used to show that candidates are not single axioms](https://fitelson.org/jar_saturation.pdf) for implicational logic by saturation (!).

>We revisit a longstanding question about the shortest single axioms
for positive implicational logic. Meredith discovered several 17-symbol
single axioms and asked whether shorter ones exist. Later work reduced
the problem to four candidate formulas of length 15. Using the automated theorem prover Vampire, we compute saturated clause sets that
yield countermodels showing that three of these candidates are not single
axioms. This demonstrates the effectiveness of saturation-based reasoning
for such problems, which have traditionally been studied via finite model
searches.