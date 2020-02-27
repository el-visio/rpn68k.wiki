So, we have data on stack, then what? Most arithmetic operations in rpn68k are just _wrappers for 68000 commands_ like **add**, **sub**, **muls**, **and**, **or**, **eor**, etc. The difference is that instead of specifying values and target addresses they only operate on what is in the stack, usually the topmost two values. The input values are removed from the stack and replaced with the result so in most cases stack size gets smaller (or stays the same with single input value arguments like **neg** or **not**).

Does doing operations in stack sounds unnecessarily complicated to you? Why not just add a value straight in the memory where the end result should be? Yep, if it's only a single value then you're right (and _should_ use standard asm for ticking frame counters etc) - but you should try something more complicated to see why stack is great for arithmetic operations.

## Example

Think the c-style expression for mixing two values with ratio of 0.0 ... 1.0

    result = a + (b - a) * ratio

For this example we'll have the input and output values in a struct pointed by a0 register, ratio is 12-bit fixed point - we'll get to local variables and actual return values later. Also this is SUPER STRICT RPN which is _in no way_ the most efficient method. The beauty of rpn68k is in how the most intuitive way is also the fastest to write and the fastest to execute, but let's get back to this a bit later.

    ld a(a0)        ; Load a
    ld b(a0)        ; Load b
    ld a(a0)        ; Load a
    sub_            ; Substraction operation between two topmost values: 'b - a', 
                    ; input values are replaced with the sub result
    ld ratio(a0)    ; load ratio
    mul12f          ; multiply the topmost values: result of the previous substraction and 'ratio'
    add             ; add the multiplication result and 'a'
                    ; (remember the 'a' we added on the first line?)
    sto result(a0)  ; store the result

This is how it's done RPN style. But as I said it's SUPER STRICT RPN and we _don't need that_. 

In rpn68k syntax it's possible to optionally give arguments for the arithmetic commands. It's the same functionality as if the value was put to stack by the _previous_ **ld** command. The command names are the same, they just behave differently if they are called with an argument.

Of course we can't do that if we want to do operations with results of earlier operations, but if we want to apply an operation between top of stack and a new value then let's do it like this:

    ld a(a0)          ; Load 'a' to the stack
    ldc b(a0)         ; Load 'b' to the stack (cached)
    sub_ a(a0)        ; Substract 'a' from 'b'
    mul12f ratio(a0)  ; Multiply substraction result by 'ratio'
    add_              ; Add multiplication result and 'a'
    sto result(a0)    ; Store to 'result'

One more thing! Since now it's different if we do operations on previous results vs new value we gain advantage if we move the 'a +' to the end as '+ a'

    ldc b(a0)         ; Load 'b' to the stack (cached)
    sub_ a(a0)        ; Substract 'a' from 'b'
    mul12f ratio(a0)  ; Multiply substraction result by 'ratio'
    add_ a(a0)        ; Add multiplication result and 'a'
    sto result(a0)    ; Store to 'result'

Whoa! Seems like we didn't need the stack at all, now it's just an accumulator. The magic of rpn68k! This is how the cached top of stack in d0 is so powerful! Memory is slow, avoid memory.

So, it was a shitty example since we did not need actual stack operations. But you know they could be there when you actually need them, right? 