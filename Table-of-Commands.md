For reference, here are all the 32 commands, their number, and some of the characters that can trigger them:

    ========+===================================
     Common | Sum %	|
     Chars  |  32	|	Effect
    ========+=======+==========================
     ` @  	|   0	|	Push 0
     a A !	|   1	|	Push 1
     b B "	|   2	|	Push 2
     c C #	|   3	|	Push 3
     d D $	|   4	|	Push 4
     e E %	|   5	|	Push 5
     f F &	|   6	|	Push 6
     g G '	|   7	|	Push 7
     h H (	|   8	|	Push 8
     i I )	|   9	|	Push 9
     j J *	|   10	|	Pop a and b, push (b + a)
     k K +	|   11	|	Pop a and b, push (b - a)
     l L ,	|   12	|	Pop a and b, push (b * a)
     m M -	|   13	|	Pop a and b, push (b / a) In case of / by 0, exit with error code 1
     n N .	|   14	|	Pop a and b, push (b % a) In case of % by 0, exit with error code 1
     o O /	|   15	|	Pop a, push a, push a
     p P 0	|   16	|	Pop a
     q Q 1	|   17	|	Pop a and b, push a, push b
     r R 2	|   18	|	Pop a. If a == 0, push 1. Else, push 0
     s S 3	|   19	|	Pop a and b. Push 1 iff (b > a), else push 0
     t T 4	|   20	|	Pop x. Push the ASCII value of the character at pos x. Positions <0 are used purely for memory
     u U 5	|   21	|	Pop x and v. Set the character at pos x to ASCII value v. Positions <0 are used purely for memory
     v V 6	|   22	|	Push the next valid integer from StdIn, if there is one. Pushes -1 on EOF or non-integer. Consumes a trailing space if there is one. 
     w W 7	|   23	|	Push the ASCII value of the next character from StdIn. Pushes -1 on EOF
     x X 8	|   24	|	Pop a. Print a to StdOut as an integer. Print a space.
     y Y 9	|   25	|	Pop a. Print the character with ASCII value |a| to StdOut
     z Z :	|   26	|	Push the ASCII values of the next token backwards onto the stack. Do not execute that token.
     { [ ;	|   27	|	Push -1. Push the current delimiter backwards onto the stack
     | \ <	|   28	|	Pop values v1, v2, etc until vN <0. Set the delimiter to the string with ASCII values v1, v2, ... v(N-1). This will exit with an error code of 2 if the delimiter is invalid regex
     } ] =	|   29	|	Pop a. Do not execute the next a commands.
     ~ ^ >	|   30	|	Pop a. Execute the next command a times. Skip the next command. (i.e. don't execute it (a+1) total)
       _ ?	|   31	|	End the program.
    ===================================================

Also, [here](https://tio.run/nexus/befunge-98#@1@nbe2gp6qgbq38/39IfnZqnoJHalEqAA) is a program that will Tell you what command a given token will be translated to. Just put the token in the "input" slot

[This](https://tio.run/nexus/befunge-98#@69cVmelrqCrqGiklaWqp82lbuOgp/r/v3N@SqqCR2pRKgA) program will convert a Del|m|t program to commands using the default delimiter (` `)
