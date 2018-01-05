Builtin Operators:
https://github.com/freechipsproject/chisel3/wiki/Builtin-Operators
    Chisel		Explanation		Width
Bitwise operation
    !x		    Logical NOT		1
    x && y		Logical AND		1
    x || y
Bitwise reduction operation
    val allSet = x.andR         //AND reduction
                   orR          //OR reduction
                   xorR         /XO reduction
Bitfield manupulation
    x(n)		Extract bit
    x(n,m)		Extract bitfield
    x << y		Dynamic Left shift
    x >> y		Dynamic Right shift
    x << n		Static left shit
    x >> n		Static right shift
    Fill(n,x)	Replicate x, n times
    Cat(x,y)	Concatenate bits
    Mux(c,x,y)	if c then x else y
    ~x		    Bitwise NOT
    x & y		Bitwise AND
    x | y		Bitwise OR
    x ^ y		Bitwise XOR
    
Equality compaison
    x === y		Equality
    x != y		inequality
    x =/= y		inequality
rithmetic operations
    x+y
    x+%y
    x+&y
    x-y
    x-%y
    x-&y
    x*y
    x/y
    x%y
Arithmetic comparisons
    x > y
    x >= y
    x < y
    x <= y
Shifts
    x >> y	Arithmetic right shift
    x >> n	Arithmetic right shift
