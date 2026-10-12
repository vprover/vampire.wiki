A frequently-requested feature for Vampire is LaTeX output. This is nice - it means that people are using the proofs!

However, we can't sensible have such a feature as everyone has different requirements for their TeX. Instead, here's a simple example that you (or your favourite assistant if you are not familiar with Prolog) can adapt to your needs.

We will transform Vampire's output using Prolog. Put the operators from [Transforming Vampire proofs with Prolog](https://github.com/vprover/vampire/wiki/Transforming-Vampire-proofs-with-Prolog) in `tptp.pl` and the following in `latex.pl`:

```prolog
:- use_module(library(dcg/basics)).
% import operators from Geoff
:- consult(tptp).

% ---- notation: the part to adapt to your own algebra ----
% infix(Symbol, Precedence, LaTeX): lower precedence binds tighter
infix(multiply, 1, '').
infix(meet, 1, ' \\wedge ').
infix(add, 2, ' + ').
infix(join, 2, ' \\vee ').
prefix(additive_inverse, '-').
postfix(inverse, '^{-1}').
constant(identity, 'e').
constant(additive_identity, '0').
% inferences that rewrite the first parent using the second
rewrite(superposition).
rewrite(forward_demodulation).
rewrite(backward_demodulation).

% ---- terms: term(T, Max) brackets T unless its precedence is below Max ----
term('$VAR'(N), _) --> { nth0(N, [x, y, z, u, v, w], X) }, !, atom(X).
term('$VAR'(N), _) --> !, "x_{", integer(N), "}".
term(T, _) --> { constant(T, C) }, !, atom(C).
term(T, _) --> { T =.. [F, A], postfix(F, Op) }, !, "{", term(A, 0), "}", atom(Op).
term(T, Max) --> { T =.. [F, A], prefix(F, Op) }, !, bracket(Max < 9, (atom(Op), term(A, 0))).
term(T, Max) --> { T =.. [F, A, B], infix(F, P, Op) }, !,
  bracket(P >= Max, (term(A, P), atom(Op), term(B, P))).
% anything without special notation is typeset f(t1, ..., tn)
term(T, _) --> { T =.. [F | Args] }, "\\mathit{", name(F, '\\_'), "}", args(Args).

args([]) --> [].
args([A | As]) --> "(", list(top, ', ', [A | As]), ")".

top(T) --> term(T, 9).

bracket(Test, Body) --> { call(Test) }, !, "(", Body, ")".
bracket(_, Body) --> Body.

% TPTP names contain underscores, which LaTeX does not appreciate
name(Atom, Underscore) -->
  { atomic_list_concat(Parts, '_', Atom), atomic_list_concat(Parts, Underscore, Clean) },
  atom(Clean).

% list(Item, Separator, List): typeset each element with Item, Separator in between
list(_, _, []) --> [].
list(Item, _, [X]) --> call(Item, X).
list(Item, Separator, [X, Y | Zs]) -->
  call(Item, X), atom(Separator), list(Item, Separator, [Y | Zs]).

% ---- formulas ----
formula($false) --> !, "\\bot".
formula(~F) --> !, "\\lnot ", formula(F).
formula((F | G)) --> !, formula(F), " \\lor ", formula(G).
formula(L != R) --> !, top(L), " \\neq ", top(R).
formula(L = R) --> !, top(L), " = ", top(R).
formula(F) --> top(F).

% ---- justifications ----
why(negated_conjecture, file(_, _)) --> !, "negated goal".
why(_, file(_, Name)) --> name(Name, ' ').
why(_, inference(Rule, _, [Into, Using])) --> { rewrite(Rule) }, !, ref(Using), " in ", ref(Into).
why(_, inference(Rule, _, Parents)) --> name(Rule, ' '), " ", list(ref, ' ', Parents).

% LaTeX does the numbering for us: steps are labelled with their Vampire names
ref(Name) --> "\\eqref{", atom(Name), "}".

% ---- the document ----
row(fof(Name, Role, Formula, Source)) -->
  % universal quantification is implicit: drop it and name the variables x, y, z...
  { ( Formula = (! _ : Matrix) -> true ; Matrix = Formula ), numbervars(Matrix, 0, _) },
  "& ", formula(Matrix), " && \\text{", why(Role, Source), "} \\label{", atom(Name), "}".

block(Title, Steps) -->
  "\\paragraph{", atom(Title), "}\n\\begin{align}\n", list(row, ' \\\\\n', Steps), "\n\\end{align}\n".

input(fof(_, _, _, file(_, _))).

document(Steps) -->
  { partition(input, Steps, Inputs, Derived) },
  "\\documentclass{article}\n\\usepackage{amsmath}\n\\usepackage[margin=2cm]{geometry}\n",
  "\\allowdisplaybreaks\n\\begin{document}\n",
  block('Assumptions.', Inputs),
  block('Proof.', Derived),
  "\\end{document}\n".

% each line of a TSTP proof can be parsed with read/1
proof(Steps) :-
  read(Step),
  ( Step == end_of_file -> Steps = [] ; Steps = [Step | Rest], proof(Rest) ).

main :-
  proof(Steps),
  phrase(document(Steps), Codes),
  format("~s", [Codes]).

:- initialization(main, main).
```

then you can do e.g. `vampire -p tptp Problems/GRP/GRP001-2.p | swipl latex.prolog > proof.tex` to obtain something like

```latex
\documentclass{article}
\usepackage{amsmath}
\usepackage[margin=2cm]{geometry}
\allowdisplaybreaks
\begin{document}
\paragraph{Assumptions.}
\begin{align}
& ex = x && \text{left identity} \label{f1} \\
& (xy)z = x(yz) && \text{associativity} \label{f4} \\
& xe = x && \text{right identity} \label{f5} \\
& xx = e && \text{squareness} \label{f8} \\
& \mathit{a}\mathit{b} = \mathit{c} && \text{a times b is c} \label{f10} \\
& \mathit{b}\mathit{a} \neq \mathit{c} && \text{negated goal} \label{f11}
\end{align}
\paragraph{Proof.}
\begin{align}
& e = xx && \text{reorient equations \eqref{f8}} \label{f9} \\
& \mathit{c} \neq \mathit{b}\mathit{a} && \text{reorient equations \eqref{f11}} \label{f12} \\
& x(xy) = ey && \text{\eqref{f9} in \eqref{f4}} \label{f19} \\
& \mathit{a}(\mathit{b}x) = \mathit{c}x && \text{\eqref{f10} in \eqref{f4}} \label{f25} \\
& e = x(y(xy)) && \text{\eqref{f4} in \eqref{f9}} \label{f29} \\
& x(xy) = y && \text{\eqref{f1} in \eqref{f19}} \label{f35} \\
& \mathit{c}\mathit{b} = \mathit{a}e && \text{\eqref{f9} in \eqref{f25}} \label{f108} \\
& \mathit{a} = \mathit{c}\mathit{b} && \text{\eqref{f5} in \eqref{f108}} \label{f121} \\
& xe = y(xy) && \text{\eqref{f29} in \eqref{f35}} \label{f152} \\
& x(yx) = y && \text{\eqref{f5} in \eqref{f152}} \label{f166} \\
& \mathit{c} = \mathit{b}\mathit{a} && \text{\eqref{f121} in \eqref{f166}} \label{f330} \\
& \bot && \text{forward subsumption resolution \eqref{f330} \eqref{f12}} \label{f355}
\end{align}
\end{document}
```

<img width="902" height="609" alt="image" src="https://github.com/user-attachments/assets/376132bc-83a1-431f-a14b-cd15fa35e25f" />

...but, of course, the exact format of the proof and the presentation of your mathematical operators is up to you!