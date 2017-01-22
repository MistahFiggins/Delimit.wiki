Welcome to the Del|m|t wiki!

Del|m|t is a 1 dimensional stack based language, in which the source code is parsed into commands using a delimiter.

The stack is padded with an infinite amount of 0s so popping an empty stack gives 0.

The starting delimiter is specified as a command line argument.
If no string is given as an argument, the delimiter is set to ` ` (a space).

This delimiter is then used to parse the code into commands, 1 command per token. 

For example, if the delimiter was `(s|fe)+` (matches `s` or `fe` repeated 1 or more times) and the code was:

	&s(0fe?`

The commands would be <code>&, (0, and ?`</code>, in that order.
There is no need to put a delimiter at the beginning and end of the code.

Commands do one of 32 things, depending on the sum of the ASCII values of their characters % 32. Therefore, `03` is the same as `3 0` and `12`, etc.

Here is a table of all 32 commands, what they do, and their [Befunge](http://quadium.net/funge/spec98.html#Quickref) equivalents. It will come in handy later:

	===========================================
	  Sum %	|Befunge|
	   32	|Eqivlnt|	Effect
	========+=======+==========================
	   0	|	0	|	Push 0
	   1	|	1	|	Push 1
	   2	|	2	|	Push 2
	   3	|	3	|	Push 3
	   4	|	4	|	Push 4
	   5	|	5	|	Push 5
	   6	|	6	|	Push 6
	   7	|	7	|	Push 7
	   8	|	8	|	Push 8
	   9	|	9	|	Push 9
			|		|
	   10	|	+	|	Pop a and b, push (b + a)
	   11	|	-	|	Pop a and b, push (b - a)
	   12	|	*	|	Pop a and b, push (b * a)
	   13	|	/	|	Pop a and b, push (b / a) In case of / by 0, exit with error code 1
	   14	|	%	|	Pop a and b, push (b % a) In case of % by 0, exit with error code 2
			|		|	
	   15	|	:	|	Pop a, push a, push a
	   16	|	$	|	Pop a
	   17	|	\	|	Pop a and b, push a, push b
			|		|	
	   18	|	!	|	Pop a. If a == 0, push 1. Else, push 0
	   19	|	`	|	Pop a and b. Push 1 iff (b > a), else push 0
			|		|	
	   20	|	g	|	Pop x. Push the ASCII value of the character at pos x. Positions <0 are used purely for memory
	   21	|	p	|	Pop x and v.  the character at pos x to ASCII value v. Positions <0 are used purely for memory
			|		|
	   22	|	&	|	Push the next valid integer from StdIn, if there is one. Pushes -1 on EOF or non-integer. Consumes a trailing space if there is one. 
	   23	|	~	|	Push the ASCII value of the next character from StdIn. Pushes -1 on EOF
	   24	|	.	|	Pop a. Print a to StdOut as an integer.
	   25	|	,	|	Pop a. Print the character with ASCII value |a| to StdOut
			|		|
	   26	|	"'	|	Push the ASCII values of the next token backwards onto the stack. Do not execute that token.
			|		|	
	   27	|  N/a	|	Push -1. Push the current delimiter backwards onto the stack
	   28	|  N/a	|	Pop values v1, v2, etc until vN <0. Set the delimiter to the string with ASCII values v1, v2, ... v(N-1). This is the inverse of #27
			|		|	
	   29	|	j	|	Pop a. Do not execute the next a commands.
	   30	|	k	|	Pop a. Execute the next command a times. Skip the next command. (i.e. don't execute it (a+1) total)
			|		|	
	   31	|	@	|	End the program.
	===========================================

In the example above, we execute the commands `6, 24, and 31`. This pushes 6, prints it, and ends the program. Pretty simple, right?


If the end of the program is reached, execution doesn't end. Instead, we loop back around to the beginning and start again, keeping the stack the same.
This is the easiest way to have a loop.

The following is a cat program that uses this mechanic:

    Argument: #
    	Code: 7#/##1#3#>#?#9

This translates to commands `23, 15, 0, 17, 19, 30, 31, 25`

Note that `##` translated into command 0, because there were no characters in that token.
This is the fastest way to push 0.

	23		gets char input (C)
	15		duplicates
	0		pushes 0
	17		swaps top 2 - stack now [C, 0, C]
	19		checks whether C is non-negative (i.e. not EOF)
	30, 31	If C is EOF, execute "End" command
	25		print C
			repeat


Not too difficult to understand, I hope.

Here is a "Hello, World!" program:

    Argument: #
    	Code: =#:#Hello, World!#/##3#=#?#9#"

Explanation:

	29			No-op on first run, skips
				next 2 commands on repeat
	
	26, ...		Pushes "Hello, World!" backwards onto the stack
				These commands are skipped except the first time through
				
	15		duplicates
	0		Pushes 0
	19		Checks to see if we have run out of characters to print
	29, 31	If we don't have more chars to print, exit
	25		print the next character
	2		Push 2 - used to skip the commands pushing the string at the beginning
			repeat

So you've seen how some basic programs can work. We still haven't used get put,
or any of the delimiter-modifying commands.

Unlike Befunge and it's offspring, Del|m|t is 1 dimensional, making it easier to use get and put.
We only need 1 integer to specify a spot in the codespace.
In addition, negative numbers refer to storage spaces that will not be run as code,
which makes storing pure data much less annoying.

For example, this snippet switches the 2nd and 3rd values from the top, normally impossible without get/put

    Argument: #
    	Code: #!#+#5#1##!#+#4

Explanation:

	0, 1, 11	0 - 1 = -1
	21			puts the top at -1
	17			switches 2nd and 3rd
	0, 1, 11	0 - 1 = -1
	20			gets the first value again


Here's another example - we want to push the string "I'm #1!" onto the stack, but for whatever reason, "#" happens to be out delimiter.
We can't just do `:#I'm #1!`, because that's actually 3 commands: it pushes "I'm ", and then nots the top of the stack! Not what we want.

One way to fix this is to split the string into parts, and push the delimiter when we need to:

    Argument: #
    	Code: :#1!#;#1#0#:#I'm 

Remember to put the parts in the correct order, as they are pushed backwards. We don't want `1!#I'm ` to be printed later.
Also keep in mind that command 27 first pushes a -1, so we had to switch the top 2 and throw it away.


Now you might be noticing that it takes a lot of characters to do things because of all the token separators.
You may also have noticed that we have only used single-character regexes so far.

Let's fix both of those:

    Argument: [ -?]
    	Code: %A&B'C(D)[)Z>^8Q?\

First off, the regex: `[ -?]` matches a character in the ASCII range 32 - 63.
In this case, it matches every other character in the code, starting with the first.

so the tokens are `, A, B, C, D, [, Z, ^, Q, and \` (that's a 0 length token at the beginning)

Which correspond with the following commands:

	0, 1, 2, 3, 4	Push 0 - 4 onto the stack. Stack now [0, 1, 2, 3, 4] (<- Top)
	27				Pushes the regex onto the stack: [ 0, 1, 2, 3, 4, -1, "]?- [" ] (<- Top)*
	26, "^", 17		This pushes "^" and switches the top 2. Stack is now: [ ..., "]?- ^[" ] (<- Top)*
	28				The regex is read back, so it's now "[^ -?]", the opposite of what it was.
					We have negated the regex with [, Z, ^, Q, and \
					Because this is the end of the code, we restart, but with the tokens and delimiters swapped!

*The stack can only hold integers, so "abcd" just means that the ASCII for a, b, c, and d are on the stack in that order.

So the next tokens are `%, &, ', (, ), ), >, 8, and ?`

Which correspond to:

	5, 6, 7, 8, 9	Push the rest of the digits: [1, 2, 3, 4, 5, 6, 7, 8, 9]
	9				Push 9 again: [1, 2, 3, 4, 5, 6, 7, 8, 9, 9]
	30, 24			Pops 9, and prints the top 9 values as integers:987654321
	31				End the program.

Sure, this probably could have been done in fewer characters, but this is more of a program compression proof of concept.

This format is also good for doing something before going into a loop.

We also could have changed the end of the program to switch the regex back, and make it a loop, which might be interesting.
I'll leave it as an exercise to the reader...