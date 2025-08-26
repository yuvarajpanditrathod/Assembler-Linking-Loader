# System Software Implementation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Language: C](https://img.shields.io/badge/Language-C-blue.svg)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)](https://www.microsoft.com/windows)

## 📋 Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Input/Output Files](#inputoutput-files)
- [Algorithm Details](#algorithm-details)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements fundamental **System Software** components that form the core of any operating system's program development tools. It includes two major implementations:

1. **Two-Pass Assembler** - Converts assembly language programs into machine code
2. **Linking Loader** - Combines multiple object files and loads them into memory for execution

These implementations demonstrate the core concepts of:
- **Symbol Table Management**
- **Location Counter (LOCCTR) Processing**
- **Opcode Translation**
- **Memory Allocation**
- **External Symbol Resolution**
- **Relocation and Linking**

## 📁 Project Structure

```
System-Software/
├── README.md
├── Assembler/
│   ├── pass1.c                 # Pass 1 of Two-Pass Assembler
│   ├── pass1.exe               # Compiled Pass 1 executable
│   ├── pass2.c                 # Pass 2 of Two-Pass Assembler
│   ├── pass2.exe               # Compiled Pass 2 executable
│   ├── input.txt               # Assembly source code input
│   ├── optab.txt               # Operation Code Table
│   ├── intermediate.txt        # Intermediate file (Pass 1 output)
│   ├── symtab.txt             # Symbol Table
│   ├── objcode.txt            # Object code output
│   ├── output.txt             # Final assembly listing
│   └── length.txt             # Program length information
└── Linking-Loader/
    ├── pass1.c                # Pass 1 of Linking Loader
    ├── pass1.exe              # Compiled Pass 1 executable
    ├── pass2.c                # Pass 2 of Linking Loader
    ├── pass2.exe              # Compiled Pass 2 executable
    ├── algorithm.txt          # Algorithm documentation
    ├── INPUT.DAT              # Object code input (main program)
    ├── INPUT1.DAT             # Object code input (module 1)
    ├── INPUT2.DAT             # Object code input (module 2)
    ├── LINK1IN.DAT           # Additional linking input
    ├── ESTAB.DAT             # External Symbol Table
    ├── OUTPUT.DAT            # Final loaded program
    └── inp.DAT               # Additional input data
```

## ✨ Features

### Two-Pass Assembler
- **Pass 1**: 
  - Assigns memory addresses to all statements
  - Builds Symbol Table (SYMTAB)
  - Generates intermediate file
  - Calculates program length
  
- **Pass 2**:
  - Generates object code using SYMTAB and OPTAB
  - Produces final assembly listing
  - Creates relocatable object program
  - Handles forward references

### Linking Loader
- **Pass 1**:
  - Builds External Symbol Table (ESTAB)
  - Assigns load addresses to control sections
  - Processes Define (D) and Refer (R) records
  
- **Pass 2**:
  - Loads object code into memory
  - Performs address modification
  - Resolves external references
  - Generates executable code

## 🛠️ Prerequisites

- **Operating System**: Windows (PowerShell support)
- **Compiler**: GCC (MinGW) or Microsoft Visual C++
- **Text Editor**: Any text editor for modifying input files
- **Knowledge**: Basic understanding of:
  - Assembly language concepts
  - Memory management
  - System software principles

## 🚀 Installation & Setup

1. **Clone or Download the repository**:
   ```powershell
   git clone https://github.com/yuvarajpanditrathod/Assembler-Linking-Loader.git
   cd System-Software
   ```

2. **Verify Compiler Installation**:
   ```powershell
   gcc --version
   ```

3. **Compile the programs** (if needed):
   ```powershell
   # For Assembler
   cd Assembler
   gcc -o pass1.exe pass1.c
   gcc -o pass2.exe pass2.c
   
   # For Linking Loader
   cd ..\Linking-Loader
   gcc -o pass1.exe pass1.c
   gcc -o pass2.exe pass2.c
   ```

## 📖 Usage

### Running the Two-Pass Assembler

1. **Navigate to Assembler directory**:
   ```powershell
   cd Assembler
   ```

2. **Prepare your input**:
   - Edit `input.txt` with your assembly program
   - Ensure `optab.txt` contains required opcodes

3. **Execute Pass 1**:
   ```powershell
   .\pass1.exe
   ```
   *Generates: `intermediate.txt`, `symtab.txt`, `length.txt`*

4. **Execute Pass 2**:
   ```powershell
   .\pass2.exe
   ```
   *Generates: `objcode.txt`, `output.txt`*

### Running the Linking Loader

1. **Navigate to Linking-Loader directory**:
   ```powershell
   cd Linking-Loader
   ```

2. **Prepare object files**:
   - Ensure `INPUT.DAT`, `INPUT1.DAT`, `INPUT2.DAT` contain object code
   - These are typically generated by assemblers

3. **Execute Pass 1**:
   ```powershell
   .\pass1.exe
   ```
   *Input: Starting load address (hexadecimal)*
   *Generates: `ESTAB.DAT`*

4. **Execute Pass 2**:
   ```powershell
   .\pass2.exe
   ```
   *Generates: `OUTPUT.DAT`*

## 📄 Input/Output Files

### Assembler Files

| File | Type | Description |
|------|------|-------------|
| `input.txt` | Input | Assembly source code with labels, opcodes, operands |
| `optab.txt` | Input | Operation code table (mnemonic → machine code) |
| `intermediate.txt` | Output | Address, label, opcode, operand for each line |
| `symtab.txt` | Output | Symbol table (symbol → address mapping) |
| `objcode.txt` | Output | Object code in standard format |
| `output.txt` | Output | Complete assembly listing |
| `length.txt` | Output | Total program length |

### Linking Loader Files

| File | Type | Description |
|------|------|-------------|
| `INPUT*.DAT` | Input | Object code files from assembler |
| `ESTAB.DAT` | Output | External Symbol Table |
| `OUTPUT.DAT` | Output | Final executable code in memory |

## 🔍 Algorithm Details

### Two-Pass Assembler Algorithm

**Pass 1:**
1. Initialize LOCCTR to starting address
2. Read first line of source
3. If START directive, set LOCCTR = operand
4. For each line until END:
   - If label exists, add to SYMTAB
   - Search OPTAB for opcode
   - Increment LOCCTR based on instruction type
   - Write to intermediate file

**Pass 2:**
1. Read intermediate file and SYMTAB
2. For each line:
   - Search OPTAB for machine code
   - If operand is symbol, get address from SYMTAB
   - Generate object code
   - Write to output files

### Linking Loader Algorithm

**Pass 1:**
1. For each control section:
   - Process Header (H) record
   - Process Define (D) records → ESTAB
   - Process Refer (R) records
   - Assign addresses to control sections

**Pass 2:**
1. For each Text (T) record:
   - Load object code at specified address
   - Process Modification (M) records
   - Perform address relocation
   - Resolve external references

## 💡 Examples

### Sample Assembly Input (`input.txt`):
```assembly
**      START   2000
**      LDA     FIVE
**      STA     ALPHA
**      LDCH    CHARZ
**      STCH    C1
ALPHA   RESW    2
FIVE    WORD    5
CHARZ   BYTE    C'Z'
C1      RESB    1
**      END     **
```

### Sample Object Code Format:
```
H^PROGA^002000^000063
T^002000^0A^032054^77100004^050014
E^002000
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎓 Academic Context

This implementation is part of a **System Software Laboratory** course and demonstrates:
- **Compiler Design** principles
- **Operating System** concepts
- **Computer Architecture** understanding
- **Data Structures** application in system programming

## 📧 Contact

For questions or suggestions regarding this implementation, please create an issue in the repository.

---

**Note**: This is an educational implementation designed for learning system software concepts. For production use, consider using established assemblers and linkers.
