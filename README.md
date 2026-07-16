## Custom `string.h` Library (s21_string)  
##### *An academic implementation of the standard `<string.h>` library in C11, extended with custom formatting engines (`sprintf` and `sscanf`) and utility functions inspired by higher-level string classes.*
------------------------------
## 📖 Project Overview
This project is focused on low-level memory control and procedural algorithms. By rewriting these standard functions from scratch without using any existing string processing libraries, the codebase demonstrates a firm grasp of pointer arithmetic, memory blocks, buffer management, and tokenization.  
## Key Objectives

* Eliminate Code Duplication: Adhere to strict structured programming principles.
* Platform Awareness: Implement OS-conditional macro checks for error codes.
* Verification: Complete an intensive unit-testing suite ensuring zero segment faults or memory leaks.

------------------------------
## 🛠️ Technical Specifications
## 1. Requirements & Standards Compliance

* Standard: ISO C11 compliant, compiling under gcc.
* Environment Base: Built against the POSIX.1-2017 specification without legacy/obsolete constructs.
* Code Style: Strictly adheres to the Google C++ Style Guide rules adapted for C.
* Design Philosophy: Structured programming principles ensuring modularity and zero code duplication.
* Prefixing: Every custom function is explicitly isolated using the `s21_` prefix.

## 2. Core Features

## Base string.h Functions (Part 1)
* Memory Blocks: `s21_memchr`, `s21_memcmp`, `s21_memcpy`, `s21_memset`
* Concatenation & Copying: `s21_strncat`, `s21_strncpy`
* Searching & Analysis: `s21_strchr`, `s21_strncmp`, `s21_strcspn`, `s21_strlen`, `s21_strpbrk`, `s21_strrchr`, `s21_strstr`
* Tokenization: `s21_strtok`
* System Diagnostics: `s21_strerror` (uses isolated, macro-controlled hardcoded error lookups for Linux and macOS systems without referencing prohibited standard lists like sys_errlist).

## Format Engines (`sprintf` & `sscanf`) (Parts 2, 3, & 4)
Custom text parser arrays replicating input/output streaming behavior matching the standard prototypes:
* Specifiers: `c`, `d`, `f`, `s`, `u`, `%`, `g`, `G`, `e`, `E`, `x`, `X`, `o`, `p`, `n`
* Flags: `-`, `+`,` `(space), `#`, `0`
* Width & Precision: Explicit integers or dynamic runtime mappings handled via the `*` flag.
* Length Modifiers: `h`, `l`, and `L` (for long double floating points).

## Class String Utilities (C#-Inspired Bonus) (Part 5)
C#-inspired, dynamic heap-allocated functions processing null-terminated ASCII strings safely:

* `s21_to_upper` / `s21_to_lower` — Case transformation copies.
* `s21_insert` — Injects a string into a target index.
* `s21_trim` — Filters out matching boundary bytes.

------------------------------
## 🚀 Getting Started
## Workspace tree
```
src/  
  ├── s21_string.h       # Master Library Header  
  ├── s21_string.c       # Core String Logic Implementations  
  ├── s21_sprintf.c      # Formatting Output Engine  
  ├── s21_sscanf.c       # Formatting Input Engine  
  ├── s21_extensions.c   # Part 5 Extra Utilities  
  ├── Makefile           # Multi-target Automation File  
  └── tests/             # Comprehensive Testing Module  
```
## Build Commands
Navigate to your src/ directory to control the compilation pipeline:
```
# Build the s21_string.a static library
make s21_string.a

# Compile and execute the full test suite
make test

# Wipe build artifacts and binaries
make clean
```
------------------------------
## ⚙️ Testing & Code Coverage
Verification is handled via the Check unit testing framework, matching custom functional outputs against actual standard library responses.
```
# Running GCOV Reports
make gcov_report
```
* Target Limit: Minimum of 80% code coverage verified across every independent code block.

------------------------------


