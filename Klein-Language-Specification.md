# Introduction

Klein is a small, mostly functional programming language that is designed specifically to be used as a manageable source language in a course on compiler design and implementation. Though small and simple, the language is Turing-complete. Klein was motivated by Doug Baldwin's old teaching language MinimL.

Following are the original grammar and syntax features. This wiki will be updated to reflect the modified grammar and feature specifications as the project progresses.

# Grammar

Here is the grammar for Klein. In this grammar, ε, the lowercase Greek letter epsilon, stands for the empty string. It indicates that nothing is a legal alternative.

            <PROGRAM> ::= <DEFINITIONS>

        <DEFINITIONS> ::= <DEF>
                        | <DEF> <DEFINITIONS>

                <DEF> ::= <IDENTIFIER> ( <FORMALS> ) : <TYPE> <BODY>

            <FORMALS> ::= ε
                        | <NONEMPTYFORMALS>

    <NONEMPTYFORMALS> ::= <FORMAL>
                        | <FORMAL> , <NONEMPTYFORMALS>

             <FORMAL> ::= <IDENTIFIER> : <TYPE>

               <BODY> ::= <PRINT> <BODY>
                        | <EXPR>

               <TYPE> ::= integer
                        | boolean

               <EXPR> ::= <EXPR> < <SIMPLE-EXPR>
                        | <EXPR> = <SIMPLE-EXPR>
                        | <SIMPLE-EXPR>

        <SIMPLE-EXPR> ::= <SIMPLE-EXPR> or <TERM>
                        | <SIMPLE-EXPR> + <TERM>
                        | <SIMPLE-EXPR> - <TERM>
                        | <TERM>

               <TERM> ::= <TERM> and <FACTOR>
                        | <TERM> * <FACTOR>
                        | <TERM> / <FACTOR>
                        | <FACTOR>

             <FACTOR> ::= if <EXPR> then <EXPR> else <EXPR>
                        | not <FACTOR>
                        | <IDENTIFIER> ( <ACTUALS> )
                        | <IDENTIFIER>
                        | <LITERAL>
                        | - <FACTOR>
                        | ( <EXPR> )

            <ACTUALS> ::= ε
                        | <NONEMPTYACTUALS>

    <NONEMPTYACTUALS> ::= <EXPR>
                        | <EXPR> , <NONEMPTYACTUALS>

            <LITERAL> ::= <NUMBER>
                        | <BOOLEAN>

              <PRINT> ::= print ( <EXPR> )

# Syntax Features

These are the reserved words and symbols of Klein:

    integer   boolean   true   false
    +         -         *      /
    <         =         (      )
    if        then      else
    not       or        and
    //        {         }
    main      print     ,      :
Integers must be in the range -232 to 232-1.

Identifiers must be no longer than 256 characters.

Klein identifiers are case-sensitive; upper- and lower-case letters are not considered equivalent.

main and print are primitive identifiers.

There are two ways to make a comment in Klein. A single-line comment begins with two slashes, //, and continues up to the end of the line. A multiple-line comment begins with a left curly brace, {, and continues up to the matching left curly brace, }. Any characters in a comment are ignored.

Klein operators and punctuation are self-delimiting.

A function may have zero or more formal parameters. The scope of a formal parameter is the body of the function. Arguments are passed by value.

Binary operators and function calls evaluate their arguments from left to right.

Whitespace consists of blanks, tabs, and end-of-line characters. It serves to separate tokens. Whitespace characters may not appear inside a literal, identifier, keyword, or operator. Otherwise, whitespace is insignificant.

A Klein source file contains a sequence of function definitions. Each declaration consists of the function's name, its formal parameters and their types, its type, and its body, which is an expression.

# Language Features
## Data

All data in Klein are integers or booleans, and nearly every element in a program is an expression that produces an integer result or a boolean result.

## Atomic Expressions

There are only two boolean values. The two primitive boolean literals are true and false.

Integer literals are strings of digits. There are no leading plus or minus signs to indicate positive or negative values; all integer literals are positive. Leading zeros are not permitted for non-zero integer literals.

User-defined identifiers are strings beginning with a letter and consisting of letters and digits.

## Compound Expressions

The language provides the following kinds of expression.

Arithmetic

Adds, subtracts, multiplies or divides two integers.

     x + y
     x - y
     x * y
     x / y
Comparison

Compares two integers, yielding one of the boolean values true or false. < yields true if its left operand is less than its right operand, and false otherwise. = yields true if its left operand has the same value as its right operand, and false otherwise.

     x < y
     x = y
Boolean Connective

Negates a single boolean value, or computes the disjunction of two booleans. The unary not yields true if its operand is false, and false otherwise. or yields true if either its left operand or its right operand yields true, and false otherwise. and yields true if both its left operand and its right operand yield true, and false otherwise.

     not x
     x or y
     x and y
or and and short-circuit evaluation when possible.

Conditional Selection

Evaluates a test expression, and uses its value to select one of two other expressions to evaluate. Yields the value of the first of these expressions if the test expression produces a true value, and the value of the second if the test expression yields a false value. The else clause is required.

For example:

     if flag < 0 then
        x + y
     else
        x - y
produces the sum of x and y if flag is less than 0; otherwise, it produces their difference.

Function Call

Applies a function to zero or more arguments, and yields the result. All functions return either an integer result or a boolean value; Klein has no notion of a "void" function.

     f( x+y, 1 )
Miscellaneous

Compound expressions can be nested to any depth. Klein does not support the use of parentheses to override the order of precedence.

Note that the only user-defined identifiers in Klein are the names of functions and the names of formal parameters to functions. There are no "variables".

## Primitive Functions

For the purposes of user interaction, Klein provides the primitive function print(expression). For example:

     print( x+y )
print writes its argument on standard output, followed by a new line character.

Unlike all user-defined functions, the value of a call to print is undefined. For this reason, if a function contains a call to print, that call must come at the top of the function body.

## Programs

A Klein program is a sequence of function definitions. Every program must define a function named main, which is called first when the program runs.

A Klein function may refer only to its formal parameters and to other functions. A Klein function may call itself.

Users can provide arguments to main on the command line. The result returned by main is printed on standard output.

For example, here is a complete Klein program that computes the absolute value of its argument:

     main( x : integer ) : integer
        if x < 0
           then - x
           else x
If this program were compiled into an executable file named abs, then running it under Unix might look something like this:

    mac os x > abs -3
    3