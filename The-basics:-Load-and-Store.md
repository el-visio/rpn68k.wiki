## Stack operations

Computers are machines that take some data, apply operations then store the data. In reverse polish notation you first _load the values_ in the stack, then apply operations, then _store the result_ - or use it as an input value for other operations.

# ld <addr>
### Load value to stack
The **ld** command loads a value to the stack to be operated. The argument can be any 68000 addressing mode which you already know, like:

    ld #$abcd                       ; load constant value 
    ld d2                           ; load value from register d2
    ld relative_memory_address(pc)  ; load value from memory (pc-relative)
    ld struct_member(a0)            ; load value from memory relative to a pointer in a0
    ld (a1)+                        ; load value from memory buffer then increment pointer
    ... and so on

Looks familiar, right? It's an alien asm command but you know what's going in there - the macro uses what ever addressing mode you throw at it and sends it to -(a7).

Standard operation size is int16 (aka 'word' in 68000 oldspeak) but you can use **ld.l** for loading an int32 - just remember to use the right size for the arithmetic operations too. 


# ldc
### Load value (cached)
I hate to go into optimization business right away but this command needs to be on this page. This is an alternative to **ld** but instead of the stack it loads the value into d0.

    ldc #$abcd                       ; load constant value 
    ldc d2                           ; load value from register d2
    ldc relative_memory_address(pc)  ; load value from memory (pc-relative)
    ldc struct_member(a0)            ; load value from memory relative to a pointer in a0
    ldc (a1)+                        ; load value from memory buffer then increment pointer
    ... and so on

In rpn68k the d0 register has a special purpose as _the cached top of stack_ - basically an accumulator. Further operations will be done directly on d0 instead of memory-based stack so they will be as fast as possible. This is where the power of rpn68k lies, there is _no performance hit_ compared to vanilla assembly when you know how to use it.

If d0 used to contain old top of stack it will be pushed to the actual stack in memory, all this stuff is automated with the rpn68k macros. **ld** and **ldc** can be used interchangeably and your application will do all the same things. _You can't mess up here_, the only difference is in execution speed.

Don't think about this too much right away, continue learning about rpn68k and later read Optimization: rpn68k best practices. 

And naturally you can use **ldc.l** for int32 operation.


# sto <addr>
### Store value
This is the complementary command. You probably did some operations between and want to store the result:

    sto d2                 ; store value to register d2
    sto struct_member(a0)  ; store value to memory relative to a pointer in address register
    sto (a1)+              ; store value to memory buffer then increment pointer

Naturally **sto.l** is used to store int32 values - just make sure that top of stack actually is int32, for converting the data size you need to use other methods.


## Are you feeling it?

So, that isn't so weird is it? You now know how to get that data to the stack and how to get it out. 

Next, let's see what can you do with that data!