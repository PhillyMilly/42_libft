
*This project has been created as part of the 42 curriculum by pschmunk*

## Description

Libft is a project from the 42 curriculum that consists of creating a custom C library containing a collection of useful functions.

The main objective is to recreate several standard C library functions, as well as implement additional utility functions that can be reused in future C projects.

This project encourages a deeper understanding of the C language, memory management, pointers, and data structures by implementing commonly used functions from scratch.

The resulting library, `libft.a`, provides reusable functions for string manipulation, memory management, character checking, conversion, and linked list operations.

## Library Contents

### 1. Libc Functions

Reimplementations of standard C library functions.

**Character checking and conversion**
- `ft_isalpha` - Checks whether a character is alphabetic.
- `ft_isdigit` - Checks whether a character is a digit.
- `ft_isalnum` - Checks whether a character is alphanumeric.
- `ft_isascii` - Checks whether a character belongs to the ASCII character set.
- `ft_isprint` - Checks whether a character is printable.
- `ft_toupper` - Converts a lowercase character to uppercase.
- `ft_tolower` - Converts an uppercase character to lowercase.

**String manipulation**
- `ft_strlen` - Calculates the length of a string.
- `ft_strchr` - Searches for a character in a string.
- `ft_strrchr` - Searches for the last occurrence of a character.
- `ft_strncmp` - Compares two strings up to a specified number of characters.
- `ft_strlcpy` - Copies a string with size limitation.
- `ft_strlcat` - Concatenates strings with size limitation.
- `ft_strnstr` - Searches for a substring within a limited length.
- `ft_strdup` - Duplicates a string.

**Memory manipulation**
- `ft_memset` - Fills a memory area with a specified byte.
- `ft_bzero` - Sets a memory area to zero.
- `ft_memcpy` - Copies memory from one location to another.
- `ft_memmove` - Copies memory while handling overlapping regions.
- `ft_memchr` - Searches for a byte in memory.
- `ft_memcmp` - Compares two memory areas.
- `ft_calloc` - Allocates and initializes memory to zero.

**Conversion**
- `ft_atoi` - Converts a string into an integer.

### 2. Additional Functions

These functions provide useful string and memory utilities.

- `ft_substr` - Extracts a substring from a string.
- `ft_strjoin` - Concatenates two strings into a newly allocated string.
- `ft_strtrim` - Removes specified characters from the beginning and end of a string.
- `ft_split` - Splits a string into an array of strings using a delimiter.
- `ft_itoa` - Converts an integer into a string.
- `ft_strmapi` - Applies a function to each character of a string and creates a new string.
- `ft_striteri` - Applies a function to each character of a string using its index.
- `ft_putchar_fd` - Writes a character to a file descriptor.
- `ft_putstr_fd` - Writes a string to a file descriptor.
- `ft_putendl_fd` - Writes a string followed by a newline to a file descriptor.
- `ft_putnbr_fd` - Writes an integer to a file descriptor.

### 3. Bonus: Linked List Functions

The bonus part introduces basic linked list manipulation through the `t_list` structure.

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```

The linked list functions include:

- `ft_lstnew` - Creates a new list element.
- `ft_lstadd_front` - Adds an element at the beginning of a list.
- `ft_lstsize` - Counts the elements in a list.
- `ft_lstlast` - Returns the last element of a list.
- `ft_lstadd_back` - Adds an element at the end of a list.
- `ft_lstdelone` - Deletes one list element.
- `ft_lstclear` - Deletes an entire list.
- `ft_lstiter` - Applies a function to every element.
- `ft_lstmap` - Creates a new list by applying a function to each element.

## Instructions

### Requirements

- A C compiler (GCC or Clang).
- GNU Make.
- A Unix-like environment (Linux or macOS).

### Compilation

Clone the repository:

```bash
git clone https://github.com/PhillyMilly/42_libft.git libft
cd libft
```

### Makefile Rules

| Command | Description |
|---|---|
| `make` | Compiles the library. |
| `make all` | Compiles the library. |
| `make clean` | Removes object files (`.o`). |
| `make fclean` | Removes object files and `libft.a`. |
| `make re` | Rebuilds the library from scratch. |

### Using the Library

To use Libft in another C project, include the header file and link the compiled library.

Example:

```c
#include "libft.h"

int main(void)
{
    char *str;

    str = ft_strdup("Hello, Libft!");
    if (!str)
        return (1);

    ft_putendl_fd(str, 1);
    free(str);

    return (0);
}
```


## Technical Choices

- **C language:** Used to understand memory management and low-level programming.
- **Static library:** All functions are compiled into `libft.a`, making them reusable in other projects.
- **Header file:** `libft.h` contains function prototypes and shared structures.
- **Dynamic memory allocation:** Functions that return newly allocated memory require appropriate memory management by the caller.
- **Linked lists:** The bonus section introduces dynamic data structures and pointer manipulation.

## Resources

### Documentation

- [C Library Reference - cppreference](https://en.cppreference.com/w/c)
- [42 School](https://42.fr/)

### Learning Resources

- [GNU Make Manual](https://www.gnu.org/software/make/manual/)

## Project Structure

The project is organized into source files, a header file, and a Makefile.

```text
libft/
├── ft_*.c
├── ft_lst*.c
├── libft.h
├── Makefile
└── README.md
```

The source files contain the individual function implementations, `libft.h` provides their declarations, and the Makefile handles compilation and library generation.
