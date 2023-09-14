Welcome to the Worsel wiki!

```
= Worsel BASIC Programming Language Reference by Worsel BASIC Working Group on Facebook

== Section 1:    Administrative Definitions 
=== Section 1A:   Worsel BASIC is a variant of BASIC programming.
=== Section 1B:   Worsel is a character from E. E. "Doc" Smith's Lensman series.
=== Section 1C:   The language shall be referred to as Worsel BASIC in formal correspondence.
=== Section 1D:   The language may be referred to as Worsel informally.
=== Section 1E:   Worsel is pronounced "War-sehl".
=== Section 1F:   Worsel BASIC is the product of the Worsel BASIC Working Group, a Facebook Group.
=== Section 1G:   The Worsel BASIC Working Group is presently administered by Andrew Jonathan Fine, creator of Worsel and its Benevolent Dictator For Life.

== Section 2:     Duties of Benevolent Dictator For Life for Worsel
=== Section 2A:   The title of Benevolent Dictator For Life for Worsel may be abbreviated within the rest of this document as BDFL.
=== Section 2B:   The BDFL holds the final authority for the syntax, semantics, licensing, marketing and other particulars of Worsel. 
=== Section 2C:   The BDFL may hold votes to determine popularity of language features, but these votes shall be considered advisory to the BDFL's decision on implementing Worsel.
=== Section 2D:   While living, only the BDFL has the ability to decide the successor BDFL.
=== Section 2E:   If no BDFL is appointed at time of death, the owner of Facebook, Mark Zuckerman, shall decide who succeeds as BDFL.

== Section 3:  Syntax of Worsel BASIC 
=== Section 3A:  Worsel BASIC must parse any program meeting syntax from Minimal BASIC as specified by ECMA-55 First Edition, published 1978.
=== Section 3B:  Worsel BASIC must parse any program that otherwise meets the rules of the language specified here.
=== Section 3C:  The execution of any successfully parsed Worsel BASIC program is considered reserved behavior.

== Section 4:  Extending the Syntax and Semantics of Worsel BASIC 
=== Section 4A: Currently, the ECMA-55 keyword OPTION allows the specification of array indexing to being from either 0 or 1 using the BASE modifier for this keyword.
=== Section 4B: To allow the ability to change the syntax or semantics beyond the ECMA-55 standard, the OPTION statement semantics shall be generalized beyond array base count adjustment, to permit the syntax of OPTION <string expression> [ <expression> ]
=== Section 4C: To allow the ability to change the syntax or semantics of Worsel BASIC beyond the ECMA-55 standard, the OPTION statement may appear anywhere within a Worsel BASIC program.
=== Section 4D:  The Worsel BASIC parser shall require a modifier after the OPTION keyword which conforms to the string literal or string expression syntax as specified by the ECMA-55 standard, for aid in selecting an external module.
=== Section 4E:  The Worsel BASIC parser must allow but not require an argument after the OPTION modifier which may be any value literal or value expression syntax as specified by the ECME-55 standard, to be passed as a value in adjusting the behavior of an external module as selected through the modifier argument.
=== Section 4F:  The syntax and semantics of the Worsel BASIC parser shall be permitted to change the rules of parsing the rest of program input immediate as a result of customized behavior as a result of an imported library.  This is the avenue by the language modifications and supersets to Minimal Basic as defined by ECMA-55 shall occur.
```