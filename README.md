# CSE233(Operating Systems) – Assignment 2
## Basic Forks and C Style Development

### Overview
This project demonstrates basic process management in Linux using C, along with the roles of the Linker and Loader. It is based on the examples covered in Lab 5.

### Requirements
- Linux Operating System
- gcc
- Make

### Project Contents

| File | Description |
|---|---|
| `process_creation.c` | shows the process creation using `fork()`. |
| `file1.c` | Contains the `hello()` function. |
| `file2.c` | Calls the function defined in `file1.c`. |
| `simple_program.c` | shows the dynamic library loading. |
| `Makefile` | Automates compilation and execution of the programs. |
| `answers.txt` | Contains the explanations and answers to the assignment questions. |

### Exercises

#### 1. Process Creation Using fork()
shows  how the `fork()` system call creates a child process. Both parent and child processes execute independently and display their process IDs.

#### 2. Starting Processes in the Background
Uses the `&` operator to run a process in the background and the `jobs` command to list background processes.

#### 3. Stopping Processes
Uses the `ps` command to find a process ID and the `kill` command to terminate a running process.

#### 4. Pausing and Resuming Processes
shows how to pause and resume a process using:
- `kill -STOP`
- `kill -CONT`

#### 5. Role of the Linker
shows how two separate C source files can be compiled and linked together into one executable program using GCC.

#### 6. Role of the Loader
Uses the `ldd` command to display the shared libraries required by an executable program.

### Installation and Usage

Compile all programs:

```bash
make
```

Run all programs using:

```bash
make run
```

Alternatively, run individual programs:

```bash
./process_creation
./output_program
./simple_program
```

To compile an individual program:

```bash
make process_creation
make output_program
make simple_program
```

To remove generated executable files:

```bash
make clean
```

### Technologies Used
- C Programming Language
- gcc
- Linux System Calls
- Makefile
- Linux Process Management Commands

### Authors
Project developed by [Your Name].

### Project Status
Completed as part of the CSE233(Operating Systems) Assignment 2.

### License
This project is licensed under the MIT License. See the `LICENSE` file for details.

