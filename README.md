# Assignment 1 - Assembly Programming

## 1. Introduction

In this assignment, I worked with x86-64 Assembly using NASM syntax.

The main goal was to learn how data is stored in memory, how CPU
registers work, and how to perform basic mathematical operations.

The program demonstrates: 
Different data types (byte, word, dword,
qword). 
Moving data between memory and registers. 
Addition,subtraction, multiplication, and division. 
Working with positive and
negative numbers.

## 2. Development Environment

I used the following tools:
Assembler:** NASM
IDE:** SASM**
Architecture:** x86-64
**Language:** Assembly

The program has three main sections:

.data - stores variables with initial values.
.bss - reserves memory for results.
.text - contains the program instructions.

## 3. Data Representation

The program uses four data types:

  Type              Size
  ------------ ---------
  DB (Byte)       1 byte
  DW (Word)      2 bytes
  DD (Dword)     4 bytes
  DQ (Qword)     8 bytes

For example:

byte_value  db 0x2A
word_value  dw 0x1234
dword_value dd 0x12345678
qword_value dq 0x1122334455667788

I also learned about different number systems:

-   Binary - uses 0 and 1.
-   Decimal - uses numbers from 0 to 9.
-   Hexadecimal - uses 0-9 and A-F.

The processor uses Little Endian, which means the lowest byte is stored
first in memory.

For example:
0x1122334455667788

Is stored as:
88 77 66 55 44 33 22 11

Negative numbers are represented using Two's Complement. In this
program, the value -37 is stored as a signed 64-bit integer.

## 4. Registers and Instructions

Registers are small storage locations inside the CPU.

The main registers used in my program are:

  Register   Purpose
  ---------- ---------------------------------------
  RAX        Stores values and calculation results
  RCX        Stores the second number
  RDX        Stores the remainder during division

Some instructions used in the program:

MOV 
MOVZX
ADD 
SUB 
IMUL 
DIV
XOR

## 5. Program Results

The program uses two main numbers:

-   First number = 125
-   Second number = 8

The arithmetic results are:

  Operation         Calculation     Result
  ----------------- ------------- --------
  Addition          125 + 8            133
  Subtraction       125 - 8            117
  Multiplication    125 × 8           1000
  Division          125 ÷ 8             15
  Remainder         125 mod 8            5
  Signed addition   -37 + 8            -29

The program also saves the original data values in memory.

## 6. How to Run

1.  Open SASM.
2.  Select NASM and x86-64.
3.  Open `numeric_inspector.asm`.
4.  Assemble and run the program.
5.  Use the debugger to check registers and memory values.

## 7. Screenshots

I uploaded the screenshot in github.

## 8. What I Learned

During this assignment, I learned how Assembly works with memory and CPU
registers. I practiced moving data, using different data types, and
performing mathematical operations.

At first, understanding registers and the DIV instruction was difficult,
but after working with examples, I understood how values are stored and
how the processor uses them. This assignment helped me better understand
how a computer performs operations at a low level. I used ChatGPT and gemini to understand what is going on and helping me writing this README file.
```
