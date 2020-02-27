So, we have data on stack, then what? Most arithmetic operations in rpn68k are just _wrappers for 68000 commands_ like *add*, *sub*, *muls*, *and*, *or*, *eor*, etc. The difference is that instead of specifying values and target addresses they only operate on what is in the stack, usually the topmost two values. The input values are removed from the stack and replaced with the result so in most cases stack size gets smaller (or stays the same with single input value arguments like *neg* or *not*).

Does doing operations in stack sounds unnecessarily complicated to you? Why not just add a value straight in the memory where the end result should be? Yep, if it's only a single value then you're right (and _should_ use standard asm for ticking frame counters etc) - but you should try something more complicated to see why stack is great for arithmetic operations.

## Example

Think the c-style expression for mixing two values with ratio of 0.0 ... 1.0

    result = a + (b - a) * ratio

For this example we'll have the input and output values in a struct pointed by a0 register, ratio is 12-bit fixed point - we'll get to local variables and actual return values later. Also this is SUPER STRICT RPN which is _in no way_ the most efficient method. The beauty of rpn68k is in how the most intuitive way is also the fastest to write and the fastest to execute, but let's get back to this later.

    ld a(a0)        ; Load a
    ld b(a0)        ; Load b
    ld a(a0)        ; Load a
    sub_            ; Substraction operation between two topmost values: 'b - a', 
                    ; input values are replaced with the sub result
    ld ratio(a0)    ; load ratio
    mul12f          ; multiply the topmost values: result of the previous substraction and 'ratio'
    add             ; add the multiplication result and a - remember the a we added on the first line? 
    sto result(a0)  ; store the result

