This program prints the command-line arguments passed to it.

## Concise version
```c
#include <stdio.h>
int main(int c, char **v) { while (--c) puts(*++v); }
```

## Code

```c
#include <stdio.h>

int main(int c, char **v) {
    while (--c)
        puts(*++v);
}
```

## Description

The program takes command-line arguments and prints them to the console. The `main` function accepts two parameters:

- `c`: An integer representing the number of command-line arguments.
- `v`: A pointer to an array of strings containing the command-line arguments.

Inside the `main` function, there is a `while` loop that iterates over the command-line arguments. The loop starts from `c` (excluding the program name) and continues until `c` reaches zero. In each iteration, the `puts` function is called to print the current argument pointed to by `*++v`.

## Usage

To run the program, open a command prompt and execute the compiled executable file, providing command-line arguments. For example:

```
$ ./program arg1 arg2 arg3
```

The program will output:

```
arg1
arg2
arg3
```

Note that the program name itself is not included in the output.