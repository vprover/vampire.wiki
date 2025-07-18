Vampire can output [TSTP](https://tptp.org/TSTP/) proofs, and this turns out to be very useful as TPTP (and therefore TSTP) are just Prolog with some operators defined. Very complex transformations can then be defined declaratively as a Prolog program.

To get started, you need a Prolog (I used SWI, but plenty of others are available), and then to define the operators that TPTP uses. I got my operators from tptp2X in the TPTP distribution, snipping out the following from `tptp2X.main`:

```prolog
%==============================================================================
%----The tptp2X  utility is used  to make transformations on the 
%----clauses in TPTP problem, and to output the clauses in formats 
%----accepted  by existing ATP systems. 
%----
%----Written by Geoff Sutcliffe, July 1992.
%----Updated by Geoff Sutcliffe, November 1992.
%----Updated by Geoff Sutcliffe, March 1993.
%----Revised by Geoff Sutcliffe, January, 1994.
%----Updated by Geoff Sutcliffe, April, 1994.
%----Revised by Geoff Sutcliffe, May-August 1994, with ideas from
%----    Gerd Neugebauer
%----Revised by Geoff Sutcliffe, May, 1995.
%----Extensions for FOF by Geoff Sutcliffe, October 1996.
%==============================================================================
%------------------------------------------------------------------------------
%------------------------------------------------------------------------------
%----These are used in the TPTP and need to exist before the 
%----transformations and formats are loaded. They are also declared at 
%----runtime in tptp2X/4.
:-op(70,fx,'$$').
:-op(80,fx,'$').
:-op(80,fx,'#').
:-op(90,xfx,/).     %----Rationals need to bind tighter than =
:-op(100,fx,++).
:-op(100,fx,--).
%----Postfix for !=
:-op(100,xf,'!').
%---- .. used for range in tptp2X. Needs to be stronger than :
:-op(400,xfx,'..').
%----! and ? are of higher precedence than : so ![X]:p(X) is :(![X],p(X))
%----Otherwise ![X]:![Y]:p(X,Y) cannot be parsed.
%----! is fy so Prolog can read !! (blah) as !(!(blah)) and it gets fixed
:-op(400,fy,!).
:-op(400,fx,?).
:-op(400,fx,^).
:-op(400,fx,'!>').
:-op(400,fx,'?*').
:-op(400,fx,'@-').
:-op(400,fx,'@+').
:-op(401,fx,'@@-').
:-op(401,fx,'@@+').
:-op(402,fx,'!!').
:-op(402,fx,'??').
:-op(403,yfx,*).     %----X product
:-op(403,yfx,+).     %----Union
%----= must bind more tightly than : for ! [X] : a = X. = must binder looser
%----than quantifiers for otherwise X = ! [Y] : ... is a syntax error (the =
%----grabs the quantifier). That means for THF it is necessary to bracket 
%----formula terms, e.g., a = (! [X] : p(X))
:-op(405,xfx,'=').
%---!= not possible because ! is special - see postfix cheat :-op(405,xfx,'!=').
:-op(440,xfy,>).     %----Type arrow
%----Made @ stronger than : for TH1 type construction, e.g., rs: stream @ rule
%----Need : stronger than binary connectives for ! [X] : p(X) <=> !Y ...
%----Need ~ and : equal and right-assoc for ![X] : ~p and for ~![X] : ...
:-op(450,fy,~).      %----Logical negation
:-op(450,xfy,:).
:-op(501,yfx,@).
:-op(1102,xfy,'|').
:-op(1102,xfx,'~|').
:-op(1103,xfy,&).
:-op(1103,xfx,~&).
:-op(1104,xfx,=>).
:-op(1104,xfx,<=).
:-op(1105,xfx,<=>).
:-op(1105,xfx,<~>).
:-op(1110,xfx,-->).
:-op(1150,xfx,:=).
```

Save this file and call it `tptp.prolog`. Then make a new file for your own transformation, let's say `transform.prolog`:

```prolog
% import operators from Geoff
:- consult(tptp).

% this is our transform - anything you like
% here we are ignoring any non-FOF input and just printing the inference graph
output(fof(Name, _, _, inference(Inference, _, Parents))) :-
  format("~w by ~w ~w\n", [Name, Inference, Parents]),
  main.
output(_).

% this predicate keeps reading inputs and producing the corresponding output until EOF
process(end_of_file) :- !.
process(Input) :-
  output(Input),
  main.

% this is the entry point
main :-
  % magic happens here: each line of a TSTP proof can be parsed with read/1
  read(Input),
  % once read, the line is just a Prolog term and can be manipulated as usual
  process(Input).

% tell the runtime that this is the entry point
:-initialization(main, main).
```

Now we can do something like

```shell-session
$ vampire /media/michael/data/TPTP-v9.0.0/Problems/PUZ/PUZ001+1.p -p tptp --output_axiom_names on | swipl transform.prolog
f97 by avatar_sat_refutation [f66,f71,f83,f96]
f96 by avatar_contradiction_clause [f95]
f95 by subsumption_resolution [f94,f42]
f42 by cnf_transformation [f13]
f94 by resolution [f90,f38]
f38 by cnf_transformation [f22]
f22 by ennf_transformation [f9]
f90 by resolution [f87,f37]
f37 by cnf_transformation [f21]
f21 by ennf_transformation [f8]
f87 by superposition [f44,f57]
f57 by avatar_component_clause [f55]
f44 by resolution [f35,f30]
f30 by cnf_transformation [f26]
f26 by skolemisation [f1,f25]
f35 by cnf_transformation [f19]
f19 by ennf_transformation [f6]
f83 by avatar_contradiction_clause [f82]
f82 by subsumption_resolution [f81,f77]
f77 by forward_demodulation [f76,f65]
f65 by avatar_component_clause [f63]
f76 by resolution [f46,f30]
f46 by resolution [f39,f36]
f36 by cnf_transformation [f20]
f20 by ennf_transformation [f7]
f39 by cnf_transformation [f23]
f23 by ennf_transformation [f10]
f81 by superposition [f41,f78]
f78 by resolution [f48,f41]
f48 by resolution [f40,f38]
f40 by cnf_transformation [f24]
f24 by ennf_transformation [f11]
f41 by cnf_transformation [f28]
f28 by skolemisation [f12,f27]
f71 by avatar_contradiction_clause [f70]
f70 by subsumption_resolution [f68,f43]
f43 by cnf_transformation [f16]
f16 by flattening [f15]
f15 by negated_conjecture [f14]
f68 by superposition [f30,f61]
f61 by avatar_component_clause [f59]
f66 by avatar_split_clause [f53,f63,f59,f55]
f53 by resolution [f34,f29]
f29 by cnf_transformation [f26]
f34 by cnf_transformation [f18]
f18 by flattening [f17]
f17 by ennf_transformation [f5]
$
```

NB the broken order of premises should be fixed by [#735](https://github.com/vprover/vampire/pull/735) shortly.

---

You may want to read a whole proof and then do a non-local transformation. This can be done easily (although I'm sure there are other ways) by `assert`ing the proof steps into the Prolog database, then querying the database to do the transform.

Happy Prologging,

- Michael