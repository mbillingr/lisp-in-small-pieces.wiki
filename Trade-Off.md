|                         | eval | bytecode| compile-to c/rust |
|-------------------------|------|---------|-------------------|
| ease of implementation  |  X   |         |                   |
| runtime performance     |      |         |  X                |
| preparation performance |  X   |         |                   |
| flexibility             |      |  X      |                   |
| tail-recursive          |      |  X      |                   |
| non-local control       |      |  X      |                   |
| FFI                     |      |         |  X                |
| Score                   |  2   |  3      |  2                |

I guess I'd stick with Bytecode for an embedded language. Going through the process of compiling an other language seems to cumbersome. Although direct evaluation would be less work in implementation, it's more difficult to implement features such as tail-recursion or call/cc if the host language does not support them. Finally, a bytecode interpreter is not the end of the story; bytecode can be optimized, jit-compiled, or translated into another language...