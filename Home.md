1. Instructions You Should Know

Which instructions are most used in writing a program? 
From my experience, it is these (42 total): 

A, AH, AR				Add
BAL, BALR, BAS, BASR, BASSM, BC, BCR	Branch
C, CL, CH, CLC, CLI			Compare
EX					Execute
ICM, IC	 				1 Byte Load
L, LH, LR, LTR, LM			2 and 4 Byte Load
LA					Address Calculation
MVC, MVI				Data Movement
NC, NI, OC, OI, XR, XC			Logical Operations (AND, OR, XOR)
PACK, UNPK				Decimal/Character Conversion (Pack, Unpack)
SLL, SRL				Shift
ST, STC, STCM, STM			Store
TM					Bit Test
TR					Translate

There are some other useful instructions, but these are beyond the scope of this tutorial:  

BXH, BXLE, CLR, CLCL, CS, CVB, CVD, ED, MVCL, N, NR, O, OR, SAC

Some special applications will also be discussed, as needed: 

Convert a virtual address to a real address - LRA (Load Real Address)
Know the key of each page - IVSK (Insert Virtual Storage Key)
Branch with a memory switch - PC (Program Call)
(A recent macro to be used with care.  Also, for example, the STORAGE macro)
Serialization instruction for a multi-task setting - CS (Compare and Swap)

Be careful to avoid confusing assembler mnemonics with their actual usage, as these may sometimes differ. 
For example, LA (Load Address) instructions may be used for binary arithmetic operations, as well as calculation of an address. Also, the NOP (do nothing) instruction in SYSTEM/370 is a 'BCR 0,0' but does NOT actually branch.  It is used for alignment (4-BYTES). In addition there are the floating point instructions, but these are rarely used except for scientific programming.
