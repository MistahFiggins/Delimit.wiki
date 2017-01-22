Welcome to the Del|m|t tutorial.

Sometimes the specs are unclear, and concrete examples are needed to understand the language completely. So here you go:

If the delimiter was `(s|fe)+` (matches `s` or `fe` repeated 1 or more times) and the code was:

	&s(0fe?`

The commands would be <code>&, (0, and ?`</code>, in that order.
There is no need to put a delimiter at the beginning and end of the code.

Commands do one of 32 things, depending on the sum of the ASCII values of their characters % 32. Therefore, `03` is the same as `3 0` and `12`, etc.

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