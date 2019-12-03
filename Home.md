# API Specification for Saving and Loading Presets - v0.2
The NDLR can communicate via ‘serial over USB’ via serial commands to read/write
the Presets, Patterns, Rhythms, & Chord Sequences. There is some boundary condition checking however
it is not bullet proof.

This is not a Preset librarian app but can be used to create such an application. If
you are handy cutting and pasting, you could use these commands to clumsily save and
load your data in a terminal app.

## Serial Terminal
[Cool Term](https://download.cnet.com/CoolTerm/3000-2094_4-10915882.html) is a serial terminal program that was tested and available at CNET. We do not endorse CoolTerm or take responsibility if you download a virus etc. Always download with caution! :-)
For debug testing…
In menu: Connection -> Options turn on “line mode” via radio button
In menu: Connection -> Options turn on “local echo”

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

## The NDLR RHYTHMS…
### 1) Read the Rhythms from all 20 NDLR memory slots (21-40). 
The results are formatted the same way the Write command expects. Note there is no carriage return between the “<…>”.

**Command**: `<c>`

**Send**: `<c>`

**Result**:

> Dump Rhythms:

> <Rhym21-127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127>

> <Rhym22-127,128,95,128,127,128,95,128,127,128,95,128,127,128,95,85,127,128,100,128,75,128,50,128,75,128,100,128,127,128,127,127>

> <Rhym23-127,0,0,127,0,0,0,95,127,0,0,127,75,0,0,95,127,0,0,127,0,0,0,95,127,0,0,127,75,0,0,95>

> <Rhym24-127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90,127,90>

> <Rhym25-127,90,90,90,127,90,90,90,127,90,90,90,127,90,90,90,127,90,90,90,127,90,90,90,127,90,90,90,127,90,90,90>

> <Rhym26-127,100,100,100,127,100,100,100,127,100,100,100,127,100,100,127,100,100,100,127,100,100,100,127,127,100,100,127,127,100,100,127>

> <Rhym27-20,30,40,50,60,70,80,90,120,110,100,90,80,70,60,50,20,30,40,50,60,70,80,90,120,110,100,90,80,70,60,50>

> <Rhym28-127,100,100,127,100,100,127,100,100,127,100,127,127,100,100,127,100,100,127,100,100,127,100,127,127,100,100,127,100,100,127,100>

> <Rhym29-90,0,90,0,127,100,90,0,127,128,128,0,90,0,90,0,127,100,90,0,127,128,128,0,90,0,90,0,127,100,90,0>

> <Rhym30-0,127,127,0,127,0,127,127,0,127,0,127,0,127,127,0,127,127,0,127,0,127,0,0,0,0,0,0,0,0,0,0>

> <Rhym31-90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127,127,90,127>

> <Rhym32-90,127,127,90,127,127,90,127,127,90,127,90,127,127,90,127,127,90,127,127,90,127,90,127,127,90,127,127,90,127,127,90>

> <Rhym33-90,127,127,90,127,127,90,127,0,90,127,127,90,127,127,90,127,90,127,127,90,127,127,90,127,0,90,127,127,90,127,127>

> <Rhym34-127,0,100,0,115,0,100,0,127,0,100,0,115,0,100,0,127,0,100,0,115,0,100,0,127,0,100,0,115,0,100,0>

> <Rhym35-127,127,127,127,127,0,127,127,127,127,127,0,127,127,127,127,127,0,127,127,127,127,127,0,127,127,127,127,127,0,127,127>

> <Rhym36-127,127,127,127,127,127,0,127,127,127,127,127,127,0,127,127,127,127,127,127,0,127,127,127,127,127,127,0,127,127,127,127>

> <Rhym37-127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,0>

> <Rhym38-127,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,127,0,127,127,127,127,0>

> <Rhym39-127,127,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,127,127,0,127,127>

> <Rhym40-127,127,127,127,127,127,127,127,127,127,0,127,127,127,127,127,127,127,127,127,127,0,0,0,0,0,0,0,0,0,0,0>

### 2) Write a Rhythm to The NDLR. 
Note there is no carriage return between the “<…>”.

**Command**: `<Rhym##-(32 x values)>, Rhym##=21-40, value 0-128, 0=rest, 1-127=vel,`
`128=tie.`

**Send**: `<Rhym39-0,40,80,120,40,50,60,70,80,127,127,127,127,127,127,127,`
`127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127>`

**Result**:

> SUCCESS39

There is a verbose mode if you want some feedback on errors "ERRxx", switch the "y"
with a "V".

**Command**: `<RhVm##-…>`

**Send**: `<Rhym39-0,40,80,120,40,50,60,70,80,127,127,127,127,127,127,127,
127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127>`

**Result**:

> Verbose mode...

> SUCCESS39

**Send**: `<RhVm39-0,40,80,120,40,50,60,70,80,127,127,127,127,127,127,127,
127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,99>`

**Result**:

> Verbose mode...

> Params of count > 31 are being ignored

> ERR39

**Send**: `<RhVm39-299,40,80,120,40,50,60,70,80,127,127,127,127,127,127,127,
127,127,127,127,127,127,127,127,127,127,127,127,127,127,127,127>`

**Result**:

> Verbose mode...

> Param out of bounds: Rhym[38][0]=299 which is > 127

> ERR39

### 3) Save a Rhythm to The NDLR memory.

**Command**: `<STRRhym##>, (## = 21-40)`

**Send**: `<STRRhym31>`

**Result**:
> SUCCESS31

## The NDLR CHORD SEQUENCES…
### 1) Read the Chord Seqs from all 5 NDLR memory slots (1-5).
The results are formatted the same way the Write command expects. Note there is no carriage return between the “<…>”.

**Command**: `<d>`

**Send**: `<d>`

**Result**:

Dump Chord Sequence:

> <CSeq1-10,0,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0>

> <CSeq2-14,0,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0>

> <CSeq3-18,0,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0>

> <CSeq4-22,0,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0>

> <CSeq5-29,0,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
> 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0>

### 2) Write a Chord Seq to The NDLR. 
Note there is no carriage return between the “<…>”.

**Command**: `<CSeq#-(18 x 5 ‘A’ values), (8 x 2 ‘B’ values)>, #=1-5.
‘A’ (Chord Attribs) val1-5: beat=0-32, Deg=1-7, Type=1-7, Key=1-12, Mode=1-15.
‘B’ (Section Repeat) val1-2: ChordSec=1-3, Repeats=0-8.`

**Send**: `<CSeq3-16,1,1,1,1,16,4,1,1,1,16,5,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
16,2,2,1,1,24,3,2,1,1,16,6,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
16,1,1,1,1,16,4,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
1,2,2,1,1,2,3,2,2,2,1,0,1,0,1,0>

**Result**: 

> SUCCESS3

There is a verbose mode if you want some feedback on errors "ERRxx", switch the "e"
with a "V".

**Command**: `<CSVq##-…>`

**Send**: `<CSVq3-16,1,1,1,1,16,4,1,1,1,16,5,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
16,2,2,1,1,24,3,2,1,1,16,6,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
16,1,1,1,1,16,4,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,0,1,1,1,1,
1,2,2,1,1,2,3,2,2,2,1,0,1,0,1,0>`

**Result**:

> Verbose mode...

> SUCCESS3
