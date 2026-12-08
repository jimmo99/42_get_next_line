*This project has been created as part of the 42 curriculum by ssaavedr.*

# get_next_line

## Description

**get_next_line** is a C function that reads and returns one line at a time from a file descriptor (`fd`). The goal of this project is to learn how **static variables** work in C, how to manage dynamic heap memory safely (`malloc` and `free`), and how to read data at a low level using the `read()` system call.

Each call to `get_next_line()` returns the next line ending with `\n`, except when reaching the end of the file (`EOF`) if the file does not end with a newline. When there is nothing left to read or an error occurs, it returns `NULL`.

### Project structure

```text
.
├── README.md
├── get_next_line.h        # Prototypes, BUFFER_SIZE macro, and required headers
├── get_next_line.c        # Core functions: read_to_stash, extract_line, update_stash, get_next_line
└── get_next_line_utils.c  # Helper functions: ft_strlen, ft_strchr, ft_strjoin, ft_substr
```
## Instructions
### Compilation
Compile the source files together with a test main.c using cc and the flags -Wall -Wextra -Werror. You can choose the buffer size at compile time with -D BUFFER_SIZE=n (if omitted, it defaults to 42 in get_next_line.h):

```Bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
To test edge cases during evaluation, recompile with different buffer sizes:
```
```Bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 get_next_line.c get_next_line_utils.c main.c -o gnl
cc -Wall -Wextra -Werror -D BUFFER_SIZE=9999 get_next_line.c get_next_line_utils.c main.c -o gnl
```
## Usage & Evaluation Test Main
Copy and paste this main.c during evaluation to test any file passed as an argument (for example, ./gnl README.md) or standard input (stdin) if run with no arguments:

```C
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	int		fd;
	char	*line;

	if (argc == 2)
		fd = open(argv[1], O_RDONLY);
	else
		fd = 0;
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line != NULL)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	if (fd > 0)
		close(fd);
	return (0);
}
```
Run it against the README.md itself or read from standard input (Ctrl + D to send EOF):

```Bash
./gnl README.md
./gnl
```
## Algorithm and data structure
### How the algorithm works
Because read() reads fixed chunks of BUFFER_SIZE bytes rather than stopping at \n, one read often grabs characters belonging to the next line. To keep those leftover characters between calls without using forbidden global variables, get_next_line() uses a single static char *stash pointer and splits the work into four functions:

Validation (get_next_line): Checks that fd >= 0 and BUFFER_SIZE > 0. If not, it returns NULL.

Reading (read_to_stash): Allocates a temporary heap buffer of BUFFER_SIZE + 1 bytes and calls read() in a loop until ft_strchr(stash, '\n') finds a newline or read() returns 0 (EOF). Each chunk is appended to stash with ft_strjoin(), which automatically frees the old stash pointer to avoid memory leaks.

Extracting (extract_line): Counts characters in stash up to the first \n (included) or \0 and allocates the exact line to return using ft_substr().

Updating (update_stash): Copies everything after the \n into a new heap string for the next call and frees the old stash. If no \n remains (EOF), stash is freed and set to NULL.

## Data structures
static char *stash: Stored in static memory (.bss segment, initialized to NULL by default) so its pointer persists across function calls while remaining private to get_next_line().

Heap-allocated buffer: Allocated with malloc() instead of a stack array so that extreme compile flags like -D BUFFER_SIZE=10000000 do not cause a stack overflow.

## Resources
### References
man 2 read – reading bytes from a file descriptor and handling EOF (0) and errors (-1).

man 2 open / man 2 close – opening and closing file descriptors in test programs.

man 3 malloc / man 3 free – dynamic heap memory allocation and cleanup.

42 Network Urduliz – Peer-to-peer learning and code reviews.

## Use of AI
In accordance with 42 AI guidelines, all C code and logic were developed by me through peer-to-peer learning. AI was used to review edge cases, check Norminette compliance, and format this README.md. I have reviewed the entire codebase and can explain every function and line during evaluation.
