# get_next_line

Get_next_line (GNL) is a C function that returns a line read from a file descriptor. By repeatedly calling the function, it returns all the lines from the file, one by one, until it reaches the end of file (EOF). GNL mainly touches upon string manipulation, memory management, and the concept of static variables.

## Main Logic

GNL uses the external function `read()` and several helper functions. The most important function is `read()`, which takes three parameters: a file descriptor (`fd`), a memory address (`void *`), and a specified number of bytes (`BUFFER_SIZE`). It attempts to read up to `BUFFER_SIZE` bytes from the file descriptor into the provided memory address.

In this implementation, `BUFFER_SIZE` is defined in `get_next_line.h`, but can be overridden at compilation time using `-D BUFFER_SIZE=n`. GNL should be able to handle different `BUFFER_SIZE` values, ranging from `1` to very large values.

# Instructions

Two common ways to test GNL are:
1. Manually creating text files containing a specific amount of data.
2. Using standard input, which corresponds to file descriptor `0`.

## From Text File

Use the external function `open()` with the first parameter being the filename and the second parameter being `O_RDONLY`, a file access mode flag defined in the `<fcntl.h>` header that instructs `open()` to open a file for reading only.

`open()` then returns a file descriptor (`fd`), which can be passed to GNL to initiate the reading process.

Print the returned string from GNL to display the first line. By repeatedly calling GNL, it will eventually read the entire file until it reaches EOF, at which point it returns `NULL`.

Remember to free each returned line after using it to avoid memory leaks.

## From Standard Input

Set `fd` to `0`, and the program will read standard input from the terminal.

A line can be manually entered by typing text followed by pressing `Enter`. Press `Ctrl + D` to signal EOF.

# Resources

## AI Usage

AI was mainly used for consultative and educational purposes, particularly to explain key concepts such as static variables, standard input, and the `read()` function. It was also employed to test the robustness of the implemented functions.