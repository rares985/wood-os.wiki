The libc is the standard library for the C programming language. It consists of the functions you would usually call when writing a C program. Some of the headers in the library include: `stdio.h`, `stdlib.h`, `string.h` and so on.
These functions' implementations are OS dependent, so you will have to write your own implementations.

# Non-standard headers
Other headers, which are also part of libc but which you can use, as they are provided by the compiler, are:
* `stdint.h` - for the `uint8_t`, `uint16_t` and other types
* `stddef.h` - for the `size_t` and `NULL`
* `stdarg.h` - for functions with a variable number of parameters
* `stdbool.h` - for the `bool_t` type

Those headers are special because they are self-standing and are not calling any lower level functions. For example, the `printf` function in the `stdio.h` header would call a lower level `print` function, which directly accesses the video memory. This is why they are not providable by the compiler.