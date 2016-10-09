# Design Philosophy

Conceptum is aimed to be 1: Lightweight, 2: Fast, 3: Educational.

Therefore, the current design for Conceptum DOES NOT include functions. All codes are executed from top to down in a linear fashion, with occational `goto`s and `if` statements.

The core part of the lexer can be found in the `parser()` function. The lexer contains a gigantic `if` control statement, mapping a `char *` instruction read from a file to the actual macro. Macros are used in lieu of enums or structs to provide the best performance.

The core part of the interpreter can be found in the `event_loop()` function. The core part consists of a gigantic `switch()` control statement that dispatches different actions based on different instruction macros. Since Conceptum is a stack-based VM, instructions are easy to interpret, as only occationally an one and only parameter is needed.

Being completely none-oriented, storage in Conceptum is easy. Everything is stored in one single stack allocated in the `run()` function. All operation functions such as `concept_iadd()` utilize pointers to access and modify the contents of the stack. Note that references are not always used; One needs to `malloc()` a memory space in order to store a local variable inside the stack, and maintain its usability (but not get collected by the system). In order to monitor `malloc()` usages and memory leaks, Conceptum utilizes the [memman](https://github.com/frjalex/memman) library to keep track of memory usage. The `memman` library stores the address of the memory space in a stack every time its wrapper function `rmalloc()` is called. In the end, `cleanup()` is executed, where all pointers stored on `memman`'s stack gets `free`'d.