# alx-low_level_programming

**Coursework for the low-level programming specialisation of the ALX Software Engineering programme: C from "Hello, World" to hash tables and search algorithms.**

## What it covers

Each `0xNN-topic` folder is one project from the ALX low-level programming curriculum and holds the C solutions (and, where the project asks for them, shell scripts, Makefiles or Python files) for that project's tasks. Most folders have their own `README.md` with the task descriptions.

## Projects

| Folder | Topic |
| --- | --- |
| `0x00-hello_world` | Hello World: preprocessing, compiling and assembling C, small C programs |
| `0x01-variables_if_else_while` | Variables, `if`/`else`, `while` loops |
| `0x02-functions_nested_loops` | Functions and nested loops |
| `0x03-debugging` | Debugging C programs |
| `0x04-more_functions_nested_loops` | More functions and nested loops (`_isupper`, `_isdigit`, ...) |
| `0x05-pointers_arrays_strings` | Pointers, arrays and strings (part 1) |
| `0x06-pointers_arrays_strings` | Pointers, arrays and strings (part 2): `strcat`, `strncat`, `strncpy`, ... |
| `0x07-pointers_arrays_strings` | Pointers, arrays and strings (part 3): `memset`, `memcpy`, `strchr`, ... |
| `0x08-recursion` | Recursion |
| `0x09-static_libraries` | Static libraries (`libmy.a`, `create_static_lib.sh`) |
| `0x0A-argc_argv` | Command-line arguments (`argc`, `argv`) |
| `0x0B-malloc_free` | `malloc` and `free` |
| `0x0C-more_malloc_free` | More `malloc` and `free` |
| `0x0D-preprocessor` | The C preprocessor: macros and header files |
| `0x0E-structures_typedef` | Structures and `typedef` |
| `0x0F-function_pointers` | Function pointers |
| `0x10-variadic_functions` | Variadic functions |
| `0x12-singly_linked_lists` | Singly linked lists |
| `0x13-more_singly_linked_lists` | More singly linked lists |
| `0x14-bit_manipulation` | Bit manipulation |
| `0x15-file_io` | File I/O and file descriptors |
| `0x17-doubly_linked_lists` | Doubly linked lists |
| `0x18-dynamic_libraries` | Dynamic (shared) libraries |
| `0x1A-hash_tables` | Hash tables (djb2, key index, set/get/print/delete, sorted hash table) |
| `0x1C-makefiles` | Makefiles |
| `0x1E-search_algorithms` | Search algorithms (linear, binary, jump, interpolation, exponential, ...) |

## Compile and run

The projects are written for `gcc` on Linux with the ALX flags. Compile a task together with its test `main.c`:

```sh
gcc -Wall -pedantic -Werror -Wextra -std=gnu89 0-isupper.c main.c -o isupper
./isupper
```

Notes:

- `main.c` files are the test drivers supplied with each task; the headers (`main.h`, `lists.h`, `hash_tables.h`, `search_algos.h`, ...) sit next to the sources.
- Some tasks need extra files, for example `_putchar.c` in the early projects.
- Folders with a `Makefile` (`0x1C-makefiles`) are built with `make -f <Makefile name>`.
- The library projects include scripts that build the library: `0x09-static_libraries/create_static_lib.sh` and `0x18-dynamic_libraries/1-create_dynamic_lib.sh`.

## Author

Bereket Zelalem
