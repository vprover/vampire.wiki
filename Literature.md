Ancient:
- Stickel M.E. (1985) Automated deduction by theory resolution.  _J. Autom. Reasoning_ (Martin SKIMMED)

Spass+T:
- Prevosto V., Waldmann U. (2006), SPASS+T, Sutcliffe G., Schmidt R., Schulz S., _Proceedings of the FLoC'06 Workshop on Empirically Successful Computerized Reasoning_ (PRINTED Martin)
- Zimmer S. (2007), Intelligent Combination of a First Order Theorem Prover and SMT Procedures, _MSc thesis, Saarland University (Saarbruecken, Germany). _

Melia:
- Peter Baumgartner, Alexander Fuchs, Cesare Tinelli (2008), ME(LIA) - Model Evolution with Linear Integer Arithmetic Constraints. _LPAR : 258-273_ (PRINTED Giles)
- Baumgartner P., Tinelli C. (2011), Model Evolution with Equality Modulo Built-in Theories, _CADE_ (PRINTED Giles)
 - Peter Baumgartner and Uwe Waldmann (2011), A Combined Superposition and Model Evolution Calculus,  _J. Autom. Reasoning_
  - [slides from previous paper](http://users.rsise.anu.edu.au/baumgart/public_html/slides/MESUP-CADE-22.pdf)

Princess:
- Rümmer P. (2008), A Constraint Sequent Calculus for First-Order Logic with Linear Integer Arithmetic, _LPAR_ (PRINTED Martin)
- Rümmer P. (2012), E-Matching with Free Variables, _LPAR_ (PRINTED Martin)

Hiearchical Superposition (impl. Beagle):
- Bachmair, L., Ganzinger, H., Waldmann, U. (1994), Refutational theorem proving for hierarchic first-order theories. _Appl. Algebra Eng. Commun. Comput_ (PRINTED Martin)
- Baumgartner P., Waldmann U. (2013), Hierarchic Superposition With Weak Abstraction, _CADE_ (PRINTED Martin)
[There is also a TR](http://domino.mpi-inf.mpg.de/internet/reports.nsf/NumberView/2013-RG1-002) 
 - [There are these slides](http://users.cecs.anu.edu.au/~baumgart/slides/dagstuhl-deduction-2013.pdf)
- Baumgartner, P., Waldmann, U. (2013), Hierarchic superposition: Completeness without compactness. _MACIS_
(PRINTED Martin)

- Kruglov, E. (2013) Superposition Modulo Theory; _dissertation_

"On the other hand the hierarchic approach cannot be easily extended to deal simultaneously with several different theories outside the free part in a straight forward way as it is the case for SMT based procedures using the Nelson-Oppen method, even if queries are ground. Here further research is needed."
- Althaus, E., Kruglov, E.,Weidenbach, C. (2009), Superposition modulo linear arithmetic SUP(LA). _FroCoS_
- Kruglov, E., Weidenbach, C. (2012), Superposition decides the first-order logic fragment over ground theories. _Mathematics in Computer Science_ 

Hierarchic Reasoning in Local Theory Extensions
- Viorica Sofronie-Stokkermans.(2005) Hierarchic reasoning in local theory extensions. _CADE_
- Carsten Ihlemann, Swen Jacobs, and Viorica Sofronie-Stokkermans. (2008) On local reasoning in verification. _TACAS_
- Carsten Ihlemann and Viorica Sofronie-Stokkermans. (2010) On hierarchical reasoning in combinations of theories. _IJCAR_


Further first order + arithmetic (either are incomplete; do not accept free BG-sorted operators at all?):
- Korovin, K., Voronkov, A. (2007) Integrating linear arithmetic into superposition calculus. _CSL_ (PRINTED Giles)
- Ganzinger, H., Korovin, K. (2006) Theory instantiation, _LPAR_ (DOWNLOADED Giles)

SMT (general):
- Nieuwenhuis, R. and Oliveras, A. and Tinelli, C. (2006), Solving SAT and SAT Modulo Theories: from an Abstract Davis-Putnam-Logemann-Loveland Procedure to DPLL(T)  _J. ACM_
- Roberto Sebastiani. (2007) Lazy satisability modulo theories. _JSAT_
- Clark Barrett, Roberto Sebastiani, Sanjit A. Seshia, and Cesare Tinelli. (2009) Satisfiability modulo theories. _In Handbook of SAT._ (read Martin)

different equality sharing methods in SMT
- Leonardo Mendonça de Moura and Nikolaj Bjørner. (2008) Model-based theory combination. _Electr. Notes Theor. Comput. Sci_ (PRINTED Martin)

SMT with `heuristic instantiation' (E-matching?):
- DAVID DETLEFS, GREG NELSON, AND JAMES B. SAXE (2005) Simplify: A Theorem Prover for Program Checking, _J. ACM_
- Michał Moskal, et al. (2006) Fast Quantifier Reasoning With Lazy Proof Explication _(TR)_

- Ge, Y., Barrett, C.W., Tinelli, C. (2007), Solving quantified verification conditions using satisfiability modulo theories. _CADE_ (PRINTED Martin) -- there is also a journal version from 2009
- de Moura, L., Bjørner, N.S. (2007) Efficient E-matching for SMT solvers. _CADE_ (PRINTED Martin)
- Ge, Y., de Moura, L. (2009) Complete Instantiation for Quantified Formulas in Satisfiabiliby Modulo Theories. _CAV_ (PRINTED Martin)
- (the above is inspired by) Aaron R. Bradley, Zohar Manna, and Henny B. Sipma (2006) What’s Decidable About Arrays? _VMCAI_


SMT + FO on top:
- L. M. de Moura and N. Bjørner. (2008) Engineering DPLL(T) + saturation. _IJCAR_ (PRINTED Martin)
- A. Armando, M. P. Bonacina, S. Ranise, and S. Schulz. (2009) New results on rewrite-based satisfiability procedures (maybe rather not) _ACM Trans. Comput. Log._

- M. P. Bonacina, C. Lynch, and L. M. de Moura. (2009) On deciding satisfiability by DPLL(\Gamma+T) and unsound theorem proving. _CADE_
- M. P. Bonacina, C. Lynch, and L. M. de Moura. (2011) On deciding satisfiability by theorem proving with speculative inferences (We describe a theorem-proving method that tightly integrates superposition-based inference system and SMT solver) _ J. Autom. Reasoning_ (PRINTED Martin) 

(CVC4)
- Andrew Reynolds, Cesare Tinelli, Leonardo de Moura (2014), Finding Conflicting Instances of Formulas in SMT _FMCAD_ (PRINTED Martin)

Some finiteness restriction:
- in Hiearchical:
Peter Baumgartner and Joshua Bax and Uwe Waldmann (2014), Finite Quantification in Hierarchic Theorem Proving, _IJCAR_
- in SMT (CVC4):
Andrew Reynolds, Cesare Tinelli, Amit Goel, Sava Krstic (2013), Finite Model Finding in SMT, _CAV_
Reynolds, A., Tinelli, C., Goel, A., Krsti´c, S., Deters,M., Barrett, C. (2013) Quantifier instantiation techniques for finite model finding in SMT. _CADE_

Congruence closure:
- Greg Nelson, Derek C. Oppen (1980) Fast Decision Procedures Based on Congruence Closure. _J. ACM_ (PRINTED Martin)
- Jean H. Gallier, Paliath Narendran, David A. Plaisted, Stan Raatz, Wayne Snyder (1993) An Algorithm for Finding Canonical Sets of Ground Rewrite Rules in Polynomial Time. _J. ACM_ (PRINTED Martin)
- Wayne Snyder (1993) A Fast Algorithm for Generating Reduced Ground Rewriting Systems from a Set of Ground Equations. _J. Symb. Comput._ (PRINTED Martin)
- Deepak Kapur (1997) Shostak's Congruence Closure as Completion. _RTA_ (PRINTED Giles)
- Robert Nieuwenhuis , Albert Oliveras (2006) Fast Congruence Closure and Extensions, _Inf. Comput._ (PRINTED Martin)
- Natarajan Shankar , Harald Rueß (2002) Combining Shostak Theories (PRINTED Giles)
- Robert Nieuwenhuis , Albert Oliveras (2005) Proof-Producing Congruence Closure