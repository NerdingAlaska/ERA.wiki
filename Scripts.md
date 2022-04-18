# *era_assembler.py*
*era_assembler.py* executes the parsing of microcode and assembly instruction definitions, processing according to configuration flags and files, and outputs the necessary ROM files to be loaded into the CPU ROMs. 

The program will seek out the arch folder which will be expected to contain the following files: microcode.txt, assembly.txt, and flags.txt

The formatting of microcode.txt is given at parser.py 

*The following is the original documentation in the file for the first version. It will be edited and transferred above to describe the correct files and formatting the assembler expects.*

When the -a flag is set the compiler will first parse microcode.txt into a dictionary which it will use to generate the hex codes for each 
assembly instruction step, outputting a new CPUROM to be uploaded into bb's CPU ROM. It will also generate a file that maps the assembly instructions
to the binary codes that the compiler assigns. It assigns these simply by the order in which they are listed in assembly.txt. flags.txt will 
be parsed to ensure that the CPUROM will be created with the appropriate microcode for the appropriate flags.
Whether or not the -a flag is set the program will now parse the assembly.txt file into a dictionary that will be used to translate the programs
in the programs folder.

The programs folder is expected to hold all of the user-defined programs that one wishes to include in bb's RAM. bb assembly code is defined in the 
documentation, and each program file should be named in the convention programname.txt. 
Each program file will be evaluated to ensure that it can be compiled, and assuming that it is free of syntax errors the compiler will compile the
program and generate the program manifest so that there is a map of available programs and what memory address they can be accessed at. 
Additionally, the compiler will recognize comments and labels to make the process of defining jumping much simpler for the user. 

Each program file will be expected to be formatted as such:
```
#Label1 Defining a label
LDA P10000000 Loading register A from program RAM
ADD P10000001 Adding to register A a value from program RAM
WRI P10000000 Writing back to program RAM the new sum
JMP #Label1 Jump back to the label we defined earlier
```

The compiler will take care of any necessary address substitutions for the labels, as well as any other translation that needs to occur. 
For the moment the compiler will not attempt to optimize any code, but simply translate the assembly instructions into the correct codes for the RAM.

The compiler will generate the compiledRAM file as well as the programManifest.txt so that the user can see how the compiler has mapped the programs
into memory.

# *parser.py*
*parser.py* provides functions to parse the microcode and assembly instruction definitions from their respective files and into a form that can be used by the assembler. 

## `parse_microcode()`
`parse_microcode()` examines [*microcode.txt*](https://github.com/NerdingAlaska/ERA/blob/main/arch/microcode.txt) and expects the following formatting:

`CONTROL_LINE_NAME CONTROL_LINE_NUMBER (int) [Description]`

For example:

```#CL0
MAR0I 0 Memory address register 0 input from data bus
MAR0O 1 Memory address register 0 output to data bus
.
.
.
#CL1
.
.
.
```

Lines beginning with # are ignored and are used to denote which groups of control signals are grouped into control lines.
The first string of characters is treated as the code for the control signal, followed by a space and the integer defines which bit in the microcode ROM will be set high to enable this control signal. All other information on the line is ignored and used as a comment.
Control signals can appear in any order and are grouped sequentially for the convenience of the programmer.
Consideration has been given to which control signals have been allocated to which control lines in order to simplify wiring from the CPU to the other components. 

## `parse_flags()`
`parse_flags()` examines [*flags.txt*](https://github.com/NerdingAlaska/ERA/blob/main/arch/flags.txt) and expects the following formatting:

`FLAG_LETTER FLAG_BIT_NUM [Description]`

For example:

```
C 1 Carry flag
Z 2 Zero flag
.
.
.
```

the first word is the symbol that represents the flag code that will be used in the assembly.txt file. The integer value is the bit
in the status register that the flag occupies. Comments can be added after a space and will be ignored by the parser.

## `parse_assembly()`
`parse_assembly()` examines [*assembly.txt*](https://github.com/NerdingAlaska/ERA/blob/main/arch/assembly.txt) and expects the following formatting:

```
#OPCODE [FLAGS] [ARGUMENT_BYTE] [CUSTOM_AFFIX]
[CUSTOM PREFIX IF CUSTOM_AFFIX SET]
CLX, CLY
CLZ, CLQ
[CUSTOM SUFFIX IF CUSTOM_AFFIX SET]
```

For example:

```
#ADD 
```

Each opcode may have a different definition based on what flag configuration is represented by the FLAGS register. 
Each opcode may have an argument byte which will be loaded into the argument register prior to execution of this instruction. 