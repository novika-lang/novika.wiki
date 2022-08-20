# Welcome to the Novika wiki!

Novika is an experimental interpreted programming language. To a newcomer, Novika would probably feel like [Ithkuil](http://ithkuil.net/) of semantics, but hey, its syntax is almost non-existent and is therefore so easy to learn! :smiling_imp:

To see where roughly Novika stands in the world of programming languages, let's compare the *amount* of syntax and semantics in them (of course the word amount doesn't apply to such things, but we're humans and we're smart!).

Languages like Raku, Perl (yes, they are of the same family but hey!), APL mainly expand on syntax (`syntax > semantics`). In other words, their semantics is *weaker* than their syntax. One could say their syntax manipulates a smaller semantic core: you see a lot of switches and knobs you can toggle and turn left and right (syntax), but all of them or some of them are abstract controls that are routed and cross-routed to a much smaller set of devices which actually *do something*, normally something irreducible (at least from the language's point of view). [NOTE: bad logic & disputable]

For instance, in my language, Ven, I had `|+| [1 2 3]`, which is basically a syntax for reducing via `+`. Why have it when you can express `sum([1 2 3])` using the existing language constructs, like `loop` and a `memo` variable? If you think about it, there is no reason to have it (and brevity doesn't count because it's more about humans, and we're not talking humans here).

C, C++, Go, Crystal, Python, and others, all in some sense more classical languages, have a rough-equals sign in the middle: `syntax ≈ semantics`. Their semantics is in equilibrium with their syntax. Their knobs and switches are mapped directly to the corresponding devices, with no or almost no "sugar". [NOTE: disputable]

Novika, Lisp, Forth, and a few others have a higher pull towards semantics: `syntax < semantics`. Their semantics manipulates their syntax, and sometimes syntax just disappears. And here you are, soldering the wires yourself or talking with a device labeled "symbol table", thinking yourself crazy. [NOTE: still disputable]

Of course, in real world there are no clear boundaries, even less so when humans are in the game and there is no property to divide. Languages, even computer languages, are rather hard to classify. The only two core goals that are well apparent in all programming languages is the desire to abstract away, and the desire to isolate the user. You lock yourself within abstractions that you know everything about, abstractions that are good tools for the job. [NOTE: generalization, opinion in the context where truth is expected]

TODO