## The NDLR PRESETS…

### 1) Read a preset from all or one of The NDLR memory slots, 1-8. The results are
### formatted the same way the Write command expects.

**Command**: `<a> or <a#>, (# = 1-8)`

**Send**: `<a1>`

**Result**:

> Dump RAW Preset:1

> <PreL01-50,0,4,1,0,0,0,63,26,1,5,0,0,0,0,1,3,7,0,0>

> <PreL02-64,0,3,1,0,0,0,75,19,0,1,0,0,0,0,1,1,1,0,0>

> <PreL03-4,1,10,2,0,0,0,75,5,1,0,0,0,0,0,100,7,1,0,0>

> <PreL04-100,1,1,60,0,0,0,100,12,0,1,0,0,0,0,1,1,1,0,0>

> <PreL05-8,0,7,2,12,21,8,7,15,127,5,0,0,0,0,63,21,21,0,0>

> <PreL06-1,0,1,6,50,50,50,2,16,127,1,0,0,0,0,0,1,1,0,0>

> <PreL07-1,0,4,0,13,22,9,4,1,127,0,0,0,0,0,0,3,18,0,0>

> <PreL08-0,21,0,1,50,50,50,100,1,75,0,0,0,0,0,0,5,0,0,0>

> <PreL09-8,0,7,1,0,1,1,0,4,0,21,0>

> <PreL10-6,0,8,2,0,2,3,0,8,0,14,0>

Pre = Preset, L = Line, nn = _line number_



### 2) Write a Preset layer to The NDLR. NOTE: This requires 10 layer writes for ONE
### full preset.

**Command**: `<PreL##-(20 x params)>, (## = 01-10)`

**Send**: `<PreL01-50,0,4,1,0,0,0,63,26,1,5,0,0,0,0,1,3,7,0,0>`

**Result**:
> SUCCESS01

There is a verbose mode if you want some feedback on errors "NACKxx", switch
the "e" with a "V".

**Command**: `<PrVL##-(20 x params)>, (## = 01-10)`

**Send**: `<PrVL01-60,0,4,1,0,0,0,63,26,1,5,0,0,0,0,1,3,7,0,0>`

**Result**:

> Verbose mode...

> SUCCESS01

**Send**: `<PrVL01-60,0,4,1,0,0,0,63,26,1,5,0,0,0,0,1,3,7,0,0,99>`

**Result**:

> Verbose mode...

> Too many Params (>20), received:21 in L=1

> ERR01

**Send**: `<PrVL01-460,0,4,1,0,0,0,63,26,1,5,0,0,0,0,1,3,7,0,0,99>`

**Result**:

> Verbose mode...

> Param out of bounds: Layer=1 Preset Param[0][0]. KnobVal=4600

> ERR01

### 3) Store (STR) a preset to The NDLR memory.

**Command**: <STRPre#>, (# = 1-8)

**Send**: `<STRPre5>`

**Result**:
> SUCCESS5


