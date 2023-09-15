# Worsel BASIC Programming Language Reference by Worsel BASIC Working Group on Facebook

## Section 1:    Administrative Definitions 
### Section 1A:   Worsel BASIC is a variant of BASIC programming.
### Section 1B:   Worsel is a character from E. E. "Doc" Smith's Lensman series.
### Section 1C:   The language shall be referred to as Worsel BASIC in formal correspondence.
### Section 1D:   The language may be referred to as Worsel informally.
### Section 1E:   Worsel is pronounced "War-sehl".
### Section 1F:   Worsel BASIC is the product of the Worsel BASIC Working Group, a Facebook Group.
### Section 1G:   The Worsel BASIC Working Group is presently administered by Andrew Jonathan Fine, creator of Worsel and its Benevolent Dictator For Life.

## Section 2:     Duties of Benevolent Dictator For Life for Worsel
### Section 2A:   The title of Benevolent Dictator For Life for Worsel may be abbreviated within the rest of this document as BDFL.
### Section 2B:   The BDFL holds the final authority for the syntax, semantics, licensing, marketing and other particulars of Worsel. 
### Section 2C:   The BDFL may hold votes to determine popularity of language features, but these votes shall be considered advisory to the BDFL's decision on implementing Worsel.
### Section 2D:   While living, only the BDFL has the ability to decide the successor BDFL.
### Section 2E:   If no BDFL is appointed at time of death, the owner of Facebook, Mark Zuckerman, shall decide who succeeds as BDFL.

## Section 3:  Syntax of Worsel BASIC 
### Section 3A:  Worsel BASIC must parse any program meeting syntax from Minimal BASIC as specified by ECMA-55 First Edition, published 1978.
### Section 3B:  Worsel BASIC must parse any program that otherwise meets the rules of the language specified here.
### Section 3C:  The execution of any successfully parsed Worsel BASIC program is considered reserved behavior.

## Section 4:  Extending the Syntax and Semantics of Worsel BASIC 
### Section 4A: Currently, the ECMA-55 keyword OPTION allows the specification of array indexing to being from either 0 or 1 using the BASE modifier for this keyword.
### Section 4B: To allow the ability to change the syntax or semantics beyond the ECMA-55 standard, the OPTION statement semantics shall be generalized beyond array base count adjustment, to permit the syntax of OPTION string-expression  expression
### Section 4C: To allow the ability to change the syntax or semantics of Worsel BASIC beyond the ECMA-55 standard, the OPTION statement may appear anywhere within a Worsel BASIC program.
### Section 4D:  The Worsel BASIC parser shall require a modifier after the OPTION keyword which conforms to the string literal or string expression syntax as specified by the ECMA-55 standard, for aid in selecting an external module.
### Section 4E:  The Worsel BASIC parser must allow but not require an argument after the OPTION modifier which may be any value literal or value expression syntax as specified by the ECME-55 standard, to be passed as a value in adjusting the behavior of an external module as selected through the modifier argument.
### Section 4F:  The syntax and semantics of the Worsel BASIC parser shall be permitted to change the rules of parsing the rest of program input immediate as a result of customized behavior as a result of an imported library.  This is the avenue by the language modifications and supersets to Minimal Basic as defined by ECMA-55 shall occur.

## Section 5: Modelling the Syntax and Semantics of Worsel BASIC
### Section 5A: Worsel BASIC shall use Python as the specification language to model the limits of behavior for any contemplated parsing and execution tools.
### Section 5B: The models shall use boundary condition tests composed with rigor at least as strict as DO-178B standards for embedded systems software. The BDFL shall provide guidance on this and other relevant standards.
### Section 5C: The BDFL has final responsibility for determining which tests are considered adequate to admit a new models change into the main development branch.

## Section 6: Execution Platform for Worsel BASIC
### Section 6A: Any execution engine platform is valid for Worsel BASIC so long said it can pass the same tests on that platform as for those specified for the core definition.
### Section 6B: Said platform is not required to pass any non-core definition regardless of whether or not they are commonly used by that platform.
### Section 6C: Any usage of projects presently outside of the core definition shall be at the user's own risk.
### Section 6D: The BDFL has sole responsibility for determining core definition for any given platform.

## Section 7:  Bare-Metal Feature Definition of Worsel BASIC
### Section 7B: When Worsel BASIC executes in a bare metal environment, any feature beyond what is essential for that environment must first be imported by the OPTION statement before use.
### Section 7C: In said environment, Worsel BASIC code shall operate only in main scope without the GO SUB or RETURN statements, without additional support via the OPTION SCOPE statement 
### Section 7D: In said environment, Worsel BASIC code shall operate without support of the DEF statements, without additional support via the OPTION FUNCTION statement 
### Section 7E: In said environment, Worsel BASIC code shall operate only in the ECMA-55 supported 8-bit character set without additional support via some OPTION statement.
### Section 7F: In said environment, Worsel BASIC code shall not support iteration other than using GO TO without additional support via the OPTION FOR, OPTION DO, or OPTION WHILE statements.
### Section 7G: In said environment, Worsel BASIC code shall not support string variables or related operations without additional support via the OPTION STRING statement.
### Section 7H: In said environment, Worsel BASIC code shall not support arrays or related operations without additional support via the OPTION ARRAY statement. 
### Section 7I:  In said environment, Worsel BASIC code shall not support more than 26 general purpose variables denoted as upper case A through Z, no more than 26 memory mapped pointers denoted as upper case A& - Z&, no more than 26 I/O port pointers denoted as upper case A% - Z%, and no more than 26 serial port devices denoted as upper case A@ - Z@; without additional support via the OPTION VARIABLES statement.
### Section 7J: LET shall be made flexible enough to assign values to and from the left and right hand sides of hardware (memory, IO, serial) variables so as to make the introduction of non-standard functions PEEK and POKE unnecessary. 
### Section 7K:  Outside said environment: OPTION SCOPE, OPTION FUNCTION, OPTION FOR, OPTION DO, OPTION WHILE, OPTION STRING, OPTION ARRAY, and OPTION VARIABLES shall be considered as implicitly read by the program at start up, before executing the first actual line of code.  The programmer need not mention these in code.

## Section 8:  Summary of Bare-Metal Statements Supported.
### Section 8A:  OPTION A B:  Where A represents the name of an import library, and B represents the library's version level.  A library, when imported, shall modify the run-time model of the Worsel BASIC process currently under execution to immediately support the imported feature.
### Section 8B:  END:  Sentinel to denote end of program.  Run time behavior upon encountering this sentinel shall be platform dependent. 
### Section 8C: STOP: Halt program. Run time behavior upon encountering this sentinel shall be platform dependent. 
### Section 8D: LET X = V, where X is a variable and V is the result of an expression.  In bare-metal environments, LET has an expanded use for reading hardware or assigning values to hardware.
### Section 8E: [ ON X ] GO TO A, ... Z : Standard computed GO TO. If ON X is not present, then X takes the value of zero.
### Section 8F: IF A [THEN B] [ELSE C]:  where A is an expression evaluating to zero for false or non-zero for true, with B and C being statement blocks.
### Section 8G: REM: where everything between REM and the start of the next line shall be disregarded during execution.  In bare-metal environments, the memory address of the starting location of the code shall be placed in address pointer variable Z& to make it less difficult to utilize REM statements for binary data storage.

