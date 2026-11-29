# CSE233 (Operating Systems) – Assignment 2
### Basic Forks and C Style Development

## Overview
This is my solution for Assignment 2 in CSE233 (Operating Systems). It's based on the examples we went through in Lab 5, and it covers two things: managing processes in Linux with `fork()`, and understanding what the linker and the loader do when you compile and run a C program.

## Requirements
- Linux
- GCC
- Make

## Project Contents

| File | Description |
|---|---|
| `process_creation.c` | Creates a child process with `fork()` and prints the process IDs of the parent and the child. |
| `file1.c` | Defines the `hello()` function. |
| `file2.c` | Calls `hello()` from `file1.c`. Both files are linked together into `output_program`. |
| `simple_program.c` | A simple program that shows how dynamic libraries get loaded. |
| `Makefile` | Has the commands to build and run everything. |
| `answers.txt` | My written answers and explanations for the assignment questions. |

## Exercises

### 1. Process Creation Using `fork()`
Shows how `fork()` creates a new child process. The parent and the child keep running independently, and each one prints its own process ID.

### 2. Running Processes in the Background
Runs a process in the background with `&`, then uses `jobs` to see what's running.

### 3. Stopping Processes
Finds a process ID with `ps`, then stops the process with `kill`.

### 4. Pausing and Resuming Processes
Pauses a running process and then continues it using:
- `kill -STOP`
- `kill -CONT`

### 5. Role of the Linker
Compiles two separate C files and links them together with GCC into one executable.

### 6. Role of the Loader
Uses `ldd` to list the shared libraries an executable needs when it runs.

## Installation
Build all the programs with:

```bash
make
```

## Usage
Run everything at once:

```bash
make run
```

Or run each program on its own:

```bash
./process_creation
./output_program
./simple_program
```

To build just one program:

```bash
make process_creation
make output_program
make simple_program
```

To delete the compiled files:

```bash
make clean
```

## Built With
- C
- GCC
- Linux system calls
- Make
- Linux commands (`ps`, `jobs`, `kill`, `ldd`)

## Author
Ahmed Ossama

## Project Status
Finished. Done as part of CSE233 (Operating Systems), Assignment 2.

## License
This project is licensed under the [MIT License](https://opensource.org/license/mit).
