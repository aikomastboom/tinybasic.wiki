[https://github.com/slviajero/tinybasic/blob/main/TinyBASIC-2.0.pdf](https://github.com/slviajero/tinybasic/blob/main/TinyBASIC-2.0.pdf)

## Original Text DR. WANG'S PALO ALTO TINY BASIC by Roger Rauskolb

Tiny Basic was first proposed in Dr. Dobb's Journal. Li-Chen Wang's version of Palo Alto Tiny Basic originally appeared in Issue No.5, May 1976 of Dr. Dobb's Journal. A complete listing was printed, but Dr. Wang did the assembly on an IBM computer and he defined different mnemonics. In order to assemble with an Intel Compatible Assembler a translation of most mnemonics had to be performed.

I had developed my own system, which consists of two small p.c. boards, one containing the 8080 CPU, 4k of 2708 type EROM and 1K of RAM. The other PCB contained the RS-232 Interface using the Intel 8251. So I wanted to change the 1/0 section.
If you want to change 1/0, all routines are contained in the OUTC and CH Kia routines. My system uses the following configuration:

2708 EROMS OOOOH TO 07FFH
1k OF RAM 1000H TO 13FFH

_(technical details omitted)_

The program is contained in locations OOOOH to 0768H. In 1K of RAM 847 bytes are left over for program. Tiny Basic does not offer much in terms of functions and general mathematical capabilities. But it is great to teach programming basics to children (and adults) and for games, since it has the RN0 function. It takes up little memory space and executes a lot faster than other basics.
Dr. Wang was very helpful and assisted me all the way. Some errors were eliminated. I appreciate his help and he deserves a lot of credit for his implementation of Tiny Basic (see Microcomputer Software Depository Program Index for Copies of this program).

## THE TINY BASIC LANGUAGE 

### Numbers

In Tiny Basic, all numbers are integers and must be less than or equal to 32767.

### Variables

There are 26 variables denoted by letters A through Z. There is also a single array @(1). The dimension of this array (i.e., the range of value of the index 1) is set automatically to make use of all the memory space that is left unused by the program. (i.e., 0 through SIZE/2, see SIZE function below.)

### Functions

For the time being, there are only 3 functions: ABS(X) gives the absolute value of X.
RND(X) gives a random number between 1 and X (inclusive).
SIZE gives the number of bytes left unused by the program.

### Arithmetic and Compare Operators

/ divide. Note that since we have integers only, 2/3=0.

* multiply.

- subtract. 

+ add.

> compare if greater than.

< compare if less than.

= if equal to. Note that to certain ver sions of Basic "LET A=B=O" means "set both A and B to 0". To this version of Tiny Basic, it means "set A to the result of comparing B with 0".

# compare if not equal to.

>= compare if greater than or equal to.

<= compare if less than or equal to.

+, -, *, and I operations result in a value of between -32767 and 32767. 

All compare operators result in a 1 if true and a 0 if not true.

### Expressions

Expressions are formed with numbers, variables, and functions with arithmetic and compare operators between them. + and - signs can also be used at the beginning of an expression. The value of an expression is evaluated from left to right. except that * and I are always done first. and then + and - , and then com- pare operators. Parentheses can also be used to alter the order of evaluation.

### Statements

A Tiny Basic statement consists of a statement

