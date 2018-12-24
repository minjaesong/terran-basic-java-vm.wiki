## ADD(Rd, Rs, Rm : Float)

### *Add*

Adds two numbers in registers and stores the result in the register.

```Rd = Rs + Rm```


## SUB(Rd, Rs, Rm : Float)

### *Subtract*

Subtracts two numbers in registers and stores the result in the register.

```Rd = Rs - Rm```


## MUL(Rd, Rs, Rm : Float)

### *Multiply*

Multiplies two numbers in registers and stores the result in the register.

```Rd = Rs * Rm```


## DIV(Rd, Rs, Rm : Float)

### *Divide*

Divides two numbers in registers and stores the result in the register.

```Rd = Rs / Rm```


## POW(Rd, Rs, Rm : Float)

### *Powerof*

Raises to power of numbers in registers and stores the result in the register.

```Rd = Rs ^ Rm```

Zero to the zeroth power must be evaluated to 1.0
## MOD(Rd, Rs, Rm : Float)

### *Modulo*

Modulos numbers in registers and stores the result in the register.

```Rd = Rs % Rm```


## ADDINT(Rd, Rs, Rm : Int32)

### *Add Integer*

Adds two integers in registers and stores the result in the register.

```Rd = Rs + Rm```


## SUBINT(Rd, Rs, Rm : Int32)

### *Subtract Integer*

Subtracts two integers in registers and stores the result in the register.

```Rd = Rs - Rm```


## MULINT(Rd, Rs, Rm : Int32)

### *Multiply Integer*

Multiplies two integers in registers and stores the result in the register.

```Rd = Rs * Rm```


## DIVINT(Rd, Rs, Rm : Int32)

### *Divide Integer*

Divides two integers in registers and stores the result in the register.

```Rd = Rs / Rm```


## POWINT(Rd, Rs, Rm : Int32)

### *Powerof Integer*

Raises to power of two integers in registers and stores the result in the register.

```Rd = Rs ^ Rm```

Zero to the zeroth power must be evaluated to 1
## MODINT(Rd, Rs, Rm : Int32)

### *Modulo Integer*

Modulos two integers in registers and stores the result in the register.

```Rd = Rs % Rm```


## SHL(Rd, Rs, Rm : Int32)

### *Bitwise Shift Left*

Shifts to left an integer by specific amount and stores the result in the register.

```Rd = Rs << Rm```


## SHR(Rd, Rs, Rm : Int32)

### *Bitwise Signed Shift Right*

Signed shifts to left an integer by specific amount and stores the result in the register.

```Rd = Rs >> Rm```

This is logical shift-right; the negative sign will be preserved.
## USHR(Rd, Rs, Rm : Int32)

### *Bitwise Unsigned Shift Right*

Shifts to right an integer by specific amount and stores the result in the register.

```Rd = Rs >>> Rm```


## AND(Rd, Rs, Rm : Int32)

### *Bitwise And*

Calculates binary AND of two integers and stores the result in the register.

```Rd = Rs AND Rm```


## OR(Rd, Rs, Rm : Int32)

### *Bitwise Or*

Calculates binary OR of two integers and stores the result in the register.

```Rd = Rs OR Rm```


## XOR(Rd, Rs, Rm : Int32)

### *Bitwise Xor*

Calculates binary AND of two integers and stores the result in the register.

```Rd = Rs XOR Rm```


## ABS(Rd, Rs : Float/Int32)

### *Absolute*

Turns negative number into a positive.

```Rd = |Rs|```

This function will work for both Int32 and Float.
## SIN(Rd, Rs : Float)

### *Sine*

Calculates trigonometric sine of given angle and stores the result in the register.

```Rd = Sin(Rs)```

The angle is in radians.
## COS(Rd, Rs : Float)

### *Cosine*

Calculates trigonometric cosine of given angle and stores the result in the register.

```Rd = Cos(Rs)```

The angle is in radians.
## TAN(Rd, Rs : Float)

### *Tangent*

Calculates trigonometric tangent of given angle and stores the result in the register.

```Rd = Tan(Rs)```

The angle is in radians.
## FLOOR(Rd, Rs : Float)

### *Floor*

Floors the given number and stores the result in the register.

```Rd = Floor(Rs)```


## CEIL(Rd, Rs : Float)

### *Ceiling*

Ceilings the given number and stores the result in the register.

```Rd = Ceil(Rs)```


## ROUND(Rd, Rs : Float)

### *Round*

Rounds the given number and stores the result in the register.

```Rd = Round(Rs)```


## LOG(Rd, Rs : Float)

### *Log*

Caltulates the natural logarithm of given number and stores the result in the register.

```Rd = Log(Rs)```

The base is 'e', the Euler's number.
## RNDI(Rd: Int)

### *Random Integer*

Generates a random integer and stores the result in the register.

```Rd = Rndint()```


## RND(Rd: Float)

### *Random*

Generates a random number and stores the result in the register.

```Rd = Rnd()```


## SGN(Rd, Rs : Float)

### *Sign*

Gets the sign of the given number and stores the result in the register. If the number is greater than zero, 1.0 will be returned; if less than zero, -1.0 instead; otherwise, it's 0.

```Rd = (Rs > 0) ? 1.0 : (Rs < 0) ? -1.0 : 0.0```


## SQRT(Rd, Rs : Float)

### *Square Root*

Square roots the given number and stores the result in the register.

```Rd = Rs ^ (1 / 2)```


## CBRT(Rd, Rs : Float)

### *Cubic Root*

Cubic roots the given number and stores the result in the register.

```Rd = Rs ^ (1 / 3)```


## INV(Rd, Rs : Float)

### *Invert*

Inverts the number by the multiplication operation. That is, constant 1.0 is divided by the given number and the result is stored in the register.

```Rd = 1 / Rs```


## RAD(Rd, Rs : Float)

### *Radian*

Converts degrees angle of given number into radians and stores the result in the register.

```Rd = Rs * (PI / 180)```


## NOT(Rd, Rs : Int32)

### *Bitwise Not*

Inverts the bits of the integer and stores the result in the register.

```Rd = NOT Rs```


## HALT()

### *Halt*

Immediately halts the machine.

``` ```

Execution will immediately terminate. Manual reset of the machine is required.
## YIELD()

### *Yield*

Yields the current program so that the other can be executed by the machine.

``` ```

Machine will pause execution at this point when yielding is requested from the host.
## PAUSE()

### *Pause*

Immediately pauses the current program.

``` ```

Machine will pause itself unconditionally.
## JCTX(Rd : Int32)

### *Jump With New Context*

Jumps to the new context (program), leaving current context untouched.

```PUSH(current context ID); pc <- CONTEXT_TO_PC(Rs)```


## RCTX()

### *Return With Old Context*

Leaves current context (program) and returns to the old context stored in the stack.

```pc <- CONTEXT_TO_PC(POP())```

Top of the stack must contain the context ID to return.
## MOV(Rd, Rs : Int32)

### *Register Move*

Writes whatever stored in a register to the other register.

```Rd <- Rs```


## XCHG(Rd, Rs : Int32)

### *Register Exchange*

Exchanges contents of two registers.

```Rd <-> Rs```


## INC(Rd : Int32)

### *Register Increment*

Increments the value contained in the register by one.

```Rd += 1h```

Increment is in integer.
## DEC(Rd : Int32)

### *Register Decrement*

Decrements the value contained in the register by one.

```Rd -= 1h```

Decrement is in integer.
## MALLOC(Rd, Rs : Int32)

### *Malloc*

Allocates the memory with given capacity and stores its pointer to the register.

```Rd = allocated memory pointer; Rs = size in bytes```


## FREE()

### *Free*



```(TBA, likely be unimplemented, DO NOT USE!!!)```


## FTOI(Rd : Int32, Rs : Float)

### *Float To Int*

Casts given number into an integer and stores the result in the register.

```Rd = (int) Rs```


## ITOF(Rd : Float, Rs : Int32)

### *Int To Float*

Casts given integer into a number and stores the result in the register.

```Rd = (float) Rs```


## ITOS(Rd, Rs : Int32)

### *Int To String*

Writes string representation of the integer to the memory and stores its pointer to the register.

```Rd <- (string pointer) Rs.intToString()```

The memory offset is to be expected, not the actual address.
## STOI(Rd, Rs : Int32)

### *String To Int*

Converts the string into a decimal integer and stores the result in the register.

```Rd <- (int) Rs```

The memory offset is to be expected, not the actual address.
## FTOS(Rd : Int32, Rs : Float)

### *Float To String*

Writes string representation of the number to the memory and stores its pointer to the register.

```Rd <- (string pointer) Rs.floatToString()```

The memory offset is to be expected, not the actual address.
## STOF(Rd : Float, Rs : Int32)

### *String To Float*

Converts the string into a decimal number and stores the result in the register.

```Rd <- (float) Rs```

The memory offset is to be expected, not the actual address.
## ITOX(Rd, Rs : Int32)

### *Int To Hexstring*

Writes hexadecimal string representation of the integer to the memory and stores its pointer to the register.

```ITOS except hexadecimal```

The memory offset is to be expected, not the actual address.
## XTOI(Rd, Rs : Int32)

### *Hexstring To Int*

Converts the string into a hexadecimal integer and stores the result in the register.

```STOI except hexadecimal```

The memory offset is to be expected, not the actual address.
## JSR(Rd : Int32)

### *Jump To Subroutine*

Jumps to the subroutine (memory address) given in the register. Current program counter is pushed to the stack.

```PUSH(pc); JMP(addr)```

The actual address is to be expected.
## RETURN()

### *Return*

Returns to the underlying subroutine (memory address) stored in the stack.

```pc <- POP()```

The actual address is to be expected.
