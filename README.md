*This project has been created as part of the 42 curriculum by airzane.*

# get_next_line

## Description

`get_next_line` is a C function that reads a file descriptor one line at a time.

```c
char	*get_next_line(int fd);
```

Each call returns the next line from `fd`, including the terminating `\n`. The last line of a file has no `\n` if the file does not end with one. When there is nothing left to read, or when an error occurs, the function returns `NULL`.

The goal of the project is to learn how **static variables** work in C. A static variable keeps its value between function calls, so the function can remember any text it has already read but not yet returned.

The function works with regular files, standard input and any other readable file descriptor. It works with any buffer size, from `1` to very large values.

## Instructions

### Files

| File | Content |
| --- | --- |
| `get_next_line.c` | The `get_next_line` function and its internal helpers |
| `get_next_line_utils.c` | String helpers: `ft_strlen`, `ft_strchr`, `ft_strdup`, `ft_strjoin` |
| `get_next_line.h` | Prototypes, includes and the default `BUFFER_SIZE` |

### Compilation

Compile the files together with your own `main.c`. `BUFFER_SIZE` sets how many bytes are read at a time:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

If `BUFFER_SIZE` is not given, it defaults to `42`.

### Usage example

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("file.txt", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

The caller must `free` every line the function returns.

## Algorithm

### Overview

The function uses one static variable, `stash`. It holds text that was read from the file but not yet returned. Each call goes through three steps:

1. **Read (`read_to_stash`)**
   It reads `BUFFER_SIZE` bytes into a temporary buffer and appends them to `stash`. It repeats until `stash` contains a `\n` or `read` returns `0` (end of file). If `stash` already contains a `\n` from a previous call, it does not read at all.

2. **Extract (`extract_line`)**
   It copies the start of `stash`, up to and including the first `\n`, into a newly allocated string. If there is no `\n`, it copies the whole of `stash`, which is the last line of the file. This string is the line that gets returned.

3. **Clean (`clean_stash`)**
   It keeps only the part of `stash` after the `\n` and frees the rest. That leftover is used at the start of the next call. If nothing is left, `stash` is freed and set to `NULL`.

### Example

With `BUFFER_SIZE = 5` and a file containing `"ab\ncd\nef"`:

| Call | Bytes read | `stash` before extract | Returned | `stash` after |
| --- | --- | --- | --- | --- |
| 1 | `"ab\ncd"` | `"ab\ncd"` | `"ab\n"` | `"cd"` |
| 2 | `"\nef"` | `"cd\nef"` | `"cd\n"` | `"ef"` |
| 3 | nothing (EOF) | `"ef"` | `"ef"` | `NULL` |
| 4 | nothing (EOF) | `NULL` | `NULL` | `NULL` |

### Why this approach

- **It reads as little as possible.** Reading stops as soon as a full line is available, so the whole file is never loaded at once, as the subject requires.
- **It works with any buffer size.** A small `BUFFER_SIZE` just means more reads per line. A large one leaves more text in `stash` for later calls. The buffer is allocated with `malloc` rather than on the stack, so a very large size such as `10000000` does not overflow the stack.
- **It keeps state with a single static variable.** Only `stash` needs to survive between calls. Everything else is local, and no global variables are used.
- **It has no memory leaks.** Every temporary buffer is freed, `ft_strjoin` frees the old `stash` when it builds the new one, and `stash` is freed and set to `NULL` at end of file or on any error.

### Error handling

The function returns `NULL` in these cases:

- `fd` is negative or `BUFFER_SIZE` is `0` or less.
- `read` returns `-1`.
- A `malloc` fails.

In each case `stash` is freed and reset, so no memory leaks.

## Resources

- `man 2 read`, `man 3 malloc`, `man 3 free`
- [Static variables in C – GeeksforGeeks](https://www.geeksforgeeks.org/static-variables-in-c/)
- [File descriptors – Wikipedia](https://en.wikipedia.org/wiki/File_descriptor)
- The 42 Norm (norminette) documentation

### Use of AI

AI was used to:
- Understand key concepts: static variables, file descriptors, how `read()` works, and how to manage a buffer between calls.
- Understand memory management in this project: when the stash must be freed (at EOF, on a `read()` error, on a `malloc` failure) and why it must be reset to `NULL` after `free`.
