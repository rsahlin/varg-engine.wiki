# Welcome to the varg-engine wiki!  
## Some random thoughts:  
### Turing Render Engine  
In order to support programmable behavior for a massive number of objects I am creating an opcode based turing engine for organisms (actor objects)  
The goal of the opcodes are to enable behavior on a very large scale  
- more than tens of thousands of objects on a device on par with `Nvidia Orin Nano`  
This means that there will be no room for traditional script (parsed) based programming running on CPU core(s)  
Instead this must run in parallell on GPU.  
  
`Behavior, physics and appearance data`  
  
Each organism (sprite) has a number of data structures that define behavior, physics and appearance.  
The data for each organism is accessed using load & store operators, via structures that are called `builtin` variables.    

`Opcode design considerations`  
Arithmetic operators put result in accumulator, precision is determined by the opcode.  
All opcodes are same size, probably 32 bits, this is to simplify branches and jumps etc.  
  

`Registers`  
By default registers are VEC4, 16 registers each for INT32, INT16, FLOAT16, FLOAT32


`Load & Store operators`  
These operators load or store values in or from builtin behavior structs.  

LD DEST,SOURCE  
ST SOURCE,DEST  
  
`LD R16_0, POS`  - loads the object position into VEC4 float16
`ST R16_0, POS`  - stores the VEC4 float16 object position

`Arithmetic operators`  
All arithmetic operators have a precision qualifier, this controlls the precision of the calculations.  
Implicit conversion shall be avoided.  
  
`Builtin`  
  
Data structures that provide the organism data.  
`BODY`  
MASS - float  
DRAG - float  
MAX_SPEED - float  
TRANSLATION - vec4  
ROTATION - vec4 [quaternion]  
SCALE - vec4  
MOVEMENT - vec4  
KA_INDEX - int  
  
`KINETIC ACCELERATOR`  
FORCE - vec4 [direction + power]  
THROTTLE - float [0 - 1.0]  
  
