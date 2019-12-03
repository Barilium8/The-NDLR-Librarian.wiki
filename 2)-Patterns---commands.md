## The NDLR PATTERNS…
### 1) Read the Patterns from all 20 NDLR memory slots (21-40). 
The first number is the Pattern Type (20,40,60), the following 16 numbers are the step values. The results are formatted the same way the Write command expects.

**Command**: `<b>`

**Send**: `<b>`

**Result**:

> Dump Patterns:

> <Patt21-20,0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15>

> <Patt22-20,0,0,3,3,1,1,5,5,2,2,0,0,4,4,2,1>

> <Patt23-20,4,3,2,3,2,1,2,1,6,5,4,5,4,3,2,2>

> <Patt24-20,0,1,2,0,1,2,0,1,2,0,1,2,0,1,2,3>

> <Patt25-20,1,2,3,4,5,6,4,3,2,4,6,8,10,7,5,3>

> <Patt26-20,0,2,4,6,8,6,4,2,0,2,4,6,0,2,4,6>

> <Patt27-20,0,4,1,4,2,4,3,4,4,4,5,4,6,4,7,4>

> <Patt28-20,4,5,6,7,5,6,7,8,6,7,8,9,7,9,11,13>

> <Patt29-20,8,6,5,6,4,3,5,8,10,11,12,9,7,9,7,6>

> <Patt30-20,0,1,2,3,6,7,8,9,1,2,3,4,5,6,7,8>

> <Patt31-20,4,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10>

> <Patt32-20,1,2,3,2,3,4,3,5,1,2,3,2,3,4,3,5>

> <Patt33-40,0,3,7,3,10,7,14,10,18,10,3,10,14,11,3,7>

> <Patt34-20,3,5,6,5,9,8,9,10,3,5,6,5,9,8,9,10>

> <Patt35-20,2,2,2,0,0,0,1,1,3,3,4,5,6,4,4,3>

> <Patt36-20,1,3,5,9,8,7,6,1,3,5,8,5,9,6,10,7>

> <Patt37-40,15,14,12,20,19,18,13,14,17,15,27,25,19,12,13,14>

> <Patt38-40,26,25,24,36,29,27,30,34,37,36,36,24,29,31,32,36>

> <Patt39-40,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37>

> <Patt40-60,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30>

### 2) Write a Pattern to The NDLR.

**Command**: `<Patt##-PattType##,(16 x values)>, Patt##=21-40, PattType=20,40,60`

**Send**: `<Patt31-20,4,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10>`

**Result**: 

> SUCCESS31

There is a verbose mode if you want some feedback on errors "ERRxx", switch the 1st "t" with a "V".

**Command**: `<PaVt##-…>`

**Send**: `<PaVt31-20,4,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10>`

**Result**:

> Verbose mode...

>SUCCESS31

**Send**: `<PaVt31-20,4,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10,99>`

**Result**:

> Verbose mode...

> Params of count > 17 are being ignored

> ERR31

**Send**: `<PaVt31-25,4,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10>`

**Result**:

> Verbose mode...

> Bad Pattern Type (valid=20,40,60) input val=25

> ERR31

**Send**: `<PaVt31-25,54,3,5,2,1,3,4,5,7,10,11,13,12,8,7,10>`

**Result**:

> Verbose mode...

> Param out of bounds: Patt[31][0]=54 which is > 20

> ERR31

### 3) Save a Pattern to The NDLR memory.
**Command**: 
`<STRPatt##>, (## = 21-40)`

**Send**: 

`<STRPatt31>`

**Result**: 

> SUCCESS31