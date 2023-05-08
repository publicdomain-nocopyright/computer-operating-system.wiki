This C program checks if a given string is a valid ASCII or UTF-8 string.

## Code

```c
#include <stdio.h>

int is_ascii(const char* s) { while (*s) if (*s++ & 0x80) return 0; return 1; }

int is_utf8(const char* s) {
    while (*s) {
        if (*s & 0x80) {
            if ((*s & 0xE0) == 0xC0 && (*(s + 1) & 0xC0) == 0x80) { s += 2; continue; }
            if ((*s & 0xF0) == 0xE0 && (*(s + 1) & 0xC0) == 0x80 && (*(s + 2) & 0xC0) == 0x80) { s += 3; continue; }
            if ((*s & 0xF8) == 0xF0 && (*(s + 1) & 0xC0) == 0x80 && (*(s + 2) & 0xC0) == 0x80 && (*(s + 3) & 0xC0) == 0x80) { s += 4; continue; }
            return 0;
        } else s++;
    }
    return 1;
}

int main() { const char* s = "Hello, world!"; printf("String is %s\n", is_ascii(s) ? "ASCII" : (is_utf8(s) ? "UTF-8" : "not ASCII or UTF-8")); return 0; }
```

## Description

The program consists of three main functions:

1. `int is_ascii(const char* s)`: This function takes a string `s` as its input and checks if all the characters in the string are valid ASCII characters (0-127). It returns 1 if the string is valid ASCII and 0 otherwise.

2. `int is_utf8(const char* s)`: This function takes a string `s` as its input and checks if all the characters in the string are valid UTF-8 encoded characters. It returns 1 if the string is valid UTF-8 and 0 otherwise.

3. `int main()`: The main function initializes a string, checks if it is a valid ASCII or UTF-8 string using the `is_ascii` and `is_utf8` functions, and prints the result.

## Usage

To use the program, compile it using a C compiler, such as GCC:

```sh
gcc -o validator validator.c
```

Then, run the compiled program:

```sh
./validator
```

The program will output the result for the given string, indicating whether it is ASCII, UTF-8, or neither:

```
String is ASCII
```

To test a different string, replace the string in the `main()` function and recompile the program.