### The philosophy of rpn68k

The target audience of rpn68k is people who already know how to program the 68000 and some high level language - experience with reverse polish notation is _totally NOT needed_, you'll get it soon enough. If you don't have any ASM experience but are feeling adventurous then rpn68k will be smoother experience than diving into vanilla 68000 but you still need to learn some things about the CPU itself.

So, rpn68k is basically a wrapper that abstracts away the boilerplate from assembly programming and adds automation that helps with implementing arithmetic operations and the application structure. We all know that GOTO is evil, so rpn68k helps to implement the program flow in ways that you know from c or python etc. If / Else / Endif instead of branching around. 

You will still need the know about 68000 registers and addressing modes. These are not abstracted away by rpn68k, it's just here to make your experience less repetitive. As an assembly programmer you will still have total control on how you want to utilize the CPU resources - and this is probably why you are interested in asm programming anyway. These days people have no need to use assembly language unless they REALLY want to. I know I want to!


## Stack operations

Computers are machines that take some data, apply operations then store the data. In reverse polish notation you first _load the values_ in the stack, then apply operations, then _store the result_ - or use it as an input value for other operations.

# ld <addr>
The **ld** command loads a value to the stack to be operated. The argument can be any 68000 addressing mode which you already know, like:

    ld #$abcd                       ; load constant value 
    ld d2                           ; load value from register d2
    ld relative_memory_address(pc)  ; load value from memory (pc-relative)
    ld struct_member(a0)            ; load value from memory relative to a pointer in address register
    ld (a1)+                        ; load value from memory buffer then increment pointer
    ... and so on

Looks familiar, right? It's alien asm command but you know what's going in there - the macro uses what ever addressing mode you throw at it and sends it to -(a7).

Standard operation size is int16 (aka 'word' in 68000 oldspeak) but you can use **ld.l** for loading an int32 - just remember to use the right size for the arithmetic operations too. 

# sto <addr>
This is the complementary command. You probably did some operations between and want to store the result:

    sto d2                 ; store value to register d2
    sto struct_member(a0)  ; store value to memory relative to a pointer in address register
    sto (a1)+              ; store value to memory buffer then increment pointer

Naturally **sto.l** is used to store int32 values - just make sure that top of stack actually is int32, for converting the data size you need to use other methods.


## Are you feeling it?

So, that isn't so weird is it? You now know how to get that data to the stack and how to get it out. 

Next, let's see what can you do with that data!