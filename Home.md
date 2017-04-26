Welcome to the Del|m|t wiki!

Del|m|t is a 1 dimensional stack based language, in which the source code is parsed into commands using a delimiter.

The stack is padded with an infinite amount of 0s so popping an empty stack gives 0.

The starting delimiter is specified as a command line argument.
If no string is given as an argument, the delimiter is set to ` ` (a space).

This delimiter is then used to parse the code into commands, 1 command per token. 
Tokens are parsed by taking the sum of the ASCII values of their characters, mod 32, and comparing the number given to the chart below. 

Here is a table of all 32 commands, what they do, and their [Befunge](http://quadium.net/funge/spec98.html#Quickref) equivalents. It will come in handy later:

	===========================================
	  Sum %	|Befunge|
	   32	|Eqivlnt|	Effect
	========+=======+==========================
	   0	|   0   |	Push 0
	   1	|   1	|	Push 1
	   2	|   2	|	Push 2
	   3	|   3	|	Push 3
	   4	|   4	|	Push 4
	   5	|   5	|	Push 5
	   6	|   6	|	Push 6
	   7	|   7	|	Push 7
	   8	|   8	|	Push 8
	   9	|   9	|	Push 9
		|   	|
	   10	|   +	|	Pop a and b, push (b + a)
	   11	|   -	|	Pop a and b, push (b - a)
	   12	|   *	|	Pop a and b, push (b * a)
	   13	|   /	|	Pop a and b, push (b / a) In case of / by 0, exit with error code 1
	   14	|   %	|	Pop a and b, push (b % a) In case of % by 0, exit with error code 1
		|   	|	
	   15	|   :	|	Pop a, push a, push a
	   16	|   $	|	Pop a
	   17	|   \	|	Pop a and b, push a, push b
		|   	|	
	   18	|   !	|	Pop a. If a == 0, push 1. Else, push 0
	   19	|   `	|	Pop a and b. Push 1 iff (b > a), else push 0
		|   	|	
	   20	|   g	|	Pop x. Push the ASCII value of the character at pos x. Positions <0 are used purely for memory
	   21	|   p	|	Pop x and v. Set the character at pos x to ASCII value v. Positions <0 are used purely for memory
		|   	|
	   22	|   &	|	Push the next valid integer from StdIn, if there is one. Pushes -1 on EOF or non-integer. Consumes a trailing space if there is one. 
	   23	|   ~	|	Push the ASCII value of the next character from StdIn. Pushes -1 on EOF
	   24	|   .	|	Pop a. Print a to StdOut as an integer. Print a space.
	   25	|   ,	|	Pop a. Print the character with ASCII value |a| to StdOut
		|   	|
	   26	|   "'	|	Push the ASCII values of the next token backwards onto the stack. Do not execute that token.
		|   	|	
	   27	|  N/a	|	Push -1. Push the current delimiter backwards onto the stack
	   28	|  N/a	|	Pop values v1, v2, etc until vN <0. Set the delimiter to the string with ASCII values v1, v2, ... v(N-1). This is the inverse of #27
		|   	|	This will exit with an error code of 2 if the delimiter is invalid regex
		|   	|	
	   29	|   j	|	Pop a. Do not execute the next a commands.
	   30	|   k	|	Pop a. Execute the next command a times. Skip the next command. (i.e. don't execute it (a+1) total)
		|   	|	
	   31	|   @	|	End the program.
	===========================================

When all the tokens in the code are parsed, execution loops back to the beginning of the program, keeping the same stack as before.

Some notes:
* If you have any questions, first see the tutorial. Then, if it still exists, go ahead and ping me in [the nineteenth byte](http://chat.stackexchange.com/rooms/240/the-nineteenth-byte) (If you have a [PPCG](http://codegolf.stackexchange.com/) account. If you don't, what are you doing with your life?)
* The Put command (#21) will extend the code with null bytes if the index given is out of range. This will not affect the last command, as they all add 0 to the sum. 
* Get and Put (20 and 21) are 0 indexed for the code (get 0 will get the first character in the code, and get -1 will get the first memory location
* The set delimiter command (#28) will also stop setting the delimiter if the stack is empty except for the 0s padded at the bottom. This doesn't include 0s pushed by the code