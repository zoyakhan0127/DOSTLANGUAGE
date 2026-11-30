# DostLang Compiler

**DostLang** is a mini programming language developed using C++ as part of our Compiler Construction project.

## Features
- Lexical Analysis
- Syntax Analysis
- Abstract Syntax Tree (AST) Generation
- Semantic Analysis
- Symbol Table Management
- Error Detection and Reporting

## Technologies Used
- C++
- C++17
- Recursive Descent Parsing

## Project Structure
The project contains the source code, test cases, and documentation for the DostLang compiler.

## How to Compile

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -O2 -o dostlang main.cpp lexer.cpp parser.cpp ast_printer.cpp ast.cpp symbol_table.cpp semantic.cpp
```

## How to Run

```bash
./dostlang test.dost
```

On Windows:

```powershell
.\dostlang.exe test.dost
```

## Project Purpose
This project demonstrates the basic working of a compiler through lexical, syntax, and semantic analysis.
