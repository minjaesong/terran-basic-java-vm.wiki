## LOADBYTE(destination, source, peripheral)

Loads destination register with a byte from address (NOT at offset) stored in source register, in the device (IRQ) stored in peripheral register.

```Rd = dev[Rperi].mem[Rs]```

Rs should contain memory address, NOT an offset.
## LOADHWORD(destination, source, peripheral)

Loads destination register with a halfword (two consecutive bytes) from address stored in source register, in the device (IRQ) stored in peripheral register.

```Rd = dev[Rperi].mem[Rs]```

Rs should contain memory address, NOT an offset.
## LOADWORD(destination, source, peripheral)

Loads destination register with a full word (four consecutive bytes) from address stored in source register, in the device (IRQ) stored in peripheral register.

```Rd = dev[Rperi].mem[Rs]```

Rs should contain memory address, NOT an offset.
## LOADWORDILO/LOADWORDIHI(destination, halfword immediate)

Loads destination register with a halfword immediate. If you are loading a byte/halfword, only the LO part is needed; if you are loading a full word, you must string LO and HI together.

```Rd = immediate```

Consisted with two opcodes to write high/low bytes.
## LOADWORDIMEM(destination, memory address offset)

Loads destination register with a full word from specified memory address.

```Rd = mem[offset]```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## STOREBYTE(destination, source, peripheral)

Stores a byte from destination register to address (NOT an offset) stored in source register, in the device (IRQ) stored in peripheral register.

```dev[Rperi].mem[Rs] = Rd```


## STOREHWORD(destination, source, peripheral)

Stores a halfword (two consecutive bytes) from destination register to address stored in source register, in the device (IRQ) stored in peripheral register.

```dev[Rperi].mem[Rs] = Rd```


## STOREWORD(destination, source, peripheral)

Stores a full word (four consecutive bytes) from destination register to address stored in source register, in the device (IRQ) stored in peripheral register.

```dev[Rperi].mem[Rs] = Rd```


## STOREHWORDI(destination, peripheral, halfword immediate)

Stores a halfword immediate from address stored in destination register.

```dev[Rperi].mem[Rd] = immediate```


## STOREWORDIMEM(destination, memory address offset)

Stores a full word from destination register to specified memory address offset.

```mem[offset] = Rd```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## PUSH(pushvalue (register))

Push whatever value in the destination register into the stack.

```stack <- PushValue```


## POP()

Pop whatever value in the stack and write the value to the register.

```Rd <- stack.pop()```

If Rd is zero, popped value will go to the LR register.
## CMP/CMPII(lhand, rhand (registers))

Make a comparison. Two arguments are both integer.

```Rcmp = rHand - lHand```


## CMPFI(lhand, rhand (registers))

Make a comparison. Lhand is float, Rhand is integer.

```Rcmp = rHand - lHand```


## CMPIF(lhand, rhand (registers))

Make a comparison. Lhand is integer, Rhand is float.

```Rcmp = rHand - lHand```


## CMPFF(lhand, rhand (registers))

Make a comparison. Two arguments are both float.

```Rcmp = rHand - lHand```


## JMP(memory address offset)

Unconditionally jump to the memory address.

```pc = offset```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## JZ(memory address offset)

Jump to the memory address, if rCMP is equal to zero.

```if (rCMP == 0) pc = offset```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## JNZ(memory address offset)

Jump to the memory address, if rCMP is not equal to zero.

```if (rCMP != 0) pc = offset```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## JGT(memory address offset)

Jump to the memory address, if rCMP is greater than zero.

```if (rCMP > 0) pc = offset```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## JLS(memory address offset)

Jump to the memory address, if rCMP is less than zero.

```if (rCMP < 0) pc = offset```

You can only address xxx0h, xxx4h, xxx8h, xxxCh addresses; offset is a forementioned memory address divided by four.
## JFW(number of words to jump)

Unconditionally increments the program counter.

```pc += words```


## JBW(number of words to jump)

Unconditionally decrements the program counter.

```pc -= words```


## JSRI(memory address offset)

Jump to the arbitrary subroutine.

```stack <- current PC; pc <- immediate```


## CALL(command, peripheral)

Calls the device at specified IRQ number with provided command stored in the register.

```dev[IRQ].call(Rd)```


## MEMSIZE(peripheral)

Saves the memory size of specified peripheral into the register.

```Rd <- dev[IRQ].memSize```

IRQ 0 for the main memory.
## INT(interrupt)

Will JSR to the interrupt by referring the Interrupt Vector using given interrupt

```JSRI(LOADWORDIMEM(interrupt * 4))```


## NOP()

Does nothing. This instruction is guaranteed to finish in single cycle.

```Nop```

The other types of NOPs, e.g. MOV r1, r1; XCHG r4, r4; etc. is not guaranteed to finish in single cycle.
